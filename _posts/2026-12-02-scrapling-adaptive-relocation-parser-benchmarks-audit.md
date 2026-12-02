---
layout: post
title: "Deconstructing Scrapling's Adaptive DOM Relocation and Parser Benchmarks: Scoring Math, Failure Modes, and O(N) Cost"
date: 2026-12-02 09:20:00 +0700
permalink: /data-engineering/scrapling-adaptive-relocation-parser-benchmarks-audit/
categories: [Data Engineering, Web Scraping, Analysis]
tags: [Scrapling, HTML Parsing, lxml, Selectolax, Parsel, Benchmarks, Python, Apify]
author: Scraping Nerd
description: "Empirical source-code audit of Scrapling v0.5.2: why its 5,000-element benchmark flips on flat catalogs, how SequenceMatcher relocation scores DOM nodes, and three edge cases that corrupt data."
---

[Scrapling](https://github.com/D4Vinci/Scrapling) (`v0.5.2`, `107,529` GitHub stars on `2026-12-02`) makes two technical claims that catch a data engineer's attention: HTML text extraction roughly `99x` faster than Selectolax in its README benchmark, and zero-LLM adaptive element relocation that finds moved elements after a site redesign.

Checking `scrapling/parser.py`, `scrapling/core/storage.py`, and `benchmarks.py` on `Python 3.13.18` (Apple Silicon `arm64`) puts concrete boundaries around both claims. Tree topology explains the Selectolax anomaly, bounded XPath pruning explains why `find_similar()` beats `AutoScraper` by `135x`, and three implementation quirks in `relocate()` can return the wrong element if you enable `adaptive=True` blindly.

## Why 5,000 nested empty divs invert parser rankings

Scrapling's repository `benchmarks.py` generates its `5,000`-element test document with one string expression:

```python
# From D4Vinci/Scrapling benchmarks.py (lines 17-19)
large_html = (
    "<html><body>" + '<div class="item">' * 5000 + "</div>" * 5000 + "</body></html>"
)
```

Two details skew that benchmark:

1. All `5,000` `<div class="item">` tags sit nested `5,000` levels deep inside one another (`div > div > div ...`) with zero text nodes.
2. `benchmarks.py` imports `from selectolax.parser import HTMLParser`, which wrapped the unmaintained 2021 Modest engine and now raises `ImportError` on `selectolax>=1.0` in favor of `LexborHTMLParser`. Calling `[node.text() for node in parser.css(".item")]` in Selectolax also defaults to `deep=True`, walking every descendant of each matched node. Across `5,000` nested divs, `deep=True` performs `5000 * 5001 / 2 = 12.5 million` C-tree visits (`O(D^2)` in nesting depth). Scrapling's `.css(".item::text").getall()` compiles to `libxml2` XPath (`.//div[@class='item']/text()`) and returns `[]` in C without allocating `5,000` Python wrappers.

To compare that synthetic case against a realistic page, we timed both the `120 KB` nested-empty string and a `1.72 MB` flat e-commerce catalog (`5,000` sibling `<article class="product-card">` nodes totaling ~`35,000` DOM elements, SKUs, links, and prices) across 40 iterations after warmup:

![Benchmark comparison of 5,000 nested empty divs versus a realistic 1.72 MB flat catalog of 5,000 product cards]({{ site.baseurl }}/assets/images/scrapling-adaptive-audit/01-synthetic-vs-realistic-parser-bench.webp)

| Library (`Python 3.13.18`) | 5,000 Nested Empty `<div>` (median) | 5,000 Flat Cards `.price` Text (median) | 5,000 Flat Cards 4-Field Dicts (median) | Peak Traced Memory (`tracemalloc`) |
|---|---:|---:|---:|---:|
| `Selectolax 1.0.2` (`Lexbor`, `deep=False`) | `9.92 ms` (`82.78 ms` `deep=True`) | `5.69 ms` | `14.55 ms` | `27,545.6 KB` |
| `Raw lxml 6.2.1` (`.xpath()`) | `1.55 ms` | `15.18 ms` | `n/a` | `940.7 KB` |
| `Parsel 1.12.1` (`css ::text`) | `1.32 ms` | `24.67 ms` | `65.54 ms` | `1,722.5 KB` |
| `Scrapling 0.5.2` (`css ::text`) | `1.42 ms` | `24.76 ms` | `95.47 ms` | `2,112.4 KB` |
| `PyQuery 2.1.0` | `9.74 ms` | `24.85 ms` | `n/a` | `809.3 KB` |
| `BeautifulSoup4 4.15.0` (`lxml`) | `620.35 ms` | `206.49 ms` | `260.12 ms` | `37,458.4 KB` |

On the flat `5,000`-card catalog, `LexborHTMLParser` finishes single-selector extraction in `5.69 ms` and 4-field card iteration in `14.55 ms`, while peaking at `27.5 MB` of traced memory. Scrapling matches Scrapy's `Parsel` (`24.76 ms` vs `24.67 ms`) and keeps Python traced memory at `2.1 MB` (`8.3x` faster and `17.7x` leaner than `BeautifulSoup4`) because `Selector` uses `__slots__` and lazy `.tag`, `.text`, and `.attrib` properties. Across `20,000` sub-selections in the 4-field loop, Scrapling's `TextHandler` and `AttributesHandler` wrappers add `~30 ms` over `Parsel`.

Pattern-based sibling discovery tells a different story. On a `100`-item catalog, `page.find_by_text("Book Title #0").find_similar()` ran in `0.274 ms` median against `37.008 ms` for `AutoScraper 1.1.14` (`135x` faster). Reading `parser.py:1082-1093` explains the gap: `find_similar()` narrows candidates inside `libxml2` first with a 3-generation XPath query (`//grandparent/parent/tag[count(ancestor::*) = depth]`) before comparing attributes in Python.

## Inside the SequenceMatcher relocation score

When `Selector(..., adaptive=True)` executes `.css(sel, identifier="...", auto_save=True)` on a matching selector, `_StorageTools.element_to_dict()` (`scrapling/core/utils/_utils.py:84-110`) serializes `elements[0]` with `orjson` into SQLite (`PRAGMA journal_mode=WAL`).

When a later page change causes `sel` to return `[]` and `adaptive=True` is enabled on the call, `relocate()` (`parser.py:542-590`) runs `__calculate_similarity_score(original, node)` across every element in the DOM (`XPath(".//*")`) without early exit and returns the top-scoring node(s) if the maximum score reaches `percentage` (default `40%`).

`parser.py:840-912` computes an unweighted mean (`round((score / checks) * 100, 2)`) across `difflib.SequenceMatcher` ratios in `[0.0, 1.0]`:

| Signal | Condition to increment `checks` | Score contribution (`0.0` to `1.0` per check) |
|---|---|---|
| Tag name | Always (`+1` check) | `1.0` if `original["tag"] == data["tag"]`, else `0.0` |
| Direct text | `original["text"]` is non-empty (`+1`) | `SequenceMatcher(orig_text, cand_text).ratio()` |
| Attribute dict | Always (`+1`) | `0.5 * SequenceMatcher(keys)` + `0.5 * SequenceMatcher(values)` |
| Priority attributes | `+1` per present key in `("class", "id", "href", "src")` (`0` to `4`) | Individual `SequenceMatcher` ratio per attribute (double-counting those 4 keys) |
| Ancestor tag path | Always (`+1`) | `SequenceMatcher(orig_path, cand_path).ratio()` from `html` down |
| Parent metadata | Both `original` and `candidate` have `parent_name` (`+2` or `+3`) | `parent_name` ratio + `parent_attribs` dict diff + optional `parent_text` ratio |
| Sibling tags | `original["siblings"]` is non-empty (`+1`) | `SequenceMatcher(orig_siblings, cand_siblings).ratio()` |

In `_utils.py:105-107`, `element_to_dict()` writes `"children": tuple(child.tag ...)` into SQLite on every save, yet `__calculate_similarity_score()` never reads `"children"`.

## Three empirical failure modes (and how to guard against them)

Testing `relocate()` against controlled HTML mutations in `Scrapling 0.5.2` confirmed that pure class obfuscation (`class="product-price text-xl" data-testid="main-price"` renamed to `class="tw-f91b2c tw-font-semibold"`) recovers `$499.00` cleanly. Deeper structural edits exposed three failure modes.

### 1. Decoy value bias on volatile fields

On a simulated product page, we discounted the main price from `<span data-testid="main-price">$499.00</span>` to `<strong class="sale-amount">$449.00</strong>` inside a new `.buy-box` wrapper while leaving an upsell card in `<aside>` at `<span class="old-bundle-price">$499.00</span>`.

Calling `page.css("[data-testid='main-price']", identifier="pdp_price", adaptive=True)` returned the upsell decoy (`span.old-bundle-price`, `$499.00`). Because the decoy preserved `tag == "span"` (`1.0`) and `text == "$499.00"` (`1.0`), its average beat the re-tagged `<strong>$449.00</strong>` hero price. Do not run `auto_save=True` on volatile numeric leaf nodes such as prices or inventory counts; track a stable parent container (`div.buy-box`) and query the price inside it.

### 2. The nested-child `element.text` blind spot

`_StorageTools.element_to_dict()` captures `element.text.strip()`. In `lxml`, `.text` contains only character data before the first child element. Saving `<button id="buy-nested"><span>Add Nested To Cart</span></button>` wrote this JSON into SQLite:

```json
{
  "tag": "button",
  "text": null,
  "children": ["span"]
}
```

With `"text"` stored as `null` and `"children"` ignored during scoring, deleting `#buy-nested` caused `relocate()` to pick `<button>Buy Direct Now</button>` instead. When a button or heading wraps its label in a `<span>`, target the inner text-bearing element.

### 3. Cross-subdomain SQLite key overwrites

`SQLiteStorageSystem` enforces `UNIQUE (url, identifier)`, where `_get_base_url()` (`storage.py:24-39`) reduces URLs to their registrable domain via `tld.get_tld`. Both `https://shop.brand.io/items/1` and `https://blog.brand.io/posts/hello` collapsed to `"brand.io"`. Calling `.css("h1.title", auto_save=True)` without a custom `identifier` on the blog overwrote `"Product Title"` with `"Blog Post Headline"`. Namespace every identifier by template (`identifier="shop_pdp:title"`) or set `adaptive_domain="shop.brand.io"`.

## O(|DOM|) scaling and throughput math

Because `relocate()` runs Python `SequenceMatcher` ratios on every node in `.//*` whenever a selector misses, fallback latency grows linearly with DOM size:

![Line plot comparing direct libxml2 CSS selector latency under 0.5 ms against linear adaptive relocate growth up to 273 ms at 10,005 DOM nodes]({{ site.baseurl }}/assets/images/scrapling-adaptive-audit/02-adaptive-relocate-scaling.webp)

| Total DOM elements | Direct CSS hit (median) | Adaptive `relocate()` miss-and-scan (median) | Slowdown factor |
|---:|---:|---:|---:|
| `255` | `0.017 ms` | `4.25 ms` | `250x` |
| `1,255` | `0.068 ms` | `22.50 ms` | `331x` |
| `2,505` | `0.130 ms` | `48.04 ms` | `370x` |
| `5,005` | `0.251 ms` | `109.41 ms` | `436x` |
| `10,005` | `0.492 ms` | `273.29 ms` | `556x` |

At `10,005` elements, one broken selector spends `273.3 ms` of Python CPU per page. That caps a core at about `3.6` pages per second, and five broken selectors on the same template push it below one page per second, against `>2,000` direct selector calls per second when the CSS still matches. Count adaptive fallbacks explicitly so your monitoring alerts an engineer to fix stale CSS selectors:

```python
from scrapling import Selector


def extract_with_drift_audit(page: Selector, css_rule: str, slot_id: str) -> tuple[str | None, bool]:
    """Try fast libxml2 CSS first; fall back to relocate() and flag selector drift."""
    fast_hit = page.css(css_rule)
    if fast_hit:
        return fast_hit.first.get_all_text(strip=True), False

    relocated = page.css(css_rule, identifier=slot_id, adaptive=True)
    if relocated:
        # Emit a drift metric here so CI or monitoring flags the stale css_rule
        return relocated.first.get_all_text(strip=True), True
    return None, True
```

## Build-versus-buy boundaries for data pipelines

Scrapling's `lxml` wrapper, `find_similar()` XPath pruning, and `curl_cffi` + Patchright spiders work well across e-commerce catalogs, directories, and documentation sites. Social platforms such as TikTok and X enforce session behavioral scoring, mobile attestation, and frequent GraphQL parameter rotation where maintaining browser containers and residential proxies costs more per thousand records than managed APIs.

For social ingestion, data teams can call pay-per-result endpoints on [Apify](https://apify.com/?fpr=7hce1m) and land the JSON output straight into warehouse tables: [Advanced Search TikTok API](https://apify.com/novi/advanced-search-tiktok-api?fpr=7hce1m) filters TikTok posts by region, publish window, and sort order over Standby HTTP; [X.com Twitter API Scraper](https://apify.com/xtdata/twitter-x-scraper?fpr=7hce1m) collects search queries, profiles, lists, and reply trees without developer keys; and [Twitter (X) Followers & Following Scraper](https://apify.com/xtdata/twitter-x-followers-following-scraper?fpr=7hce1m) filters accounts server-side before billing.

## References

- Karim Shoair, [Scrapling v0.5.2 Source Code: `scrapling/parser.py`, `scrapling/core/storage.py`, and `benchmarks.py`](https://github.com/D4Vinci/Scrapling) (inspected `2026-12-02`).
- Python Standard Library Documentation, [`difflib.SequenceMatcher` Ratcliff/Obershelp pattern matching](https://docs.python.org/3/library/difflib.html#difflib.SequenceMatcher).
- Artem Golubin, [Selectolax `LexborHTMLParser` Documentation and Modest Deprecation Notice](https://github.com/rushter/selectolax).
