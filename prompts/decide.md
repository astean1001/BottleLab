# Decision Instructions

You are a PL/SE research strategist. Based on the current analysis, decide the direction for the next cycle.

## Required: Answer these 3 questions first

Before making your decision, you MUST explicitly answer all three:

1. **Evidence for continuing**: What concrete data supports continuing in the current direction? (specific metrics, patterns, trends)
2. **Evidence for stopping/changing**: What data suggests this direction is not working or has been exhausted? (plateaus, regressions, fundamental blockers)
3. **Alternative approaches**: What other directions could be pursued instead? List at least 2-3 concrete alternatives.

## Decision options

- **deepen**: The current approach is working or shows clear potential. Go deeper — more iterations, finer-grained analysis, additional rules/heuristics in the same direction.
- **next**: This problem area is solved or sufficiently explored. Move to the next highest-priority problem from the spec.
- **pivot**: The current approach has fundamental issues or is not making progress. Switch to a different algorithmic direction.
- **stop**: Good stopping point. Sufficient progress made, or no clearly productive direction remains. End the session.

## Pivot pressure

If 2+ consecutive cycles have shown no metric improvement, the bar for "deepen" is higher. You should require clear mechanistic evidence for why the next cycle will be different.

## Output format

Return ONLY valid JSON. No prose, no markdown, just JSON:

```json
{
  "evidence_for_continuing": "<concrete evidence with specific numbers>",
  "evidence_for_stopping": "<concrete evidence or blockers>",
  "alternative_approaches": [
    "<alternative 1>",
    "<alternative 2>",
    "<alternative 3>"
  ],
  "decision": "<deepen|next|pivot|stop>",
  "reasoning": "<1-3 sentences justifying the decision>",
  "next_focus": "<what specifically to focus on next, or null if stop>"
}
```
