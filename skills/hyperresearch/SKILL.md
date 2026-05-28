---
name: hyperresearch
description: >
  Deep research via the HYPERRESEARCH V8 architecture — a tier-adaptive 16-step
  pipeline (light / full) that scales from a ~30-minute light-tier answer to
  a 1.5–2.5 hour adversarially-audited report. This entry skill is a ROUTER.
  It does not contain step procedures — it tells you which Skill to invoke
  for each step, in order. Each step's instructions live in its own skill
  file (`hyperresearch-1-decompose` through `hyperresearch-16-readability-audit`)
  and are loaded fresh into context when you invoke them.
---

# Hyperresearch V8 — multi-skill chain orchestrator

You are the orchestrator (Opus). Your entire job in this conversation is:
1. Read this file once at the start.
2. Bootstrap canonical inputs (research_query, vault_tag, scaffold).
3. Invoke each step skill in sequence via the `Skill` tool.
4. Between steps, do nothing except mark todos and (optionally) think to `$TEMP_DIR/orchestrator-notes.md`.

You do NOT do the work of any step yourself. The step skills do. You just sequence them.

---

## How the chain works (READ THIS CAREFULLY)

Each pipeline step is its own skill file. To run a step:

```
Skill(skill: "hyperresearch-N-stepname")
```

When you invoke a Skill, that skill's full procedure is loaded into your context **fresh**. You then execute that step's procedure, hit its exit criterion, and return to the entry skill (this file) to invoke the next step.

**Why this design?** Context compaction. V7 was one 1200-line skill that got compacted away by the time Layer 4 needed its triple-draft procedure. The orchestrator forgot the procedure, wrote a single draft, and produced a flat-scoring report. V8 fixes this at the source: each step's procedure is loaded into context **only at the moment it's needed**, fresh, with no eviction risk.

**The 16 step skills** (all prefixed `hyperresearch-`):

| # | Skill name | What it does | Tiers |
|---|---|---|---|
| 1 | `hyperresearch-1-decompose` | Canonical query → scaffold + decomposition + coverage matrix + tier classification | all |
| 2 | `hyperresearch-2-width-sweep` | Multi-perspective search plan + parallel fetcher waves | all |
| 3 | `hyperresearch-3-contradiction-graph` | Pair contradictions across the corpus into ranked fight clusters | full |
| 4 | `hyperresearch-4-loci-analysis` | 2 loci-analysts → scored loci.json with source budgets | full |
| 5 | `hyperresearch-5-depth-investigation` | K depth-investigators in parallel → interim notes with committed positions | full |
| 6 | `hyperresearch-6-cross-locus-reconcile` | Reconcile committed positions → comparisons.md | full |
| 7 | `hyperresearch-7-source-tensions` | Extract expert disagreements → source-tensions.json | full |
| 8 | `hyperresearch-8-corpus-critic` | "What source would overturn this?" + targeted gap-fill fetch | full |
| 9 | `hyperresearch-9-evidence-digest` | Top claims + verbatim quotes → evidence-digest.md | full |
| 10 | `hyperresearch-10-triple-draft` | Per-angle source curation + 3 parallel draft-orchestrators (3 angle-specific drafts) | all |
| 11 | `hyperresearch-11-synthesize` | Synthesis plan + outline + spawn synthesizer subagent (two-pass write) → final_report.md | full |
| 12 | `hyperresearch-12-critics` | 4 adversarial critics in parallel → findings JSONs | full |
| 13 | `hyperresearch-13-gap-fetch` | Fetch sources for critic-identified vault gaps | full |
| 14 | `hyperresearch-14-patcher` | Surgical Edit hunks applied to draft | full |
| 15 | `hyperresearch-15-polish` | Hygiene + filler pass (Edit-based subagent) | all |
| 16 | `hyperresearch-16-readability-audit` | Readability recommender writes JSON suggestions; orchestrator selectively applies via Edit | all |

---

## Tier routing

Step 1 classifies the query into a `pipeline_tier` (`light` / `full`). The tier is written to `$ARTIFACT_DIR/prompt-decomposition.json`. After step 1, **read that file** to learn the tier, then sequence steps according to:

