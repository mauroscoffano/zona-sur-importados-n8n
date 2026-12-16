# Setup

How to run the system on your own n8n instance. No keys are included anywhere in this repository: you create each credential in n8n and select it in the nodes that use it.

## 1 · n8n

Self-hosted with Docker (tested on a nightly build of n8n 1.x):

```bash
docker run -d --name n8n --restart unless-stopped \
  -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  -e GENERIC_TIMEZONE=America/Argentina/Buenos_Aires \
  n8nio/n8n
```

Environment variables for a public deployment (values go in a `.env` file outside the repository):

| Variable | Value | Why |
|---|---|---|
| `WEBHOOK_URL` | `https://your-domain/` | Public HTTPS address for the webhook |
| `N8N_ENCRYPTION_KEY` | a long random string | Encrypts stored credentials; keep it secret and backed up |
| `GENERIC_TIMEZONE` | `America/Argentina/Buenos_Aires` | Timestamps in logs and traces |
| `EXECUTIONS_DATA_PRUNE` | `true` | Deletes old executions automatically |
| `EXECUTIONS_DATA_MAX_AGE` | `2160` | Keeps 90 days (in hours) |

## 2 · Credentials

| Credential in n8n | Used by | Minimum access |
|---|---|---|
| Google Gemini (PaLM) API | Manager classifier, workers, judge | API key from Google AI Studio |
| Header Auth (`Authorization: Bearer <key>`) | Shipping & payments worker → LlamaCloud retrieval | LlamaCloud API key, one index |
| Google Sheets OAuth2 | Product worker (catalog), judge (Events), manager (Traces) | Read the catalog, append to the two log sheets |
| Airtable Personal Access Token | Manager (session memory) | `data.records:read`, `data.records:write` on one base |
| HubSpot Service Key | Manager (contact upsert) | `crm.objects.contacts.read`, `crm.objects.contacts.write`, `crm.schemas.contacts.read` |
| Gmail OAuth2 | Manager (reply draft) | Creates drafts only; never sends |
| Slack OAuth2 | Judge (Approve / Edit), manager (notices and alerts), error workflow | Posts in one channel |

## 3 · Data

**Catalog** (Google Sheet): one row per product with `Producto`, `Precio Proveedor`, `Precio Final`, `Stock` (`Disponible` / `Sin stock`).

**Policies manual**: indexed in LlamaCloud. The worker retrieves the top 3 chunks and must cite the section it used.

**Session memory** (Airtable table `Memoria de sesiones`):

| Field | Type |
|---|---|
| `Session_ID` | single line text (primary, upsert key) |
| `Nombre del usuario` | single line text |
| `Fecha de actualización` | date and time |
| `Resumen consolidado` | long text |
| `Estado del caso` | single select (`Abierto`, `Resuelto`, …) |
| `Datos clave` | long text (JSON: last `traceId`, category, verdict) |
| `Historial reciente` | long text |
| `Mensajes desde el último resumen`, `Total de mensajes` | number |

**Observability** (Google Sheet with two tabs):

- `Eventos`, one row per judge evaluation or human decision: `traceId, spanId, timestamp, fecha, workflow, nodeName, eventType, input, output, toolOutput, systemPromptSnapshot, model, confidenceScore, categoria_error, status, detalle_json`
- `Trazas`, one row per inquiry: `traceId, fecha, canal, sesion, categoria, worker, resultado, veredicto, exactitud, confidenceScore, intentos, reintento, revisado_por, duracion_s, traceId_ok, chars_consulta, chars_respuesta, prompt_versions, estado_log, log_json`

## 4 · Import order

1. Import `02_worker_product.json`, `03_worker_shipping_payments.json` and `04_supervisor_judge.json`. Select the credentials in each one and **publish** them.
2. Import `05_failure_alerts.json`, select the Slack credential and publish it.
3. Import `01_manager_final.json`. In the three *Execute Workflow* nodes pick the workers and the supervisor from the list; select the credentials, the catalog and log sheets, the Airtable base and the Slack channel.
4. In the manager's **Settings → Error workflow**, choose the failure-alerts workflow. Publish the manager.

## 5 · Test

```powershell
Invoke-RestMethod -Method Post -Uri "http://localhost:5678/webhook/zonasur-consulta" `
  -ContentType "application/json" `
  -Body '{"mensaje":"Hola, cuanto sale el Khamrah de Lattafa y tienen stock?","nombre":"Ana","email":"cliente@ejemplo.com","session_id":"demo-1","message_id":"msg-001","canal":"web"}'
```

Expected: `status: recibido` with a `traceId` in under a second; about 25 seconds later a Gmail draft, a HubSpot contact, an Airtable row, a Slack notice and a row in `Trazas`. Send the same body again: the run stops at *Stop - Duplicado ignorado*.

| Field | Required | Notes |
|---|---|---|
| `mensaje` | yes | The customer's message; missing → HTTP 400 |
| `message_id` | recommended | Idempotency key; without it one is derived from the session and the text |
| `session_id` | recommended | Memory key in Airtable |
| `nombre`, `email`, `canal` | optional | Without a valid email there is no CRM update or email draft |
