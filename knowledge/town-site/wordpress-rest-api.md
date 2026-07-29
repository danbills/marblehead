---
type: API Endpoint
resource: https://marbleheadma.gov/wp-json/wp/v2
title: Marblehead town site WordPress REST API
description: marbleheadma.gov runs WordPress 7.0.2 with an open, unauthenticated
  REST API that exposes posts, documents, media, and categories, making HTML
  scraping unnecessary.
tags:
- marbleheadma.gov
- wordpress
- rest-api
- ingest
generated:
  by: claude-code/opus-5
  at: '2026-07-29T13:20:33+00:00'
status: stable
stale_after: 2027-01-29
sources:
- id: types-registry
  resource: https://marbleheadma.gov/wp-json/wp/v2/types
  title: Registered post types
  last_modified: 2026-07-29
- id: generator-tag
  resource: https://marbleheadma.gov/feed/
  title: RSS generator tag reporting WordPress 7.0.2
  last_modified: 2026-07-29
- id: robots
  resource: https://marbleheadma.gov/robots.txt
  title: robots.txt
  last_modified: 2026-07-29
---

The town website is WordPress 7.0.2 with the standard REST API left open. Every
endpoint below answers unauthenticated GET requests: no key, no cookie, no
session. This matters because the repo's older town-site capture
(`scripts/minutes/discover_*.mjs`) parses category-archive HTML with regexes,
and the dormant `pull_meetings.mjs --pdfs` path guesses URL shapes. Neither is
necessary. The REST API returns the same content as structured JSON with
pagination, date filtering, and total counts.

All counts on this page were taken on 2026-07-29 and are expected to drift.

# Schema

Base URL: `https://marbleheadma.gov/wp-json/wp/v2`

Registered post types with a public `rest_base`, from `/types`:

- `post` -> `/posts`, the news stream. See [syndication feeds](syndication-feeds.md).
- `document` -> `/document` (singular, not `documents`). See [document post type](document-post-type.md).
- `attachment` -> `/media`, where the PDFs actually live. See [media library](media-library.md).
- `page` -> `/pages`
- `tribe_events` -> `/tribe_events`, The Events Calendar plugin, only 3 records
- `tribe_venue`, `tribe_organizer`, supporting types for the above
- Core internal types (`wp_block`, `wp_template`, `wp_navigation`, `wp_font_family`, ...) and Jetpack types (`jp_pay_order`, `jp_pay_product`, `jp_act_log_event`), none of them useful here

Query parameters confirmed working:

- `per_page` - capped at 100. `per_page=200` returns HTTP 400 `rest_invalid_param`.
- `after`, `before` - filter on publish date, ISO 8601.
- `modified_after` - filter on last-modified date. Useful for catching edits to
  already-published records, which `after` misses.
- `_fields` - comma-separated allowlist, e.g. `_fields=id,date_gmt,source_url`.
  Worth using: the default media record is large and mostly boilerplate.
- `mime_type` - on `/media`, e.g. `mime_type=application/pdf`.
- `parent` - on `/media`, selects attachments of one container post.
- `orderby`, `order` - `orderby=modified&order=desc` confirmed on `/document`.

Response headers `X-WP-Total` and `X-WP-TotalPages` carry the full result count
and are listed in `access-control-expose-headers`, so a `per_page=1` request is
a cheap way to count a collection without paging it.

# Examples

Count PDFs added since a date, one request:

    curl -sS -D - -o /dev/null \
      -A 'marblehead-data-research/1.0' \
      'https://marbleheadma.gov/wp-json/wp/v2/media?mime_type=application/pdf&after=2026-06-29T00:00:00&per_page=1'
    # X-WP-Total: 82

Fetch a trimmed page of recent uploads:

    curl -sS -A 'marblehead-data-research/1.0' \
      'https://marbleheadma.gov/wp-json/wp/v2/media?mime_type=application/pdf&after=2026-07-20T00:00:00&per_page=100&orderby=date&order=desc&_fields=id,date_gmt,source_url,post,title'

# Politeness

`robots.txt` disallows nothing and points at
`https://marbleheadma.gov/sitemap_index.xml`, but it sets `Crawl-delay: 10`.

A daily REST poll is about five requests total and is trivially inside that
budget. Bulk PDF downloading is not: pace it deliberately and cap the number of
files per run. Use the `marblehead-data-research/1.0` User-Agent already
established by `scripts/minutes/`, so town staff can identify the traffic.

# Caveats

An open REST API is a configuration choice, not a commitment. The town can
disable it, put it behind authentication, or move off WordPress without notice,
and nothing here would warn us. Any ingest built on it needs to fail loudly
rather than silently write an empty index. Re-probe before trusting this page
after `stale_after`.
