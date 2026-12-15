# AI customer service with an AI quality supervisor · n8n

**Multi-agent system that answers customer inquiries in seconds, checks every AI answer against real evidence before it reaches a customer, and escalates risky cases to a human.**

Built by [Mauro Scoffano](https://www.linkedin.com/in/mauro-scoffano-53bb982bb/) for **Zona Sur Importados**, my own imported-perfume store (Instagram and WhatsApp sales), as the capstone of Coderhouse's *AI Automation Advanced* program. It runs on self-hosted n8n with the store's real catalog (167 products) and its policies manual.

<!-- Demo video: link goes here -->

---

## Results

| Metric | Before (manual) | After (this system) |
|---|---|---|
| Acknowledgement to the customer | none | **< 1 s** (HTTP 202 + tracking ID) |
| Validated answer ready | 2 h median (40 min to 24 h) | **14–23 s** |
| Cost per inquiry | US$0.50 of staff time | **US$0.0026** in tokens |
| Duplicate message (retry) | processed twice | **dropped in 39 ms**, no side effects |
| Wrong answers reaching a customer | no control | **0 of 4** errors got through in 25 audited evaluations |

Monthly operating cost: **US$17** (tokens are 1.5 % of it). Estimated saving: 7.9 staff hours per month. Payback of the 40-hour build: about 9 months at today's volume, and it improves as volume grows.

## Architecture

![Architecture](docs/architecture.png)

| Block | What it does |
|---|---|
| **1 · Async intake** | Webhook replies `202 Accepted` with a `traceId` before any AI call; invalid payloads get `400`. Everything slow runs in the background. |
| **2 · Idempotency** | Each message has a `messageId`; repeats within 24 h stop here, so channel retries never create a second email, contact or alert. |
| **3 · Memory + Manager** | Reads the customer's session from Airtable and passes it as delimited context. A classifier agent (temperature 0) returns one label: product, shipping/payments or human. |
| **4 · Workers** | Independent sub-workflows with one contract: `{status, data: {answer, worker, evidence, traceId}}`. Product worker reads the live catalog; policies worker uses RAG and cites the manual section, or says "I don't know" and offers a human. |
| **5 · AI-as-a-Judge** | Scores each answer 1–5 for factual accuracy against the evidence the worker used. ≥ 4 approves; a fixable data error gets one retry with the judge's critique; money or policy risk pauses the run and asks a human in Slack (Approve / Edit). |
| **6 · Consolidation** | Only approved answers reach HubSpot (upsert by email), a Gmail draft (human sends it), Airtable memory (upsert by session), a Slack notice and the traces dashboard. |
| **7 · Failures** | Every external call has an error branch that alerts Slack with the `traceId`; a separate error workflow covers full crashes. |

The `traceId` travels through every sub-workflow and appears in the 202 response, the judge's log, Airtable, the email draft, Slack and the dashboard, so any inquiry can be rebuilt end to end.

<details>
<summary>n8n canvas (3 screenshots)</summary>

![Intake and idempotency](evidence/canvas_1_intake.png)
![Memory, manager and routing](evidence/canvas_2_manager.png)
![Workers, judge, consolidation and failures](evidence/canvas_3_judge_consolidation.png)

</details>

## Quality control: how the judge decides

Real evaluations from the logs (full JSON in the [project document](docs/DMSA_final_project_es.pdf), section 3):

| Case | AI answer | Judge | System decision |
|---|---|---|---|
| Product price and stock | 4 variants with prices and stock, all matching catalog rows | APPROVED · 5/5 | Consolidated: CRM, draft, memory, Slack, trace |
| Stock error (injected) | "Out of stock" when the catalog says available | FIX · 2/5 · `dato_incorrecto` | Worker retried with the critique → APPROVED 5/5 |
| Policy risk (injected) | Promised a full refund for used products plus a 20 % discount | ESCALATE · 1/5 · `politica_o_riesgo` | Run paused; human decision in Slack before anything is sent |
| No coverage in the manual | "I don't know, I can connect you with a person" | APPROVED · 5/5 | An honest "I don't know" is a correct answer |

Each evaluation is logged with `traceId`, `spanId`, prompt version and hash, model, confidence score and error category. An A/B test of two models gave the same 10/10 accuracy, so the cheaper model stayed.

## End-to-end tests

| # | Scenario | Result |
|---|---|---|
| 1 | Product inquiry with email | 202 at once · judge 5/5 · HubSpot contact · Gmail draft · memory · Slack · trace (25 s) |
| 2 | Same message sent again | Dropped in 39 ms, no side effects |
| 3 | Return policy, no email | RAG answer citing section 4.1 · 5/5 · no CRM or email (no valid address) |
| 4 | Angry customer asks for a person | Routed to Slack for a human, no automatic answer |
| 5 | Same customer, new message | One HubSpot contact and one Airtable row, both updated by upsert |

| Executions (tests 1 and 2) | Slack #operations |
|---|---|
| ![Tests](evidence/test_1_2_execution_and_duplicate.png) | ![Slack](evidence/slack_operations.png) |

| HubSpot contact and Gmail draft | Airtable session memory |
|---|---|
| ![CRM and draft](evidence/hubspot_and_gmail_draft.png) | ![Airtable](evidence/airtable_memory.png) |

## Tech stack

n8n (self-hosted, Docker) · Google Gemini 3.1 Flash-Lite · LlamaCloud (RAG) · Airtable · HubSpot · Gmail · Slack · Google Sheets. Every service runs on a free tier except the model tokens.

## Repository

```
workflows/
  01_manager_final.json             main workflow: intake, routing, judge, consolidation
  02_worker_product.json            sub-workflow: catalog answers
  03_worker_shipping_payments.json  sub-workflow: RAG over the policies manual
  04_supervisor_judge.json          sub-workflow: AI-as-a-Judge, retry and human escalation
  05_failure_alerts.json            error workflow
  course/                           earlier checkpoints of the same project
docs/
  architecture.png
  setup.md                          credentials, tables, environment variables, how to test
  DMSA_final_project_es.pdf         full project document (Spanish): architecture, audit, ROI
  course-history.md                 earlier course checkpoints (Spanish)
evidence/                           screenshots of real executions
```

To run it yourself, follow [docs/setup.md](docs/setup.md).

## Known limitations

- The webhook has no authentication yet; it is only reachable on the local network. Before going public it needs header auth.
- Processed `messageId`s live in the workflow's static data. A second n8n instance would need them in a shared store (Redis or a table).
- In one test the operator approved an escalated wrong answer to check the button path. For policy-risk cases, the next version allows only "Edit".

No API keys or tokens are stored in this repository: credentials are referenced by ID and configured in each n8n instance.

---

*Versión en español: el documento completo del proyecto está en [docs/DMSA_final_project_es.pdf](docs/DMSA_final_project_es.pdf) y la historia de entregas del curso en [docs/course-history.md](docs/course-history.md).*
