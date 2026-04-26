# Wiki Entity Layer Build Reference

Reusable pattern for upgrading a concept-heavy LLM wiki into a graph-like knowledge base with explicit entity nodes.

## When to Use

Use after a wiki has healthy concepts/pages but `entities/` is empty or sparse, especially in research projects where concepts repeatedly mention experimental objects, methods, models, molecules, cell types, datasets, or instruments.

Typical trigger:
- Concept pages repeatedly mention terms like `B16F10`, `ABX`, `LPS`, `APC`, `BMDC`, methods, cell lines, mouse models.
- Lint is already mostly healthy: 0 broken links, index consistent, taxonomy stable.
- User wants the wiki to become a "knowledge graph" rather than a pile of review pages.

## 1. Scan Candidate Entity Mentions

Run a frequency scan across Layer 2 pages, excluding `raw/` and top-level schema/index noise where appropriate.

```python
import os, re
WIKI = "/path/to/wiki"
terms = ["B16F10", "C57BL/6", "ABX", "LPS", "APC", "BMDC", "BMMo", "CTL", "TRP2",
         "Flow Cytometry", "流式", "ELISA", "qRT-PCR"]

for term in terms:
    hits = []
    for root, dirs, files in os.walk(WIKI):
        if "/raw/" in root:
            continue
        for f in files:
            if not f.endswith(".md"):
                continue
            p = os.path.join(root, f)
            txt = open(p, encoding="utf-8").read()
            if re.search(re.escape(term), txt, re.I):
                hits.append(os.path.relpath(p, WIKI))
    print(f"{term}: {len(hits)} pages")
    print("  " + ", ".join(hits[:12]))
```

Prioritize entities that are:
1. central to the project, and
2. appear in 2+ pages, or
3. are necessary anchors for future raw data indexing.

## 2. Create Entity Pages

Each entity page should be concise and relational. Avoid making it another full review article.

Template:

```markdown
---
title: Entity Name 中文/英文说明
created: YYYY-MM-DD
updated: YYYY-MM-DD
type: entity
tags: [canonical-tags-only]
sources: []
---

## 定义
[What it is]

## 在课题中的作用
- [How this entity functions in the user's project]
- [Experimental/mechanistic role]

## 机制位置 / 实验关联
[Short chain or bullet list]

## 关联页面
- [[existing-concept-a]]
- [[existing-concept-b]]
```

Entity page principles:
- Use project-specific meaning first, generic textbook definition second.
- Link to at least 2 existing pages.
- Keep under ~100 lines.
- Use only tags already present in `SCHEMA.md`; if needed, update taxonomy first.
- `sources: []` is acceptable if the source is distributed across existing wiki pages, but the field must exist.

## 3. Update index.md

Add entity sections grouped by function rather than alphabetically if the domain is experimental/research-oriented:

```markdown
## Entities

### 实验模型与对象
- [[abx-model]] — 联合抗生素菌群剔除模型
- [[b16f10-melanoma]] — B16F10小鼠黑色素瘤模型

### 免疫细胞与分子
- [[apc]] — 抗原提呈细胞，机制核心节点
- [[lps]] — 脂多糖/内毒素信号

### 实验方法
- [[core-experimental-methods]] — Flow cytometry、ELISA、qRT-PCR、ELISPOT等
```

Remember to update total page count in the index header.

## 4. Add Backlinks From Core Concept Pages

To avoid entity pages becoming invisible, append a short `## 核心实体` section to the concept pages that already discuss them.

Example:

```markdown
## 核心实体

- [[abx-model]]
- [[b16f10-melanoma]]
- [[lps]]
- [[apc]]
- [[ctl-cd8-t-cell]]
```

Patch 5-10 high-value pages, not every occurrence. Good targets:
- thesis/manuscript pages
- central mechanism concepts
- review/synthesis hub pages
- timeline/core project pages

## 5. Verification Script

After entity creation and backlinking, re-run a full lint check:

```python
import os, re, yaml
from collections import defaultdict
WIKI = "/path/to/wiki"
dirs = ["entities", "concepts", "comparisons", "queries"]

page_paths = {}
for d in dirs:
    root = os.path.join(WIKI, d)
    if os.path.isdir(root):
        for f in os.listdir(root):
            if f.endswith(".md"):
                page_paths[f[:-3]] = os.path.join(root, f)
existing = set(page_paths)

broken = []
inbound = defaultdict(set)
used_tags = set()
fm_issues = []

for stem, p in page_paths.items():
    txt = open(p, encoding="utf-8").read()
    for m in re.finditer(r'\[\[([^\]|]+)(?:\|[^\]]*)?\]\]', txt):
        target = m.group(1)
        inbound[target].add(stem)
        if target not in existing:
            broken.append((stem, target))

    mm = re.match(r'^---\n(.*?)\n---', txt, re.S)
    if not mm:
        fm_issues.append((stem, "no frontmatter"))
        continue
    y = yaml.safe_load(mm.group(1)) or {}
    missing = [k for k in ["title", "created", "updated", "type", "tags", "sources"] if k not in y]
    if missing:
        fm_issues.append((stem, "missing " + str(missing)))
    if isinstance(y.get("tags"), list):
        used_tags.update(y["tags"])

orphans = sorted([s for s in existing if not inbound.get(s)])
print("broken", len(broken), broken[:20])
print("orphans", len(orphans), orphans[:20])
print("frontmatter", len(fm_issues), fm_issues[:20])
```

Also verify:
- all pages appear in `index.md`
- no phantom index entries
- no tags outside `SCHEMA.md`

## Pitfalls Learned

1. Do not wikilink tags or abstract concepts unless a page exists.
   - Bad: `[[microbiome]]`, `[[th1]]`, `[[tlr4]]` if no corresponding page exists.
   - Good: plain text `microbiome`, `Th1`, `TLR4/CD14`, or create the entity page immediately.

2. Entity frontmatter still needs `sources`.
   Missing `sources` caused lint failures on older thesis pages; enforce it everywhere.

3. Adding entities can expose old tag drift.
   After adding entity pages, run a full tag audit. Historical pages may still contain tags like `LPS`, `SCFA`, `gut-microbiota`, `lab-methods` that need canonicalization.

4. Backlinking matters more than replacing every mention.
   It is enough to add a `核心实体` section to central concept pages. Do not mass-rewrite every textual mention unless needed.

5. Index total must be updated after adding pages.
   Entity creation often changes page count by 10+; forgetting the header breaks index consistency.

## Example Outcome From phd-wiki

Created 10 entities:
- `abx-model`
- `b16f10-melanoma`
- `c57bl6-mouse`
- `lps`
- `apc`
- `bmdc`
- `bmmo`
- `ctl-cd8-t-cell`
- `trp2-antigen`
- `core-experimental-methods`

Then patched 10 core concept pages with `## 核心实体` links and verified:
- 43 pages
- 0 broken links
- 0 orphans
- 0 frontmatter issues
- 0 tags outside taxonomy
- 0 index mismatch
