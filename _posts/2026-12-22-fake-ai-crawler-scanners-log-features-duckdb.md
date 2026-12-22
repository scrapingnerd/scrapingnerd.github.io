---
layout: post
title: "Telling Secret Scanners From AI Crawlers in Your Logs: Six Features and a DuckDB Query"
date: 2026-12-22 09:00:00 +0700
permalink: /data-engineering/fake-ai-crawler-scanners-log-features-duckdb/
categories: [Data Engineering, Analysis]
tags: [Security, AI Crawlers, Logs, DuckDB, Bot Detection, TLS]
author: Scraping Nerd
description: "Three scanners watched from late September to November 2026 used 32 AI crawler names, Chrome-like TLS and machines that lived under an hour. The features that separate them from real crawlers, measured on the published data, and a DuckDB query to score your own access logs."
---

On 18 November 2026, a team at Tin published seven weeks of observations from ten of their own websites. They found three secret scanners and named them Octopus, Gecko and Tortoise. Octopus sent requests under 32 different AI crawler names. Gecko sent a truncated Chrome user agent and asked for Claude Code, Codex and Cursor credential files. Tortoise was slow and small.

Their write-up is a good dataset for anyone who builds bot filters, because it reports the network-level details that usually get left out: TLS handshakes, redirect behaviour, request timing, machine lifetimes and hosting. This post pulls those details into features you can compute from ordinary logs, and ends with a DuckDB query that scores clients by them.

## The numbers behind each scanner

| | Octopus | Gecko | Tortoise |
|---|---|---|---|
| User agents | 32 AI crawler names, a new one per request | One Chrome 128 string cut at 60 characters | Chrome 126 on Windows |
| Burst | About 300 secret paths in about 10 s | Median 206 requests in 0.86 s | One request every 1 to 7 s |
| TLS | Same handshake as Chrome (likely Go with a Chrome-like TLS library) | .NET default cipher list on Linux | Go standard library |
| Redirects | Follows, keeps UA, adds Referer | Never sends Referer | Does not follow |
| Hosting | Google Compute Engine, 15 regions | Google Cloud europe-west1, plus two Windows VPS | Budget VPS (AS218785) |
| Machines | 97 seen; 95 used on one site only, 65 gone within an hour | 54 addresses in one region; since 10 November, most used one day | 2 addresses |
| Path list | 457 total, picked per framework | Grew from 104 to 244 paths per sweep | Spring, PHP and Rails debug pages |

The authors also say Octopus and Gecko each fetch the home page first, and Octopus does a full browse with a median of 68 links before the scan. That first stage uses a normal browser user agent, so a filter keyed on crawler names misses it.

## Six features that separate them

