# Parley

A support desk for small businesses. WhatsApp messages and website chats arrive in one shared inbox, a flow-based assistant handles the routine questions, and the team takes over when a person is needed.

**Live:** [parley.praxline.com](https://parley.praxline.com) (try the demo inbox from the landing page)
**Code:** private, because this is a product I sell. I'm happy to walk a reviewer through it or give temporary read access on request.

All screenshots use the built-in sample workspace (Northwind Outfitters). The customers in them are made up.

![Shared inbox](docs/inbox.png)

## What it does

- **Shared inbox.** Waiting, mine, assistant and done views, reply timers that show when a reply is late, internal notes, saved replies on `/`, assignment, topics, resolve with a satisfaction (CSAT) question, and customer notes and history.
- **Flow builder.** Teams build the assistant without code from steps: message, buttons, ask a question, look something up over HTTP, check opening hours, answer from the knowledge library, tag, hand over to a person, end. A built-in test phone runs the saved flow exactly as a customer would see it.
- **Knowledge library.** Answers and saved replies in one place, plus a list of the questions the assistant could not answer, so the team knows what to add next. With an Anthropic API key set, Claude phrases answers from the library.
- **Website chat widget.** One script tag adds a chat button to any website. Its styles are isolated so the host page cannot break it, it only loads on the domains listed in Settings, and visitors can come back to the same conversation later.
- **WhatsApp details.** Message templates, the 24-hour reply window (locked replies offer a template picker), broadcasts with STOP/START opt-out, and image and PDF messages.
- **Insights.** Chats per day, how many the assistant solved alone, median first reply, replies within 10 minutes, customer rating, topics, busiest hours and a per-agent table, with a weekly report by email.
- **Multi-tenant.** Anyone can sign up and get an isolated workspace with its own inbox, flows, team and webhook addresses. Tests confirm that one workspace cannot read or change another's data.

| Flow builder with a test phone | Insights |
|---|---|
| ![Flow builder](docs/flows.png) | ![Insights](docs/insights.png) |

| Website chat widget | Widget on a phone |
|---|---|
| ![Widget](docs/widget.png) | <img src="docs/widget-mobile.png" width="300" alt="Widget on a phone"> |

## How it's built

- **Server:** Node 20 and Express 5, with SQLite through better-sqlite3. Every table carries a workspace id, and each request is scoped to the signed-in workspace.
- **Front end:** a React and Vite app for the product, plus a separate static landing page with a playable "you are the customer" demo.
- **Real time:** server-sent events push new messages, typing and status to open inboxes.
- **Channels:** Meta's WhatsApp Cloud API and Twilio sit behind one channel interface. Webhook signatures (`X-Hub-Signature-256`) are verified. A phone simulator lets the demo run without a WhatsApp business number.
- **Flow engine:** a small runner that steps through the saved flow for each conversation, records where a customer is, and hands over with a summary of the conversation so far.
- **Email:** new-chat alerts and weekly reports go out through Resend.
- **Deploy:** Docker on my own Linux server behind Nginx Proxy Manager with HTTPS. Data lives in one SQLite file on a volume, and the demo workspace resets every night.
- **Tests:** Node's built-in test runner. The tests start a real server with a throwaway database and cover the website chat: keys and allowed origins, one workspace never reading another's chats, real-time replies that never leak internal notes, rate limits, key rotation, no server text in `innerHTML`, and a schema upgrade that keeps existing data.

## Stack

JavaScript · Node.js · Express · SQLite · React · Vite · Server-sent events · WhatsApp Cloud API · Twilio · Anthropic API · Resend · Docker · Nginx

## My role

I designed and built Parley: the product, data model, server, React app, widget, landing page and deployment.
