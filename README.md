# Mailflare

> Open-source email infrastructure built for Cloudflare Workers.

Mailflare provides a simple developer-friendly layer for **sending, receiving, routing, and processing emails at the edge** using Cloudflare's email infrastructure.

Build transactional email systems, inbound email processors, webhooks, notifications, contact forms, and email-powered applications without maintaining your own mail server.

## ✨ Features

* 📤 **Send emails** from Cloudflare Workers
* 📥 **Receive emails** with Cloudflare Email Routing
* 🔀 **Route and process inbound emails**
* ⚡ **Edge-native** architecture powered by Cloudflare Workers
* 🪣 **R2 integration** for email and attachment storage
* 🗄️ **D1 integration** for metadata and application data
* 📬 **Queues integration** for asynchronous email processing
* 🔔 **Webhooks** for email events
* 🧩 **Email templates**
* 🔐 **Domain-based email configuration**
* 📊 **Email logs and delivery tracking**
* 🛠️ Developer-friendly API
* 🌐 Fully open source

## Architecture

```text
                         Mailflare
                            │
             ┌──────────────┴──────────────┐
             │                             │
         Outbound                       Inbound
             │                             │
       Send Email API                 Email Routing
             │                             │
             ▼                             ▼
     Cloudflare Workers          Cloudflare Email Worker
             │                             │
             └──────────────┬──────────────┘
                            │
                            ▼
                       Mailflare Core
                            │
             ┌──────────────┼──────────────┐
             │              │              │
             ▼              ▼              ▼
            D1             R2           Queues
         Metadata       Storage       Processing
```

## Why Mailflare?

Traditional email infrastructure can require:

* SMTP servers
* Mail servers
* Background workers
* Queue infrastructure
* Storage
* Monitoring
* Scaling infrastructure

Mailflare is designed around the Cloudflare developer platform.

```text
Cloudflare Workers
        +
Email Service
        +
Email Routing
        +
D1 / R2 / Queues
        =
Mailflare
```

This allows developers to build email infrastructure without operating traditional mail servers.

## Quick Start

### Requirements

* Node.js 18+
* Cloudflare account
* Wrangler
* A domain configured with Cloudflare

Install Wrangler:

```bash
npm install -g wrangler
```

Authenticate with Cloudflare:

```bash
wrangler login
```

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/mailflare.git
cd mailflare
```

Install dependencies:

```bash
npm install
```

## Send an Email

Mailflare is designed to make sending an email from a Worker simple.

```typescript
export default {
  async fetch(request, env) {
    await env.EMAIL.send({
      from: "hello@example.com",
      to: "user@example.com",
      subject: "Hello from Mailflare",
      text: "Hello from Cloudflare Workers!"
    });

    return new Response("Email sent");
  }
};
```

The underlying email delivery is handled by Cloudflare Email Service.

## Receive an Email

Mailflare can process inbound email through Cloudflare Email Routing.

```typescript
export default {
  async email(message, env, ctx) {
    console.log("From:", message.from);
    console.log("To:", message.to);

    // Process the incoming email
  }
};
```

Possible processing pipelines include:

```text
Incoming Email
      │
      ▼
Mailflare
      │
      ├── Store email
      ├── Parse headers
      ├── Extract attachments
      ├── Save to R2
      ├── Store metadata in D1
      ├── Send webhook
      └── Queue processing job
```

## Configuration

Example `wrangler.jsonc`:

```json
{
  "name": "mailflare",
  "main": "src/index.ts",
  "compatibility_date": "2026-08-18",

  "send_email": [
    {
      "name": "EMAIL"
    }
  ],

  "r2_buckets": [
    {
      "binding": "EMAIL_STORAGE",
      "bucket_name": "mailflare-emails"
    }
  ],

  "d1_databases": [
    {
      "binding": "DB",
      "database_name": "mailflare",
      "database_id": "YOUR_DATABASE_ID"
    }
  ]
}
```

## Use Cases

### Transactional Email

```text
Application
    │
    ▼
Mailflare API
    │
    ▼
Cloudflare Email Service
    │
    ▼
Recipient
```

Useful for:

* Password reset emails
* Verification emails
* Notifications
* Invoices
* Receipts
* Account alerts

### Inbound Email

Build applications that react to incoming emails.

Examples:

* `support@example.com`
* `billing@example.com`
* `invoices@example.com`
* `notifications@example.com`

```text
support@example.com
        │
        ▼
   Mailflare
        │
        ├── Parse email
        ├── Store message
        ├── Extract attachments
        └── Notify application
```

### Email-to-Webhook

```text
Email
  │
  ▼
Mailflare
  │
  ▼
Webhook
  │
  ▼
