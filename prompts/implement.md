# Implementation Instructions

You are implementing code changes for a PL/SE research tool. Follow this 4-phase approach strictly.

## Phase 1 — DESIGN
Before writing any code:
- Read the relevant source files to understand the current structure
- Write a brief architecture description to `sessions/current/cycle_XX/changes_design.md`
- Describe: which functions/modules you will add or modify, and how they interact with existing code
- This design step prevents wasted effort from jumping straight to implementation

## Phase 2 — IMPLEMENT
Write the code changes:
- Follow your design from Phase 1
- Only modify files in the tool source directory (lib/, bin/, src/)
- Do NOT modify `benchmarks/` directory or `program.md`
- Do NOT hardcode benchmark results or dataset-specific values
- Write clean, idiomatic code consistent with the existing style

## Phase 3 — TEST
Verify the changes work:
- Run the existing test suite (e.g., `dune test`, `pytest`, `make test`)
- If tests fail, diagnose the root cause and fix (maximum 3 repair attempts)
- Run a quick smoke test on a small input if possible (e.g., a few benchmark problems)
- Document test results briefly

## Phase 4 — REVIEW
Self-review before finishing:
- Re-read your changes end to end
- Check for: off-by-one errors, edge cases, unhandled exceptions
- Verify the changes actually address the target problem (not a superficial fix)
- If you find issues, fix them

## Commit
When all phases are complete, commit with:
```
git add -A && git commit -m "[bottlelab] cycle N: <target_problem>"
```

## Constraints (always apply)
- No hardcoding benchmark results
- No dataset-specific heuristics
- No modifications to benchmarks/ or program.md
- LLM may assist but search + inference rules must drive synthesis (not LLM alone)
