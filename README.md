# Message Timing Insights

Privacy-first analytics for **message timestamps you own or are authorized to access**. It reports neutral timing statistics (delivery, read, reaction and reply intervals) and never claims anything about a person's attention, activity, screen state or intent.

**Supported data sources**
1. The official WhatsApp Business Cloud API (webhooks to your own server), or
2. CSV/JSON files you upload (a demo dataset is built in).

**Not supported:** WhatsApp Web scraping, QR-code login, online/last-seen detection, device or screen monitoring, or unofficial integrations.

## Quick start

Requirements: Node.js 20.12 or newer.

```bash
npm test
npm start
```

Open http://localhost:3000, accept the privacy notice, and load the demo data. The browser app stores imported data locally in browser storage. Chart.js is bundled for offline use.

## Definitions

| Metric | Measured |
|---|---|
| Delivery delay | sent → delivered |
| Read delay | delivered → read (falls back to sent) |
| Reply delay | read → reply (falls back to delivered, then sent) |
| Reaction delay | read → reaction (same fallbacks) |

Fallbacks are shown in Timeline notes. Out-of-order timestamps are flagged and excluded. Missing data is shown as unavailable.

## Import format

Required columns: `conversation_id, message_id, direction, sent_at`. Optional: `participant_label, delivered_at, read_at, reaction_at, replied_at, reaction_type`.

`direction` is `incoming` or `outgoing`. Timestamps are ISO 8601 with offset or Unix seconds; timestamps without an offset are treated as UTC. Maximum import size: 5 MB / 20,000 rows. Invalid files are rejected with row-numbered errors. Samples are in `public/sample-data/`.

## Optional WhatsApp Business Cloud API backend

The backend is optional and only supports the official Business Cloud API. Configure credentials locally in an untracked `.env` file using `.env.example` as a template. Never commit real credentials.

The server validates Meta webhook signatures, rate-limits webhook/API routes, limits request size, encrypts stored data with AES-256-GCM, and requires bearer-token authorization for read/delete endpoints. Deploy only behind HTTPS and configure the webhook with your own Meta app credentials and business phone number ID.

Cloud API limitations: status events apply to supported messages sent through the business API; read status depends on recipient read receipts; replies are matched only when WhatsApp's reply-to-message context is provided; there is no historical backfill before subscription. This is not a connector for a personal WhatsApp Messenger account.

## Android APK

The repository includes a GitHub Actions workflow at `.github/workflows/build-apk.yml`. After the complete source tree and workflow are pushed to `main`, GitHub Actions builds a debug APK and uploads it as the `message-timing-insights-debug-apk` artifact. A debug APK is for sideloading, not Play Store release.

## Privacy and interpretation

Use only data you own or are authorized to access, with any required consent. Timing patterns cannot prove intent, attention, screen state, emotional state, or whether someone is ignoring a message.
