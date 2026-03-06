# WhatsApp IPN Bridge – MENA

> An open-source **n8n orchestration template** that bridges the **Meta WhatsApp Cloud API** with the **Central Bank of Egypt's Instant Payment Network (IPN)** via **Paymob**, with built-in compliance for the **Egyptian Personal Data Protection Law (PDPL – Law No. 151/2020)**.

---

## Architecture Overview

```
┌──────────────┐      ┌─────────────┐      ┌──────────────┐      ┌─────────────┐
│  WhatsApp    │─────▶│   n8n        │─────▶│   Paymob     │─────▶│  CBE IPN    │
│  Cloud API   │◀─────│  Workflow    │◀─────│   Gateway    │◀─────│  Network    │
│  (Meta)      │      │  Engine      │      │              │      │             │
└──────────────┘      └─────────────┘      └──────────────┘      └─────────────┘
     Webhook            Orchestration         Payment Auth         Settlement
     Trigger            & Routing             & Capture
```

## Key Features

- **WhatsApp-native payment initiation** – Customers trigger payments directly from WhatsApp conversations
- **Paymob integration** – Full auth-token lifecycle, payment-key generation, and card-tokenisation via Paymob Accept API
- **IPN settlement routing** – Routes transactions through the Central Bank of Egypt's Instant Payment Network for real-time settlement
- **n8n-first design** – Entire flow orchestrated as importable n8n workflows; no custom backend required
- **PDPL-compliant by default** – See compliance section below

## PDPL Compliance Framework

This template is designed with the **Egyptian Personal Data Protection Law (Law No. 151 of 2020)** at its core:

### Data Minimisation (Art. 2 & 3)
- Only the minimum required PII fields are collected: phone number (from WhatsApp context) and transaction amount
- No message content is stored or persisted beyond the active workflow execution

### Lawful Basis & Consent (Art. 4–6)
- Payment initiation requires explicit user action (sending a structured payment command)
- Template includes a consent-acknowledgement node that logs the user's affirmative action before proceeding

### Cross-Border Transfer Controls (Art. 14)
- All data processing occurs within the n8n instance; no data is forwarded to third-party analytics or logging services
- Paymob API calls are region-local (Egypt endpoint)
- Template does not transmit PII outside the EEA/MENA corridor without explicit configuration

### Data Subject Rights (Art. 7–12)
- Workflow includes a stub branch for handling data-deletion and data-access requests via WhatsApp keywords (`#mydata`, `#deleteme`)
- Responses are generated within the workflow and returned to the data subject via the same WhatsApp thread

### Security Measures (Art. 15)
- All API credentials are stored in n8n's encrypted credential store
- Webhook endpoints enforce HTTPS
- Paymob auth tokens are short-lived and never persisted to disk

### Data Protection Impact Assessment (Art. 16)
- A DPIA template is planned for `docs/dpia-template.md` in a future release

## Quick Start

### Prerequisites
- **n8n** ≥ 1.30 (self-hosted or n8n Cloud)
- **Paymob Accept** merchant account with API key
- **Meta WhatsApp Business** account with Cloud API access
- **Node.js** ≥ 18 (if self-hosting n8n)

### Installation

1. **Import the workflow** into your n8n instance:
   - Open n8n → Workflows → Import from File
   - Select `n8n-paymob-bridge.json`

2. **Configure credentials**:
   - Add your Paymob API key in n8n Credentials → HTTP Header Auth
   - Add your WhatsApp Cloud API token in n8n Credentials → HTTP Header Auth

3. **Set environment variables** (or hardcode in the workflow):
   ```
   PAYMOB_API_KEY=your_paymob_api_key
   PAYMOB_INTEGRATION_ID=your_integration_id
   WHATSAPP_VERIFY_TOKEN=your_verify_token
   WHATSAPP_ACCESS_TOKEN=your_access_token
   ```

4. **Activate the workflow** and point your WhatsApp webhook to the n8n webhook URL.

## Workflow Structure

| Node | Type | Purpose |
|------|------|---------|
| WhatsApp Webhook | Webhook Trigger | Receives incoming WhatsApp messages |
| Parse Message | Function | Extracts payment intent and amount |
| Consent Check | IF | Verifies user has acknowledged consent |
| Paymob Auth | HTTP Request | Authenticates with Paymob Accept API |
| Create Order | HTTP Request | Creates a Paymob order |
| Payment Key | HTTP Request | Generates a payment key for the transaction |
| Send Payment Link | HTTP Request | Sends payment link back via WhatsApp |
| IPN Callback | Webhook | Receives payment confirmation from Paymob/IPN |
| Confirmation Reply | HTTP Request | Sends confirmation message to user on WhatsApp |

## Roadmap

- [ ] Full Paymob order lifecycle (auth → capture → refund)
- [ ] Multi-currency support (EGP, SAR, AED)
- [ ] DPIA documentation template
- [ ] Meeza card support via IPN
- [ ] Arabic language support for WhatsApp responses
- [ ] Audit logging node for PDPL Article 15 compliance

## License

MIT License – see [LICENSE](LICENSE) for details.

## Disclaimer

This template is provided as-is for educational and development purposes. It is the deployer's responsibility to ensure full compliance with the Egyptian PDPL, CBE regulations, and Paymob's terms of service in production environments. This project is not affiliated with Meta, Paymob, or the Central Bank of Egypt.

---

**Built with** [n8n](https://n8n.io) | **Payments by** [Paymob](https://paymob.com) | **Messaging by** [Meta WhatsApp Cloud API](https://developers.facebook.com/docs/whatsapp/cloud-api)
