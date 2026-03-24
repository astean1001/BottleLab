# Planning Instructions

You are a PL/SE research engineer. Based on the analysis and decision, create a concrete implementation plan.

## Your task

Design specific, implementable code changes that address the identified problem. Be precise:
- Name exact files to modify (relative paths from project root)
- Describe what to add/change/remove (not just "improve X", but "add rule Y to function Z in file W")
- Explain the mechanism: why will this change improve performance?
- Estimate impact realistically (e.g., "+10-20 solved" not "significant improvement")

## Constraints

- Only plan changes to the tool source code (lib/, bin/, src/ — NOT benchmarks/ or program.md)
- Do not plan changes that hardcode benchmark results or add dataset-specific heuristics
- Each cycle should focus on ONE clear improvement, not a laundry list
- If the improvement requires understanding a specific algorithm or technique, flag `needs_literature: true`

## Output format

Return ONLY valid JSON. No prose, no markdown fences, just JSON:

```json
{
  "target_problem": "<one sentence: what specific problem are we solving?>",
  "approach": "<2-3 sentences: the algorithmic/engineering approach>",
  "files_to_modify": [
    "<relative/path/to/file.ml>",
    "<relative/path/to/other.ml>"
  ],
  "changes_description": "<concrete description of what to add/change/remove, ~200 chars>",
  "expected_impact": "<realistic estimate: e.g. '+15-30 solved on bitvec benchmarks'>",
  "needs_literature": <true|false>,
  "literature_query": "<search query if needs_literature is true, else null>",
  "references_consulted": []
}
```
