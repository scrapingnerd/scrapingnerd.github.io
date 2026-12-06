---
layout: post
title: "Sampling YouTube Comments: Top vs Newest, Reply Coverage and a Cost Model"
date: 2026-12-06 09:00:00 +0700
permalink: /apify/youtube-comments-sampling-top-vs-newest-cost/
categories: [Data Engineering, Analysis]
tags: [Web Scraping, Apify, YouTube, Comments, Sampling, Cost Model]
author: Scraping Nerd
description: "Measurements from scraping one YouTube video's comments three ways: how little 'top' and 'newest' overlap, how complete reply threads are, which fields are rounded or approximate, and a per-row cost model compared with the YouTube Data API quota."
---

Most comment analyses start with "we collected N comments from video X" and move straight to the charts. The N hides two choices that shape every result after it: which comments YouTube hands you first, and whether replies are in the sample. This post measures both on one video and turns the numbers into a cost model.

The scraper is [YouTube Comments Scraper](https://apify.com/novi/youtube-comments-scraper?fpr=7hce1m), an Apify actor that returns one row per comment or reply and charges per row. The sampling questions apply to any tool that reads YouTube's comment feed, the official API included.

## Setup

Target: 3Blue1Brown's "But what is a neural network? | Deep learning chapter 1" (`aircAruvnKk`). YouTube displayed 9,721 comments on it at the time. Three runs on 3 December 2026, all at 512 MB:

| Run | Input | Rows | Run time |
|---|---|---|---|
| A | `sortBy: top`, `maxComments: 500` | 500 | 15.5 s |
| B | `sortBy: newest`, `maxComments: 500` | 500 | 9.9 s |
| C | `sortBy: top`, `maxComments: 50`, `includeReplies: true`, `maxRepliesPerComment: 1000` | 1,167 | 106.6 s |

One video and one day is a small sample, so read the numbers as an illustration of the effects, not as constants.

## `maxComments` counts threads, not rows

`maxComments` caps top-level comments. Replies come on top of it, up to `maxRepliesPerComment` each. Run C asked for 50 comments and returned 1,167 rows, because those 50 threads had 1,117 replies between them.

For budgeting, this is the number to watch. The row count of a run with replies is

```
rows = C + Σ min(replyCount_i, R)
```

where `C` is the number of top-level comments and `R` is the reply cap. The sum is dominated by a few large threads. In run C, the largest thread alone had 172 replies.

## Top and newest are almost different samples

Runs A and B shared 171 of 500 comment IDs, a 34% overlap. Neither run contained duplicates.

The age mix explains it. "Top" isn't "most liked of all time". YouTube's ranking mixes in recent comments:

| `publishedTimeText` unit | Top (A) | Newest (B) |
|---|---|---|
| years ago | 268 | 0 |
| months ago | 123 | 251 |
| weeks ago | 46 | 108 |
| days ago | 58 | 132 |
| hours ago | 5 | 9 |

The newest 500 covered 8 hours to 4 months. On a video that's nine years old, that's the last few percent of its comment history.

Engagement differs too. Median `likeCount` was 4 for top and 0 for newest. 142 of the top 500 had at least one reply, against 7 of the newest 500.

Practical consequences:

- "Top" is a popularity-weighted sample with a recency component. It's the right choice for "what does the audience agree with", and it's the comment set most viewers actually see, but it isn't uniform.
- "Newest" is a time window. Its length depends on the video's comment rate, so 500 newest comments may span an hour on a new upload and months on an old one. Record the span along with N.
- Reply analyses need "top". Fresh comments haven't had time to collect replies. A reply-network study on a newest-first sample will find almost nothing.
- For trend tracking, scrape newest on a schedule and dedupe on `commentId`. Re-reading "top" each day mostly returns the same old comments.

## Reply coverage is close to complete

For each of the 50 comments in run C, I compared the reported `replyCount` with the number of reply rows whose `parentCommentId` pointed to it.

- Sum of `replyCount`: 1,124. Replies returned: 1,117, or 99.4%.
- 35 of the 40 threads with replies matched exactly. The largest gap was 175 reported against 172 returned.

The small shortfall is plausible on YouTube's side: replies deleted or held between the count being computed and the thread being read. That's good enough for thread-structure analysis. An exact census isn't possible from the public feed with any tool.

The flags were sparse but present: in the top 500, 2 comments hearted by the creator, 4 by verified authors and 42 marked as edited. Run C included 2 replies written by the channel owner.

## Fields with limited precision

Two fields carry less information than their types suggest.

**`likeCount`** is parsed from YouTube's display string. All 20 comments in run A with 1,000 or more likes had counts that were exact multiples of 100, because "3.1K" is all YouTube shows. Below 1,000 the number is exact. Above it, the relative error can reach about 10% at the low end (a value shown as 1.0K can be anything from 1,000 to 1,099) and shrinks as values grow. That's fine for ranking, and worth knowing before you fit a distribution to the tail.

**`publishedAt`** is computed from the relative text ("6 years ago") at scrape time. Its precision is the unit of that text: hours for fresh comments, a whole year for old ones. Two comments posted months apart in 2020 can share the same `publishedAt` to the second. If you need timestamps, scrape newest-first often enough that comments are still in the hours-and-days range when you see them.

`totalCommentsText` also needs care. It's YouTube's display count, which includes replies and held comments, so it isn't a denominator for "fraction of comments collected".

## Throughput

Top-level comments arrived at roughly 30 to 50 rows per second of run time (runs A and B). The reply-heavy run C managed about 11 rows per second, because every thread with replies is paged separately. Wall-clock time from `call()` to finished dataset added about 2 to 3 seconds of start-up on top.

So a reply-heavy job costs about the same per row as a flat one but takes several times longer. For large jobs, split videos across several runs instead of putting everything into one.

## Cost model

The actor charges per dataset row: $0.0003 on the Apify Free plan, $0.00025 on Gold and above, plus a $0.0005 start fee per run. Error rows (private or removed videos) are free. Prices were checked on 3 December 2026. The charged event count matched the row count exactly in all three runs.

```
cost ≈ 0.0005 × runs + p × (C + Σ min(replyCount_i, R))
```

With p = $0.0003:

- 500 top-level comments, no replies: $0.15.
- 50 comments with full threads (run C): $0.35, more than twice the cost of run A for a tenth of the top-level comments.
- 100 videos × 300 comments, replies capped at 5: at most 100 × 1,800 rows, so up to $54. The real number is lower, since most comments have no replies. In run A, 72% had none.

The reply cap `R` is the main lever on cost.

## Compared with the YouTube Data API

The official API is the other route. Google's documentation gives each project a default quota of 10,000 units per day, and a `commentThreads.list` call costs 1 unit [1][2]. At up to 100 threads per page, run A would cost 5 units, and the default quota covers a lot of comments at no charge.

So per comment, the API is cheaper if you're within quota. What the scraper changes is setup and output. It needs no Google Cloud project or API key, you don't manage a shared quota pool (other endpoints like search draw from the same 10,000 units [1]), and you get flat rows with replies, flags and video context already joined. For a one-off study or a no-code user, that's usually worth a few dollars. A team running steady volume inside quota should compare both on their own workload.

## Recommendations

1. Report N together with sort order, reply settings and, for newest, the time span.
2. Use top for "what the audience agrees with" and reply networks. Use scheduled newest runs, deduped on `commentId`, for anything over time.
3. Budget from the row formula and set `maxRepliesPerComment` deliberately. The default of 10 is a reasonable middle.
4. Treat `likeCount` above 1,000 as rounded, and `publishedAt` as accurate only to the unit of its source text.
5. If the content of the video matters to the analysis, pair comments with the transcript from [YouTube Transcript API](https://apify.com/novi/youtube-transcript-api?fpr=7hce1m), so comments that cite a timestamp can be matched to what was said.

Run the same three inputs on a video in your domain with [YouTube Comments Scraper](https://apify.com/novi/youtube-comments-scraper?fpr=7hce1m). The top/newest overlap on a fresh upload will look very different, and that difference is worth measuring before you trust any comment statistic.

## References

1. [YouTube Data API: Quota calculator](https://developers.google.com/youtube/v3/determine_quota_cost)
2. [YouTube Data API: CommentThreads: list](https://developers.google.com/youtube/data/reference/rest/v3/commentThreads/list)
