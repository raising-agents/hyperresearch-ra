# Changelog — raising-agents fork of hyperresearch V8

Base: jordan-gibbs/hyperresearch v0.8.5
Fork date: 2026-05-28

---

## Changes from upstream

### 1. File-path query resolution (entry skill — bootstrap step 1)

**File:** `skills/hyperresearch/SKILL.md`

**Problem:** The bootstrap section had no documented pattern for passing a `.md` or `.txt` file as the research query. The user would type `/hyperresearch light research/briefs/brief_02.md` but the skill had no rule for reading the file — the orchestrator had to improvise.

**Change:** Added a third precedence tier to query resolution:

> If the user's prompt or command args contain a path to an existing `.md` or `.txt` file, read that file. Its contents are the canonical research query. The file path itself is NOT part of the query. Also parse any tier override word before or after the path (`light /path/to/brief.md` → forced_tier=light; `/path/to/brief.md full` → forced_tier=full). Set `source: brief-file` in the query file frontmatter.

**Why useful:** Multi-run research projects (e.g. 6 brief files) use this constantly. Without it, each run requires improvisation.

---

### 2. Steps 15+16 opt-in for light tier (entry skill + step 10)

**Files:** `skills/hyperresearch/SKILL.md`, `skills/hyperresearch-10-triple-draft/SKILL.md`

**Problem:** Light tier always ran steps 15 (polish) and 16 (readability). These cost ~15–20k tokens. For personal research use — where the report is consumed by the researcher and not delivered externally — they add cost without meaningful value. The report is clean after step 10.

**Change:**

Tier routing table updated:

| Tier | Steps |
|---|---|
| `light` (default) | 1 → 2 → 10 |
| `light --polish` | 1 → 2 → 10 → 15 → 16 |
| `full` | 1 → 2 → 3 → … → 16 (unchanged) |

Step 10's light-tier exit now routes to "pipeline complete" by default, not step 15.

Invariant #9 updated: "For `light`, steps 1–2–10 always run; steps 15–16 run only when `--polish` is requested."

**Why useful:** Saves 25–33% of light-tier token cost for personal/iterative use. Full-tier is unchanged — step 14 (patcher) makes surgical edits that need a hygiene pass.

---

### 3. Curation pass in step 16 pipeline-complete (step 16)

**File:** `skills/hyperresearch-16-readability-audit/SKILL.md`

**Problem:** Source notes fetched during a run all start as `status: draft`. There was no step in the pipeline that upgraded them to `evergreen`/`review`. The CLAUDE.md said "run curation after every session" but this was a manual reminder that always got skipped.

**Change:** Added an explicit curation pass to the "Pipeline complete" section of step 16:

- List all draft notes tagged with the vault_tag
- For each: `evergreen` (peer-reviewed papers), `review` (practitioner/institutional), `deprecated` (wrong-paper fetches, API noise)
- Explicit note: `deprecated` sets a YAML field only — `.md` file is NOT deleted

**Why useful:** Without this, every run ends with 30+ notes stuck as `draft`, degrading vault search quality (hyperresearch scores penalize deprecated/stale, boosts evergreen).

---

## Changes NOT proposed upstream (project-specific)

### PostToolUse hook: Obsidian vault prep

**File:** `hooks/research_postprocess.py`

**What it does:** Fires automatically when `research/notes/final_report_*.md` is written. Injects Obsidian-ready YAML frontmatter (title, type, vault_tag, run_id, tier, status: evergreen, topic tags), copies the report to `research/reports/`, creates `.obsidianignore` if missing.

**Why not upstream:** Project-specific file organization (`research/reports/`, `.obsidianignore`). The upstream skill shouldn't assume Obsidian usage.
