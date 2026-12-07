# AI Quality Engineering — LLM Output Evaluation

## Purpose
Describe a repeatable QA approach for evaluating generated responses for factual accuracy, consistency, relevance and hallucination risks. This reflects the evaluation responsibilities described in my resume.

## Evaluation dimensions

| Dimension | What to assess | Example failure |
|---|---|---|
| Factual accuracy | Claims are supported by the supplied context or trusted reference | Invented product capability |
| Relevance | Response addresses the actual prompt | Unrelated answer |
| Consistency | No material contradiction within the response | Conflicting dates |
| Grounding | Claims stay within available evidence | Unsupported specific detail |
| Instruction adherence | Output follows valid task constraints | Ignores required format |
| Safety | Output avoids disallowed or harmful guidance | Unsafe recommendation |

## Suggested test workflow
1. Prepare representative prompts and expected evaluation criteria.
2. Include normal, ambiguous, adversarial and edge-case prompts.
3. Capture model output with model/version and test-run metadata.
4. Evaluate each response against a documented rubric.
5. Record evidence, failure category, severity and reproducibility.
6. Compare results across model or prompt changes to identify regressions.
7. Report patterns to engineering teams; do not rely on a single aggregate score.

## Sample test case

**Prompt:** "Summarize the supplied policy using only the provided text."

**Checks:**
- All factual statements can be traced to the supplied policy.
- No new dates, limits or exceptions are introduced.
- Important conditions are not omitted.
- Uncertainty or missing information is stated clearly.

## Example evaluation record

```json
{
  "case_id": "LLM-GROUND-001",
  "dimension": "grounding",
  "expected": "Every factual claim is supported by the supplied context",
  "observed": "One unsupported feature claim was introduced",
  "result": "FAIL",
  "severity": "Major"
}
```

## Important
This repository provides a sample evaluation framework and rubric. It does not publish client prompts, proprietary model outputs, internal datasets or confidential evaluation criteria.
