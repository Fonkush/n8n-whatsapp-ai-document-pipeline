# WhatsApp AI Document Intake & Status Pipeline (n8n)

![Project Cover](assets/upwork-cover.jpg)

End-to-end workflow automation built in **n8n** that handles client onboarding via WhatsApp, manages conversation states in Google Sheets, parses incoming PDF documents asynchronously with **LlamaParse API v2**, extracts structured fields using **Groq LLM**, and triggers automated payment/status notifications.

## Architecture Overview

![Workflow Architecture](assets/workflow-architecture.png)

## Tech Stack
- **Orchestration:** n8n (Self-hosted via Docker Compose)
- **Messaging:** Twilio WhatsApp API (Webhook + Outbound notifications)
- **Document Parsing:** LlamaCloud Parse API v2 (`multipart/form-data` + async polling)
- **LLM Extraction:** Groq Chat Model + LangChain Basic LLM Chain
- **State & Database:** Google Sheets API (`Usuarios` state machine + `Casos` tracking + Trigger)

## Key Engineering Highlights
- **Payload Normalization:** JavaScript code node sanitizes incoming Twilio webhooks (`whatsapp:` prefix stripping, fallback handling for names and media URLs).
- **Stateful Routing:** Uses Google Sheets as a lightweight state machine (`ESPERANDO_DOCUMENTO`, `PROCESANDO_DOCUMENTO`, `PAGO_EN_ESPERA`, `VISA_HABILITADA`) routed via `If` and `Switch` nodes.
- **LlamaParse API v2 Async Polling:** Uploads binary PDFs with required v2 `configuration` metadata, waits, polls job status until completion, and retrieves expanded Markdown (`?expand=markdown`).
- **Resilient JSON Parsing:** Strips Markdown code fences from LLM outputs before parsing numeric values into structured sheet columns.
- **Reactive Notifications:** Secondary `Google Sheets Trigger` watches status updates in `Estado_de_pago` to notify users automatically on WhatsApp.

## Sample Output (Google Sheets)

![Google Sheets Output](assets/sheets-output.png)

## Quick Start

1. **Start n8n locally with Docker:**
   ```bash
   docker compose up -d
   ```
2. **Import the workflow:**
   Open n8n at `http://localhost:5678`, go to **Workflows → Import from File**, and select `workflows/WhatsApp AI Document Intake & Status Pipeline.json`.
3. **Configure credentials:**
   Connect your own credentials in n8n for **Twilio**, **Google Sheets**, **LlamaCloud (Header Auth / Bearer token)**, and **Groq API**, and replace the placeholder Spreadsheet ID with your own sheet containing the `Usuarios` and `Casos` tabs.
4. **Activate:**
   Expose your webhook endpoint (e.g., via `ngrok` or reverse proxy), configure it in Twilio Sandbox/WhatsApp, and activate the workflow.