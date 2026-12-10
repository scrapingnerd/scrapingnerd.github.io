---
layout: post
title: "Anti-Bot Difficulty Rankings Are Cost Models: Reading AWS WAF Bot Control From the Scraper's Side"
date: 2026-12-10 10:00:00 +0700
permalink: /data-engineering/anti-bot-difficulty-rankings-aws-waf-bot-control-cost-model/
categories: [Data Engineering, Web Scraping, Analysis]
tags: [Anti-Bot, AWS WAF, Bot Control, Rate Limiting, Cloudflare, DataDome, Cost Model, Apify]
author: Scraping Nerd
description: "Why 'easiest to hardest' anti-bot rankings mislead, what AWS WAF's documented thresholds (token reuse, immunity time, rate windows, 2027 pricing) imply for crawler design, and a per-request cost view of each escalation tier."
---

[Web Scraping FYI's overview of anti-bot protections](https://webscraping.fyi/overview/anti-bot-protections/) ranks nine vendors from easiest to hardest: AWS WAF, Imperva, Cloudflare, PerimeterX, Kasada, Arkose Labs, Akamai, DataDome, F5 Shape [1]. Rankings like this get passed around a lot. I think they are more useful when read as a statement about cost: how much client-side machinery you need per successful request, and how fast that cost grows with volume.

AWS WAF is a good vendor to test that idea on, because it is the only one of the nine that publishes its thresholds. The docs list the request counts, time windows and token rules that trigger each Bot Control rule, and the price the site owner pays for each one. The other eight treat that information as a trade secret.

## What the ranking measures

The overview gives each vendor a set of detection techniques and a difficulty label [1]. Grouped by where the check runs:

| Layer | Example vendors (per [1]) | What the scraper must supply |
|---|---|---|
| Static request (TLS, HTTP/2, headers, IP) | All nine. Cloudflare is the clearest case | Browser-like TLS and HTTP/2, clean IPs |
| Client-side script result | Cloudflare JS challenge, Imperva reese84, Kasada proof-of-work, AWS `challenge.js` | A JS engine that passes environment checks |
| Device fingerprint | DataDome, PerimeterX, Akamai sensor data (`_abck`), F5 VM | A coherent real browser |
| Behavior over time | DataDome, PerimeterX, AWS Targeted ML | Plausible pacing and sessions |
| Interactive challenge | Turnstile, DataDome slider, Arkose FunCaptcha | A human, or a solving service |

The vendor order tracks how far down this table each product goes by default, and whether its model is shared across customers or trained per customer. DataDome sits near the bottom because the overview says it runs "per-customer ML models" [1]. Your traffic is compared against that one site's baseline, so a setup that passes on one DataDome customer tells you little about the next.

There are two reasons to hold the ranking loosely. The page is undated, and its per-vendor success rates (94% to 98%) all link to bypass pages run by one commercial scraping API [1]. Those numbers measure that product on its own chosen targets, so they should not be read as a vendor-neutral difficulty score. A narrow spread like 94 to 98% also says little about the ordering.

The more important problem is that difficulty is set per site, not per vendor. AWS WAF ranks as easiest because its Common level only analyzes static request data for self-identifying bots [2]. A site that enables the Targeted level, attaches the JavaScript SDK to its login pages, and blocks absent tokens behaves very differently from the AWS WAF in the ranking.

## AWS WAF in numbers

Everything below comes from the AWS WAF Developer Guide.

The response codes tell you which action fired. A Challenge returns HTTP 202 with `x-amzn-waf-action: challenge`. A CAPTCHA returns HTTP 405 with `x-amzn-waf-action: captcha`. The interstitial HTML is only sent when the request has `Accept: text/html`; other requests get the bare status and header [3].

State lives in an encrypted `aws-waf-token` cookie. It holds the timestamps of the last solved challenge and CAPTCHA, client signals, browser interrogation results, and, when the site uses the SDK, "mouse movements, key presses, and interactions with any HTML form" [4]. By default a token is accepted only when its domain exactly matches the `Host` header, so a token from `www.example.com` doesn't carry over to `api.example.com` unless the owner configured a token domain list [5].

Tokens expire based on immunity time. The default is 300 seconds. The minimum is 300 s for challenges and 60 s for CAPTCHA, and the maximum is 259,200 s, which is three days [6].

The Targeted level adds these rules [2]:

| Rule | Trigger | Default action |
|---|---|---|
| `TGT_VolumetricIpTokenAbsent` | 5+ requests from one client in 5 min without a valid token | Challenge |
| `TGT_VolumetricSession` | Session volume above a learned baseline, 5 min window | CAPTCHA |
| `TGT_TokenReuseIp` Low / Medium / High | Same token from more than 2 / 5 / 8 IPs in 5 min | Count / CAPTCHA / Block |
| `TGT_TokenReuseCountry` | More than 1 / 2 / 3 countries | Count / CAPTCHA / Block |
| `TGT_TokenReuseAsn` | More than 1 / 2 / 3 ASNs | Count / CAPTCHA / Block |
| `TGT_ML_CoordinatedActivity*` | ML on cross-client patterns. Can take up to 24 h to go into effect | Challenge / CAPTCHA |

Plain rate-based rules sit beside these. Their windows are 60, 120, 300 or 600 s (default 300), and the minimum limit is 10 requests [7]. AWS's own comparison puts mitigation lag at "usually 30-50 seconds" for rate-based rules and "usually less than 10 seconds" for Targeted Bot Control. It describes the Targeted rules as aimed at "slow scrapers" [8].

## What those thresholds mean for crawler design

The token-reuse rules work against the usual scaling pattern. A common design solves the challenge once in a headless browser, extracts the cookie, then spreads cheap HTTP requests across a rotating proxy pool. That design lands in `TGT_TokenReuseIp` once the token appears on a third IP within five minutes, and gets blocked outright after the ninth [2]. On a Targeted deployment, the unit you scale is a session pinned to one IP and one token. Throughput comes from running more of those sessions in parallel.

The 300-second default immunity time sets your re-challenge rate. A sticky session that runs for an hour has to pass a fresh challenge roughly 12 times, if the owner kept the default. Each pass needs a JS-capable client, so browser time per hour is roughly fixed regardless of how many pages you fetch in between.

The ML rules have a 24-hour warm-up [2]. A crawler can run cleanly for a day and then degrade without any change on your side. When you evaluate a new target, run the test for at least a day before deciding a configuration works.

Defender pricing also tells you which configuration you're likely to meet. Through January 31, 2027, Common costs $1 per million requests with 10 million free per month, and Targeted costs $10 per million with 1 million free [9]. A tenfold price difference is why many AWS-hosted sites stop at Common, and why the ranking calls AWS WAF easy. From February 1, 2027, AWS includes Common Bot Control, CAPTCHA and Challenge in base protection, and Targeted becomes a $5 per million "premium request" on top of the $0.60 base [9]. Challenge actions stop costing the site owner anything extra, so expect to see more of them on AWS-hosted sites next year.

## A cost model for the escalation ladder

The overview's "Choosing the Right Approach" table [1] is an escalation ladder: plain HTTP client, TLS-impersonating client (`curl-cffi`, `primp`), headless or anti-detect browser, CAPTCHA solver plus browser, managed scraping API. Each rung multiplies the cost per successful page:

```
cost_per_page = (compute + proxy_bandwidth + solver_fees) / success_rate
              + engineering_hours_per_month / pages_per_month
```

From plain HTTP to a TLS-impersonating client, compute barely changes and success rate jumps on Cloudflare-style static checks. Moving to a browser multiplies compute and bandwidth many times over, because you now load the assets and scripts behind every page. Solvers add a per-challenge fee. The engineering term is the one most teams leave out. It grows with the number of distinct vendors you target, and with how often those vendors retrain. Per-customer models like DataDome's make it grow with the number of sites as well.

That gives a practical rule. Stay on the lowest rung that holds a stable success rate over 24 hours. Once the engineering term dominates, compare against a per-result price. For social platforms that comparison is easy to run: [Ultimate TikTok Scraper](https://apify.com/novi/tiktok-scraper-ultimate?fpr=7hce1m), [X.com Twitter API Scraper](https://apify.com/xtdata/twitter-x-scraper?fpr=7hce1m) and [Twitter (X) Followers & Following Scraper](https://apify.com/xtdata/twitter-x-followers-following-scraper?fpr=7hce1m) all charge per result on [Apify](https://apify.com/?fpr=7hce1m), so the managed cost per thousand rows is a published number you can put next to your own estimate.

The open question for me is how stable these numbers are. AWS publishes its thresholds, so you can design around them. The other eight vendors don't, and a ranking built on 94 to 98% success claims can't show how quickly any of them adapt. If you have measured how long a working configuration lasts against DataDome or Kasada, I would like to see that data.

## References

1. [Web Scraping FYI: Anti-Bot Protections overview](https://webscraping.fyi/overview/anti-bot-protections/)
2. [AWS WAF Developer Guide: Bot Control rule group](https://docs.aws.amazon.com/waf/latest/developerguide/aws-managed-rule-groups-bot.html)
3. [AWS WAF Developer Guide: CAPTCHA and Challenge action behavior](https://docs.aws.amazon.com/waf/latest/developerguide/waf-captcha-and-challenge-actions.html)
4. [AWS WAF Developer Guide: Token characteristics](https://docs.aws.amazon.com/waf/latest/developerguide/waf-tokens-details.html)
5. [AWS WAF Developer Guide: Token domains and domain lists](https://docs.aws.amazon.com/waf/latest/developerguide/waf-tokens-domains.html)
6. [AWS WAF Developer Guide: Token immunity times](https://docs.aws.amazon.com/waf/latest/developerguide/waf-tokens-immunity-times.html)
7. [AWS WAF Developer Guide: Rate-based rule statement](https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statement-type-rate-based.html)
8. [AWS WAF Developer Guide: Rate limiting options](https://docs.aws.amazon.com/waf/latest/developerguide/waf-rate-limiting-options.html)
9. [AWS WAF pricing](https://aws.amazon.com/waf/pricing/)
