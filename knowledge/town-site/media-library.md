---
type: Dataset
resource: https://marbleheadma.gov/wp-json/wp/v2/media
title: Town site media library
description: 6,185 PDFs under /wp-content/uploads, filterable by upload date and
  parent container, growing at roughly three per day.
tags:
- marbleheadma.gov
- wordpress
- pdf
- ingest
generated:
  by: claude-code/opus-5
  at: '2026-07-29T13:20:33+00:00'
status: stable
stale_after: 2027-01-29
sources:
- id: media-pdf-count
  resource: https://marbleheadma.gov/wp-json/wp/v2/media?mime_type=application/pdf&per_page=1
  title: PDF count via X-WP-Total
  last_modified: 2026-07-29
- id: media-recent
  resource: https://marbleheadma.gov/wp-json/wp/v2/media?after=2026-07-20T00:00:00&per_page=100
  title: Recent uploads, all mime types
  last_modified: 2026-07-29
---

Every document the town publishes is an `attachment` record here, with the file
itself under `/wp-content/uploads/YYYY/MM/`. On 2026-07-29 the library held
6,530 attachments, of which 6,185 were `application/pdf`.

This is the collection to poll. Filtering by upload date costs one or two
requests and returns exactly the new files, which is why the ingest design does
not walk the [document containers](document-post-type.md) or scrape HTML.

# Schema

- `id`, `slug`, `title.rendered`
- `source_url` - the actual file, e.g.
  `https://marbleheadma.gov/wp-content/uploads/2026/07/2026-07-30-Compensation-Committee-Agenda-AMENDED-.pdf`
- `mime_type`, `media_type` - filter on `mime_type=application/pdf`
- `post` - the parent container id, or `null` for standalone uploads
- `date_gmt`, `modified_gmt`

The `post` field is how a PDF gets its board. Agendas and minutes carry a
container id; files attached directly to a news post carry that post's id; some
uploads carry `null` and have no board context at all.

Filenames are frequently dated and descriptive
(`2026-07-30-Compensation-Committee-Agenda-AMENDED-.pdf`), but the pattern is
inconsistent enough that the trailing disambiguators matter: the same agenda
appeared three times in July 2026 as `-AMENDED`, `-AMENDED-2`, and
`-AMENDED-` (trailing hyphen). Treat `source_url` as the identity, not the
human-readable stem.

# Volume

| Window | New PDFs |
| --- | --- |
| Last 30 days | 82 |
| Last 90 days | 279 |
| Last 365 days | 4,249 |
| Total | 6,185 |

The 365-day figure is misleading and should not be used to size ongoing work.
The steady state is the 30- and 90-day rate, roughly **3 PDFs per day**. The
year figure is inflated by a one-time bulk import from the 2025 site rebuild;
the WordPress install advertises itself as 7.0.2 and the site favicon was
uploaded in June 2025.

The practical consequence: a forward-only ingest handles about 3 files a day,
while a full historical backfill is 6,185 files. Those are different projects
with different cost profiles, and conflating them is the main way this gets
expensive.

# Examples

New PDFs since a date, trimmed to the fields an ingest needs:

    curl -sS -A 'marblehead-data-research/1.0' \
      'https://marbleheadma.gov/wp-json/wp/v2/media?mime_type=application/pdf&after=2026-07-20T00:00:00&per_page=100&orderby=date&order=desc&_fields=id,date_gmt,modified_gmt,source_url,post,title'

A representative week returned 31 records across all mime types, mixing board
agendas (`post` set to a container), news attachments, and site imagery.

# Caveats

Polling on `after` alone misses files that were replaced in place rather than
re-uploaded. Pair it with `modified_after`, or re-poll with an overlap window of
a day or two, and key on `source_url` so a re-upload is recognized as the same
file.
