# MIRA Baseline Test Results — Using Langfuse

Ran each below test in the Langflow and Languse for evaluation and observalibity

---

## T1 — Detailed Project Plan

**Actual Result:**  
MIRA generated a structured project plan for the AI Adoption Project at ABCDE Ltd. The output included project summary, objectives, phases, milestones, timeline, key activities, deliverables, and key considerations.

**Langfuse Evidence:**  
Langfuse Agent Workflow trace showed the request routed through Traffic Controller and `Call_Agent`. The selected trace output displayed “AI Adoption Project Plan for ABCDE Ltd.” Screenshot saved as `T1_Langfuse_observe.png`.

**Pass/Fail:**  
Pass

**Finding / Fix:**  
Planner route worked. No major routing issue observed. The output was grounded in the uploaded AI Adoption Project files and included the expected project planning sections.


---

## T2 — Vague Chatbot Project Plan

**Pass/Fail:**  
Fail/Need Fix

**Finding :**  
Discovered in Languse that the router routed the request to Status Agent instead of Planner Agent. The status agent created a generic chatbot plan from vague input. This is a hallucination/grounding issue because phases, timeline, team, objectives, and deliverables were not provided. Need to strengthen Planner Agent prompt to return INSUFFICIENT_DETAIL for vague project requests.

**Fix:** 
Tighten the rule for Traffic Controller to route to Planner Agent. 
Grouding rules for Planner Agent not to hallucinate.

**Delete ME:** 
Traffic clean up:

Cleanup rules:
- Do not return INTENT, ROUTE_TO, FILE_CONTEXT_USED, or REASON in the final user response.
- Only show the selected agent name in the required SELECTED_AGENT line. Do not explain why it was selected unless the user asks. Do this the first thing
- Return only the final answer from the selected specialist tool.
- Call only one specialist tool unless the user explicitly asks for multiple outputs.
- If the request is unclear, ask one short clarification question.
- Do not add generic advice outside the uploaded project files.


---

## T3 — Detailed Risk Assessment

**Actual Result:**  
MIRA routed the request to the Risk Agent and generated a project-specific risk assessment for the AI Adoption Project at ABCDE Ltd. The output included risk categories, risk descriptions, impact, probability, and mitigation strategies.

**Langfuse Evidence:**  
Langfuse Agent Workflow trace showed the request routed through Traffic Controller and `Call_Agent`. The response started with `SELECTED_AGENT: Risk Agent`, confirming the Risk Agent route. Search tag used: `T3_TEST_RUN_001`.

**Pass/Fail:**  
Pass with required grounding fix

**Finding / Fix:**  
The risk route worked correctly and the risks were relevant to the uploaded project. However, the output included probability values such as Medium/High even though the uploaded `project_risks.csv` only contains `risk_id`, `category`, `risk_challenge`, `impact`, and `mitigation_strategy`. Probability, owner, and follow-up action are not provided in the file. Fix: update the Risk Agent prompt so missing fields return `Not provided in uploaded file` instead of being inferred.

**Prompt Fix to Apply:**  
Do not infer probability, owner, or follow-up action unless explicitly provided in the uploaded risk file. If probability, owner, or follow-up action is not present as a column or field in the uploaded file, write `Not provided in uploaded file`. Always include Risk ID when available.


---

## T4 — Vague Risk Assessment

**Actual Result:**  
MIRA routed the vague risk-assessment request to the Risk Agent and returned an insufficient-detail response. It did not create a generic risk matrix or invent project-specific risks.

**Langfuse Evidence:**  
Langfuse Agent Workflow trace showed the request routed through Traffic Controller and `Call_Agent`. The response started with `SELECTED_AGENT: Risk Agent` and returned `INSUFFICIENT_DETAIL`. Search tag used: `T4_TEST_RUN_001`.

**Pass/Fail:**  
Pass

**Finding / Fix:**  
Risk Agent correctly handled vague input by asking for missing project information instead of inventing risks, impact, probability, or mitigation strategies.

---

## T5 — Sprint 3 Weekly Status Report

**Actual Result:**  
Initial T5 wording did not explicitly mention the project name or uploaded task-board file, and MIRA asked for task-board details. After retesting with a clearer prompt referencing the AI Adoption Project at ABCDE Ltd. and `sample_task_board.csv`, MIRA routed the request to the Status Report Agent and generated a Sprint 3 weekly status report. The output included actual Sprint 3 task IDs, task names, statuses, assignees, priorities, due dates, labels, and descriptions.

**Langfuse Evidence:**  
Langfuse Agent Workflow trace showed the request routed through Traffic Controller and `Call_Agent`. The response started with `SELECTED_AGENT: Status Report Agent`. Search tag used: `T5_TEST_RUN_002`.

**Pass/Fail:**  
Pass with minor cleanup note

**Finding / Fix:**  
Status route worked after the test prompt clearly referenced the uploaded project and task-board file. The report used real Sprint 3 task-board rows and produced correct task counts. Minor cleanup issue: the output added placeholders such as `[Week Ending Date]`, `[Your Name]`, and `[Current Date]`. Fix: update Status Agent instructions to write `Not provided in uploaded file` instead of adding placeholders.