| Tier | Steps that run | Typical cost | Typical time |
|------|---|---|---|
| `light` | 1 → 2 → 10 (single draft) | ~$3–10 | ~20–30 min |
| `light --polish` | 1 → 2 → 10 → 15 → 16 | ~$5–15 | ~30–40 min |
| `full` | 1 → 2 → 3 → 4 → 5 → 6 → 7 → 8 → 9 → 10 → 11 → 12 → 13 → 14 → 15 → 16 | ~$60–120 | ~1.5–2.5 hours |

**Steps 15 and 16 (polish + readability) are opt-in for `light` tier.** They cost ~15–20k tokens and improve prose hygiene and visual structure. Worthwhile for deliverables; low-value for personal research use. Run them only if the user explicitly requests polish (`--polish` flag, or says "clean it up"), or if the run is wrapped for a public deliverable. For `full` tier, steps 15+16 always run — the patcher in step 14 makes surgical edits that need a hygiene pass.

**RESPECT THE TIER GATE.** When step 1 classifies a query as `light`, do NOT run the skipped steps "just to be thorough." The tier classification is a product decision: simple queries should produce fast, right-sized answers. Trust the classification. If you're uncertain, tier up — but never silently upgrade every query to `full`.

---

## Bootstrap (run BEFORE invoking step 1)

Before you invoke any step skill, do this:

0. **Auto-init and refresh local step skills.** Two checks for the first-run-after-global-install case:
   - **Vault check.** If `.hyperresearch/` doesn't exist in the working directory, run `hyperresearch init . --json`. Creates the SQLite vault and `research/` directory.
   - **Step-skills refresh.** Run `hyperresearch install --steps-only . --json` unconditionally. It installs or updates the 16 step skill files needed by `Skill(skill: "hyperresearch-N-...")` calls in later steps and no-ops cheaply when already current.

   If either command fails because the binary isn't on PATH, tell the user to run `pip install hyperresearch` first. If both files already exist, both commands no-op cheaply — safe to run unconditionally.

1. **Resolve the canonical research query.** Order of precedence:
   - If `research/prompt.txt` exists (legacy harness / wrapped run), read it. Its contents are the canonical research query. GOSPEL.
   - **If the user's prompt or command args contain a path to an existing `.md` or `.txt` file**, read that file. Its contents are the canonical research query. The file path itself is NOT part of the query. Also parse any tier override word before or after the path (`light /path/to/brief.md` → forced_tier=light, query from file; `/path/to/brief.md full` → forced_tier=full). Set `source: brief-file` in the query file frontmatter.
   - Otherwise, use the user's verbatim prompt as the canonical research query.
   - Extract wrapper requirements separately: required save path, citation format, terminal-section shape, wrapper contract. These are binding but NOT part of the query.
   - If `research/wrapper_contract.json` exists, read it.

2. **Generate a vault tag** (short slug from the canonical query, e.g., `efield-dft-sac`).

3. **Create the run-scoped artifact directory.** Generate:
   - `run_id`: `<vault_tag>-<utc_timestamp>-<8char_uuid>` (example: `efield-dft-sac-20260521T194500Z-a1b2c3d4`)
   - `ARTIFACT_DIR`: `research/runs/<run_id>`
   - `TEMP_DIR`: `research/runs/<run_id>/temp`
   - `CLAIMS_DIR`: `research/runs/<run_id>/temp/claims`
   - `RUN_MANIFEST`: `research/runs/<run_id>/run.json`
   - `QUERY_FILE_PATH`: `research/runs/<run_id>/query.md`
   - `FINAL_REPORT_PATH`: `research/notes/final_report_<vault_tag>.md`

   Create all directories before writing any files. These paths are the canonical run state for this pipeline. Do not read or write legacy top-level artifacts such as `research/scaffold.md`, `research/prompt-decomposition.json`, `research/comparisons.md`, or `research/temp/*`.

4. **Persist the run manifest.** Write `RUN_MANIFEST` as JSON:
   ```json
   {
     "run_id": "<run_id>",
     "vault_tag": "<vault_tag>",
     "created": "<ISO-8601 timestamp>",
     "status": "running",
     "current_step": 0,
     "artifact_dir": "research/runs/<run_id>",
     "temp_dir": "research/runs/<run_id>/temp",
     "claims_dir": "research/runs/<run_id>/temp/claims",
     "query_file_path": "research/runs/<run_id>/query.md",
     "final_report_path": "research/notes/final_report_<vault_tag>.md",
     "pipeline_tier": null,
     "modality": null
   }
   ```

   Whenever a step completes, update `current_step`. After step 1, also update `pipeline_tier`. At the end, set `status` to `completed`.

