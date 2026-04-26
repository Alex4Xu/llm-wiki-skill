# Source Registry Reference

Use `_meta/source-registry.json` to track raw source identity, hashes, ingest status, and generated/updated pages. This prevents duplicate ingestion and makes wiki provenance auditable.

## File location

```text
_meta/source-registry.json
```

## Minimal schema

```json
{
  "version": 1,
  "updated_at": "YYYY-MM-DDTHH:MM:SS+08:00",
  "sources": [
    {
      "source_id": "YYYY-MM-DD-short-slug",
      "path": "raw/articles/example.md",
      "original_url": "https://example.com",
      "title": "Example Title",
      "type": "web|pdf|docx|pptx|image|audio|video|transcript|paste|other",
      "sha256": "hex",
      "imported_at": "YYYY-MM-DDTHH:MM:SS+08:00",
      "last_ingested_at": "YYYY-MM-DDTHH:MM:SS+08:00",
      "status": "registered|ingested|skipped-unchanged|needs-review|failed|superseded",
      "generated_or_updated_pages": [
        "concepts/example.md"
      ],
      "analysis_path": "_meta/ingest-analysis/YYYY-MM-DD-short-slug.md",
      "notes": ""
    }
  ]
}
```

## Hash calculation

Use SHA256 of the saved raw file content, not the URL. URLs can change while content stays the same, and content can change at the same URL.

Python snippet:

```python
import hashlib, pathlib
path = pathlib.Path("raw/articles/example.md")
sha256 = hashlib.sha256(path.read_bytes()).hexdigest()
```

## Ingest policy

- New source path/hash: register and ingest.
- Existing source path with same hash and status `ingested`: skip by default.
- Existing source path with different hash: treat as changed source; update registry and ingest.
- Same hash under a different path: likely duplicate; ask whether to keep both or merge.
- Failed source: keep registry entry with `status: failed` and error note; do not delete raw files.
- Superseded source: keep entry, set `status: superseded`, and point to newer source in `notes`.

## Re-ingest policy

Only re-ingest unchanged sources when:
- user explicitly asks
- schema changed substantially
- purpose changed substantially
- a prior ingest analysis was incomplete or wrong
- new pages make cross-linking materially better

Record reason in `notes`.

## Lint checks

During lint, check:
- valid JSON
- every registry path exists
- every raw source has a registry entry
- every page `sources: [raw/...]` points to existing raw files
- every ingested source has `last_ingested_at`
- every non-trivial ingested source has `analysis_path`
- `generated_or_updated_pages` paths exist unless intentionally archived
