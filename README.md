# MIRA: AI-Powered Project Intelligence Assistant

MIRA is a multi-agent project intelligence assistant built in Langflow for PMs/TPMs. It takes uploaded project files plus a chat request and routes the request to the correct specialist agent.

## Problem

Nexora PMs/TPMs need a faster way to create project plans, risk assessments, weekly status reports, and milestone alerts from raw project data.

## Architecture

```text
Project Files + Chat Input
        ↓
Main Prompt Template
        ↓
Traffic Controller / Orchestrator
        ↓
Calls one specialist tool:
  - Planner Agent
  - Risk Assessor Agent
  - Status Reporter Agent
  - Milestone Tracker Agent
        ↓
One Chat Output
```

## Orchestration Pattern

MIRA uses a **Router / Dispatcher** orchestration pattern.

The Traffic Controller acts as the Orchestrator Agent. It reads the uploaded project context and the user request, selects the correct specialist tool, calls only that tool, and returns the final answer.

## Agents

| Agent | Role |
|---|---|
| Traffic Controller / Orchestrator | Routes each request to the correct specialist agent tool |
| Planner Agent | Generates grounded project plans with phases, milestones, deliverables, and timeline |
| Risk Assessor Agent | Produces project-specific risk assessments with impact and mitigation |
| Status Reporter Agent | Generates weekly status reports from task-board data |
| Milestone Tracker Agent | Identifies blocked, overdue, and at-risk tasks, and upcoming milestones |

## Sample Data

The `sample-data/` folder contains the project files used to test MIRA:

- `project_description.txt`
- `project_timeline.csv`
- `project_risks.csv`
- `sample_task_board.csv`
- `eval_mira_inputs.txt`

Additional supporting files are also included for project context and testing.

## Langflow Flow

The exported Langflow workflow is included in:

```text
flows/MIRA_1_0_langflow.json
```

## Evaluation & Observability

MIRA is connected to Langfuse for tracing. Langfuse is used to inspect:

- Traffic Controller routing
- Specialist tool calls
- Inputs and outputs
- Latency
- Token/cost usage
- Grounding issues and hallucination risks

See:

```text
test-results/mira_baseline_test_results.md
test-results/observability_findings.md
```

## Current Status

- Langflow workflow: completed
- Planner, Risk, Status, and Milestone routes: implemented
- Langfuse tracing: connected
- Baseline evaluation T1–T12: completed and documented
- Observability findings: documented
- LLM-as-a-Judge hallucination evaluator: explored as optional secondary evaluation

## Future Improvements

- Add RAG / Knowledge Retrieval for larger project files
- Add Human-in-the-Loop approval before stakeholder sharing
- Add Stakeholder Update Agent
- Add LLM-as-a-Judge scoring in Langfuse
- Fine-tune agents using corrected high-quality outputs
- Expand LLM-as-a-Judge scoring in Langfuse

## Repository Contents

| Folder / File | Purpose |
|---|---|
| `flows/MIRA_1_0_langflow.json` | Exported Langflow workflow for the MIRA multi-agent assistant |
| `sample-data/` | Sample project files used to test MIRA, including project description, risks, timeline, task board, and baseline inputs |
| `prompts/agent_prompts.md` | Final prompts/instructions for the Traffic Controller and specialist agents |
| `docs/MIRA_Assignment_Q1_Q2_Q3_Q4_Draft.docx` | Main assignment writeup covering ideation, build, program charter, and reflection |
| `docs/architecture.md` | Architecture notes and diagram explanation |
| `docs/screenshots/` | Langflow canvas, architecture diagrams, and observability screenshots |
| `test-results/mira_baseline_test_results.md` | Baseline test results for T1–T12 |
| `test-results/observability_findings.md` | Langfuse trace findings, prompt fixes, and evaluation observations |