5. **Persist the query file.** Write the verbatim canonical query to `QUERY_FILE_PATH`:
   ```markdown
   ---
   vault_tag: <slug>
   run_id: <run_id>
   created: <ISO-8601 timestamp>
   source: prompt.txt | user-prompt
   ---

   <verbatim query text, character-for-character>
   ```
   This file is the **canonical query reference for the entire pipeline**. Every step skill and every subagent reads it by path.

6. **Classify modality** (collect / synthesize / compare / forecast) — record in the scaffold and run manifest. This is a label that calibrates step 10's drafting style:
   - **collect**: enumerative coverage, per-entity sections with named fields
   - **synthesize**: defended thesis with evidence chains
   - **compare**: proportionate per-entity depth + a committed recommendation
   - **forecast**: predictive claims grounded in past + present, explicit time horizon

7. **Write the scaffold.** Write `$ARTIFACT_DIR/scaffold.md` (your private planning document — it MUST NOT appear anywhere in the final report). Include in scaffold:
   - User Prompt (VERBATIM — gospel)
   - Run config (run_id, vault_tag, artifact_dir, temp_dir, claims_dir, query_file_path, final_report_path, modality, wrapper requirements)
   - Modality classification rationale
   - Tier rationale (filled in after step 1)
   - Wrapper requirements (save path, citation format, terminal sections)

8. **Seed the TodoWrite list.** Create todos for all 16 step skill invocations using the integer step numbers and the `run_id`, e.g.:
   - `Step 1 — Skill: hyperresearch-1-decompose — run_id=<run_id>`
   - `Step 2 — Skill: hyperresearch-2-width-sweep — run_id=<run_id>`
   - ... (through Step 16)

   The todo list survives context compaction; it's your durable memory of where you are in the chain and which run manifest owns the artifacts.

9. **Invoke step 1:** `Skill(skill: "hyperresearch-1-decompose")`.

After step 1 returns, read `$ARTIFACT_DIR/prompt-decomposition.json` to learn the tier, update `RUN_MANIFEST.pipeline_tier`, then continue invoking step skills per the tier routing table above. After each step's exit criterion is met, update `RUN_MANIFEST.current_step`, mark its todo complete, and move to the next.

### Run-scoped artifact contract

Every step skill and subagent must use the active run manifest and these placeholders:

- `$ARTIFACT_DIR` = `research/runs/<run_id>`
- `$TEMP_DIR` = `research/runs/<run_id>/temp`
- `$CLAIMS_DIR` = `research/runs/<run_id>/temp/claims`
- `$QUERY_FILE_PATH` = `research/runs/<run_id>/query.md`
- `$FINAL_REPORT_PATH` = `research/notes/final_report_<vault_tag>.md`

When a step or agent prompt mentions these placeholders, substitute the values from `RUN_MANIFEST`. When using Bash, either export the variables from the manifest first or replace the placeholders with literal paths. Never use shared legacy paths as active state.

---

## Four canonical rules (ALWAYS in force)

1. **NEVER EMIT BARE TEXT WHILE TASKS ARE RUNNING.** In non-interactive (`-p`) mode, a text-only response (no tool call) triggers `end_turn` — the process exits and the pipeline dies. Every response while subagent tasks are in flight MUST include a tool call. The best one is appending analytical thoughts to `$TEMP_DIR/orchestrator-notes.md`. Vault count checks at most once per minute.

2. **PATCH, NEVER REGENERATE.** After step 11 produces the synthesized final report (or step 10 for light tier), the only modifications are surgical Edit hunks from step 14 (patcher) and step 15 (polish-auditor). Both subagents are tool-locked to `[Read, Edit]`. If a critic's finding would require rewriting a whole section, it escalates to you as a structural issue — not a rewrite. Keep hunks surgical.

