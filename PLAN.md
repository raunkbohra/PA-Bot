# WhatsApp PA Bot — CRM for Small Business Owners

## Context

Small business owners in emerging markets (India, Brazil, SE Asia) run their entire business on WhatsApp — sales, customer communication, order tracking, and collections all happen in chat threads. There is no tooling designed for them. Existing AI assistants (Gemini, ChatGPT) are generic and don't solve the specific operational pain of tracking customers, orders, and payments in a WhatsApp-native way.

**Goal:** Build a WhatsApp bot that acts as a lightweight CRM and PA for small business owners — generic enough to work across retail, services, food, and freelancers.

**Core differentiator:** Lives entirely in WhatsApp. No new apps, no dashboards, no behavior change. The owner logs customer activity in natural language; the bot structures, stores, and follows up.

---

## Design Decisions

- **Input model:** Active logging — owner explicitly tells the bot about customers/orders
- **Follow-up model:** Bot reminds the owner; owner can approve bot to send a message to the customer directly
- **Scope:** Single-owner v1 — the registering WhatsApp number is the owner
- **Language:** Freeform multilingual input handled by LLM (not rule-based parsing)

---

## Architecture

```
Owner (WhatsApp)
    ↓ natural language messages
Meta Cloud API (WhatsApp Business API)
    ↓
Webhook → Node.js/TypeScript Backend
    ↓              ↓
NLP Parser     Scheduler Engine (node-cron)
(Claude API)       ↓
    ↓         Reminder Triggers
Customer DB (PostgreSQL + Prisma)
    ↓
Response Generator → back to Owner (WhatsApp)
```

---

## Tech Stack

| Layer | Choice |
|---|---|
| Runtime | Node.js (TypeScript) |
| WhatsApp | Meta Cloud API (free tier) |
| AI/NLP | Claude API — `claude-haiku-4-5-20251001` |
| Database | PostgreSQL + Prisma ORM |
| Scheduler | node-cron |
| Hosting | Railway or Render (free tier) |

---

## Core Features

### Owner → Bot (natural language logging)
- "Ramesh ordered 3 shirts, will pay Friday" → creates/updates record, sets due date
- "Priya paid 500" → marks payment received
- "Add Suresh, 9876543210, owes 1200 for last week" → new customer with debt
- "Who hasn't paid this week?" → returns outstanding payments list
- "What did Ramesh order last time?" → returns order history
- "Remind me about Priya tomorrow" → sets manual follow-up reminder

### Bot → Owner (proactive reminders)
- Daily morning summary: "Good morning! 3 payments due today: Ramesh (₹500), Priya (₹200), Suresh (₹1200)"
- Overdue alert: "Ramesh's payment was due 2 days ago. Want to follow up?"

### Follow-up flow
```
Bot: "Ramesh's payment was due 2 days ago. Want to follow up?"

Owner options:
  → "yes draft it"   → Bot drafts message, owner copy-pastes to Ramesh
  → "yes send it"    → Bot sends WhatsApp message to Ramesh directly
  → "remind me tmrw" → Snoozes reminder 24hrs
  → "ignore"         → Dismisses
```

---

## Data Model

```
Customer
├── id
├── name
├── whatsapp_number
├── created_at

Order
├── id
├── customer_id
├── description        (freeform text)
├── amount
├── payment_status     (pending | partial | paid)
├── due_date
├── created_at

Reminder
├── id
├── customer_id
├── note
├── remind_at
├── dismissed          (bool)

Message_Log
├── id
├── customer_id
├── message_text
├── sent_at
```

---

## Error Handling

| Scenario | Bot behavior |
|---|---|
| Ambiguous message ("Ramesh paid") | Asks: "Got it — how much did Ramesh pay?" |
| Customer not found | "I don't have a Priya yet — want me to add her?" |
| No phone number stored, owner says "send it" | "I don't have Ramesh's number. Share it and I'll send the message." |
| WhatsApp delivery failure | Notifies owner: "Couldn't reach Ramesh — message not delivered." |
| Completely unrecognizable input | Shows example: "Try: 'Add [name], [number], owes [amount]'" |

**Principle:** Bot never silently fails. Every write operation gets a confirmation message back to the owner.

---

## Project Structure

```
/
├── src/
│   ├── index.ts                    # Express server, webhook entry point
│   ├── whatsapp/
│   │   ├── client.ts               # Meta Cloud API wrapper (send messages)
│   │   └── webhook.ts              # Incoming message handler
│   ├── nlp/
│   │   └── parser.ts               # Claude API — parse owner messages to structured intent
│   ├── handlers/
│   │   ├── logCustomer.ts          # Handle new customer/order logging
│   │   ├── queryHandler.ts         # Handle "who owes me" style queries
│   │   └── reminderHandler.ts      # Handle follow-up approvals ("yes send it")
│   ├── scheduler/
│   │   └── dailyReminders.ts       # node-cron job for daily summaries + overdue alerts
│   └── db/
│       ├── prisma.ts               # Prisma client singleton
│       └── schema.prisma           # DB schema
├── .env.example                    # WHATSAPP_TOKEN, CLAUDE_API_KEY, DATABASE_URL
├── package.json
└── tsconfig.json
```

---

## Verification / Testing

1. **Unit tests** — feed sample owner messages to `parser.ts`, assert correct intent + entities extracted
2. **Integration tests** — simulate WhatsApp webhook POST payloads end-to-end
3. **Manual smoke test checklist:**
   - [ ] Register owner number
   - [ ] Log a new customer with order and phone number
   - [ ] Query "who hasn't paid this week?"
   - [ ] Trigger overdue reminder → approve "yes send it" → verify message delivered to customer
   - [ ] Send ambiguous input → verify bot asks clarifying question
   - [ ] Send unrecognizable input → verify fallback message shown

---

## Implementation Order

1. Project scaffold (TypeScript, Prisma, env setup)
2. Meta Cloud API webhook setup + verification
3. Claude NLP parser (core intent extraction)
4. DB schema + Prisma migrations
5. Core handlers (log, query, reminder)
6. Scheduler (daily summaries + overdue alerts)
7. "Send it" delegation flow
8. Error handling + confirmation messages
9. Tests + smoke test checklist
