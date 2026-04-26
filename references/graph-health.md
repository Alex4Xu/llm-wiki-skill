# Graph Health Reference

Use this reference for linting the wiki as a knowledge graph without adding a database. The baseline remains pure Markdown + wikilinks.

## Outputs

Write the latest report to:

```text
_meta/graph-health.md
```

Append a log entry:

```text
## [YYYY-MM-DD] lint | Graph health report
```

## What to scan

Wiki pages:
- `entities/**/*.md`
- `concepts/**/*.md`
- `comparisons/**/*.md`
- `queries/**/*.md`

Usually exclude:
- `raw/**`
- `_archive/**` unless explicitly auditing archives
- `_meta/ingest-analysis/**`

## Checks

### 1. Broken wikilinks

Find `[[target]]` where no matching page exists. Normalize:
- strip aliases: `[[page|label]]` -> `page`
- strip headings: `[[page#section]]` -> `page`
- compare against page stems and relative paths

### 2. Orphan pages

Pages with zero inbound links from other wiki pages. Orphans are not always wrong, but they are easy to forget.

### 3. No outbound links

Pages with fewer than 2 outbound wikilinks. New pages should usually link to at least two existing pages.

### 4. Index completeness

Every active wiki page should appear in `index.md`.

### 5. Source coverage

Every active page should have frontmatter `sources: [...]` unless it is a purely structural/meta page. Each source path must exist.

### 6. Tag audit

All tags must appear in the taxonomy defined by `SCHEMA.md`.

### 7. Oversized pages

Flag pages over ~200 lines for possible splitting.

### 8. Source-overlap clusters

Pages sharing multiple raw sources may be related even if not linked. Suggest possible links, but do not auto-add without checking semantic fit.

### 9. Bridge pages

Pages with many inbound/outbound links connecting otherwise separate clusters are bridge nodes. Protect them during edits; keep summaries especially clear.

### 10. Knowledge gaps

Look for raw sources or ingest analyses that mention a central entity/concept not represented in `entities/` or `concepts/`. Put uncertain candidates in `_meta/review.md` instead of creating weak pages.

## Report template

```markdown
# Graph Health Report

## Summary
- Date:
- Pages scanned:
- Broken links:
- Orphans:
- Pages with <2 outbound links:
- Missing index entries:
- Missing source files:
- Tags outside taxonomy:
- Oversized pages:
- Open review items:

## Critical
[Broken links, missing sources, invalid frontmatter.]

## Important
[Orphans, missing index entries, contradictions, stale review items.]

## Suggestions
[Potential source-overlap links, bridge pages, split candidates.]

## Follow-up Actions
- [ ] action
```

## Implementation hint

Use `execute_code` for graph scans. Keep output concise and write details to `_meta/graph-health.md`; report only the summary to the user.