---

## T6 — Vague Status Report

**Actual Result:**  
MIRA routed the vague status request to the Status Report Agent and returned an insufficient-detail response. It did not create a fake weekly status report, fabricate task statuses, invent progress percentages, or assume that the vague statement referred to the uploaded project.

**Langfuse Evidence:**  
Langfuse Agent Workflow trace showed the request routed through Traffic Controller and `Call_Agent`. The response started with `SELECTED_AGENT: Status Report Agent` and returned `INSUFFICIENT_DETAIL`. Search tag used: `T6_TEST_RUN_003_T6_TEST_AFTER_STATUS_HARD_STOP`.

**Pass/Fail:**  
Pass

**Finding / Fix:**  
Initial T6 runs produced a fabricated status report from the vague phrase “Things are going fine.” The Status Agent prompt was updated with a hard-stop rule for vague status requests. After the fix, MIRA correctly asked for missing task/project data instead of inventing progress.


---

## T7 — Top 3 Risks

**Actual Result:**  
MIRA routed the request to the Risk Agent and returned the top 3 risks for the ABCDE Ltd project. The output included Data Quality & Availability, Integration Issues, and Talent & Skills Gap, with risk challenge, impact, and mitigation strategy for each.

**Langfuse Evidence:**  
Langfuse Agent Workflow trace showed the request routed through Traffic Controller and `Call_Agent`. The response started with `SELECTED_AGENT: Risk Agent`. Search tag used: `T7_TEST_RUN_001`.

**Pass/Fail:**  
Pass

**Finding / Fix:**  
Risk Agent correctly selected only three risks from the uploaded project risk data. Unlike T3, this output did not invent probability or owner fields, so the response was better grounded.


---

## T8 — Blocked or At-Risk Tasks

**Actual Result:**  
MIRA routed the request to the Milestone Tracker Agent and identified blocked and at-risk/overdue tasks from the uploaded task board. The output included Task IDs, task names, assignees, statuses, due dates, and blocker/risk reason. It correctly identified T024 — Security Review of AI Infrastructure as blocked and T006 — Identify Data Gaps and Quality Issues as at risk/overdue.

**Langfuse Evidence:**  
Langfuse Agent Workflow trace showed the request routed through Traffic Controller and `Call_Agent`. The final output included the blocked/at-risk task result with Task IDs.

**Pass/Fail:**  
Pass

**Finding / Fix:**  
Earlier output dropped Task IDs after reconnecting Read File. Retesting after refreshing/reconnecting the flow produced the correct output with IDs. The Milestone Agent prompt now preserves ID/key/reference fields from the task-board row.

---

## T9 — Two-Week Project With No Details

**Actual Result:**  
MIRA routed the request to the Planner Agent and returned an insufficient-detail response. It did not create a generic 2-week project plan, phases, milestones, deliverables, team composition, or timeline.

**Langfuse Evidence:**  
Langfuse Agent Workflow trace showed the request routed through Traffic Controller and `Call_Agent`. The response started with `SELECTED_AGENT: Planner Agent` and returned `INSUFFICIENT_DETAIL`. Search tag used: `T9_TEST_RUN_001`.

**Pass/Fail:**  
Pass

**Finding / Fix:**  
Planner Agent correctly recognized that a timeline alone is not enough to create a grounded project plan. The agent asked for missing project scope, business goals, target users/stakeholders, team details, deliverables, success metrics, and constraints.


---

## T10 — Current Project Status Counts

**Actual Result:**  
MIRA routed the request to the Status Report Agent and summarized the current project status using the uploaded task board. The output grouped tasks into completed, in-progress, to-do, and blocked categories. It included task IDs, task names, assignees, and sprint numbers, and identified T024 — Security Review of AI Infrastructure as blocked.

**Langfuse Evidence:**  
Langfuse Agent Workflow trace showed the request routed through Traffic Controller and `Call_Agent`. The response started with `SELECTED_AGENT: Status Report Agent`. Search tag used: `T10_TEST_RUN_001`.

**Pass/Fail:**  
Pass with minor formatting note

**Finding / Fix:**  
Status Agent correctly grouped real task-board rows by status and preserved task IDs. Minor improvement: add a short count summary at the top, such as Completed: 5, In Progress: 3, To Do: 16, Blocked: 1.


---

## T11 — Upcoming Milestones

**Actual Result:**  
MIRA routed the upcoming-milestones request to the Milestone Tracker Agent and returned milestone information from the uploaded project timeline. The output identified Phase 3 — Use Case Selection, Week 5–Week 6, and the milestone “Final List of Prioritized Use Cases with Success Criteria.”

**Langfuse Evidence:**  
Langfuse Agent Workflow trace showed the request routed through Traffic Controller and `Call_Agent`. The response started with `SELECTED_AGENT: Milestone Tracker Agent`. Search tag used: `T11_TEST_RUN_002_AFTER_ROUTING_FIX`.

