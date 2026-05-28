# Upstream contribution proposal

**Target repo:** https://github.com/jordan-gibbs/hyperresearch
**Base version:** v0.8.5
**Proposed as:** GitHub Issue (with offer to open a PR)

---

## How to submit

1. Open an issue at https://github.com/jordan-gibbs/hyperresearch/issues/new
2. Paste the issue body below
3. If Jordan accepts, open a PR with the diffs in the "Exact changes" sections

---

## Issue body (paste this)

---

**Title:** Two quality-of-life improvements for light tier — brief-file input + opt-in polish steps

Hi Jordan — been running V8 heavily for a multi-brief research project and hit two friction points that feel worth sharing. Both are small, backward-compatible, and apply to any project using light tier.

### 1. File-path query resolution (entry skill bootstrap)

**Problem:** When running `/hyperresearch light research/briefs/brief_02.md`, the bootstrap section has no documented rule for reading the file as the research query. The orchestrator improvises correctly most of the time, but it's undocumented behavior. Running 6–7 brief files in a project makes this pattern constant.

**Proposed addition to bootstrap step 1** (after the `prompt.txt` check, before the verbatim-prompt fallback):

> If the user's prompt or command args contain a path to an existing `.md` or `.txt` file, read that file. Its contents are the canonical research query. The file path itself is NOT part of the query. Also parse any tier override word before or after the path (`light /path/to/brief.md` → forced_tier=light; `/path/to/brief.md full` → forced_tier=full). Set `source: brief-file` in the query file frontmatter.

This makes `/hyperresearch light research/briefs/brief_02.md` work consistently without orchestrator improvisation.

---

### 2. Steps 15+16 opt-in for light tier

**Problem:** Light tier always runs steps 15 (polish) and 16 (readability), costing ~15–20k tokens. For personal/iterative research where the report is consumed by the researcher — not delivered externally — these steps add ~25–33% to light-tier cost without meaningful value. The report is clean after step 10 for this use case.

**Proposed change to tier routing table:**

| Tier | Steps |
|---|---|
| `light` (default) | 1 → 2 → 10 |
| `light --polish` | 1 → 2 → 10 → 15 → 16 |
| `full` | unchanged |

Full tier is untouched — step 14 (patcher) makes surgical edits that genuinely need a hygiene pass.

**Step 10 exit routing** for light tier becomes:
- Default: pipeline complete after step 10
- With `--polish`: invoke step 15 as before

**Invariant #9 update:** "For `light`, steps 1–2–10 always run; steps 15–16 run only when `--polish` is requested."

---

### 3. Curation pass in step 16 pipeline-complete

**Problem:** Source notes fetched during a run all start as `status: draft`. The CLAUDE.md says "run curation after every session" but this is a manual reminder that doesn't survive — every run ends with 30+ notes stuck as `draft`, degrading vault search quality.

**Proposed addition to step 16 "Pipeline complete" section:**

```
**Curation pass** — before declaring done, upgrade source note statuses:

  $HPR note list --tag <vault-tag> --status draft --json

For each draft note:
- evergreen → peer-reviewed papers (DOI, PMC, Nature, Frontiers, PLoS, arXiv)
- review → quality practitioner/institutional sources
- deprecated → wrong-paper fetches, API result pages, empty/junk

  $HPR note update <note-id> --status evergreen --json

Note: `deprecated` sets a YAML field only — .md file is NOT deleted.
```

---

Happy to open a PR with these changes if you're interested. All three are backward-compatible — the only default behavior change is that light-tier runs no longer auto-run steps 15+16, but `--polish` restores the prior behavior.

---

## Exact changes for the PR

### File 1: `skills/hyperresearch/SKILL.md` — bootstrap step 1

**Find:**
```
1. **Resolve the canonical research query.** Order of precedence:
   - If `research/prompt.txt` exists (legacy harness / wrapped run), read it. Its contents are the canonical research query. GOSPEL.
   - Otherwise, use the user's verbatim prompt as the canonical research query.
```

**Replace with:**
```
1. **Resolve the canonical research query.** Order of precedence:
   - If `research/prompt.txt` exists (legacy harness / wrapped run), read it. Its contents are the canonical research query. GOSPEL.
   - **If the user's prompt or command args contain a path to an existing `.md` or `.txt` file**, read that file. Its contents are the canonical research query. The file path itself is NOT part of the query. Also parse any tier override word before or after the path (`light /path/to/brief.md` → forced_tier=light, query from file; `/path/to/brief.md full` → forced_tier=full). Set `source: brief-file` in the query file frontmatter.
   - Otherwise, use the user's verbatim prompt as the canonical research query.
```