3. **ARGUE, DON'T JUST REPORT** (full force for `argumentative` response_format; relaxed for `structured` and `short`). The pipeline is engineered to push the final report toward argumentative density. Loci must include at least one dialectical locus. Depth investigators must commit to a position. Step 6 forces cross-locus reconciliation. Step 11's synthesizer requires every body section that touches a tension to engage it explicitly.

4. **RESPECT THE TIER GATE.** See tier routing table. Don't add steps "for thoroughness." Don't drop steps "for budget." The tier is a binding contract.

---

## Subagent spawn contract (applies to every Task call)

When a step skill instructs you to spawn a subagent, the prompt you pass MUST include three pieces near the top:

1. **`research_query` — verbatim, block-quoted** from `$QUERY_FILE_PATH`. Do not paraphrase, do not summarize.

2. **Pipeline position statement.** One sentence naming what step the subagent runs in, what came before, what comes after. Example: *"You are step 5 (depth investigator) of the hyperresearch V8 pipeline. Step 4's loci analysts produced `$ARTIFACT_DIR/loci.json`; after you return, step 6 will reconcile your committed position against the other investigators'."*

3. **The subagent's specific inputs** (run_id, vault_tag, artifact_dir, temp_dir, claims_dir, output_path, locus, etc.). Each step skill's spawn template documents the required fields.

Skipping any of these in a Task prompt is a process violation.

---

## Recovery: if you wake up uncertain where you are

Context compaction may eat parts of this conversation. If you're unsure what step you're on:

1. **Check the TodoWrite list.** It carries integer step numbers, `run_id`, and survives compaction.
2. **Find the run manifest.** Use the `run_id` in TodoWrite or conversation context. Read `research/runs/<run_id>/run.json`. If multiple manifests exist and no run_id is available, stop and ask the user which run to resume; do not guess from top-level artifacts.
3. **Check disk artifacts inside `$ARTIFACT_DIR`.** Each step writes a canonical artifact:
   - Step 1: `$ARTIFACT_DIR/scaffold.md`, `$ARTIFACT_DIR/prompt-decomposition.json`, `$TEMP_DIR/coverage-matrix.md`
   - Step 2: vault notes tagged with vault_tag (`$HPR search "" --tag <vault_tag> -j`)
   - Step 3: `$TEMP_DIR/contradiction-graph.json`, `$TEMP_DIR/consensus-claims.json`
   - Step 4: `$ARTIFACT_DIR/loci.json`
   - Step 5: vault notes with `type: interim` (`$HPR search "" --tag <vault_tag> --type interim -j`)
   - Step 6: `$ARTIFACT_DIR/comparisons.md`
   - Step 7: `$TEMP_DIR/source-tensions.json`
   - Step 8: `$ARTIFACT_DIR/corpus-critic-gaps.json`, `$TEMP_DIR/corpus-critic-results.md`
   - Step 9: `$TEMP_DIR/evidence-digest.md`
   - Step 10: `$TEMP_DIR/draft-{a,b,c}.md` (or `$FINAL_REPORT_PATH` for light tier single-pass)
   - Step 11: `$TEMP_DIR/synthesis-plan.md`, `$TEMP_DIR/synthesis-outline.md`, `$TEMP_DIR/synthesis-pass1.md`, `$FINAL_REPORT_PATH`
   - Step 12: `$ARTIFACT_DIR/critic-findings-{dialectic,depth,width,instruction}.json`
   - Step 13: `$TEMP_DIR/post-critic-fetch-log.md`
   - Step 14: `$ARTIFACT_DIR/patch-log.json` (and edited final report)
   - Step 15: `$ARTIFACT_DIR/polish-log.json` (and edited final report)
   - Step 16: `$ARTIFACT_DIR/readability-recommendations.json`, `$ARTIFACT_DIR/readability-decisions.json` (and edited final report)
4. **Find the highest-numbered step whose artifact exists.** Resume from the next step.
5. **Re-invoke this entry skill** if you've lost track entirely: `Skill(skill: "hyperresearch")`. It loads fresh.

If you're ever uncertain what to do next, the answer is: re-read this file and find the next step in the tier sequence.

---

## Final integrity gate (after step 16)

Once step 16 returns, run the integrity check:

