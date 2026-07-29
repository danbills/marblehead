---
type: Dataset
resource: https://marbleheadma.gov/wp-json/wp/v2/document
title: Town site document post type
description: The document post type holds 318 empty container records, one per
  board per year, whose PDFs are attached as media rather than stored in the
  record itself.
tags:
- marbleheadma.gov
- wordpress
- documents
- ingest
generated:
  by: claude-code/opus-5
  at: '2026-07-29T13:20:33+00:00'
status: stable
stale_after: 2027-01-29
sources:
- id: document-collection
  resource: https://marbleheadma.gov/wp-json/wp/v2/document?per_page=2&orderby=modified&order=desc
  title: Document collection, most recently modified first
  last_modified: 2026-07-29
- id: document-9080
  resource: https://marbleheadma.gov/document/compensation-committee-2026/
  title: Compensation Committee 2026, worked example
  last_modified: 2026-07-29
---

The public page at `marbleheadma.gov/documents/` is backed by a custom post type
whose `rest_base` is `document`, singular. There were 318 records on 2026-07-29.

The important structural fact, and the one that breaks naive designs: **a
`document` record is a container, not a file.** It has no content. The PDFs are
separate `attachment` records in the [media library](media-library.md) whose
`post` field points back at the container id. Code that reads
`document.content.rendered` gets an empty string, every time.

# Schema

Fields that carry signal:

- `id` - container id, the value to pass as `parent` when listing its attachments
- `slug`, `link` - e.g. `compensation-committee-2026`,
  `https://marbleheadma.gov/document/compensation-committee-2026/`
- `title.rendered` - HTML-escaped, e.g.
  `Compensation Committee 2026 &#8211; Agendas &amp; Minutes`
- `categories` - array of category ids, resolved via the
  [category taxonomy](category-taxonomy.md); this is where the responsible board
  comes from
- `date_gmt`, `modified_gmt` - ISO 8601, no timezone suffix
- `_links["wp:attachment"][0].href` - the attachment collection for this container

Fields that are consistently empty and should not be relied on:

- `content.rendered` - empty string on every record inspected
- `acf` - empty array, despite `meta._acf_changed` being true

# Examples

Container slugs follow a `<board>-<year>` convention, but it is a convention and
not a guarantee. Derive the board from `categories`, not by parsing the slug.

    {
      "id": 9080,
      "slug": "compensation-committee-2026",
      "title": { "rendered": "Compensation Committee 2026 &#8211; Agendas &amp; Minutes" },
      "link": "https://marbleheadma.gov/document/compensation-committee-2026/",
      "categories": [163],
      "date_gmt": "2025-12-30T15:49:11",
      "modified_gmt": "2026-07-28T19:43:41",
      "content": { "rendered": "" }
    }

List that container's PDFs:

    curl -sS -A 'marblehead-data-research/1.0' \
      'https://marbleheadma.gov/wp-json/wp/v2/media?parent=9080&per_page=100&orderby=date&order=desc'

# Change detection

`modified_gmt` on the container bumps when a PDF is attached to it. Container
9080 was modified `2026-07-28T19:43:41`, the same minute its newest agenda
landed. That makes `modified_after` on `/document` a usable secondary signal.

It is only secondary, though. Enumerating containers is 4 requests at
`per_page=100`, but discovering their attachments one container at a time would
be 318 requests. Poll the [media library](media-library.md) by upload date
instead, which is 1 to 2 requests, and use the container list purely to resolve
titles and boards.

# Caveats

Containers accumulate one per board per year, so the collection grows by roughly
the number of active boards each January. A run that assumes a fixed container
list will silently miss a whole year of a board's documents.
