# Espoir ADOUWEKONOU

### Founder-minded engineer building cloud products end to end, on the road to solutions architecture

I turn a business problem into an architecture, then into a running product: event-driven serverless back ends, AI agent pipelines, web and mobile front ends, and industrial PLM.

## Architecture spotlight: flight booking alerts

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

## Also built

| Product | What makes it interesting |
|---|---|
| **Project Factory** | AI agents with versioned prompts and validated outputs, cost caps and retries, idempotent webhooks, Durable Objects, CI/CD |
| **Noulien** *(in development)* | One codebase for mobile and web (React Native), shared domain rules, on-edge AI transcription |
| **Career Match** | Row-level security, edge functions that keep AI calls server-side, fallback model provider |
| **[Public equipment register](https://github.com/OloToby/registre-equipements-publics)** *(prototype)* | QR-based reporting, offline maintenance, unit and end-to-end tests |
| **UHIFADHI Trace** | Textile traceability, exhibited at VivaTech 2025 |

## Toolbox

**Cloud** Cloudflare (Workers, D1, KV, Queues, Durable Objects) · Firebase · Supabase  
**Code** TypeScript · Python · SQL · React · React Native · Next.js  
**Industry** Siemens Teamcenter (Associate certified) · requirements analysis · change management

[LinkedIn](https://www.linkedin.com/in/espoiradouwekonou/)
