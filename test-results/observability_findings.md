# MIRA Observability Findings

## Tool

Langfuse

## Purpose

Langfuse was used to trace MIRA runs, inspect routing, verify specialist tool calls, and document latency, cost, quality, hallucination, and prompt-fix findings.

## What Was Observed

| Area | What Was Checked | Result |
|---|---|---|
| Traffic Controller | Did it route each request to the correct specialist? | Mostly yes. Planner, Risk, Status, and Milestone routes were observed through `SELECTED_AGENT` and `Call_Agent` traces. |
| Planner Agent | Did it create project plans only when grounded? | T1 and T9 worked. T2 still needs fix because it generated a generic plan for vague chatbot input. |
| Risk Agent | Did it avoid invented risk fields? | T4 and T7 worked. T3 inferred probability values that were not present in `project_risks.csv`. |
| Status Agent | Did it use real task-board rows? | T5, T10, and T12 used task-board data. T6 initially hallucinated status from vague input but passed after hard-stop prompt fix. |
| Milestone Agent | Did it preserve task IDs and handle milestones? | T8 passed after ID-preservation rule. T11 routed correctly but should state reference date/current week for “next 2 weeks.” |
| LLM-as-a-Judge | Did the Hallucination evaluator help identify unsupported outputs? | Useful as secondary evidence. Scores required manual interpretation. |

## Key Findings

| Finding | Evidence | Fix / Next Step |
|---|---|---|
| Planner generated generic plan for vague input | T2 produced a generic chatbot/project plan even though user gave only a vague idea | Add stronger pre-planning sufficiency gate or separate input sufficiency checker before Planner Agent |
| Risk Agent inferred probability values | T3 output included Medium/High probability even though `project_risks.csv` did not include probability column | Risk Agent prompt updated: missing probability/owner/follow-up must be `Not provided in uploaded file`; rerun T3 for full verification |
| Status Agent initially fabricated vague status report | Initial T6 output claimed project was on track/no blockers/high morale from “Things are going fine” | Added hard-stop vague-status rule; retest passed with insufficient-detail response |
| Milestone Agent initially dropped Task IDs | Earlier T8 output omitted task IDs for blocked/at-risk tasks | Added task-board ID/key/reference preservation rule; retest passed with T024 and T006 |
| T11 “next 2 weeks” needs reference-date logic | T11 returned Phase 3 Week 5–6 but did not clearly state reference date/current project week | Add rule: state the reference date/current week used or say exact two-week filtering cannot be determined |
| Langfuse uses generic internal names | Trace rows often showed `Agent`, `AgentExecutor`, or `Call_Agent` instead of exact node names | Added `SELECTED_AGENT` line to final output for easier route verification |
| Langfuse background noise made tracing difficult | HTTP events and internal spans made it hard to find specific runs | Added unique test tags such as `T6_TEST_RUN_003...` and used Agent Workflow view/search filters |

## LLM-as-a-Judge Evaluation

A Langfuse Hallucination evaluator was configured as an optional automated evaluation layer. It produced numeric hallucination scores from 0 to 1.

- Lower score = more grounded / lower hallucination risk
- Higher score = more likely hallucinated or unsupported

The evaluator was useful for flagging risky outputs, such as vague status responses that invented project progress. However, it was used only as secondary evidence because some scores required manual interpretation against the uploaded project files.

## Prompt Fixes Made

### Fix 1 — Milestone ID Preservation

**Issue:**  
Milestone output initially dropped Task IDs for blocked/at-risk tasks.

**Agent:**  
Milestone Tracker Agent

**Fix Applied:**  
Added task-board mapping rules requiring the agent to preserve ID/key/reference fields from the same task row and always include Task ID when available.

**Retest Result:**  
Passed. T8 returned blocked/at-risk tasks with IDs such as T024 and T006.

### Fix 2 — Vague Status Hard Stop

**Issue:**  
Vague status requests generated fabricated reports with unsupported claims such as “on track,” “no major blockers,” morale, and placeholders.

**Agent:**  
Status Report Agent

**Fix Applied:**  
Added a hard-stop vague-status rule. If the request does not clearly identify a project, sprint, reporting period, task board, or task-status data source, the agent must return insufficient detail instead of creating a report.

**Retest Result:**  
Passed. T6 returned an insufficient-detail response and did not fabricate task statuses or progress.

### Fix 3 — Risk Missing-Field Grounding

**Issue:**  
Risk assessment output inferred probability values even though the uploaded risk file did not include probability data.

**Agent:**  
Risk Agent

**Fix Applied:**  
Added grounding rule: do not infer probability, owner, or follow-up action unless explicitly present in the uploaded risk file. If missing, write `Not provided in uploaded file`.

**Retest Result:**  
Partially verified. T7 did not invent probability or owner fields. T3 should be rerun after the fix for full verification.

### Fix 4 — Selected Agent Output

**Issue:**  
Langfuse sometimes displayed generic internal node names, making it hard to see which specialist agent was chosen.

**Agent:**  
Traffic Controller / Orchestrator

**Fix Applied:**  
Updated final output format to always print `SELECTED_AGENT: [Agent Name]` at the top.

**Retest Result:**  
Improved trace and screenshot clarity for T3–T12.

## Screenshots to Include

- Clean Langflow canvas
- Langfuse trace list showing MIRA runs
- T1 Planner trace
- T3 Risk trace
- T5/T6 Status trace
- T8/T11 Milestone trace
- Langfuse Hallucination evaluator configuration/results
- Failed-before/fixed-after example for T6 or T8

## Remaining Improvements

1. Fix T2 completely by adding a stronger Planner sufficiency gate or separate Input Sufficiency Checker.
2. Rerun T3 after Risk Agent grounding fix to confirm probability fields are no longer inferred.
3. Add explicit count summary to T10 output.
4. Add reference-date/current-week rule for T11 “next 2 weeks.”
5. Consider adding a separate Stakeholder Update Agent for T12.