---

### File 2: `skills/hyperresearch/SKILL.md` — tier routing table

**Find:**
```
| Tier | Steps that run | Typical cost | Typical time |
|------|---|---|---|
| `light` | 1 → 2 → 10 (single draft) → 15 → 16 | ~$5–15 | ~30–40 min |
| `full` | 1 → 2 → 3 → 4 → 5 → 6 → 7 → 8 → 9 → 10 → 11 → 12 → 13 → 14 → 15 → 16 | ~$60–120 | ~1.5–2.5 hours |

**RESPECT THE TIER GATE.**
```

**Replace with:**
```
| Tier | Steps that run | Typical cost | Typical time |
|------|---|---|---|
| `light` | 1 → 2 → 10 (single draft) | ~$3–10 | ~20–30 min |
| `light --polish` | 1 → 2 → 10 → 15 → 16 | ~$5–15 | ~30–40 min |
| `full` | 1 → 2 → 3 → 4 → 5 → 6 → 7 → 8 → 9 → 10 → 11 → 12 → 13 → 14 → 15 → 16 | ~$60–120 | ~1.5–2.5 hours |

**Steps 15 and 16 (polish + readability) are opt-in for `light` tier.** For personal/iterative research use, the draft is clean enough after step 10. Invoke them with `--polish` for external deliverables. For `full` tier, they always run.

**RESPECT THE TIER GATE.**
```

---

### File 3: `skills/hyperresearch/SKILL.md` — invariant #9

**Find:**
```
9. **NEVER skip a step that the tier gate says to run.** For `full` tier, ALL 16 steps run. For `light`, the prescribed 5 steps run.
```

**Replace with:**
```
9. **NEVER skip a step that the tier gate says to run.** For `full` tier, ALL 16 steps run. For `light`, steps 1–2–10 always run; steps 15–16 run only when `--polish` is requested.
```

---

### File 4: `skills/hyperresearch-10-triple-draft/SKILL.md` — light tier exit (step 5)

**Find:**
```
5. **Exit and route.** Once `$FINAL_REPORT_PATH` is written, return to the entry skill and invoke `Skill(skill: "hyperresearch-15-polish")`. Light tier skips steps 11–14 entirely.
```

**Replace with:**
```
5. **Exit and route.** Once `$FINAL_REPORT_PATH` is written, return to the entry skill. Light tier skips steps 11–14 entirely. Steps 15–16 are opt-in for light tier (see tier routing in entry skill) — only invoke them if `--polish` was requested. Default: pipeline complete after step 10.
```

---

### File 5: `skills/hyperresearch-10-triple-draft/SKILL.md` — Next step section

**Find:**
```
- **light tier:** You already wrote `$FINAL_REPORT_PATH` directly. Skip steps 11-14 (no synthesis, no critics, no patcher) and invoke `Skill(skill: "hyperresearch-15-polish")`.
- **full tier:** Invoke `Skill(skill: "hyperresearch-11-synthesize")`.
```

**Replace with:**
```
- **light tier (default):** Skip steps 11–14 and 15–16. Update manifest to `completed`. Tell user the report path. Done.
- **light tier + `--polish`:** Skip steps 11–14. Invoke `Skill(skill: "hyperresearch-15-polish")`.
- **full tier:** Invoke `Skill(skill: "hyperresearch-11-synthesize")`.
```

---

### File 6: `skills/hyperresearch-16-readability-audit/SKILL.md` — Pipeline complete section

**Find:**
```
## Pipeline complete

Return to the entry skill (`hyperresearch`). Mark all todos complete. Tell the user the final report path.

You're done.
```

**Replace with:**
```
## Pipeline complete

Return to the entry skill (`hyperresearch`). Mark all todos complete.

**Curation pass** — upgrade source note statuses from `draft` before declaring done:

```bash
$HPR note list --tag <vault-tag> --status draft --json
```

For each draft note:
- **`evergreen`** → peer-reviewed papers (DOI, PMC, Nature, Frontiers, PLoS, arXiv)
- **`review`** → quality practitioner/institutional sources
- **`deprecated`** → wrong-paper fetches, API result pages saved as notes, empty/junk

```bash
$HPR note update <note-id> --status evergreen --json
$HPR note update <note-id> --status review --json
$HPR note update <note-id> --status deprecated --json
```

`deprecated` sets a YAML field only — `.md` file is NOT deleted.

Tell the user the final report path. You're done.
```
