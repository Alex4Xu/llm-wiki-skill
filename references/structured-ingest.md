# Structured Ingest Reference

Use this when adding a non-trivial source to an LLM Wiki. The goal is to analyze first, then edit, while keeping the process auditable and lightweight.

## Rule 0: No private chain-of-thought

Do not ask the model to reveal or save private chain-of-thought. The ingest analysis file is a decision record containing:
- conclusions
- evidence notes
- source quality
- affected pages
- proposed actions
- review items

It is not a hidden reasoning transcript.

## Step 1 — Orient

Read, in order:
1. `SCHEMA.md`
2. `purpose.md` if present
3. `index.md`
4. recent `log.md`
5. `_meta/review.md` if present
6. relevant pages found by `search_files`

For large wikis, search before creating any page.

## Step 2 — Capture and register source

Save source under `raw/...` and compute SHA256. Update `_meta/source-registry.json`.

Suggested source ID:

```text
YYYY-MM-DD-short-source-slug
```

If the source path and SHA256 are already marked `ingested`, skip by default unless the user explicitly requests re-ingest.

## Step 3 — Write structured analysis

Create:

```text
_meta/ingest-analysis/YYYY-MM-DD-source-slug.md
```

Template:

```markdown
# Ingest Analysis: [Source Title]

## Source
- Source ID:
- Raw path:
- Original URL:
- Type:
- SHA256:
- Imported at:

## Purpose Fit
- In scope: yes/no/partial
- Relevant purpose sections:
- Why it matters:

## Evidence Quality
- Source type:
- Date:
- Strengths:
- Limitations:
- Confidence: high/medium/low

## Summary
[Concise source summary.]

## Key Entities
- Entity: why it matters; existing page? create/update/no-op

## Key Concepts
- Concept: why it matters; existing page? create/update/no-op

## Key Claims
- Claim:
  - Evidence:
  - Affected pages:
  - Confidence:

## Connections to Existing Wiki
- Existing page:
  - New information:
  - Required update:

## Contradictions / Tensions
- Issue:
  - Existing claim:
  - New claim:
  - Proposed handling:
  - Review needed: yes/no

## Recommended Page Actions
- create: path — reason
- update: path — reason
- archive: path — reason
- no-op: item — reason

## Review Items
- [open] short title — decision needed

## Suggested Follow-up Queries
- query 1
- query 2
```

## Step 4 — Plan before editing

Classify every candidate page:
- create
- update
- archive
- no-op
- needs review

Ask user before touching 10+ existing pages.

## Step 5 — Apply updates

For each new/updated page:
- update YAML frontmatter
- use wiki-root-relative `sources: [raw/...]`
- add at least 2 meaningful `[[wikilinks]]` where possible
- keep pages scannable; split if >200 lines
- if a contradiction exists, keep both claims with dates/sources and add `contradictions:` in frontmatter if appropriate

## Step 6 — Update navigation and metadata

Update:
1. `index.md`
2. `log.md`
3. `_meta/source-registry.json`
4. `_meta/review.md` if uncertainty/conflict exists
5. `_meta/graph-health.md` if lint/graph scan was part of the task

## Step 7 — Report

Tell the user:
- files created
- files updated
- sources skipped because unchanged
- unresolved review items
- suggested follow-up queries
