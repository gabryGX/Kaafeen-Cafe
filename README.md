# ☕ Kaafeen Café — Order Coffee in a DM

A café ordering bot for **Messenger and Instagram**, built in **n8n**. Customers write in Arabic, English or Franco ("3ayez 2 latte"). **Gemini** reads what they mean, but **every price and total comes from a Google Sheet**, so the bot can never invent a price. The kitchen is alerted on **Telegram** and updates the customer from a form.

**Live demo:** https://gabrygx.github.io/Kaafeen-Cafe/ · pick Messenger or Instagram and place an order.

## How one DM becomes an order

```
Messenger / Instagram Trigger → Read Message → Read Menu → Find Cart
  → Build AI Prompt → AI Read Order (Gemini) → Decide Reply → Route Action
        ├─ confirm → Order Row → Save Order → Close Cart → Kitchen Alert ┐
        ├─ cart    → Cart Row → Save Cart ───────────────────────────────┤
        ├─ clear   → Empty Cart Row → Empty Cart ────────────────────────┼→ Send Reply → Check Delivery
        ├─ human   → Call a Human (Telegram) ────────────────────────────┤
        └─ reply   ──────────────────────────────────────────────────────┘
Kitchen form → Find Order → Check Order → Update Order → Message Customer
```

## Business rules (in the `Decide Reply` code, not in the AI)

- Delivery costs **25 EGP**; pickup is free.
- Orders are confirmed only between **8:00 and midnight** (Cairo). Outside those hours the cart is saved.
- At most **20** of one item. Unknown or unavailable items are named in the reply, never added.
- A delivery order needs an address before it can be confirmed.
- If the AI can't read a message, or the customer complains, a person is called on Telegram.

## Repository

| File | What it is |
|---|---|
| `workflows/kaafeen-dm-orders.json` | The bot + kitchen status form (import into n8n) |
| `workflows/kaafeen-error-handler.json` | Error handler: logs to the `Errors` tab and alerts Telegram |
| `index.html` | Interactive demo page (no dependencies) |

## Setup

1. **Google Sheet** named `Kaafeen · Orders by DM`, timezone Cairo, with five tabs and these row-1 headers:
   - `Menu`: item_id, name_en, name_ar, category, price_egp, available, keywords
   - `Carts`: customer_id, platform, items_json, fulfilment, address, total_egp, status, updated_at
   - `Orders`: order_id, created_at, platform, customer_id, language, items, subtotal_egp, delivery_egp, total_egp, fulfilment, address, status, updated_at
   - `Specials`: date, text, posted, post_id
   - `Errors`: time, workflow, node, message, execution_url
2. **n8n credentials:** Google Sheets OAuth2, Google Gemini (PaLM) API, Telegram, Facebook Graph API (Page token), Facebook Graph API (App) = `APP_ID|APP_SECRET`.
3. **Import** both workflows, then replace the placeholders:
   `YOUR_SPREADSHEET_ID` · `YOUR_TELEGRAM_CHAT_ID` · `YOUR_PAGE_ID` · `YOUR_META_APP_ID` · `YOUR-N8N-DOMAIN`.
   Re-pick each credential on its node.
4. In the error handler's workflow settings, set it as the **Error workflow** of the main workflow.
5. n8n must be reachable on a public **https** address (`WEBHOOK_URL`). Connect your Meta app webhooks, then publish.
6. Test with the `Test Message → Sample DM` nodes before connecting Meta.

## Privacy

Exports contain **no tokens, chat IDs, Page/App IDs or sheet IDs**. Never commit real credentials.

## Built with

n8n · Google Gemini · Google Sheets · Telegram Bot API · Meta Graph API — by Mostafa Elgabry.
