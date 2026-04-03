# WhatsApp Messaging via Evolution API

Use this skill to send WhatsApp messages using Evolution API.

## Base URL
https://evolution.planeaapp.com

## Authentication
All requests require the header:
- `apikey: evolution_api_key_aqui`

## Send a Text Message

**Endpoint:** POST /message/sendText/Ron

**Body:**
```json
{
  "number": "521XXXXXXXXXX",
  "text": "Your message here"
}
```

**Example:**
```bash
curl -X POST https://evolution.planeaapp.com/message/sendText/Ron \
  -H "apikey: evolution_api_key_aqui" \
  -H "Content-Type: application/json" \
  -d '{"number": "5215664077387", "text": "Hello from Paperclip!"}'
```

## Number Format
- Always use country code + number
- Mexico: 52 + 10 digits = 5215664077387
- No spaces, dashes or plus sign
