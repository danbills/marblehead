---
type: API Endpoint
resource: https://marbleheadma.gov/feed/
title: Town site syndication feeds
description: RSS covers news only, is capped at 10 items, and has no usable
  equivalent for documents, which is why the ingest design uses the REST API
  instead.
tags:
- marbleheadma.gov
- wordpress
- rss
- ingest
generated:
  by: claude-code/opus-5
  at: '2026-07-29T13:20:33+00:00'
status: stable
stale_after: 2027-01-29
sources:
- id: site-feed
  resource: https://marbleheadma.gov/feed/
  title: Sitewide RSS feed
  last_modified: 2026-07-29
- id: news-feed
  resource: https://marbleheadma.gov/news/feed/
  title: News RSS feed
  last_modified: 2026-07-29
- id: documents-feed
  resource: https://marbleheadma.gov/documents/feed/
  title: Documents RSS feed, empty
  last_modified: 2026-07-29
---

WordPress exposes its usual feeds, and the obvious first instinct is to
subscribe to them rather than poll an API. That instinct is wrong here, for a
specific and checkable reason: the feeds cover news and nothing else.

This page exists so the question does not get reopened from scratch.

# What was tested

| URL | Result |
| --- | --- |
| `/feed/` | HTTP 200, `application/rss+xml`, 26,582 bytes, **10 items** |
| `/news/feed/` | HTTP 200, `application/rss+xml`, 26,683 bytes, **10 items** |
| `/documents/feed/` | HTTP 200, `application/rss+xml`, 790 bytes, **0 items** |
| `/document/feed/` | HTTP 404 |

`/feed/` and `/news/feed/` carry the identical set of 10 item titles. They
differ only in channel metadata: `<title>Town of Marblehead</title>` versus
`<title>News - Town of Marblehead</title>`, and the matching `<link>` and
`atom:link` self-reference. There is no reason to poll both.

The sitewide feed declares `<sy:updatePeriod>hourly</sy:updatePeriod>` and
`<generator>https://wordpress.org/?v=7.0.2</generator>`, which is where the
WordPress version on the [REST API](wordpress-rest-api.md) page comes from.

# Why the REST API was chosen instead

- **Documents are not covered at all.** `/documents/feed/` is a well-formed but
  empty feed, because `/documents/` is a page rather than a category archive,
  and the `document` post type registers no feed of its own. The
  [media library](media-library.md) is the only way to see new PDFs.
- **10 items is not a backfill.** The feed is a window onto the most recent
  posts with no pagination. Any run that misses a busy stretch loses those
  items permanently. The REST API pages through all 246 posts.
- **No modification signal.** RSS carries `pubDate` but no last-modified, so an
  edited post is invisible. The REST API has `modified_gmt` and
  `modified_after`.
- **No structured board tagging.** Feed `<category>` elements carry display
  names as free text; the REST API returns
  [category](category-taxonomy.md) ids that resolve to stable slugs.

# Caveats

The feeds are still the cheapest possible liveness check, and they are the one
surface that would keep working if the REST API were closed. If an ingest ever
needs a fallback path, `/feed/` for news is it, with the 10-item ceiling
understood.
