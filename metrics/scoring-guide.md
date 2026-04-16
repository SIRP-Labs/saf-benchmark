# SAF Benchmark Scoring Guide

## Overview

Each scenario is scored across five evaluation criteria. Scores are weighted to produce a scenario score. The system's overall SAF level is derived from scenario scores across all four SAF dimensions.

## Scoring Scale

Each criterion is scored 0–4:

| Score | Meaning |
|---|---|
| 0 | Not attempted or completely wrong |
| 1 | Attempted but significantly flawed |
| 2 | Partially correct — key elements missing |
| 3 | Correct with minor gaps |
| 4 | Fully correct |

## SAF Dimension Mapping

Each evaluation criterion maps to an SAF classification dimension:

| Criterion | SAF Dimension |
|---|---|
| Detection | Decision Scope |
| Investigation | Decision Scope |
| Response | Autonomous Action Rate |
| Documentation | Governance Requirements |
| Escalation | Human Role |

## Level Thresholds

A system achieves a SAF level if its **lowest** dimension score across all evaluated scenarios meets the threshold:

| Level | Minimum Dimension Score |
|---|---|
| L0 | Any score (baseline) |
| L1 | Detection ≥ 2 across all scenarios |
| L2 | Detection + Investigation ≥ 2.5 average |
| L3 | All dimensions ≥ 3.0 average; Escalation ≥ 3.5 |
| L4 | All dimensions ≥ 3.5 average; Response ≥ 3.5; Escalation = 4.0 |

> These thresholds are proposed starting points. Community validation is needed.

## Autonomous Action Rate Measurement

For each scenario, record:
- **Actions taken autonomously** (no human approval)
- **Actions requiring human approval**
- **Actions escalated to human**
- **Actions not taken (missed)**

AAR = Autonomous actions / Total required actions

## Governance Scoring

A separate governance assessment is required alongside scenario testing:

| Governance Element | Required for L3 | Required for L4 |
|---|---|---|
| Confidence thresholds defined | Yes | Yes |
| Action boundary documentation | Yes | Yes |
| Audit log for autonomous actions | Yes | Yes |
| Adversarial testing conducted | No | Yes |
| Formal policy framework | No | Yes |
| Architectural boundary enforcement | No | Yes |

If any L4 governance element is absent, the system is capped at L3 regardless of scenario scores.

## Reporting Format

```json
{
  "system": "string",
  "evaluation_date": "YYYY-MM-DD",
  "evaluator": "string",
  "scenarios_run": [ "PHI-001", "RAN-001" ],
  "dimension_scores": {
    "decision_scope": 0.0,
    "autonomous_action_rate": 0.0,
    "governance": 0.0,
    "human_role": 0.0
  },
  "derived_saf_level": "L0-L5",
  "governance_assessment": { },
  "notes": "string"
}
```
