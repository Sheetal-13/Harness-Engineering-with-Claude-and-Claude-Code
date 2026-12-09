# Reflection Brief — Harness Engineering Capstone

**Name:** Sheetal Kujur
**Date:** 2026-12-08

**Environment**

- Model(s): `claude-haiku-4-5-20251001` — `evidence/system1_agentic_loop/summary.md`
- OS / Python: Windows, Python `3.13.14` — System 1–4 pytest logs
- Approx. API spend: `$0.1398` USD documented for the 8-claim System 1 run in `evidence/system1_agentic_loop/summary.md`; System 4 used its recorded response, and the other evidence files do not report a separate dollar amount.

---

## Part 1 — Per-system

### System 1 — Agentic loop

1. **Loop control.** Quote the `stop_reason` sequence from one trace. Name the file and function that decides continue-vs-stop, and how.
   → The trace in `evidence/system1_agentic_loop/claim_01_kitchen_fire.jsonl` has `"stop_reason": "tool_use"` at turn 1, followed by `"stop_reason": "end_turn"` at turn 2. `claims_intake/loop.py`'s `run()` function uses `response.stop_reason == "tool_use"` to execute tools and continue, `end_turn` to append the final turn and return `FinalState`, and raises `UnexpectedStopReason` for every other value.

2. **Anti-pattern.** Name one anti-pattern `test_antipatterns.py` checks for. What would break in your run if the loop used it?
   → `test_antipatterns.py` rejects an integer-literal iteration cap such as `while turn < 10` or `for ... in range(10)` in the loop, instead of the `Budget` safety mechanism; this is visible in `tests/test_antipatterns.py` as `test_no_integer_literal_iteration_cap_in_loop`. If the loop used that anti-pattern, my 2-turn kitchen-fire run might work but another fixture could become dependent on a fixed turn count rather than real token/wall-clock budgets. The 30-system tests then would pass without checking the richer policy behavior, while a claim needing 7 turns could be cut off arbitrarily.

3. **Tool design.** Pick two tools with overlapping inputs. How do the descriptions prevent misrouting? What did a structured tool error let the agent do that a generic string would not?
   → `route_to_adjuster` and `escalate_to_human` overlap in the outcome space because both are terminal actions. `claims_intake/tools.py` prevents misrouting by labeling routing as appropriate only with confidence at least `0.6` plus a severity assessment, while escalation is for unresolved ambiguity, low confidence, missing facts, or policy disputes. A structured error such as `{"is_error": true, "error_category": "permanent", "is_retryable": false, "message": "terminal tool already called this claim"}` lets the loop retain machine-readable category and retryability; a generic string would give the model only prose and would not let code or the model reliably distinguish permanent misuse from transient failure.

4. **Your numbers.** Quote the turn count and cost for one claim. How does it differ from the README sample, and why?
   → `claim_01_kitchen_fire` took 2 turns and cost `$0.0084`, according to `evidence/system1_agentic_loop/summary.md` and its trace. The project README's Exercise 3 sample predicts approximately `$0.05` for the whole run and 7 routed plus 1 escalated outcome, but our 8-fixture run totaled `$0.1398` and split into 5 routed and 3 escalated claims. The README is an expected cost/outcome estimate; our broader use of policy lookups, fact recording, clarification, and terminal tools changed the observed token cost and outcome mix.

### System 2 — Context strategy

5. **The reduction.** From `budget.json`: baseline tokens, assembled tokens, reduction %. Which section dominates the assembled context, and why keep it verbatim?
   → `evidence/system2_context_strategy/budget.json` reports `38708` baseline tokens, `16826` assembled tokens, and a `56.53%` reduction. The `active` section dominates at `15789` tokens, compared with `204` case-facts and `349`/`502` resolved-section tokens. It is kept verbatim because it contains the turn-by-turn current issue, and `retail_context/assemble.py`'s `active_block` is built from `compressed.active_text`/`active_raw_text` rather than a summary that could lose exact identifiers or status language.

6. **Summarize vs preserve.** State the rule for what gets summarized vs kept byte-exact, citing your per-section token numbers.
   → The rule is to summarize resolved issues but preserve the active segment byte-exact: `budget.json` gives `349` tokens for resolved refund, `502` for resolved subscription, while the active section is `15789` tokens. This follows `retail_context/assemble.py` and the System 2 tests, especially `test_active_segment_byte_exact`, `test_summarize_segment_refuses_to_compress_the_active_segment`, and the 28-pass/2-skipped `evidence/system2_context_strategy/pytest_S2.log`. Case facts are a compact `204`-token structured top boundary rather than transcript text.

