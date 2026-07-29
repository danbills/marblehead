---
okf_version: "0.2"
---

# Knowledge

Curated, machine-readable context for agents and contributors working on
[marbleheaddata.org](https://marbleheaddata.org). Written in
[Open Knowledge Format](https://github.com/GoogleCloudPlatform/knowledge-catalog)
v0.2: one concept per markdown file, YAML frontmatter, plain links.

What belongs here is knowledge that is expensive to re-derive and is not already
recorded in the code, the git history, or `CLAUDE.md`: upstream API behavior,
negative results, and the reasoning behind an ingest design. What does not
belong here is site copy, editorial policy, or anything the repo already states
elsewhere.

Nothing in this directory is published to the site. It is excluded from the
Jekyll build in `_config.yml`.

# Subdirectories

* [town-site](town-site/index.md) - How marbleheadma.gov exposes its content: an open WordPress REST API, the document and media structure behind it, and which syndication feeds are and are not usable.
