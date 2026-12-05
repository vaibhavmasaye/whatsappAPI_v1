# 🤖 WhatsApp AI Commerce Assistant (Text-to-SQL)

> **An Express API that turns a shopper's or merchant's WhatsApp question, in English, Hindi, Marathi or Gujarati, into a safe SQL query with Google Gemini. It runs the query on a PostgreSQL mirror of Shopify data and sends the answer back through the WhatsApp Cloud API.**

![Node](https://img.shields.io/badge/Node.js-Express%205-339933?logo=node.js&logoColor=white)
![Gemini](https://img.shields.io/badge/Google-Gemini%202.5%20Flash-4285F4?logo=google&logoColor=white)
![WhatsApp](https://img.shields.io/badge/WhatsApp-Cloud%20API-25D366?logo=whatsapp&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-pg-4169E1?logo=postgresql&logoColor=white)
![Languages](https://img.shields.io/badge/Languages-EN%20%7C%20HI%20%7C%20MR%20%7C%20GU-orange)
![Vercel](https://img.shields.io/badge/Deploy-Vercel-000000?logo=vercel)

| | |
|---|---|
| **Owner** | Vaibhav Masaye |
| **Status** | Working prototype / proof of concept |
| **Entry point** | `src/server.js` (Vercel config included) |

---

## 📑 Contents

1. [Problem](#1-problem-statement) · 2. [Goals](#2-goals-and-non-goals) · 3. [Users](#3-users-and-example-questions) · 4. [Features](#4-features) · 5. [Architecture](#5-system-architecture) · 6. [Working logic](#6-working-logic) · 7. [Safety layers](#7-safety-layers) · 8. [Data model](#8-expected-data-model) · 9. [API](#9-api-reference) · 10. [Requirements](#10-requirements) · 11. [Tech stack](#11-tech-stack) · 12. [Structure](#12-project-structure) · 13. [Setup](#13-getting-started) · 14. [Roadmap](#14-limitations-and-roadmap)

---

## 1. Problem statement

Many Indian small businesses and their customers prefer **WhatsApp** and **regional languages**. Store data, however, sits behind dashboards and English-only query tools.

**Outcome:** anyone can send a natural-language question ("माझ्या ऑर्डर दाखवा", "sales this month and week") and get the data back on WhatsApp. They don't need to know SQL or open an app.

## 2. Goals and non-goals

| ✅ Goals | 🚫 Non-goals |
|---|---|
| Natural language → SQL with an LLM | Writing or changing data (read-only by design) |
| Regional-language support (Marathi, Hindi, Gujarati, English) | Voice notes / images |
| Low latency with caching and quick pattern matches | Full conversational memory |
| Protect the database from unsafe queries | Direct calls to the Shopify API (it reads a Postgres mirror) |
| Per-user rate limiting | Admin dashboard |

## 3. Users and example questions

| User | Message | Generated SQL (example) |
|---|---|---|
| Merchant | "sales this month and week" | `SUM(CASE … month …) AS monthly_sales, SUM(CASE … week …) AS weekly_sales FROM orders …` |
| Customer | "my orders" / "माझ्या ऑर्डर" | `SELECT * FROM orders WHERE customer_id = … ORDER BY order_date DESC LIMIT 50` |
| Customer | "today's order" / "आजचे ऑर्डर" | `… WHERE DATE(order_date) = CURRENT_DATE …` |
| Anyone | "show products" / "उत्पादन" | `SELECT * FROM products WHERE active = true ORDER BY name LIMIT 50` |
| Anyone | other questions | Gemini 2.5 Flash generates a `SELECT` |

## 4. Features

| Area | Feature |
|---|---|
| 🌐 Language | `franc-min` detection → Marathi / Gujarati / Hindi / English (default English) |
| ⚡ Fast path | Rule-based patterns (English + Marathi keywords) answer common questions **without an LLM call** |
| 🧠 LLM path | Gemini 2.5 Flash `generateContent` with a strict "SELECT only" prompt |
| 🧽 Clean-up | Strips Markdown fences and extracts the first `SELECT`/`WITH` statement |
| 🗃️ Cache | In-memory prompt cache keyed by `userId + normalised prompt`, 10-minute TTL, swept every 5 min |
| 🚦 Rate limit | Per user: 20 requests/min, 200 requests/hour (configurable) |
| 🛡️ SQL guard | Rejects `DROP`, `DELETE`, `UPDATE`, `INSERT`, `ALTER` |
| 🔁 Fallback | On LLM failure, returns a safe recent-orders query |
| 📤 Delivery | WhatsApp Cloud API (Graph v17.0) text message |
| 📝 Logging | Winston logger + central error handler |
| 🔥 Warm-up | Optional Gemini connection pre-warm; keep-alive HTTPS agent (50 sockets, 8 s timeout) |

## 5. System architecture

```mermaid
flowchart LR
    U["📱 WhatsApp user"] -. message .-> WA["WhatsApp Cloud API"]
    C["Client / webhook relay"] -->|POST /api/messages| R

    subgraph APP["Express app"]
        R["routes/messages.js"]
        L["utils/language.js<br/>franc-min"]
        G["services/gemini.js<br/>patterns · cache · rate limit · LLM"]
        V["utils/sqlValidator.js"]
        S["services/shopify.js<br/>runQuery"]
        W["services/whatsapp.js<br/>sendMessage"]
        E["middleware/errorHandler + winston"]
    end

    R --> L --> G
    G -->|generateContent| GM["Gemini 2.5 Flash"]
    G --> V --> S --> PG[("PostgreSQL<br/>Shopify mirror:<br/>orders, products…")]
    S --> R --> W -->|Graph API v17.0| WA
    WA -. reply .-> U
```

## 6. Working logic

### 6.1 Request lifecycle

```mermaid
sequenceDiagram
    autonumber
    participant C as Caller
    participant R as POST /api/messages
    participant L as detectLanguage
    participant G as generateSQL
    participant V as validateSQL
    participant DB as Postgres mirror
    participant WA as WhatsApp Cloud API

    C->>R: {phone, message}
    R->>R: 400 if phone or message is missing
    R->>L: detect language
    L-->>R: "Marathi" / "Hindi" / "Gujarati" / "English"
    R->>G: prompt (language + message)
    G-->>R: SQL (from cache, pattern or Gemini)
    R->>V: validateSQL(sql)
    alt unsafe
        V-->>R: false → error handler
    else safe
        R->>DB: pool.query(sql)
        DB-->>R: rows
        R->>WA: send rows as text (or "No data found.")
        R-->>C: {success: true}
    end
```

### 6.2 Inside `generateSQL`

```mermaid
flowchart TD
    P["prompt + userId"] --> RL{"Rate limit OK?<br/>≤20/min, ≤200/h"}
    RL -- no --> X["Error: rate limit exceeded"]
    RL -- yes --> CK{"Cache hit?<br/>(10 min TTL)"}
    CK -- yes --> OUT["Return cached SQL"]
    CK -- no --> PT{"Pattern match?<br/>sales / today's orders / my orders / products"}
    PT -- yes --> SAVE["Cache + return"]
    PT -- no --> LLM["Gemini 2.5 Flash<br/>'Return a precise SQL SELECT only'"]
    LLM --> CL["Clean: strip ``` fences,<br/>extract first SELECT/WITH"]
    CL --> OK{"Contains SELECT?"}
    OK -- yes --> SAVE
    OK -- no --> FB["Fallback: recent 20 orders"]
    LLM -- error / timeout --> FB
```

### 6.3 Language routing

```mermaid
flowchart LR
    T["Message text"] --> F["franc-min"]
    F -->|mar| MR["Marathi"]
    F -->|hin| HI["Hindi"]
    F -->|guj| GU["Gujarati"]
    F -->|eng / other / error| EN["English"]
```

## 7. Safety layers

| Layer | Purpose |
|---|---|
| Prompt instruction | LLM is told to return only a `SELECT` |
| Response cleaning | Keeps only the first `SELECT`/`WITH` statement |
| Keyword deny-list | Blocks `drop`, `delete`, `update`, `insert`, `alter` |
| Rate limiting | Stops abuse and controls LLM cost |
| Fallback query | A failed LLM call still returns a safe, bounded result |

> **Recommended for production:** connect to Postgres as a **read-only role**, use parameterised queries for `userId`, allow-list tables and columns, and enforce `LIMIT` and a statement timeout. A keyword deny-list alone is not enough protection against SQL injection.

## 8. Expected data model

The service reads a Postgres **mirror** of Shopify data. Queries assume at least:

```mermaid
erDiagram
    CUSTOMERS ||--o{ ORDERS : places
    ORDERS }o--o{ PRODUCTS : contains
    ORDERS { int id
        int customer_id
        timestamp order_date
        numeric total_amount }
    PRODUCTS { int id
        string name
        bool active }
```

## 9. API reference

| Method | Path | Body | Description |
|---|---|---|---|
| `GET` | `/` | — | Health message |
| `POST` | `/api/messages` | `{ "phone": "91XXXXXXXXXX", "message": "..." }` | Full pipeline: detect → SQL → query → WhatsApp reply |
| `POST` | `/api/messages/test-gemini` | `{ "message": "...", "userId": 42 }` | Returns the generated SQL only (for debugging) |

```bash
curl -X POST localhost:3000/api/messages/test-gemini \
  -H 'Content-Type: application/json' \
  -d '{"message":"sales this month and week","userId":42}'
# → { "success": true, "sql": "SELECT SUM(CASE WHEN ... ) AS monthly_sales, ..." }
```

**Errors:** `400` (missing fields), plus errors from the central handler for unsafe SQL, rate limits, DB failures or WhatsApp failures.

## 10. Requirements

| ID | Requirement | Status |
|---|---|:---:|
| R1 | Accept phone + message | ✅ |
| R2 | Detect EN / HI / MR / GU | ✅ |
| R3 | Generate SQL with Gemini, with pattern fast-path | ✅ |
| R4 | Block destructive SQL | ✅ (basic) |
| R5 | Query the Postgres mirror | ✅ |
| R6 | Reply on WhatsApp | ✅ |
| R7 | Cache and rate limit | ✅ (in memory) |
| R8 | Inbound WhatsApp webhook verification (`GET` hub challenge) | ⏳ |
| R9 | Human-readable, localised replies instead of raw JSON | ⏳ |
| R10 | Shopify → Postgres sync job | ⏳ |

**Non-functional:** Gemini timeout 8 s; keep-alive connection pool; read-only behaviour; cost control through cache, patterns and limits.

## 11. Tech stack

| Concern | Technology |
|---|---|
| Server | Node.js, Express 5 |
| LLM | Google Gemini 2.5 Flash (REST via axios; `@google/genai` installed) |
| DB | PostgreSQL via `pg` pool |
| Messaging | WhatsApp Cloud API (Meta Graph v17.0) |
| Language | `franc-min` |
| Logging | winston |
| Hosting | Vercel (`vercel.json`) |

## 12. Project structure

```text
src/
├── server.js / app.js          Express bootstrap, routes, error handler
├── routes/messages.js          /api/messages, /api/messages/test-gemini
├── services/
│   ├── gemini.js               patterns, cache, rate limit, Gemini call, fallback
│   ├── db.js                   pg Pool
│   ├── shopify.js              runQuery
│   └── whatsapp.js             Graph API sendMessage
├── utils/
│   ├── language.js             franc-min → language name
│   └── sqlValidator.js         deny-list check
├── middleware/errorHandler.js
└── logger.js                   winston
```

## 13. Getting started

```bash
git clone https://github.com/vaibhavmasaye/whatsappAPI_v1.git
cd whatsappAPI_v1
npm install
```

`.env` (keep it out of Git):

```env
PORT=3000
DATABASE_URL=postgresql://readonly_user:pass@host:5432/shopify_mirror
GEMINI_API_KEY=...
WHATSAPP_TOKEN=...
WHATSAPP_PHONE_NUMBER_ID=...
LOG_LEVEL=info
MAX_REQUESTS_PER_MINUTE=20
MAX_REQUESTS_PER_HOUR=200
```

```bash
npx nodemon src/server.js     # dev
node src/server.js            # prod
```

## 14. Limitations and roadmap

| Limitation | Next step |
|---|---|
| `userId` is inserted into SQL strings | Parameterised queries (`$1`) |
| Keyword deny-list only | Read-only DB role + SQL parser allow-list + statement timeout |
| Raw JSON reply | Format results into friendly text in the user's language |
| In-memory cache / limits | Redis for multiple instances |
| No inbound webhook route | Add Meta webhook verification + message receive endpoint |
| No tests | Unit tests for patterns, cleaning and validation; evaluation set for SQL accuracy |

```mermaid
timeline
    title Roadmap
    Now : Multilingual text-to-SQL, cache, rate limit, WhatsApp reply
    Next : Parameterised SQL, read-only role, formatted replies, webhook route
    Later : Shopify sync worker, Redis, conversation memory, voice notes
```