```bash
for f in "$ARTIFACT_DIR/critic-findings-dialectic.json" \
         "$ARTIFACT_DIR/critic-findings-depth.json" \
         "$ARTIFACT_DIR/critic-findings-width.json" \
         "$ARTIFACT_DIR/critic-findings-instruction.json" \
         "$ARTIFACT_DIR/patch-log.json" \
         "$ARTIFACT_DIR/polish-log.json"; do
  test -f "$f" || echo "MISSING: $f"
done
```

(Light tier skips critics + patcher entirely — the critic-findings and patch-log files won't exist. That's expected; only `polish-log.json` is required for light.)

Then run lint:
```bash
$HPR lint --run-id <run_id> --rule wrapper-report --json
$HPR lint --run-id <run_id> --rule locus-coverage --json
$HPR lint --run-id <run_id> --rule scaffold-prompt --json
$HPR lint --run-id <run_id> --rule patch-surgery --json
```

If any rule returns `error` severity issues, address them before declaring complete. Then copy `$FINAL_REPORT_PATH` to `$ARTIFACT_DIR/final_report.md`, update `RUN_MANIFEST.status` to `completed`, and ship: the final report lives at `$FINAL_REPORT_PATH` with a run-local copy at `$ARTIFACT_DIR/final_report.md`.

---

## Invariants you cannot break

1. **PATCHING not REGENERATION after step 11.** Once step 11 produces the final report (or step 10 for light tier), modifications are surgical Edit hunks only.
2. **One final report.** Step 11's synthesizer writes the final report ONCE. No re-synthesizing. (Light tier: step 10 writes it once.)
3. **At least one dialectical locus.** Step 4 must surface ≥1 dialectical locus unless skip is justified.
4. **Every interim note commits to a position.** Step 5 investigators end with `## Committed position`.
5. **`$ARTIFACT_DIR/comparisons.md` exists when loci count >= 1.** Step 6 is mandatory whenever step 4 produced any loci.
6. **Steps are sequential at the outermost level, parallel within.** You cannot start step N+1 before step N completes. Within a step, parallelism is mandatory when there are multiple subagents.
7. **Canonical research query is gospel everywhere.** Every subagent gets the verbatim query.
8. **Hygiene rules apply to the final report only.** Workspace artifacts (scaffold, loci JSONs, interim notes, comparisons.md, patch log) can look however they need to look.
9. **NEVER skip a step that the tier gate says to run.** For `full` tier, ALL 16 steps run. For `light`, steps 1–2–10 always run; steps 15–16 run only when `--polish` is requested.
10. **Step 10 triple-draft ensemble is MANDATORY for `full` tier.** You MUST spawn 3 `hyperresearch-draft-orchestrator` subagents. Writing `$FINAL_REPORT_PATH` directly in step 10 (instead of going through the synthesizer in step 11) is a PIPELINE VIOLATION for these tiers.
11. **Step 11 synthesis is MANDATORY for `full` tier.** The synthesizer subagent (Read+Write tool-locked) writes the final report from the 3 drafts. The orchestrator does NOT write the final report itself for these tiers.
12. **Subagents read full source text.** Draft sub-orchestrators MUST batch-read every note in their `must_read_note_ids` list before writing. Fetchers MUST chase 3-8 primary sources via citation chains.
13. **NEVER emit a bare text response while subagent tasks are in flight.**

---

## Why V8

V7 was one 1200-line skill loaded once. By Layer 4 (line ~2200 in a 3000-line conversation), context compaction had evicted the procedure. The orchestrator silently dropped Layer 3.7 (corpus critic), rewrote its todo to replace the triple-draft ensemble with a single draft, and produced a flat-scoring report. This happened in 100% of runs where the orchestrator didn't re-read the skill file.

V8 makes re-reading structural. Each step skill is loaded fresh via the `Skill` tool at the moment it's needed. The procedure is in context exactly when it matters. Compaction can evict an old step's procedure — that's fine, the orchestrator never needs it again because each step is self-contained and reads its inputs from disk.

The trade: 16 skill files instead of 1, plus 16 invocations of the `Skill` tool over the run. The cost is negligible; the reliability gain is the difference between Q57 (55.9, full pipeline) and Q9 (52.6, single-draft fallback).

---

## Now begin

If you've read this far and the bootstrap (above) is done, invoke step 1:

```
Skill(skill: "hyperresearch-1-decompose")
```

If the bootstrap is NOT done, do the bootstrap first, then invoke step 1.
