# Espoir ADOUWEKONOU

### Solution architecture in practice: I design, build and run cloud products

Industry 4.0 engineer. For my own products, I make the architecture decisions: event-driven serverless back ends, data, payments, failure handling and AI agent pipelines.

## Solution design: flight booking alerts

Detect the moment charter bookings open, then notify every subscriber by email and SMS. *(Service now ended.)*

```mermaid
flowchart LR
  S[Booking site] -->|checked every minute| W[Cloudflare Worker]
  W --> K[(KV: state)]
  W --> D[(D1: subscribers, delivery log)]
  W --> Q[[Queue: batches of 50]]
  Q --> N[Email and SMS]
  Q -.failures.-> X[[Dead-letter queue]]
  P[Stripe webhook] --> W
```

**[Read the case study: decisions and trade-offs](https://github.com/OloToby/case-study-flight-alerts)**

## Try it in your browser

| Demo | What it does |
|---|---|
| **[Kpedo](https://olotoby.github.io/kpedo/)** | Tally notebook to cut down smoking, no account ([code](https://github.com/OloToby/kpedo)) |
| **[Earring Predict](https://earring-predict.vercel.app)** | Measures tempo, levels and structure of a track in the browser ([code](https://github.com/OloToby/earring-predict)) |
| **[Trend-Gen](https://trend-gen.vercel.app)** | Turns a passage of a track into a vertical video ([code](https://github.com/OloToby/trend-gen)) |

## Also built

| Product | What makes it interesting |
|---|---|
| **Project Factory** | AI agents with versioned prompts and validated outputs, cost caps and retries, idempotent webhooks, Durable Objects, CI/CD |
| **Noulien** *(in development)* | One codebase for mobile and web (React Native), shared domain rules, on-edge AI transcription |
| **Career Match** | Row-level security, edge functions that keep AI calls server-side, fallback model provider |
| **[Public equipment register](https://github.com/OloToby/registre-equipements-publics)** *(prototype)* | QR-based reporting, offline maintenance, unit and end-to-end tests |
| **UHIFADHI Trace** | Textile traceability, exhibited at VivaTech 2025 |

Design notes for Project Factory, Noulien and Career Match: **[architecture case studies](https://github.com/OloToby/architecture-case-studies)** (English and French).

## Toolbox

**Cloud** Cloudflare (Workers, D1, KV, Queues, Durable Objects) · Firebase · Supabase  
**Code** TypeScript · Python · SQL · React · React Native · Next.js  
**Industry** Siemens Teamcenter (Associate certified) · requirements analysis · change management

[Portfolio](https://olotoby.github.io/espoir-adouwekonou/) · [LinkedIn](https://www.linkedin.com/in/espoiradouwekonou/)
