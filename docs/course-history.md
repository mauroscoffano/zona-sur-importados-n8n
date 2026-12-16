# Historia del proyecto · entregas del curso

**Autor:** Mauro Scoffano · Coderhouse · AI Automation Avanzado

El sistema final está descrito en el [README principal](../README.md) y en el [documento del proyecto](DMSA_final_project_es.pdf). Esta página conserva las entregas intermedias del curso *AI Automation Avanzado* (Coderhouse), que muestran cómo creció el mismo proyecto módulo a módulo.

| Etapa | Qué se sumó |
|---|---|
| Módulos 1–3 | Agente de preguntas frecuentes, Manager con dos Workers, memoria en Airtable |
| Módulo 4 | Canal Gmail, HubSpot sin duplicados, borradores con aprobación humana, anti auto-reply |
| Módulo 5 | RAG sobre el Manual de Políticas (LlamaCloud) con citas y «No sé» |
| Módulo 6 | Canal de voz: Telegram → Whisper → agentes → ElevenLabs |
| Módulos 7–9 | Supervisor AI-as-a-Judge, banco de pruebas A/B, observabilidad con traceId y análisis de costo |
| Módulo 10 | Caso de negocio y modelo de precios |
| Final | Entrada asincrónica, idempotencia, consolidación después del Juez, ramas de error |

---


Sistema de atención para una tienda de perfumes importados que vende por Instagram y WhatsApp. El proyecto crece módulo a módulo sobre el mismo Manager (patrón Manager–Worker).

---

## Checkpoint 4 · Integraciones seguras, contención de bucles y HITL

**Archivo:** [`checkpoint4_mauro_scoffano.json`](../workflows/course/checkpoint4_mauro_scoffano.json), exportado desde n8n (*Download*). Se importa con **Workflow → Import from File**.

Un solo workflow con **dos canales de entrada** que reutilizan los mismos Workers (Producto y Envíos/Pagos):

| Canal | Recorrido |
|---|---|
| **Chat web** (M1→M3) | Chat Trigger → memoria en Airtable (Session_ID) → Manager → Workers → resumen automático al superar 5 mensajes → **Slack** |
| **Casilla de soporte Gmail** (nuevo M4) | Gmail Trigger → **① IF anti auto-reply** → **④ Set de limpieza** + validación de email → Manager → Workers → **② Look up en HubSpot** → Update / Create → **③ Gmail Create Draft (HITL)** → **Slack** |

### 1 · Conectividad segura y mínimo privilegio (40 %)

| Integración | Autenticación | Qué hace el workflow (y nada más) |
|---|---|---|
| **Gmail** | OAuth2 | Lee solo los no leídos entregados a `maurodanielscoffano+soporte@gmail.com` (filtro `deliveredto:`) y **crea borradores**. Nunca envía. |
| **Slack** | OAuth2 | Publica un aviso con payload mínimo en **#operaciones**. La app está instalada en un solo workspace e invitada solo a ese canal. |
| **HubSpot** | Service Key | Busca, crea y actualiza **contactos**. La clave tiene **3 permisos**: `crm.objects.contacts.read`, `crm.objects.contacts.write`, `crm.schemas.contacts.read`. |

**Por qué HubSpot usa Service Key y no OAuth2:** HubSpot ya no permite crear apps OAuth públicas desde la web en cuentas nuevas: exige un proyecto por línea de comandos (`hs project create`). Además, la credencial OAuth2 de n8n pide siempre la misma lista de **14 permisos** (incluye negocios, empresas, tickets, formularios y listas). La Service Key, el método que la documentación de n8n recomienda hoy, limita el acceso a los 3 permisos que el workflow usa: es mínimo privilegio real.

**Por qué el alias `+soporte`:** la cuenta de Gmail es personal. Sin el filtro, el agente procesaría cualquier mail no leído (bancos, compras, amigos), con respuestas indebidas y contactos basura en el CRM. Gmail entrega `usuario+soporte@gmail.com` en la misma casilla, y el trigger solo toma esos mensajes.

**Payload mínimo hacia Slack:** canal, cliente, consulta (150 caracteres), especialista, resultado en el CRM, estado y respuesta resumida (300 caracteres). No viaja el cuerpo completo del mail ni datos de pago.

| Credenciales conectadas | Permisos de la Service Key |
|---|---|
| ![Credenciales](../evidence/course/m4/07_credenciales_n8n.png) | ![Permisos](../evidence/course/m4/08_hubspot_service_key_permisos.png) |

### 2 · Contención de bucles y mitigación de errores (35 %)

| Control | Nodo | Qué evita |
|---|---|---|
| **① IF anti auto-reply**, inmediatamente después del trigger | `① IF - ¿Es auto-reply?` | Bucle infinito con respuestas automáticas. Corta si el asunto contiene *Auto-reply, Automatic reply, Out of office, Undeliverable, Respuesta automática, Fuera de la oficina*, o si el remitente es *no-reply@, noreply@, mailer-daemon*. |
| **④ Set de limpieza + validación** | `④ Set - Limpiar y validar payload` → `IF - ¿Email válido?` | **Error 400.** Deja solo from_email, from_name, subject, body_text (máx. 2.000 caracteres), thread_id y message_id, y valida el email con regex antes de llamar a cualquier API. |
| **② Look up antes del Create** | `② HubSpot - Buscar contacto` → `IF - ¿Contacto existe en CRM?` | **Error 409** (duplicados). Si existe, actualiza el estado del lead sin pisar su etapa; si no existe, lo crea como lead. |

**Pruebas de regresión (ejecuciones reales):**

| # | Entrada | Resultado esperado | Evidencia |
|---|---|---|---|
| 1 | Mail nuevo de `zonasurimport2@gmail.com`, asunto *Consulta perfume* | Look up vacío → **Create contacto nuevo** → borrador → Slack | ![P1](../evidence/course/m4/01_prueba1_contacto_nuevo.png) |
| 2 | Segundo mail del **mismo remitente**, asunto *Otra consulta* | Look up encuentra el contacto → **Update** (no duplica) | ![P2](../evidence/course/m4/02_prueba2_contacto_existente.png) |
| 3 | Asunto *Respuesta automática: fuera de la oficina* | **Stop - Auto-reply ignorado**: sin IA, sin CRM, sin borrador, sin Slack | ![P3](../evidence/course/m4/03_prueba3_auto_reply_cortado.png) |

Después de las pruebas 1 y 2, HubSpot tiene **un solo** contacto para ese remitente:

![HubSpot](../evidence/course/m4/05_hubspot_un_solo_contacto.png)

### 3 · Gobernanza Human-in-the-loop (25 %)

La IA **nunca envía** un mail. `③ Gmail - Create Draft (HITL)` deja la respuesta como **borrador dentro del hilo original**, y Slack avisa *"📝 Borrador listo para aprobar"*. Una persona lo revisa, lo corrige si hace falta y recién ahí lo envía.

| Borrador en el hilo original | Aviso en #operaciones |
|---|---|
| ![Borrador](../evidence/course/m4/04_borrador_gmail_hitl.png) | ![Slack](../evidence/course/m4/06_slack_operaciones.png) |

### Cómo probarlo

1. Importar el JSON y elegir las credenciales: Airtable, Gemini, Gmail OAuth2, Slack OAuth2 y HubSpot Service Key.
2. En los 4 nodos *Execute Workflow*, elegir los Workers Producto y Envíos de la lista.
3. Mandar un mail a la casilla `+soporte` y ejecutar con **Gmail Trigger - Casilla de Soporte**.

> El JSON no contiene claves: las credenciales se referencian por ID y se cargan en cada instancia de n8n.
