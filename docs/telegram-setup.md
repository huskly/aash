# Telegram Bot Notification Setup

The Aave Loan Monitor includes a backend service that polls your loan positions and sends Telegram alerts when health factor zones change.
If multiple loans for the same wallet trigger during the same poll, the monitor groups them into a single Telegram message to reduce notification spam.
The dashboard can also display Morpho vault deposits, but Telegram monitoring/status remains focused on loan-risk positions only.

## Prerequisites

- Node.js 18+
- A Telegram account

## 1. Create a Telegram Bot

1. Open Telegram and search for **@BotFather**.
2. Send `/newbot` and follow the prompts to name your bot.
3. BotFather will reply with a **bot token** like `123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11`. Save this — it's your `TELEGRAM_BOT_TOKEN`.

## 2. Get Your Chat ID

You need the chat ID where the bot will send messages. This can be a private chat with the bot or a group chat.

**For a private chat:**

1. Open a conversation with your new bot in Telegram and send any message (e.g. `/start`).
2. Visit `https://api.telegram.org/bot<YOUR_BOT_TOKEN>/getUpdates` in a browser.
3. Look for `"chat":{"id":123456789}` in the response. That number is your chat ID.

**For a group chat:**

1. Add the bot to the group.
2. Send a message in the group.
3. Visit the `getUpdates` URL above. Group chat IDs are negative numbers (e.g. `-1001234567890`).

## 3. Configure the Server

Use the project root `.env`:

```bash
# Required
TELEGRAM_BOT_TOKEN=123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11

# Same API keys used by the frontend
VITE_THE_GRAPH_API_KEY=your_the_graph_api_key
VITE_COINGECKO_API_KEY=your_coingecko_api_key

# Optional (default: 3001)
PORT=3001
```

## 4. Start the Server

```bash
# Development (with auto-reload)
yarn dev:server

# Or run both frontend and server
yarn dev:all
```

The server starts on `http://localhost:3001`.

## 5. Configure via the UI

1. A bell icon appears in the dashboard header. Click it to open the notification settings panel.
2. Enter your **Chat ID** and enable notifications.
3. Click **Test** to verify a test message arrives in Telegram.
4. Add wallet addresses to monitor.

## 6. Alternatively, Configure via API

```bash
# Set config
curl -X PUT http://localhost:3001/api/config \
  -H 'Content-Type: application/json' \
  -d '{
    "wallets": [{"address": "0xYourWallet", "label": "Main", "enabled": true}],
    "telegram": {"chatId": "123456789", "enabled": true}
  }'

# Send test message
curl -X POST http://localhost:3001/api/telegram/test

# Check monitoring status
curl http://localhost:3001/api/status

# Force immediate state refresh (recompute zones now)
curl -X POST http://localhost:3001/api/status/refresh
```

Telegram bot commands:

- `/status` prints current loans plus a portfolio summary (average health factor, Net APY, total collateral, total debt, portfolio borrow power used, repay coverage in USD and %). Each loan row also includes the current borrow rate percentage and utilization percentage when available. Morpho Blue market collateral is risk collateral only, so it does not add market supply APY to carry.
- `/status` prints each loan with its human-readable market name; Morpho entries show labels like `morpho_cbBTC_USDC` instead of raw market IDs.
- `/refresh` refreshes monitor state first, then prints the same enriched status output.
- `/watchdog` prints watchdog mode, layer-1 thresholds, pre-rescue state, `preRescueTriggerHF`, configured rescue/vault-withdraw contracts, and recent watchdog actions.
- `/help` prints all available commands.

The server automatically syncs this command menu to Telegram on startup using `setMyCommands`, so Telegram's slash-command list stays aligned with the backend handlers.

## Health Factor Zones

| Zone     | HF Range   | Action                           |
| -------- | ---------- | -------------------------------- |
| Safe     | > 2.2      | No action                        |
| Comfort  | 1.9 – 2.2  | Monitor routinely                |
| Watch    | 1.6 – 1.9  | Monitor closely                  |
| Alert    | 1.3 – 1.6  | Prepare to act                   |
| Action   | 1.15 – 1.3 | Repay immediately                |
| Critical | < 1.15     | Emergency repay / add collateral |

Zone thresholds are configurable via the UI settings panel or the `PUT /api/config` endpoint.
For the open-ended top zone (`safe`), `maxHF` may be sent as `null` in JSON and is normalized to `Infinity` by the backend.

## Anti-Spam Rules

- Notifications fire on **zone transitions only** — no repeats for the same zone.
- **Worsening zones** notify immediately (e.g. Comfort to Watch, Watch to Alert).
- **Critical zone** bypasses debounce — instant notification.
- Loan-specific alerts, reminders, recoveries, all-clear messages, and watchdog notices include the current borrow rate percentage for that loan.
- In **Server settings → Borrow Rate Alerts**, set **Alert threshold (%)** (default **4.2%**). Enter `5.25` for 5.25%. The setting saves when you leave the field. The monitor checks each loan’s weighted borrow rate against it on the next poll, subject to the alert cooldown.
- Watchdog dry-run/live notices and action logs include projected HF from the rescue contract preview; regular status and zone alerts only show current HF.
- Pre-rescue dry-run/live notices show the current HF buffer band and the Morpho vault withdrawal amount when the watchdog plans to move debt-token liquidity from a vault into the monitored wallet.
- Other zone transitions require **2 consecutive checks** (~10 min) before alerting.
- **Recovery** sends a single message, then a 30-minute cooldown.
- If stuck in a non-safe zone for 30+ minutes, a **reminder** is sent with a human-readable elapsed duration (e.g. `2h 40m ago`).
- An **"All clear"** message is sent when returning to Safe.

## Docker

```bash
docker compose up --build
```

This starts both the frontend (port 80) and the monitor server (port 3001). The server reads environment variables from the project root `.env` and persists alert configuration to a Docker volume.

## API Reference

| Method | Path                  | Purpose                                                 |
| ------ | --------------------- | ------------------------------------------------------- |
| `GET`  | `/api/config`         | Get current alert configuration                         |
| `PUT`  | `/api/config`         | Update alert configuration                              |
| `POST` | `/api/telegram/test`  | Send test message                                       |
| `GET`  | `/api/status`         | Current monitoring state per loan                       |
| `POST` | `/api/status/refresh` | Force immediate monitor refresh and return latest state |
| `GET`  | `/api/health`         | Health check                                            |
