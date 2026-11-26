# AI Lead Qualification System (n8n + Gemini)

An automated sales assistant that **qualifies every new lead with AI, replies in the lead's own language within seconds, logs it to a CRM sheet, and alerts the owner on Telegram when a hot lead arrives**, running 24/7 with no human in the loop.

**Live demo:** fill the form at [srt-kratos.pages.dev](https://srt-kratos.pages.dev) (section "Request an automation"). 
**🎬 Video demo (34s):** [watch on YouTube](https://youtube.com/shorts/ocne_b6Fow4)
---

## The problem

Small businesses lose deals because they answer inquiries too late, treat every lead the same, and track them in scattered messages. A reply that arrives hours later is often a lost client.

## The solution

```
Website form
   ↓
Webhook (n8n)
   ↓
AI Agent: Google Gemini + Structured Output Parser
   → score 1-10 · category Hot / Warm / Cold · reason · personalized reply
   ↓
Gmail: sends the personalized reply to the lead
   ↓
Google Sheets: logs the lead in a CRM table (Reply_Sent = Yes)
   ↓
IF score ≥ 7  →  Telegram alert to the owner 🔥
```

## Features

- **AI lead scoring (1-10)** based on need, budget, urgency and business fit
- **Automatic categorization:** Hot / Warm / Cold
- **Multilingual replies:** answers in the same language the lead wrote in (tested in English, Arabic and French)
- **Instant personalized email** that mentions the lead's specific need and proposes a call
- **CRM logging** in Google Sheets: date, name, email, company, message, score, category, reply status
- **Real-time Telegram alerts** for high-value leads only, so there is no noise from cold leads
- **Structured JSON output** with a Structured Output Parser, so every field maps cleanly to the sheet
- **Spam protection** on the website form (honeypot field and validation)
- Runs **24/7** in production on n8n Cloud

## Tech stack

| Layer | Tool |
|---|---|
| Automation | n8n (Webhook, AI Agent, IF) |
| AI model | Google Gemini Flash |
| Output format | Structured Output Parser (JSON) |
| Email | Gmail API |
| CRM | Google Sheets |
| Alerts | Telegram Bot API |
| Front-end | HTML / CSS / JavaScript form on Cloudflare Pages |

## Test results

| Lead | Language | Score | Category | Telegram alert |
|---|---|---|---|---|
| Dental clinic, $800 budget, starts next week | English | 9 | Hot | ✅ |
| Restaurant, WhatsApp + Instagram bot | Arabic | 8 | Hot | ✅ |
| Real estate agency, $1,500, this month | English | 9 | Hot | ✅ |
| Consultant "just curious", no project | French | 3 | Cold | ❌ (correct) |

## How to use this workflow

1. Import `workflow.json` into your n8n instance.
2. Connect your credentials: Google Gemini, Gmail, Google Sheets and Telegram.
3. Create a Google Sheet with these columns:
   `Date | Name | Email | Company | Message | Score | Category | Reply_Sent`
4. In the Telegram node, set your own Chat ID.
5. Publish the workflow, then send a `POST` request with `name`, `email`, `company` and `message` to:
   `https://YOUR-INSTANCE/webhook/new-lead`

## Use cases

Clinics, real estate agencies, restaurants, agencies, SaaS companies, or any business that receives inquiries through a website form and wants faster, smarter follow-up.

---

**Built by Yacine Daoui (SRT_KRATOS)**: AI Automation · n8n · Chatbots
Contact: daouiyacine170@gmail.com
