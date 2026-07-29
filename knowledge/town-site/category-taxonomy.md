---
type: Dataset
resource: https://marbleheadma.gov/wp-json/wp/v2/categories
title: Town site category taxonomy
description: 87 WordPress categories that tag both news posts and document
  containers with the responsible board or department.
tags:
- marbleheadma.gov
- wordpress
- taxonomy
- ingest
generated:
  by: claude-code/opus-5
  at: '2026-07-29T13:20:33+00:00'
status: stable
stale_after: 2027-01-29
sources:
- id: categories
  resource: https://marbleheadma.gov/wp-json/wp/v2/categories?per_page=100&_fields=id,name,count,slug
  title: Full category list with post counts
  last_modified: 2026-07-29
---

87 categories, which fits in a single `per_page=100` request. They tag both
`post` records and [document containers](document-post-type.md), so this is the
one place the town states which board or department owns a given item. That
makes it the natural source for board tagging in an ingest, rather than parsing
slugs or filenames.

# Schema

- `id` - the integer that appears in a record's `categories` array
- `slug` - stable, kebab-case, e.g. `select-board`, `board-of-health`
- `name` - display form, e.g. `DPW - Department Public Works`
- `count` - number of **posts** carrying the category

# Examples

The largest categories, by post count:

| id | count | slug |
| --- | --- | --- |
| 17 | 184 | news |
| 171 | 57 | police |
| 35 | 44 | select-board |
| 12 | 38 | board-of-health |
| 197 | 31 | dpw |
| 27 | 31 | health-department |
| 157 | 29 | trash-and-recycling |
| 37 | 25 | town-administrator |
| 81 | 24 | town-planning-board |
| 28 | 23 | highway-department |
| 73 | 22 | old-historic-districts-commission |
| 20 | 18 | community-development-planning-department |

Finance-related categories, which matter most to this repo:

| id | count | slug |
| --- | --- | --- |
| 60 | 6 | finance-committee |
| 25 | 8 | finance-department |
| 49 | 4 | board-of-assessors |
| 163 | 3 | compensation-committee |
| 214 | 4 | town-meeting |
| 237 | 1 | assessors-office |

# Caveats

`count` counts posts only, not documents. `compensation-committee` shows
`count: 3` while container 9080 in that category holds a growing pile of
agendas. Do not read `count` as "how much material exists for this board."

Nine categories have `count: 0`. Some are genuinely unused; some tag only
documents. Either way an empty count is not evidence that a board publishes
nothing.

The taxonomy is redundant and overlapping by design: `dpw` and
`highway-department` and `water-department` coexist, as do `board-of-assessors`
and `assessors-office`, and a single news post commonly carries a dozen
categories (one 2026-07-28 beach reopening notice carried 12). Any mapping to a
single canonical board must pick a winner deliberately and fall back to
`uncategorized` rather than guessing.
