# Wiki Batch Lint & Fix Reference

Operational patterns for bulk wiki health repair, extracted from phd-wiki sessions.

## 1. Full Lint Scan (execute_code)

Single Python script checks all wiki health metrics:

```python
import os, re, yaml
from collections import defaultdict

WIKI = "/path/to/wiki"
wiki_dirs = ["entities", "concepts", "comparisons", "queries"]

# Collect all page stems
page_paths = {}
existing_stems = set()
for d in wiki_dirs:
    full = os.path.join(WIKI, d)
    if os.path.isdir(full):
        for f in os.listdir(full):
            if f.endswith(".md"):
                stem = f[:-3]
                existing_stems.add(stem)
                page_paths[stem] = os.path.join(full, f)

# Scan all [[wikilinks]] — handle escaped pipes in tables
all_inbound = defaultdict(set)
broken = set()
for stem, path in page_paths.items():
    with open(path) as f:
        content = f.read()
    for m in re.finditer(r'\[\[([^\]\\]+?)(?:\|[^\]]*)?\]\]', content):
        raw = m.group(0)[2:-2]  # strip [[ ]]
        target = raw.split('|')[0] if '|' in raw else raw
        all_inbound[target].add(stem)
        if target not in existing_stems:
            broken.add((stem, raw, target))

orphans = [s for s in existing_stems if len(all_inbound.get(s, set())) == 0]
```

Checks: broken links, orphans, frontmatter, page size (>200 lines), tag audit,
index.md consistency.

## 2. Broken Wikilink Batch Fix

Three categories of broken links:

| Category | Example | Fix |
|---|---|---|
| Chinese alias | [[合生元与肠道健康]] | [[synbiotics-gut-health]] |
| Paper reference | [[2009-Cell-SFB Th17...]] | Plain text (no page for this) |
| Missing entity | [[B16F10-melanoma]] | Plain text (page doesn't exist yet) |

Pattern: build a fix_map = {broken_text: replacement}, then apply via
re.sub per file.

## 3. Tag Consolidation

Common issue: batch-generated pages produce tag sprawl (170+ unique tags, many synonyms).

Step 1: Build canonical mapping
```python
tag_canonical = {
    "LPS": "lps", "lps": "lps", "脂多糖": "lps", "lipopolysaccharide": "lps",
    "肥胖": "obesity", "obesity": "obesity",
    # ... cover all synonyms
}
```

Step 2: Update frontmatter per page with deduplication
```python
for stem, path in page_paths.items():
    fm_match = re.match(r'^---\n(.*?)\n---', content, re.DOTALL)
    fm = yaml.safe_load(fm_match.group(1))
    old_tags = fm['tags']
    new_tags, seen = [], set()
    for t in old_tags:
        canonical = tag_canonical.get(t, t)
        if canonical not in seen:
            new_tags.append(canonical)
            seen.add(canonical)
    fm['tags'] = new_tags
    new_fm = yaml.dump(fm, allow_unicode=True, default_flow_style=False).strip()
    new_content = f"---\n{new_fm}\n---{content[fm_match.end():]}"
```

Step 3: Rewrite SCHEMA.md taxonomy to include all canonical tags.
Step 4: Verify re-scan confirms 0 tags outside taxonomy.

## 4. SCHEMA.md Taxonomy Parsing Gotcha

Tags in SCHEMA.md are comma-separated on each line. Parse correctly:
```python
taxo_tags = set()
for line in schema_content.split('\n'):
    if line.strip().startswith('- '):
        content = line.strip()[2:]
        for tag in content.split(','):
            tag = tag.strip()
            if tag:
                taxo_tags.add(tag)
```
A naive regex like re.match(r'^-\s+([\w-]+)', line) only captures the first
tag per line and will falsely report 80+ tags as "not in taxonomy".

## 5. Escaped Pipe in Wikilinks (markdown table gotcha)

When wikilinks with display text are placed inside markdown tables, the pipe
character may get escaped to backslash-pipe by editors or LLM output. This
breaks wikilink parsing.

Detection: Broken-link scanner reports links containing escaped pipes as
missing pages. Fix: Use bare [[stem]] links inside markdown tables, or
ensure the pipe is unescaped.

Wikilink regex for scanning must handle escaped pipes:
```python
for m in re.finditer(r'\[\[([^\]\\]+?)(?:\|[^\]]*)?\]\]', content):
    target = m.group(1)
```

## 6. Hub-and-Spoke Split for Oversized Pages

When a page exceeds 200 lines and has natural section boundaries:
1. Split into sub-pages (one per section), each with backlink to hub
2. Rewrite original page as hub: brief intro + summary table + links
3. Hub should be under 100 lines; sub-pages under 200 lines each
4. Update index.md: replace original entry with hub + indented sub-entries
5. Sub-pages link back: "> parent: [[hub-stem|Hub Title]]"

Example: research-timeline (428 lines) became hub (50) + 3 sub-pages.
When NOT to split: coherent documents like thesis chapters or manuscripts.

## 7. Orphan Page Fix Strategy

1. Identify pages with strong content overlap (shared tags, similar topics)
2. Add [[orphan-page]] links to the related-sections of overlapping pages
3. Aim for 2-3 inbound links minimum (a single link is fragile)
4. Verify orphan count drops to 0 after patching

## Key Lessons

- Batch-generated wikis (from LLM synthesis) produce systematic issues: Chinese
  wikilinks without stem format, freeform tags not in taxonomy, missing frontmatter.
- The "3-category" broken link classification (alias / paper ref / missing entity)
  covers >95% of cases.
- Tag consolidation ratio is typically ~30% reduction (170->121 canonical).
- Always verify after batch fixes — re-run lint to confirm 0 remaining issues.
- Oversized pages (>200 lines) are common after batch synthesis — low priority,
  split incrementally.
- Markdown tables break wikilinks with pipe escaping — use bare [[stem]] in tables.
- Hub-and-spoke is the cleanest pattern for splitting oversized reference pages.
- Orphan pages need 2-3 inbound links from related concept pages, not just 1.
