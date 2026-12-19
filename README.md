# Vyapar — AI Customer Assistant Bot

**Submitted by:** Sneha Manohar NSUT 2023UCA1930 (snehamanohar068@gmail.com)

**Deployed Link:** https://vyapar-x4se.onrender.com

An API-only bot WhatsApp assistant for merchants. Given data about a merchant, their category, their customers and a trigger (a reason to talk, such as a dip in views or a festival coming up), it decides whether to send a message and writes one. It then handles whatever the merchant replies.

## Approach

Trigger-kind dispatcher → per-kind grounded prompt → Gemini 2.0 Flash (free, temp=0) → post-LLM validation → intent-aware reply handler.

Groq Llama-3.3-70B kicks in automatically if Gemini fails.

## How each scoring dimension is addressed

| Dimension | What Vyapar does |
|---|---|
| Decision quality | 17 trigger kinds each get a separate instruction block that forces ONE primary signal selection before composing. No shared generic prompt. |
| Specificity | Real numbers (views, CTR vs peer benchmark, customer counts, offer prices, digest trial N) injected directly. Model instructed to use them or fail. URLs stripped post-generation. |
| Category fit | `voice.tone`, `vocab_taboos`, `offer_catalog`, `peer_stats`, `trend_signals` all injected per category. Taboo words listed in hard-rules. |
| Merchant fit | Owner first name, locality, subscription status, active offers, customer aggregate, account signals — all grounded in the message. Language (hi/en/mix) honoured. |
| Engagement compulsion | Each kind-task mandates one compulsion lever (curiosity, social proof, loss aversion, effort-externalisation). Single CTA enforced by prompt + post-parse validation. |

## How a message is made
 
`POST /v1/tick` receives the current time and a list of available triggers.
 
1. Triggers are sorted by urgency, highest first.
2. Expired triggers and triggers whose suppression key has already been used are skipped, so the same nudge is not sent twice.
3. For each remaining trigger the bot loads the merchant, category and (if any) customer, and skips it if the merchant is unknown or a conversation for that merchant and trigger already exists.
4. `composer.py` builds a prompt with the merchant facts, category voice and banned words, peer CTR, offers, trends, the trigger payload and the last few messages. It adds a task written for that trigger kind (17 kinds, plus a general fallback).
5. The model is Gemini 2.0 Flash at temperature 0, returning JSON (`body`, `cta`, `rationale`). If Gemini fails, Groq `llama-3.3-70b-versatile` is used.
6. After generation: invalid CTA labels are replaced with `open_ended`, URLs are stripped, an exact repeat of the last message to that merchant for that trigger kind is nudged so it is not identical, and `send_as` is set (`merchant_on_behalf` when the message is for a customer, otherwise `vera`).
7. Up to 20 actions are returned per tick.
 
Prompt rules the model is given: use only facts from the context, no URLs, exactly one call to action at the end, avoid the category's banned words, follow the language rule (Hindi, English or a mix, based on the merchant or customer), 3–6 lines, start with the person's name, and sign as the merchant when writing to a customer.

## How replies are handled
 
`POST /v1/reply` classifies the incoming message with regular expressions, in this order:
 
| Message type | What the bot does |
|---|---|
| Auto-reply ("thank you for contacting us", "our team will respond", Hindi equivalents) | 1st: sends a short note asking the owner to reply YES. 2nd: waits 24 hours. 3rd: ends the conversation. |
| Hostile or opt-out ("stop", "spam", "not interested", "band karo") | Ends the conversation. |
| Wait request ("later", "abhi nahi", "busy") | Waits 1 hour. |
| Commitment ("yes", "go ahead", "haan karo", "let's do it") | Switches to action mode: confirms what it is doing and asks for CONFIRM. It does not ask more qualifying questions. |
| Anything else | The LLM writes a 2–4 line follow-up using the context and the last four messages. If the LLM fails, a short safe fallback line is sent. |
 
A real reply resets the auto-reply counter.

## Model

Gemini 2.0 Flash — free tier, 10k RPM, `temperature=0` for determinism. 
Groq Llama-3.3-70B as automatic fallback.

## Endpoints
 
| Endpoint | Purpose |
|---|---|
| `GET /v1/healthz` | status, uptime, how many contexts are loaded |
| `GET /v1/metadata` | bot name, team, model and approach |
| `POST /v1/context` | store category, merchant, customer or trigger data; stale versions are rejected with 409 |
| `POST /v1/tick` | decide and compose outgoing messages |
| `POST /v1/reply` | handle an incoming reply |
| `POST /v1/teardown` | wipe all state |

## Tradeoffs

In-memory state — fast, zero infra, resets on restart. Fine for a single judge test window. Would use Redis for multi-instance production.

No retrieval layer — full context passed per prompt. Works within the 500KB payload cap. Would switch to RAG at higher context volume.

Regex intent detection for replies — saves ~200ms per turn vs. LLM classification, keeps well under the 30s timeout.

## Run and test
 
```bash
pip install -r requirements.txt
export GEMINI_API_KEY=...
export GROQ_API_KEY=...          # fallback
uvicorn bot:app --port 8080
python test_regression.py        # run before every deploy
```
 
The regression tests cover the stores, auto-reply detection, intent classification, the JSON parser, prompt contents, the reply ladder and every trigger kind.