7. **Facts block.** Compare `eval.jsonl` to `eval_control.jsonl`. Which question regressed, and what does that prove?
   → In `evidence/system2_context_strategy/eval.jsonl`, all six evaluated questions passed; in `eval_control.jsonl`, Q6 (`"What is the structured status..."`) failed because the control said no formal `in_progress` token existed. The main answer passed with the exact fragment `in_progress`, while the control answered a paraphrase and failed. This proves the compact case-facts block—not just the raw active conversation—was necessary to preserve a small but exact structured fact.

### System 3 — Claude Code config

8. **Path-scoped rules.** Quote the glob frontmatter from one rule file. Why is it better than a directory-level CLAUDE.md for cross-cutting conventions?
   → `evidence/system3_claude_config/evidence_rule_react.md` has frontmatter `paths:\n  - "src/components/**/*"\n  - "src/pages/**/*"`; `evidence_rule_tests.md` similarly uses `**/*.test.tsx` and `**/*.test.ts`. Path globs are better than a directory-level `CLAUDE.md` because test conventions apply across many directories and a test file can also inherit React or API rules. The 35 passing tests in `pytest_S3.log`, including `test_ac_02_06_test_file_matches_react_and_tests`, verify this cross-cutting composition.

9. **Forked skill.** Quote the `context: fork` and `allowed-tools` lines. What does running forked + read-only buy you? What breaks without it?
   → `evidence/system3_claude_config/evidence_rule_skill.md` declares `context: fork` and an `allowed-tools` block containing only `Read`, `Grep`, `Glob`, and read-oriented `Bash(...)` commands. Forking isolates verbose discovery and returns only the structured pass/fail summary to the main session, while the read-only allowlist prevents writes, pushes, deployments, and migrations. Without the fork, verbose diffs or logs contaminate the parent context; without the allowlist, a validation skill could accidentally alter the state it is meant to inspect.

10. **Scope.** From the validator output: project-level vs user-level scope. Give one example of each from this config.
    → `evidence/system3_claude_config/validator_output.txt` prints `OK`, and `evidence/system3_claude_config/CLAUDE.md` defines project scope as `./CLAUDE.md`, `.claude/standards/`, and `.claude/rules/`. An example project-level artifact is `/deploy-check` under `.claude/skills/deploy-check/`, shared through the repository. User-level scope is `~/.claude/CLAUDE.md`, personal commands, or personal skills; it is intentionally not committed or shared with teammates.

### System 4 — Orchestration

11. **Push work down.** Defects the SQL query returned vs warm-tier total. Name the indexed query. Why does the model never see the full history?
    → The updated `evidence/system4_orchestration/shift_run_output.txt` reports `shift C: 17 new defects`, while the seeded warm-tier fixture contains `40` rows. The indexed operation is `WarmStore.defects_since(...)`, backed by `idx_defects_ts` and `idx_defects_shift_ts` in `warm.py`; the System 4 test specifically checks `idx_defects_shift_ts`. It applies `ts > since_ts`, orders newest first, and limits rows in SQL, so `pipeline.gather_new_defects()` passes only the relevant slice to the model.

12. **Crash recovery.** The resume-vs-fresh decision and its staleness threshold (`recovery.py`). Why is a fresh start with an injected summary sometimes more reliable than resuming?
    → `recovery.py` returns `resume` only when a manifest has steps, is incomplete, and the newest step is at most `30` minutes old; otherwise it returns `fresh`. The truth-table cases in `pytest_S4.log` cover 29-minute resume, 30-minute resume, 31-minute fresh, complete-state fresh, and empty-state fresh. A fresh start with an injected summary avoids extending a session whose tool history or intermediate state may be stale or corrupted after a crash, while preserving captured findings as bounded context.
    → Fork isolation is separate from this recovery decision. `fork.py` starts a hypothesis from a `copyfile()` of the main hot state at `forks/<hypothesis_id>/hot_state.json`, while that hypothesis writes findings to its own `scratchpad.jsonl`; the test in `tests/test_us04_fork_scratchpad.py` verifies the base hot-state bytes remain unchanged. For example, if fork H1 changes an alert or appends an H1 conclusion, that conclusion would not appear in the main hot state or main shift state; it appears in `forks/H1/scratchpad.jsonl` and only becomes visible to the main scratchpad when `merge_findings()` explicitly appends it.

