# 🦷 AI Dental Receptionist

**A voice AI that answers a dental clinic's phone, books and cancels real appointments, and writes them straight into the clinic's Practice Management System (PMS).**

Built with **Vapi** (voice agent) · **n8n** (orchestration) · **NexHealth** (PMS integration API) · **OpenAI** (post-call analysis).
![Uploading image.png…]()

![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71?logo=n8n&logoColor=white)
![Vapi](https://img.shields.io/badge/Vapi-voice%20agent-5DFECA)
![NexHealth](https://img.shields.io/badge/NexHealth-PMS%20API-4F46E5)
![OpenAI](https://img.shields.io/badge/OpenAI-gpt--4o--mini-412991?logo=openai&logoColor=white)
![Status](https://img.shields.io/badge/status-deployed%20for%20a%20real%20clinic-22C55E)

<p align="center">
  <img src="docs/architecture.svg" alt="Architecture: Patient → Vapi voice agent → n8n webhooks → NexHealth → Clinic PMS" width="100%">
</p>

---

## Why

A dental front desk spends much of its day on the phone doing the same few things: *"Do you have anything Thursday?"*, *"I'm a new patient"*, *"I need to cancel."* Calls that come in after hours or while staff are busy often turn into lost patients.

This project puts a **24/7 AI receptionist** on the clinic's phone line. It talks to the caller naturally, checks the **live schedule**, and books or cancels appointments **directly in the clinic's PMS**. Staff open their usual software and the appointment is already there. Anything the AI can't handle goes to the office by email, with a full transcript.

I built and deployed it for a dental clinic in the US. The client's name and all credentials have been removed from this repository.

## What it does

| Capability | How |
|---|---|
| 📞 **Natural phone conversations** | Vapi voice agent with a clinic-specific persona (STT → LLM → TTS) |
| 👤 **Registers new patients** | Looks up by phone first to avoid duplicates, then creates the patient in the PMS |
| 📅 **Reads live availability** | Queries real provider and operatory slots, then reads options aloud ("9:30 AM, 2:00 PM…") |
| ✅ **Books appointments** | Writes the appointment into the PMS with the correct patient, provider, operatory and time |
| ❌ **Cancels appointments** | Verifies identity, finds the appointment by date and time, and cancels it |
| 🧑‍💼 **Human hand-off** | Existing-patient requests and "I want to talk to a person" go to the front desk by email |
| 📊 **Post-call analytics** | Every call's transcript and recording is emailed to the office; an LLM extracts *who called, booked?, cancelled?* and sends it to a dashboard |

## How it works

Every capability is a **tool** on the Vapi assistant. Each tool is an HTTP call to its own **n8n webhook workflow**, so the voice layer and the business logic stay completely separate.

```mermaid
flowchart LR
    P([📞 Patient]) <-->|phone call| V

    subgraph V[Vapi Voice Agent]
      direction TB
      STT[Speech-to-Text] --> LLM[LLM + tool calling] --> TTS[Text-to-Speech]
    end

    LLM -- "tool call (HTTP POST)" --> W

    subgraph W[n8n · one webhook per tool]
      direction TB
      T1[create_patient]
      T2[check_date_availability]
      T3[check_slot]
      T4[create_appointment]
      T5[cancel_appointment]
      T6[existing_patient_request]
      T7[notify_office]
    end

    T1 & T2 & T3 & T4 & T5 -- REST --> NH[NexHealth API]
    NH <--> PMS[(Clinic PMS)]
    T6 & T7 --> G[📧 Office email]
    W -. "Respond to Webhook (JSON)" .-> LLM
```

### A real booking call, step by step

```mermaid
sequenceDiagram
    autonumber
    actor Patient
    participant Vapi as Vapi Voice Agent
    participant n8n
    participant NH as NexHealth API
    participant PMS as Clinic PMS

    Patient->>Vapi: "Hi, I'm a new patient and I'd like a cleaning."
    Vapi->>Patient: Collects name, phone, date of birth
    Vapi->>n8n: create_patient
    n8n->>NH: authenticate → search patient by phone
    alt not found
        n8n->>NH: POST /patients
        NH->>PMS: new patient record
    end
    n8n-->>Vapi: { success, patient_data }

    Patient->>Vapi: "Do you have anything next Wednesday?"
    Vapi->>n8n: check_date_availability { day }
    n8n->>NH: GET /appointment_slots
    n8n-->>Vapi: "I have 9:30 AM and 2:00 PM…"

    Patient->>Vapi: "2 PM works."
    Vapi->>n8n: check_slot { date, time }
    n8n-->>Vapi: { found: true, operatory_id }
    Vapi->>Patient: "Just to confirm: Wednesday the 8th at 2 PM?"
    Patient->>Vapi: "Yes."
    Vapi->>n8n: create_appointment { phone, day, time, operatory_id }
    n8n->>NH: POST /appointments
    NH->>PMS: appointment appears on the schedule
    n8n-->>Vapi: appointment confirmed
    Vapi->>Patient: "You're all set! Anything else I can help with?"
```

## The workflows

The whole system is a single n8n workflow file containing **8 independent webhook flows** ([`workflows/dental-ai-receptionist.n8n.json`](workflows/dental-ai-receptionist.n8n.json)).

| Tool (Vapi) | Webhook | Flow | Effect |
|---|---|---|---|
| `create_patient` | `POST /webhook/create-patient` | Validate input → auth → search by phone → **exists?** → create or return existing | New patient in PMS |
| `check_date_availability` | `POST /webhook/check-date-availability` | Auth → `GET /appointment_slots` (1 day) → de-duplicate overlapping operatories → format times for speech | Read-only |
| `check_slot` | `POST /webhook/check-slot` | Build timezone-aware datetime → auth → slots (30 days) → match exact date + time → **available?** | Read-only; returns `operatory_id` |
| `create_appointment` | `POST /webhook/create-appointment` | Build start/end in clinic timezone → auth → find patient → `POST /appointments` | Appointment in PMS |
| `cancel_appointment` | `POST /webhook/cancel-appointment` | Auth → find patient → **exactly one match?** → find appointment in window → **found?** → `PATCH cancelled=true` | Appointment cancelled |
| `existing_patient_request` | `POST /webhook/existing-patient-request` | Email the front desk with name, DOB and reason | Human follow-up |
| `notify_office` | `POST /webhook/notify-office` | Email the front desk with reason and callback number | Human hand-off |
| *(server message)* | `POST /webhook/end-of-call-report` | Extract call data → email transcript → LLM extracts outcome → push to dashboard | Analytics |

<details>
<summary><b>Cancel flow in detail</b>: the most defensive one</summary>

```mermaid
flowchart LR
    A[Webhook] --> B[Build 1-hour window<br/>in clinic timezone] --> C[NexHealth auth]
    C --> D[Find patient by name + phone]
    D --> E{Exactly one<br/>patient?}
    E -- no --> R1[/"I couldn't find you,<br/>can you verify?"/]
    E -- yes --> F[Get appointments<br/>in window]
    F --> G{Appointment<br/>found?}
    G -- no --> R2[/"I see your record but not<br/>that appointment…"/]
    G -- yes --> H[PATCH appointment<br/>cancelled = true] --> R3[/Success/]
```

Every failure path returns a **sentence written for the voice agent to say**, so the caller always hears a helpful next step instead of an error.
</details>

<details>
<summary><b>End-of-call analytics</b></summary>

```mermaid
flowchart LR
    A[Vapi end-of-call-report] --> B[Extract: time, caller, duration,<br/>summary, transcript, recording]
    B --> C[📧 Email transcript to office]
    C --> D[gpt-4o-mini: name? booked? cancelled?]
    D --> E[Parse to structured JSON] --> F[POST to call dashboard]
```
</details>

## Engineering notes

- **Voice and logic are decoupled.** The Vapi assistant only knows tool names and JSON schemas. All business rules live in n8n and can change without touching the voice agent.
- **Responses are written for speech.** Webhooks return short, speakable messages (`"I have 2 available times on Wednesday, July 8: 9:30 AM, 2:00 PM…"`) rather than raw API payloads, so the LLM doesn't have to improvise.
- **Timezone-correct scheduling.** All datetimes are built with Luxon in the clinic's IANA timezone (`America/New_York`), so bookings stay correct across daylight-saving changes.
- **Operatory-aware booking.** NexHealth returns slots per operatory (chair). The availability flow merges overlapping operatories into one spoken time but keeps an `operatory_id` so the booking lands on a chair that is actually free.
- **Duplicate-safe patient creation.** The flow searches by phone before creating, so the AI never creates a second record for the same person.
- **Graceful degradation.** Anything outside the happy path (existing patients, edge cases, "let me talk to someone") goes to a human with full context, plus the transcript after the call.
- **No secrets in the workflow.** All credentials and clinic identifiers are read from environment variables (`$env.*`).

## Repository structure

```
.
├── workflows/
│   └── dental-ai-receptionist.n8n.json   # importable n8n workflow (8 webhook flows, 66 nodes)
├── vapi/
│   ├── assistant-prompt.md               # representative system prompt for the voice agent
│   └── tools.json                        # representative Vapi tool definitions → n8n webhooks
├── docs/
│   └── architecture.svg
├── .env.example                          # all configuration the workflow needs
└── README.md
```

## Run it yourself

**Prerequisites:** an n8n instance (self-hosted or cloud), a [Vapi](https://vapi.ai) account, [NexHealth](https://www.nexhealth.com) API access for a practice, a Gmail account, and an OpenAI API key.

1. **Configure environment.** Copy `.env.example` and set the values in your n8n environment. Make sure `N8N_BLOCK_ENV_ACCESS_IN_NODE=false` so the workflow can read them.
2. **Import the workflow.** In n8n, go to *Workflows → Import from file* and choose `workflows/dental-ai-receptionist.n8n.json`.
3. **Attach credentials.** Select your Gmail OAuth2 credential on the three *Email Office* nodes and your OpenAI credential on *OpenAI Chat Model*.
4. **Activate** the workflow and copy its production webhook base URL.
5. **Create the Vapi assistant.** Use `vapi/assistant-prompt.md` as the system prompt, create the tools in `vapi/tools.json` (replace `YOUR-N8N-HOST`), and set the assistant's Server URL to `/webhook/end-of-call-report`.
6. **Attach a phone number** in Vapi and call it.

Quick test without a phone:

```bash
curl -X POST https://YOUR-N8N-HOST/webhook/check-date-availability \
  -H "Content-Type: application/json" \
  -d '{"day": "2026-12-02"}'
```

## Security and privacy

This system handles patient data (names, dates of birth, phone numbers). In production:

- Protect the webhooks (n8n *Header Auth* with a shared secret configured on the Vapi tools) so only your assistant can call them.
- Keep API keys in n8n credentials or environment variables, never in the workflow JSON.
- Check that every vendor in the chain (voice provider, LLM, email, hosting) meets the clinic's compliance requirements, such as HIPAA BAAs in the US.

## Roadmap

- [ ] Webhook authentication on every endpoint
- [ ] Automated booking for **existing** patients (currently handed off to staff)
- [ ] "Patient not found" branch in `create_appointment` that falls back to `create_patient`
- [ ] Cache the NexHealth auth token instead of authenticating on every request
- [ ] Reschedule as one tool (cancel and book in one step)
- [ ] SMS confirmation after booking

<details>
<summary><b>Changelog: cleanup for the public release</b></summary>

Compared with the version that ran in production:

- Removed all API keys, tokens, credential IDs, the clinic's name, email and NexHealth identifiers; everything is now `$env.*`
- Replaced random webhook paths with readable ones and renamed every node descriptively
- Timezone: replaced the hard-coded `-05:00` offset (wrong during daylight-saving time) with Luxon in the clinic's timezone
- Fixed a stray `=` in the booking start time expression, and the end-time / cancel-window arithmetic
- `create_patient` now sends the patient's own email (previously a test address) and returns real IDs in its response
- `check_date_availability`: connected and rewrote the slot formatter, which now returns speakable times plus `operatory_id`
- More robust "patient exists" check and LLM output parsing; removed request bodies from GET calls

</details>

---

**Author:** Efe Sürücü. I designed, built and deployed this system end to end: voice agent design, n8n workflows, NexHealth integration, and post-call analytics.