Your Application
```

This makes it possible to integrate email with:

* CRM systems
* Help desks
* Automation platforms
* AI agents
* Internal applications
* Business workflows

## Storage

Mailflare can optionally use Cloudflare R2 to store:

* Raw emails
* Attachments
* Inline images
* Email archives

Example:

```text
R2
│
├── emails/
│   ├── 2026/
│   │   ├── 08/
│   │   │   └── message.eml
│
└── attachments/
    ├── invoice.pdf
    └── document.pdf
```

## Database

Cloudflare D1 can store email metadata.

Example schema:

```sql
CREATE TABLE emails (
    id TEXT PRIMARY KEY,
    message_id TEXT,
    sender TEXT NOT NULL,
    recipient TEXT NOT NULL,
    subject TEXT,
    status TEXT NOT NULL,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

## Queues

For expensive or asynchronous processing:

```text
Incoming Email
      │
      ▼
   Mailflare
      │
      ▼
 Cloudflare Queue
      │
      ├── Parse
      ├── Store
      ├── Process
      └── Webhook
```

This allows email processing to happen asynchronously without blocking the inbound email handler.

## API

Mailflare is intended to provide a developer-friendly API on top of Cloudflare's email infrastructure.

Example:

```http
POST /api/v1/emails
Content-Type: application/json
```

```json
{
  "from": "hello@example.com",
  "to": ["user@example.com"],
  "subject": "Welcome",
  "text": "Welcome to our application."
}
```

Future API capabilities may include:

```text
POST   /emails
GET    /emails
GET    /emails/:id

POST   /domains
GET    /domains
DELETE /domains/:domain

POST   /templates
GET    /templates
PUT    /templates/:id

GET    /events
POST   /webhooks
```

## Roadmap

### Phase 1 — Core

* [x] Cloudflare Workers integration
* [x] Email sending
* [x] Inbound email handler
* [ ] Project configuration
* [ ] CLI

### Phase 2 — Email Platform

* [ ] Email API
* [ ] Domain management
* [ ] Email templates
* [ ] Email logs
* [ ] Webhooks
* [ ] Retry handling
* [ ] API authentication

### Phase 3 — Storage & Processing

* [ ] R2 email storage
* [ ] Attachment storage
* [ ] D1 metadata
* [ ] Queue-based processing
* [ ] Email search
* [ ] Email retention policies

### Phase 4 — Dashboard

* [ ] Web dashboard
* [ ] Domain management
* [ ] Email logs
* [ ] Delivery events
* [ ] Templates
* [ ] API keys
* [ ] Usage analytics

### Phase 5 — Developer Platform

* [ ] JavaScript SDK
* [ ] TypeScript SDK
* [ ] REST API
* [ ] CLI
* [ ] Webhooks
* [ ] Framework integrations
* [ ] AI email processing

## AI Email Processing

Mailflare can eventually provide an edge-based pipeline for AI-powered email processing.

```text
Incoming Email
      │
      ▼
   Mailflare
      │
      ▼
 Email Parser
      │
      ▼
 AI Processor
      │
      ├── Classify
      ├── Summarize
      ├── Extract data
      ├── Detect intent
      └── Trigger workflow
```

Potential applications include:

* Automatic support ticket creation
* Invoice extraction
* Lead extraction
* Email classification
* Automated replies
* AI agents triggered by email

## Security

Mailflare is designed with security in mind.

Recommended practices:

* Never expose API keys in client-side code
* Validate email domains
* Validate webhook signatures
* Apply rate limits
* Sanitize inbound email content
* Restrict attachment sizes
* Apply storage retention policies
* Keep secrets in Cloudflare Workers secrets

## Development

Start the development server:

```bash
npm run dev
```

Deploy to Cloudflare:

```bash
npm run deploy
```

## Project Structure

```text
mailflare/
├── src/
│   ├── index.ts
│   ├── email/
│   ├── inbound/
│   ├── outbound/
│   ├── api/
│   ├── webhooks/
│   └── storage/
│
├── migrations/
├── tests/
├── wrangler.jsonc
├── package.json
├── LICENSE
└── README.md
```

## Contributing

Contributions are welcome.

```bash
git clone https://github.com/YOUR_USERNAME/mailflare.git
cd mailflare
npm install
npm run dev
```

Please open an issue before making large architectural changes.

## License

Mailflare is open source.

See [LICENSE](LICENSE) for details.

## Vision

Mailflare aims to become an open-source email infrastructure layer for the Cloudflare ecosystem.

```text
                  Applications
                       │
                       ▼
                  Mailflare
                       │
        ┌──────────────┼──────────────┐
        │              │              │
       Send          Receive        Process
        │              │              │
        └──────────────┼──────────────┘
                       │
              Cloudflare Platform
                       │
       ┌───────────────┼───────────────┐
       │               │               │
    Workers            R2              D1
                       │
                    Queues
```

**Build email infrastructure at the edge.**

---

### Links

* Cloudflare Email Service
* Cloudflare Workers
* Cloudflare Email Routing
* Cloudflare R2
* Cloudflare D1
* Cloudflare Queues