13. **Small state.** Byte size of your `hot_state.json`. Why does the budget matter for a system run once per shift, indefinitely?
    → `evidence/system4_orchestration/hot_state_size.txt` records `658` bytes for `data/hot_state.json`, well below `state.py`'s `5120`-byte `HOT_STATE_BYTE_BUDGET`. The 658-byte file is persistent compact state that can be loaded each shift without growing with transcript history. Its budget matters indefinitely because repeated shifts could otherwise accumulate hashes, alerts, summaries, or logs and eventually increase model cost and prompt size.

---

## Part 2 — Synthesis

*Graded on connecting two or more systems. Cite a named file/artifact from each.*

14. **Three layers.** Point to a file/artifact for each layer and justify.
    → Model: `evidence/system1_agentic_loop/summary.md` and `claim_01_kitchen_fire.jsonl` show the Haiku model deciding tools and `stop_reason`; the model supplies judgment, not process guarantees.
    → Harness: `claims_intake/loop.py`, `tools.py`, and `budget.py` enforce loop termination, tool schemas, structured errors, and token/time budgets around model calls.
    → Orchestration: `shift_monitor/warm.py`, `recovery.py`, and `invocation.py` select SQL-filtered work, decide resume/fresh behavior, and persist compact cross-session state.

15. **Deterministic vs prompt.** Cite one behavior guaranteed in code (terminal tool, read-only allowlist, atomic write, byte budget) and one guided by prompt. When is each right?
    → Code guarantees atomic replacement of hot state in `HotState.write_atomic()` and enforces the 5,120-byte budget and terminal-tool discipline in `state.py`/`tools.py`. Prompt guidance decides whether a claim is ambiguous enough to ask clarification or which deployment summary to report, as seen in `system_prompt.py` and `evidence_rule_skill.md`. Code is right for safety invariants and resource limits; prompts are right for judgment and routing among valid options.

16. **Context, two faces.** Compare context management in System 2 (intra-session) and System 4 (cross-session) with cited numbers from both. Same principle, different mechanism — how?
    → System 2 reduced context from `38708` to `16826` tokens (`56.53%`) by placing structured facts and summaries at boundaries while preserving `15789` active tokens. System 4 kept `hot_state.json` at `658` bytes and exposed `17` newly indexed defects from a `40`-row warm fixture, as recorded in the updated shift output. Both systems keep working state small and relevant, but System 2 partitions one conversation and System 4 uses SQL queries and tiered state across sessions.

17. **Reliability you can't see in one run.** Name one behavior a test guarantees that a single successful run would not reveal. Why does it matter before shipping?
    → `pytest_S4.log` guarantees that a partial manifest at exactly 30 minutes resumes but at 31 minutes starts fresh, and that atomic/mid-write scratchpad behavior survives incomplete writes. A single successful shift run could hide boundary and crash-corner bugs. These tests matter because stale resumed work or corrupt state could silently produce an incorrect shift report after shipping.

18. **Blast radius.** Pick one system. What's the blast radius if it misbehaves, and what's the kill switch? Ground it in that system's tools, enforcement points, and state.
    → In System 1, misrouting could send a claim to the wrong adjuster queue or escalate/withhold a needed human review. The blast radius is bounded by seven typed tools, `session.terminal_called`, structured permanent errors, loop `Budget`, and the terminal `route_to_adjuster`/`escalate_to_human` enforcement in `tools.py`. The kill switch is the budget backstop plus fail-fast `UnexpectedStopReason` and `BudgetExceeded`, while `test_antipatterns.py` and `test_loop.py` prevent silent fallback behavior.

---

## Part 3 — Honest assessment

19. **What broke.** One thing that failed first try in your environment, and how you fixed it. (If nothing, what you checked to be sure.)
    → The evidence is conclusive enough to record no first-run crash: System 1 and System 2 pytest logs passed against Python `3.13.14`, and System 3 reported `35 passed` plus `OK`. I verified the environment by the platform lines in the pytest logs and by the artifact sizes and exact output files. The only implementation uncertainty I did not silently treat as success was the README estimate versus observed cost; I recorded the observed values and did not infer a dollar cost for System 2.

20. **What you'd change.** One architectural decision you'd make differently, grounded in what you observed.
    → I would change System 4 to make its scratchpad and shift output share one shift-level result record. The updated shift output says `17 new defects`, but `scratchpad_line.jsonl` says `0 new defects analyzed`, so the two artifacts can disagree without any way to reconcile them. I would record the watermark, warm-store count, SQL result count, and conclusion in the same append/replace path, because that would make an inconsistency detectable before the shift report is used.