1. User-agent cardinality per connection. No real crawler changes its name between requests on one TLS connection. Octopus did it on every request. If you log the connection ID (nginx `$connection`, or a load balancer's connection identifier), distinct user agents per connection is close to a perfect signal. Without it, distinct user agents per IP per minute works almost as well.

2. Claimed identity vs source network. OpenAI, Google and Microsoft publish JSON lists of their crawler ranges. A request claiming GPTBot from a Google Compute Engine address is not GPTBot. This is the cheapest check and the most reliable one.

3. 404 probes before sensitive paths. Octopus sends two random-looking paths (`/gubgyjrd34ipmzr98uwq` in their example) right after its canary, to learn what the site returns for a missing page. Random high-entropy paths followed by dotfile requests from the same IP within seconds is a distinctive sequence.

4. Dotfile and secret-path ratio. Share of a client's requests that start with `/.` (excluding `/.well-known/`) or match a list of secret names. Real crawlers sit near zero. Gecko's sweeps were about 10% AI tool files alone in mid-November.

5. Burst rate. 200 requests in under a second (Gecko) or 300 in ten seconds (Octopus) is far above what any documented AI crawler does on a small site. Tortoise is the exception, so rate alone isn't enough.

6. TLS fingerprint vs claimed browser. Gecko's handshake matched .NET 9's `HttpClient` byte for byte, while its user agent says Chrome. If you have JA4 or JA3 in your logs (Cloudflare and several CDNs expose it), a mismatch between the TLS family and the user agent is strong evidence. Octopus is harder: its handshake looks like Chrome, so this feature misses it, and features 1 and 2 catch it instead.

## Features that don't help

Two that look useful and aren't. First, IP reputation. Most of Octopus's machines were unknown to GreyNoise because it doesn't sweep address space; it works from a hostname list. Second, source map requests. Both scanners asked for hashed source map files they could only find by reading the page, and real AI crawlers asked for the same files. Tin's conclusion was that a source map request alone means nothing.

Blocking by AI crawler name also fails, for a reason worth stating with numbers: 29 of Octopus's 32 names appear in the popular ai.robots.txt list.

## A DuckDB query over access logs

The query below reads a combined-format nginx log, extracts IP, time, path and user agent, and scores each IP per hour on features 1, 3, 4 and 5. Feature 2 needs the published ranges joined in, which I left out to keep it short.

```sql
-- duckdb -c ".read score_clients.sql"
CREATE OR REPLACE TABLE hits AS
SELECT
  regexp_extract(line, '^(\S+)', 1)                                   AS ip,
  strptime(regexp_extract(line, '\[([^\]]+)\]', 1), '%d/%b/%Y:%H:%M:%S %z') AS ts,
  regexp_extract(line, '"\S+ (\S+) [^"]*"', 1)                       AS path,
  regexp_extract(line, '"([^"]*)"$', 1)                               AS ua
FROM read_csv('access.log', columns = {'line': 'VARCHAR'}, delim = E'\x01', header = false, quote = '');

WITH per_ip AS (
  SELECT
    ip,
    date_trunc('hour', ts)                                              AS hour,
    count(*)                                                            AS requests,
    count(DISTINCT ua)                                                  AS distinct_uas,
    avg(CASE WHEN path LIKE '/.%' AND path NOT LIKE '/.well-known/%' THEN 1 ELSE 0 END) AS dotfile_share,
    sum(CASE WHEN regexp_matches(path, '^/[a-z0-9]{18,}$') THEN 1 ELSE 0 END)          AS random_probes,
    epoch(max(ts) - min(ts))                                            AS span_s
  FROM hits
  GROUP BY ALL
)
SELECT *,
  (distinct_uas >= 5)::INT
  + (dotfile_share > 0.2)::INT
  + (random_probes >= 2 AND dotfile_share > 0)::INT
  + (requests >= 100 AND span_s <= 15)::INT                             AS score
FROM per_ip
WHERE requests >= 20
ORDER BY score DESC, requests DESC
LIMIT 50;
```

On the patterns Tin describes, Octopus would score 4 (many user agents, high dotfile share, random probes, a dense burst), Gecko 2 or 3 (one user agent, so feature 1 stays at zero), and Tortoise 1 or 2. That's the right order of confidence. A score of 2 or more on a small site is worth a manual look. Tune the thresholds on your own traffic before you block anything.

One caveat on the regex for random probes: long slugs from your own routes will match it. Exclude your known route prefixes first.

## Rotating machines make IP blocks pointless

The hosting data is the strongest argument against IP blocklists for this kind of traffic. Of 82 consecutive Octopus machines, only 3 used the same Google Cloud region as the previous one. On 24 October, five machines in five regions scanned one site within 25 minutes. Blocking an address protects you from a machine that is already gone.

Blocking paths works better. Return 404 for every dotfile except `/.well-known/`, and make sure the files don't exist in the web root in the first place. Tin's list of paths to test on your own site is the most useful part of their post.

## Why this belongs on a data engineering blog

The scanners target what data teams leave around: `.env` files with API tokens, MCP configs with keys for scraping tools, LiteLLM proxies, Jupyter and Vite dev servers. If your pipelines call hosted scrapers like [Ultimate TikTok Scraper](https://apify.com/novi/tiktok-scraper-ultimate?fpr=7hce1m) or [X.com Twitter API Scraper](https://apify.com/xtdata/twitter-x-scraper?fpr=7hce1m), the [Apify](https://apify.com/?fpr=7hce1m) token is the one secret that matters. Keep it in an environment variable or a secret manager, never in a file inside a build directory.

## Sources

1. [Tin: Octopus, Gecko and Tortoise, the scanners hunting your AI keys (18 November 2026)](https://tin.computer/blog/fake-ai-crawler-secrets-scanners)
2. [Hacker News discussion](https://news.ycombinator.com/item?id=50550461)
3. [OpenAI GPTBot IP ranges](https://openai.com/gptbot.json)
4. [DuckDB documentation: CSV import](https://duckdb.org/docs/data/csv/overview)
