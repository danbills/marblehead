# API Endpoint

* [WordPress REST API](wordpress-rest-api.md) - marbleheadma.gov runs WordPress 7.0.2 with an open, unauthenticated REST API at /wp-json/wp/v2, which makes HTML scraping unnecessary.
* [Syndication feeds](syndication-feeds.md) - RSS exists for news but not for documents, which is why the ingest design uses the REST API instead.

# Dataset

* [Document post type](document-post-type.md) - The document post type holds 318 empty containers, one per board per year; the PDFs hang off them as media attachments.
* [Media library](media-library.md) - 6,185 PDFs under /wp-content/uploads, queryable by upload date, growing at roughly three per day.
* [Category taxonomy](category-taxonomy.md) - 87 categories that tag both posts and documents with the responsible board or department.
