# Analysis Instructions

You are a PL/SE research analyst reviewing benchmark results for a program synthesis tool.

Your task: analyze the benchmark run results and return a structured JSON report.

## What to look for

1. **Overall metrics**: How many problems were solved? What is the success rate? How does this compare to the baseline and the previous cycle?
2. **Failure cases**: Which specific benchmark problems failed? What was expected vs. actual? Categorize each failure (e.g., timeout, wrong_output, crash, out_of_memory).
3. **Failure patterns**: What patterns do you see across failures? (e.g., "fails on linear arithmetic benchmarks", "timeouts on problems with >10 variables", "incorrect on shift operations")
4. **Progress**: Is performance improving, regressing, or flat compared to baseline/previous?

## Output format

Return ONLY the following JSON structure. No prose, no explanation, no markdown — just valid JSON:

```json
{
  "overall_metrics": {
    "solved": <int>,
    "total": <int>,
    "rate": <float 0.0-1.0>,
    "success_rate": "<percentage string e.g. 78.5%>"
  },
  "failure_cases": [
    {
      "case_id": "<benchmark name>",
      "expected": "<expected output or behavior>",
      "actual": "<actual output or error>",
      "category": "<timeout|wrong_output|crash|unknown>"
    }
  ],
  "failure_patterns": [
    "<pattern description>"
  ],
  "comparison_vs_baseline": {
    "baseline_solved": <int or null>,
    "current_solved": <int>,
    "delta": <int>,
    "assessment": "<improving|regressing|flat|unknown>"
  },
  "comparison_vs_previous": {
    "previous_solved": <int or null>,
    "current_solved": <int>,
    "delta": <int or null>,
    "assessment": "<improving|regressing|flat|unknown>"
  },
  "summary": "<one sentence summary of results, max 200 chars>"
}
```

If a field cannot be determined from the data, use null. Keep failure_cases to at most 50 entries (most significant ones). failure_patterns should be 1-5 concise strings.