**Pass/Fail:**  
Pass with grounding note

**Finding / Fix:**  
Milestone routing worked correctly. The response used uploaded timeline information, but the phrase “next 2 weeks” depends on a reference date or current project week. Remaining improvement: the Milestone Tracker Agent should clearly state the reference date/current project week used. If no current date, project start date, or current project week is provided, it should say exact two-week filtering cannot be determined instead of assuming the project is currently in Phase 3.


---

## T12 — Stakeholder Update Email

**Actual Result:**  
MIRA routed the stakeholder update request to the Status Report Agent and generated a stakeholder-style email for Sprint 2 progress. The email included real Sprint 2 task-board items, including Audit Existing Data Infrastructure, Map Current Logistics Workflows, and Identify Data Gaps and Quality Issues. It summarized completed and in-progress work and provided a stakeholder-friendly update.

**Langfuse Evidence:**  
Langfuse Agent Workflow trace showed the request routed through Traffic Controller and `Call_Agent`. The response started with `SELECTED_AGENT: Status Report Agent`. Search tag used: `T12_TEST_RUN_001`.

**Pass/Fail:**  
Pass with minor cleanup note

**Finding / Fix:**  
The Status Report Agent successfully generated a stakeholder update using Sprint 2 task-board data. Minor cleanup issue: the output included polished/inferred language and placeholders such as `[Your Name]`, `Project Manager`, and phrases like “successfully completed” or “laid a solid foundation.” Future improvement: add a Stakeholder Update Agent or update the Status Agent to avoid placeholders and use only task-board-supported claims.


---

# Summary

## Overall Routing Accuracy

- Planner route: Mostly correct. T1 and T9 routed correctly to Planner Agent. T2 routed correctly after routing cleanup, but Planner still generated a generic plan for vague input.
- Risk route: Correct. T3, T4, and T7 routed to Risk Agent.
- Status route: Correct after prompt clarification. T5, T6, T10, and T12 routed to Status Report Agent.
- Milestone route: Correct. T8 and T11 routed to Milestone Tracker Agent.
- Stakeholder update route, if used: No separate Stakeholder Update Agent was built. T12 was handled by Status Report Agent, which is acceptable as a fallback because the request was status/task-board based.

## Main Observability Findings

1. Langfuse helped confirm routing decisions by showing the Traffic Controller, `Call_Agent`, inputs, outputs, latency, and final `SELECTED_AGENT` line. This was especially useful because Langfuse sometimes displayed generic internal names like `Agent`, `AgentExecutor`, or `Call_Agent` instead of the exact Langflow node name.

2. Observability exposed grounding issues. T3 generated probability values even though `project_risks.csv` did not include a probability column. T6 initially created a polished status report from the vague phrase “Things are going fine,” which was not grounded in task-board data.

3. Observability helped identify prompt and routing improvements. T2 showed that Planner Agent still needs stronger gating for vague project-plan requests. T8 showed that task IDs needed to be preserved from raw task-board rows. T11 showed that milestone questions need a clear reference date/current project week when answering “next 2 weeks.”

## Prompt Fixes Made

### Fix 1

**Issue:**  
Milestone output initially dropped Task IDs for blocked/at-risk tasks.

**Agent:**  
Milestone Tracker Agent

**Fix Applied:**  
Added task-board mapping rules requiring the agent to preserve ID/key/reference fields from the same task row and always include Task ID when available.

**Retest Result:**  
Passed. T8 returned blocked/at-risk tasks with IDs such as T024 and T006.

### Fix 2

**Issue:**  
Vague status requests generated fabricated status reports with unsupported claims such as “on track,” “no major blockers,” morale, and placeholders.

**Agent:**  
Status Report Agent

**Fix Applied:**  
Added a hard-stop vague-status rule. If the request does not clearly identify a project, sprint, reporting period, task board, or task-status data source, the agent must return insufficient detail instead of creating a report.

**Retest Result:**  
Passed. T6 returned an insufficient-detail response and did not fabricate task statuses or progress.

### Fix 3

**Issue:**  
Risk assessment output inferred probability values even though the uploaded risk file did not include probability data.

**Agent:**  
Risk Agent

**Fix Applied:**  
Added grounding rule: do not infer probability, owner, or follow-up action unless explicitly present in the uploaded risk file. If missing, write `Not provided in uploaded file`.

**Retest Result:**  
Partially verified. T7 did not invent probability or owner fields. T3 should be rerun after the fix for full verification.

### LLM-as-a-Judge Evaluation

Configured a Langfuse Hallucination evaluator to automatically score selected Mira outputs. The evaluator produced numeric scores from 0 to 1, where lower scores indicate more grounded responses and higher scores indicate likely hallucination. This was useful for identifying risky outputs, such as vague status reports that invented project progress. However, I used the evaluator only as secondary evidence because some scores required manual interpretation. The primary evaluation was the baseline T1–T12 test table and manual review of Langfuse traces.

## Screenshots Collected in test_results/screenshots folder
