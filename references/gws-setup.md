# Google Workspace CLI Setup for Accounting

The [Google Workspace CLI (gws)](https://github.com/googleworkspace/cli) is used to search Gmail for invoices and download PDF attachments programmatically.

## Installation

```bash
npm install -g @googleworkspace/cli
```

Or build from source:

```bash
cargo install --git https://github.com/googleworkspace/cli --locked
```

## Authentication

### Option A: With gcloud installed

```bash
gws auth setup     # creates Cloud project, enables APIs
gws auth login -s gmail
```

### Option B: Manual OAuth setup

1. Open [Google Cloud Console](https://console.cloud.google.com)
2. Create a project (or use existing)
3. Enable the Gmail API
4. Create OAuth credentials → **Desktop app** type
5. Download `client_secret.json` to `~/.config/gws/`
6. Add your email as a test user in the OAuth consent screen
7. Run `gws auth login`

### Scope selection

For accounting automation, only Gmail is needed:

```bash
gws auth login -s gmail
```

For unverified apps (testing mode), limit to ~25 scopes to avoid consent errors.

## Common Gmail Commands

### Search for invoices

```bash
gws gmail users messages list --params '{"userId":"me","q":"vendor invoice 2025"}'
```

### Get full message with parts

```bash
gws gmail users messages get --params '{"userId":"me","id":"MSG_ID","format":"full"}'
```

### Download attachment

```bash
gws gmail users messages attachments get \
  --params '{"userId":"me","messageId":"MSG_ID","id":"ATTACHMENT_ID"}'
```

The response `data` field is URL-safe base64. Decode:

```python
import base64

data = response_data.replace('-', '+').replace('_', '/')
padding = 4 - len(data) % 4
if padding != 4:
    data += '=' * padding
pdf_bytes = base64.b64decode(data)
```

## Useful Search Queries

| Purpose | Query |
|---------|-------|
| Vendor invoices | `"vendor name" invoice` |
| Receipts | `"Your receipt from Vendor"` |
| By date range | `after:2025/01/01 before:2025/12/31 "invoice"` |
| With attachments | `has:attachment filename:pdf "invoice"` |
