---
name: bottlelab
description: "Nightly PL/SE research automation. Use when running nightly research sessions on PL/SE tools. Manages the run→analyze→decide→plan→implement loop with knowledge base, lesson extraction, checkpoint/resume, and morning reports."
read_when:
  - Running a nightly research session on a PL/SE tool
  - Starting, resuming, or checking on a research session
  - Generating a morning report from last night's session
  - Searching for related PL/SE papers (Semantic Scholar)
  - Recording a manual research cycle result
---

# BottleLab — Nightly PL/SE Research Automation

BottleLab automates the nightly research loop for PL/SE tools:
**RUN → ANALYZE → DECIDE → PLAN → IMPLEMENT → RECORD → repeat**

Each session runs from ~21:00 to ~08:00, completing as many cycles as time allows, then generates a Morning Report sent via Telegram.

## Project Setup

Your research project needs:
```
<project>/
├── program.md              # Research spec (objectives, hypotheses, constraints)
├── benchmarks/
│   ├── run.sh              # Benchmark runner (must be executable)
│   └── collect_results.sh  # (optional) Converts results to JSON
└── lib/ (or tool/, src/)   # Source code that the agent will modify
```

## Commands

### `bottlelab-run` — Main orchestrator
```bash
bottlelab-run --project /path/to/project [--max-hours 10] [--max-cycles 8] [--session 2026-03-17] [--dry-run]
```
Runs the full nightly loop. `--dry-run` simulates without calling benchmarks or LLM.

### `bottlelab-init` — Initialize a session
```bash
bottlelab-init --project /path/to/project --session 2026-03-17
```
Creates session directory, loads recent lessons, checks for checkpoint (resume support).
Output: JSON with session context and `resume_from` if resuming.

### `bottlelab-record` — Record a cycle result
```bash
bottlelab-record \
  --project /path/to/project \
  --session 2026-03-17 \
  --cycle 3 \
  --run-result '{"solved": 1180, "total": 1282}' \
  --analysis '{"summary": "...", "failure_cases": [], "failure_patterns": [], "overall_metrics": {}}' \
  --decision '{"decision": "deepen", "reasoning": "..."}' \
  --changes '{"description": "...", "files_modified": []}'
```
Validates inputs, writes Markdown files, extracts lesson to `lessons/lessons.jsonl`, updates checkpoint, git commits.

JSON args accept a raw JSON string or `@filepath`.

### `bottlelab-status` — Check session status
```bash
bottlelab-status --project /path/to/project [--json] [--lessons]
```
Shows current session, cycle count, last decision, elapsed time, metrics.

### `bottlelab-report` — Generate Morning Report
```bash
bottlelab-report --project /path/to/project --session 2026-03-17
```
Renders `morning_report.md` from all cycle data. Prints to stdout (for Telegram delivery).

### `bottlelab-search` — Search PL/SE papers
```bash
bottlelab-search --query "stochastic program synthesis bitvector" --max 5 [--venue PLDI,POPL] [--save notes.md]
```
Queries Semantic Scholar API. Returns JSON with titles, authors, year, citations, abstract, URL.

## OpenClaw Cron Setup

Register a nightly session (21:00 KST = 12:00 UTC):
```bash
openclaw cron add \
  --name "bottlelab-gsmir" \
  --schedule "0 12 * * *" \
  --session isolated \
  --message "Run: bottlelab-run --project /root/gsmir --max-hours 10 --max-cycles 8" \
  --announce \
  --channel telegram
```

## Knowledge Base Layout

```
<project>/
├── sessions/
│   ├── current -> 2026-03-17/   (symlink)
│   └── 2026-03-17/
│       ├── context.json
│       ├── checkpoint.json       (resume support)
│       ├── status.md
│       ├── morning_report.md
│       └── cycle_01/
│           ├── analysis.json
│           ├── analysis.md
│           ├── decision.json
│           ├── decision.md
│           ├── changes.md
│           ├── changes_design.md
│           ├── research_notes.md (if literature search ran)
│           └── artifacts/
│               ├── run.log
│               ├── implement.log
│               └── *.txt         (raw LLM prompts/outputs)
└── lessons/
    └── lessons.jsonl             (Evolution Store — session-to-session learning)
```

## Requirements

- Python 3.12+
- `jinja2` — for templates: `pip install jinja2`
- `requests` — for paper search: `pip install requests`
- `claude` CLI (authenticated) — for ANALYZE/DECIDE/PLAN/IMPLEMENT steps

## Install

```bash
# Add bin/ to PATH
export PATH="$PATH:/root/BottleLab/bin"

# Install Python deps
pip install jinja2 requests
```
