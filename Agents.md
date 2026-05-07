# Broken Link & SEO Auditor

This web scraper crawls large websites and checks for broken links (404 errors) and missing SEO metadata like title tags, meta descriptions, and alt attributes for images.

## Features:
- Identifies broken links (404 errors and other HTTP response errors).
- Detects missing SEO metadata (title tags, meta descriptions).
- Checks for missing `alt` attributes on `<img>` tags.
- Counts internal and external linking structure for each page.

## Usage:
1. Provide a list of starting URLs via the input schema.
2. Set configurations such as max concurrency and crawl depth.
3. Run the Actor to collect and analyze data for SEO auditing.

---
