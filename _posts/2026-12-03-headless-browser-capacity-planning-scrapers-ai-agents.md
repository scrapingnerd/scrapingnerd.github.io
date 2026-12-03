---
layout: post
title: "Headless Browser Capacity Planning for Scrapers and AI Agents: Reading a 13-Browser Benchmark"
date: 2026-12-03 12:30:00 +0700
permalink: /data-engineering/headless-browser-capacity-planning-scrapers-ai-agents/
categories: [Data Engineering, Web Scraping, Analysis]
tags: [Headless Browsers, Lightpanda, Camoufox, Patchright, Puppeteer, Playwright, AI Agents, Capacity Planning, Apify]
author: Scraping Nerd
description: "Turning Ujeebu's November 2026 test of 13 headless browsers into sessions per server, rent-versus-own math, and a tiered engine router that escalates from Lightpanda to Chrome to Camoufox on contract failures."
---

On 19 November 2026, Ujeebu ran 13 headless browsers through five rounds on one 8 vCPU, 15 GB Ubuntu VM: memory, render speed, rendering fidelity, stealth and CAPTCHAs. Their [write-up](https://ujeebu.com/blog/new-headless-browsers-for-scraping-and-ai-agents) concludes that no browser wins all five. Lightpanda, Obscura and Moli used 2.5 to 8 times less memory than headless Chrome, none of them completed a JavaScript login that Chrome handled, and warm Chrome rendered their React test pages fastest.

That result is more useful as input to a capacity model than as a ranking. If no engine does everything, the practical question for a scraping fleet is which share of your traffic each engine can carry, how many sessions that buys per server, and how you detect the pages a light engine got wrong. All measurements below are Ujeebu's unless stated otherwise; the derived numbers are ours.

## What the test can and cannot tell you

The setup is narrow: one VM, one day, medians of three runs, about 40 page loads per browser, mostly on [scrape.li](https://scrape.li/), Ujeebu's own React test site. Memory is peak PSS of the browser processes with the Node or Python driver excluded. Every Chromium-based tool drove the same Chrome for Testing 157 binary, so differences between Puppeteer, Playwright, Patchright, Zendriver, Nodriver and Pydoll come from launch flags and patches, not Chrome versions.

Two consequences for anyone extrapolating. The per-tab memory slopes come from ten light pages; a real product page with third-party scripts will cost more. And three runs give you a median without any useful variance estimate, so treat differences under about 20% as noise.

## Memory as base plus slope

Ujeebu reports memory for one page and for ten pages at once. That fits a simple model: a fixed base for the browser plus a per-tab slope.

| Engine (driver) | 1 page | Extra tab | Isolated sessions in 12 GB | Tabs in one browser, 12 GB |
|---|---:|---:|---:|---:|
| Lightpanda 1.0.4 | 47 MB | +4 MB | 261 | ~3,060 |
| Obscura 0.2.7 | 70 MB | +18 MB | 175 | ~680 |
| Moli 1.1.26 | 88 MB | +13 MB | 139 | ~940 |
| Chrome headless shell (Puppeteer) | 216 MB | +29 MB | 56 | ~417 |
| Chrome new headless (Puppeteer) | 360 MB | +29 MB | 34 | ~412 |
| Kitesurf, local on workerd | 382 MB | +37 MB | 32 | ~322 |
| Patchright 1.64.3 | 391 MB | +30 MB | 31 | ~397 |
| Zendriver 0.17.1 | 415 MB | +26 MB | 29 | ~457 |
| Camoufox (Firefox 158) | 889 MB | +90 MB | 13 | ~127 |

"Isolated" assumes one browser process per session, which is what you want when sessions carry cookies or proxy identities that must not mix: `12,288 MB / one-page memory`. "Tabs in one browser" assumes a shared process: `1 + (12,288 - base) / slope`. The second column is an upper bound. With 8 vCPUs, the CPU runs out long before 3,000 Lightpanda tabs do anything useful, and Ujeebu's ten-tab batch already took about 2 seconds on the fastest engines.

The cheapest saving needs no new engine. The same Chrome binary used 216 MB as the headless shell and 360 MB in new headless mode, and the Python CDP libraries pushed it to 415 to 518 MB for the same page. Playwright launches the shell by default and Puppeteer launches new headless. Switching modes moves you from 34 to 56 isolated sessions on the same box.

Lightpanda's advantage grows with tab count. One page is 4.6 times lighter than the Chrome shell; ten pages at once (83 MB against 481 MB) are 5.8 times lighter, because the slope is 4 MB against 29 MB.

Kitesurf's numbers depend on where it runs. On a self-hosted box the idle workerd runtime alone took 324 MB, which puts one local Kitesurf in Chrome's weight class. On Cloudflare that runtime is shared, and Cloudflare's own benchmark reports 35 to 55 MiB per render.

## Latency: cold start and warm render favor different engines

| Engine | Cold start to content | Warm `/js-render/` | Ten tabs at once |
|---|---:|---:|---:|
| Chrome headless shell (Puppeteer) | 2,285 ms | 91 ms | 2,124 ms |
| Zendriver | 2,115 ms | 89 ms | 2,861 ms |
| Patchright | 2,162 ms | 210 ms | 1,807 ms |
| Lightpanda | 1,859 ms | 324 ms | 1,865 ms |
| Obscura | 2,313 ms | 495 ms | 6,411 ms |
| Kitesurf, local | 2,742 ms | 778 ms | 7,391 ms |
| Camoufox | 7,562 ms | 234 ms | 10,364 ms |

Cold start includes a deliberate one-second delay on the test page. Warm, Chrome rendered the React pages 3.5 times faster than Lightpanda (91 ms against 324 ms). Ujeebu's explanation is that the new engines run V8 but implement the DOM and event loop themselves, and a React app spends its time there.

For capacity planning this means the light engines pay off in workloads dominated by short, cold sessions: one page per session, fresh identity each time, which is a common scraping pattern. Long agent sessions that render many pages in one warm browser lose some of the memory gain to slower rendering, and on CPU-bound boxes a 3.5x render cost can cancel a 4.6x memory saving.

Ujeebu's harness also caught a bug worth checking in your own code. Puppeteer's `waitForFunction` polls on `requestAnimationFrame` by default, and Chrome does not run animation frames in background tabs. Their first ten-tab run reported 1 of 10 pages rendered when all ten had rendered. Polling on a timer fixed it:

```javascript
// default polling is 'raf': never fires in a background tab
await page.waitForFunction(() => document.querySelectorAll('.quote-card').length > 0, { polling: 50 });
```

## Fidelity fails one missing API at a time

Feature counts look reassuring until you see which feature is missing. Moli passed 27 of 28 JavaScript feature checks; the missing one was `IntersectionObserver`, which is exactly what the infinite-scroll page uses, so Moli stopped at 12 of 60 products. Lightpanda has no layout engine, so Puppeteer's `click()` fails ("Node is either not clickable or not an Element") because it needs a box model. A DOM click through `element.click()` worked and loaded all 48 products.

For agents, the login round is the one to read closely. Lightpanda, Obscura and Moli could not complete scrape.li's login, which happens entirely in the page's JavaScript. Kitesurf rendered the logged-in profile locally, but the session cookie never appeared in its cookie store. Ujeebu notes that nothing errors: the page just never changes.

A failure that raises no exception gets past naive retry logic. You need an output contract on every record (required fields present, counts in range) and a rule for what happens when it fails. Our earlier post on [catching silent scraper failures](/data-engineering/catching-silent-scraper-failures-simhash-adaptive-contracts/) covers contract design; here it becomes the trigger for switching engines.

## A tiered router that escalates on contract failure

Combining the rounds gives a three-tier fleet:

- Lightpanda for read-only pages that do not fight bots: lowest memory, fastest cold start.
- Chrome headless shell for logins, screenshots, layout-dependent clicks and anything Lightpanda renders incompletely.
- Camoufox, or Zendriver if you want to stay on Chromium, for targets with strict fingerprinting, at 13 isolated sessions per 12 GB.

The routing rule starts each task at the cheapest tier its requirements allow and moves up when the output contract fails:

```python
from dataclasses import dataclass

TIERS = ("lightpanda", "chrome-shell", "camoufox")


@dataclass(frozen=True)
class Task:
    url: str
    needs_login: bool = False
    needs_screenshot: bool = False
    strict_fingerprinting: bool = False


def first_tier(task: Task) -> str:
    if task.strict_fingerprinting:
        return "camoufox"
    if task.needs_login or task.needs_screenshot:
        return "chrome-shell"
    return "lightpanda"


def next_tier(current: str) -> str | None:
    position = TIERS.index(current)
    return TIERS[position + 1] if position + 1 < len(TIERS) else None


def passes_contract(record: dict, required: tuple[str, ...]) -> bool:
    return all(record.get(field) not in (None, "", []) for field in required)


def scrape_with_escalation(task: Task, render, required: tuple[str, ...]) -> tuple[str, dict]:
    tier = first_tier(task)
    while tier:
        record = render(tier, task.url)
        if passes_contract(record, required):
            return tier, record
        tier = next_tier(tier)
    raise RuntimeError(f"every tier failed the contract for {task.url}")
```

`render` is your own function that drives the named engine and returns a dict. Log the tier each URL finishes on. After a day you have a per-domain escalation rate, and that rate decides the fleet mix: if 20% of a domain's pages escalate to Chrome, start that domain on Chrome and stop paying for the failed Lightpanda attempt.

The same split works for agents. Vercel's agent-browser 0.43 drove both engines through one ref-based CLI. With Chrome the daemon and browser used 506 MB; with `--engine lightpanda` they used 60 MB and the same "Load more" clicks worked, because the CLI clicks through the DOM. Agents that only read can run on the light tier; agents that log in need Chrome.

## Stealth is a consistency problem

The stealth round matches what we found in our [cross-layer fingerprint audit](/data-engineering/cross-layer-browser-fingerprint-auditing-ja4-http2-client-hints/): detectors compare what a browser claims with how it connects.

- Plain headless Chrome scored 100% headless on CreepJS whichever library launched it.
- Patchright cut rebrowser's flags from 9 (stock Playwright) to 4 by removing protocol leaks such as `Runtime.enable`, but kept the `HeadlessChrome` User-Agent.
- Zendriver rewrote the User-Agent too and had the best Chromium scores (1 of 31 sannysoft checks failed, 33% on CreepJS).
- Camoufox had no rebrowser flags and 0% headless, with a TLS and HTTP/2 fingerprint identical to stock Firefox 160.
- Moli passed all 30 sannysoft checks while its TLS handshake looked nothing like Chrome's, and Obscura's default build spoke HTTP/1.1 under a Chrome User-Agent.

Add this to your fingerprint tests: the same Chrome binary sent 18 TLS extensions when Puppeteer or the Python libraries launched it and 17 when Playwright or Patchright did. Launch flags reach the handshake, so pin your driver version along with the browser.

## CAPTCHA demos mostly measure the demo

Plain headless Chrome, with `navigator.webdriver` set to true and a datacenter IP, scored 0.9 on a reCAPTCHA v3 demo. Every Chromium build passed Cloudflare's Turnstile demo, which turned out to use Cloudflare's documented always-pass test key. On a real key in managed mode, no browser got a token without a click, stealth builds included.

In practice, this round measured whether the vendor script runs at all. Chrome, Camoufox and Moli ran it; Lightpanda and Kitesurf never showed the widget. Beyond that, IP reputation, pacing and the site's challenge settings decide the outcome, and none of those is a browser property. If you benchmark anti-bot performance, use a production key and record which IP pool each run used.

## Rent or own

Ujeebu also collected list prices for hosted browsers on the same day. Per browser-hour after free allowances: Anchor $0.05 plus $0.01 per browser, Kernel about $0.06, Browser Use Cloud $0.06, Lightpanda Cloud $0.08, Cloudflare Browser Run $0.09, Steel and Hyperbrowser $0.10, Browserbase $0.12. Proxy traffic is extra on most, at $5 to $12 per GB.

Holding 56 Chrome sessions open for an hour, the headless-shell capacity of one 15 GB box, costs $2.80 to $6.72 at those rates before proxies. Compare that with your hourly VM price. Self-hosting wins when sessions run near-continuously; renting wins for bursty workloads, and for teams that would otherwise maintain stealth patches and CAPTCHA handling themselves, which most of the paid plans bundle.

For social platforms there is a third option: skip the browser. Sites like TikTok and X rotate request signatures and score sessions, which raises maintenance costs for any fleet. Pay-per-result APIs on [Apify](https://apify.com/?fpr=7hce1m) return JSON instead: the [Ultimate TikTok Scraper](https://apify.com/novi/tiktok-scraper-ultimate?fpr=7hce1m) covers profiles, hashtags, keywords and comments, the [X.com Twitter API Scraper](https://apify.com/xtdata/twitter-x-scraper?fpr=7hce1m) covers search, profiles and replies, and the [YouTube Transcript API](https://apify.com/novi/youtube-transcript-api?fpr=7hce1m) returns timestamped transcripts for RAG pipelines.

## References

- Ujeebu, [We Put 13 Headless Browsers for Scraping and AI Agents to the Test](https://ujeebu.com/blog/new-headless-browsers-for-scraping-and-ai-agents), tests run 19 November 2026. All memory, latency, fidelity, stealth, CAPTCHA and pricing figures above come from this article; sessions per 12 GB and hourly fleet costs are our calculations from its numbers.
- Ujeebu, [scrape.li](https://scrape.li/) test site.
- Puppeteer, [`Page.waitForFunction` polling option](https://pptr.dev/api/puppeteer.page.waitforfunction).
- Scraping Nerd, [Catching Silent Scraper Failures](/data-engineering/catching-silent-scraper-failures-simhash-adaptive-contracts/) and [Cross-Layer Browser Fingerprint Auditing](/data-engineering/cross-layer-browser-fingerprint-auditing-ja4-http2-client-hints/).
