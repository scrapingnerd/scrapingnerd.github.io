---
layout: post
title: "Success Rate Lies About Empty Results: The Empty-Run Ratio and a Retry Cost Model for Scrapers"
date: 2026-12-27 09:00:00 +0700
permalink: /data-engineering/empty-run-ratio-scraper-release-gate-metric/
categories: [Data Engineering, Analysis]
tags: [Data Quality, Monitoring, Retries, Cost Model, Apify, Web Scraping]
author: Scraping Nerd
description: "A Reddit actor passed a 50-run release gate at 100% success while 12 of 13 empty runs were silent data loss. The metric that would have caught it, the expected cost of three retry policies, and how to size a canary."
---

On 30 November 2026, Oleg Naryzhnykh published a post on the Apify blog about a release gate that passed when it shouldn't have. He ran his Reddit actor 50 times across a fixed set of scenarios. Success rate: 100%. Items: 1,354. Empty datasets: 13.

Replaying the 13 empty scenarios twice each (29 requests, since some paginate) showed that 10 returned data on both replays. Two more were profiles behind an age interstitial, holding 3 and 25 posts. One was really empty. After he added a page classifier, the same gate returned 2,545 items, 88% more, from identical inputs.

This post is about the measurement side of that story: which metric would have caught the problem, what the fix costs in requests, and how many canary runs you need to notice a regression.

## Success rate measures the wrong thing

Success rate counts runs that finished without an exception. Every one of the 12 bad runs finished cleanly: the site answered HTTP 200 with a complete document, the parser found no item nodes, and the actor reported zero items. Success rate had no way to see it.

The metric that moved is the one the author added afterwards. Call it the empty-run ratio:

```
empty-run ratio = (runs with 0 items) / (scenarios known to be empty)
```

Before the fix, 13 empty runs against 1 genuinely empty scenario: a ratio of 13. After the fix, 1 against 1: a ratio of 1. A healthy scraper sits at 1. Anything above it means some zeros are not real.

The ratio needs ground truth, so your test set has to include a few scenarios whose expected output you know: some that are definitely empty, and some that are definitely full. The author's gate had both by accident. Build them in on purpose.

## The data loss was large, and the run count hid it

Twelve bad runs out of fifty sounds like a 24% problem. The item count tells a different story. The two age-gated profiles alone accounted for 28 items. The ten impostor scenarios were listings, searches and comment trees, and some of them paginate, so one bad first page can cost a whole scenario's output. Going from 1,354 to 2,545 items means the original gate delivered 53% of the data that was there. A buyer comparing two runs of the same input would see wildly different outputs with no error to explain it.

## Expected cost of three retry policies

Once you know some zeros are fake, the question is what to do with a zero. Consider a scenario mix with these shares:

- `d`: pages with data
- `e`: honestly empty pages
- `f`: impostor pages that succeed on retry with probability `r` per attempt

and a retry budget of `k` extra attempts. Expected requests per page:

| Policy | Data page | Honest empty | Impostor |
|---|---|---|---|
| A. Never retry zeros | 1 | 1 | 1 (data lost) |
| B. Retry every zero | 1 | 1 + k | about 1/r, capped at 1 + k |
| C. Classify, retry only unexplained zeros | 1 | 1 | about 1/r, capped at 1 + k |

Policy C costs the same as B on impostors and the same as A on honest empties. The only overhead is on impostors, which you want to retry anyway.

Plugging in the gate's numbers: 50 scenarios, 1 honest empty, `k = 3`. Policy B would spend 3 extra requests on that one empty and then report a failed task for a correct answer. Policy C's actual overhead on the fixed build was 5 retries across 50 runs. The author put it at a single-digit percentage of requests. For a larger share of honest empties (say, a user-profile scraper where 20% of inputs are inactive accounts), B costs `0.2 × 3 = 0.6` extra requests per page, a 60% increase, and turns every inactive account into a failed task. C stays flat.

What makes C possible is a witness on the page: Reddit's `#noresults` element ("there doesn't seem to be anything here") or the search footer marker. Without a reliable empty marker, you can't separate honest empties from impostors, and you're stuck choosing between A and B.

## Where the classification happens matters

The author makes a point that's easy to miss: classify on raw page contents, before user filters. A page with 25 posts that a date filter reduces to 0 is a correct empty result for that query. If you classify after filtering, it looks like an impostor and you retry a page that was fine.

The same principle applies to metrics. Count `raw_items` (what the page contained) separately from `emitted_items` (what survived filters). An empty-run ratio computed on emitted items will flag every narrow filter as a failure.

## Sizing a canary

The author keeps a canary run on a six-hour schedule. How quickly does a canary catch a regression in which a fraction `p` of pages become impostors?

If each canary run hits `n` pages known to be full, the chance that at least one comes back empty is `1 - (1 - p)^n`. With `n = 10` known-full pages per run:

| Impostor rate p | Detection per run | Expected runs to detect | At a 6-hour cadence |
|---|---|---|---|
| 24% (the original gate) | 93.6% | about 1.1 | within the first run |
| 10% | 65.1% | about 1.5 | under 12 hours |
| 5% | 40.1% | about 2.5 | about 15 hours |
| 1% | 9.6% | about 10.5 | about 2.6 days |

Ten known-full pages per run catch anything above a few percent within a day. For lower rates, raise `n`. It's cheap, since canary pages are a handful of requests.

The detection rule should be "any known-full page returns zero raw items", not a threshold on success rate.

## The asymmetry the author chose

The classifier depends on Reddit's empty marker staying the same. If Reddit renames it, honest empties become impostors: three wasted retries and a failed task. The author accepted that, and the cost model shows why. A false FAILED is visible within one canary cycle. A false SUCCEEDED was invisible across a 50-run gate. When a dependency forces you to pick which way you fail, pick the way that shows up in monitoring.

## Applying this to hosted scrapers

You can compute the empty-run ratio from the outside too. For scheduled jobs on [Apify](https://apify.com/?fpr=7hce1m), add known-full control inputs, such as a large public TikTok account to [Ultimate TikTok Scraper](https://apify.com/novi/tiktok-scraper-ultimate?fpr=7hce1m) runs or a busy search term to [X.com Twitter API Scraper](https://apify.com/xtdata/twitter-x-scraper?fpr=7hce1m) runs, and alert when a control comes back empty. It's the same `1 - (1 - p)^n` logic, with the control inputs as `n`.

## Source

- [Oleg Naryzhnykh, "The empty dataset that lied: teaching an Apify Actor to tell 'no data' from 'blocked'", Apify Blog (30 November 2026)](https://blog.apify.com/empty-dataset-no-data-vs-blocked/)
