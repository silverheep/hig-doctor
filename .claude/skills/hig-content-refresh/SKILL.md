---
name: hig-content-refresh
description: Re-scan Apple's live Human Interface Guidelines and regenerate this repo's reference corpus via the scripts/hig-ingest pipeline. Use when Apple updates the HIG, when refreshing skills/*/references/ content, or when the user asks to re-crawl, re-ingest, or re-snapshot the HIG.
---

# Updating HIG content

When Apple updates the HIG, use the `scripts/hig-ingest/` pipeline (see "Content maintenance" in README.md). Run steps 1-3 from `scripts/hig-ingest/`
and the checks in step 7 from the repo root:

1. `python3 crawl.py --out .hig-cache-<date> --refresh` — crawl Apple's live DocC JSON
2. `python3 diff.py --manifest .hig-cache-<date>/manifest.json --repo-root ../..` — find added/removed/renamed topics
3. `python3 generate.py --manifest ... --cache ... --staging ... --snapshot <date> --repo-root ../..` — regenerate the corpus into staging
4. Diff staging against `skills/*/references/` and copy over files with real content changes; place any new or renamed topics via `NEW_TOPIC_PLACEMENT` in `generate.py`
5. Update `SKILL.md` reference indexes if topics were added or removed
6. Bump versions in SKILL.md frontmatter and `VERSIONS.md` (with a changelog entry)
7. Update the date references in README.md, AGENTS.md, `.claude-plugin/marketplace.json` (also bump its version for new content) and `HIG_SNAPSHOT_DATE` in `packages/hig-doctor/src-mcp/src/index.ts`, then run `node packages/hig-doctor/src/cli.js . --verbose` and `npm test`
