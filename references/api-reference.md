# Fiken & Folio API Reference

## Fiken API

**Base URL:** `https://api.fiken.no/api/v2`
**Auth:** `Authorization: Bearer {token}`
**Docs:** https://api.fiken.no/api/v2/docs

### Key Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/companies` | List companies (get your slug) |
| GET | `/companies/{slug}/purchases?page=N&pageSize=100` | List purchases (paginated) |
| POST | `/companies/{slug}/purchases` | Create a purchase |
| POST | `/companies/{slug}/purchases/{id}/attachments` | Attach PDF to purchase |
| GET | `/companies/{slug}/sales` | List sales |
| POST | `/companies/{slug}/sales` | Create a sale |
| POST | `/companies/{slug}/sales/{id}/payments` | Register payment on sale |
| GET | `/companies/{slug}/invoices?settled=false` | List unsettled invoices |
| GET | `/companies/{slug}/contacts` | List contacts |
| GET | `/companies/{slug}/accounts?fromAccount=N&toAccount=N` | Chart of accounts |
| GET | `/companies/{slug}/bankAccounts` | List bank/payment accounts |

### Pagination

- Max **100 results per page** (even if you request more)
- Response headers: `fiken-api-page-count`, `fiken-api-result-count`, `fiken-api-page`, `fiken-api-page-size`
- Pages are 0-indexed
- Default sort is by date ascending

### Purchase Creation

```json
{
  "date": "2025-01-02",
  "kind": "cash_purchase",
  "currency": "NOK",
  "paid": true,
  "lines": [{
    "description": "Description here",
    "account": "6553",
    "netPrice": 36970,
    "vat": 0,
    "vatType": "HIGH_FOREIGN_SERVICE_DEDUCTIBLE"
  }],
  "paymentAccount": "1920:10003",
  "paymentDate": "2025-01-02"
}
```

- `netPrice` and `vat` are in øre (1 NOK = 100 øre)
- For `HIGH` VAT: `netPrice = round(gross / 1.25)`, `vat = gross - netPrice`
- For foreign services: `netPrice = full_amount`, `vat = 0`
- `kind`: `cash_purchase` for paid expenses
- `purchaseId` is returned in the `Location` header, not the body

### Sale Creation

```json
{
  "date": "2025-11-06",
  "kind": "external_invoice",
  "currency": "NOK",
  "lines": [{
    "description": "Sale description",
    "netPrice": 159920,
    "vat": 39980,
    "account": "3000",
    "vatType": "HIGH"
  }],
  "customerId": 12345678,
  "paid": true,
  "totalPaid": 199900,
  "paymentAccount": "1960:10002",
  "paymentDate": "2025-11-06"
}
```

- `totalPaid` is **required** when `paid: true` for NOK sales
- `customerId`: numeric ID from the contacts endpoint

### Gotchas

- **No DELETE on purchases/sales** — returns 405. Must delete in the Fiken UI.
- **bankAccounts** endpoint is camelCase, not `bank-accounts`
- **VAT type validation is per-account.** `HIGH_FOREIGN_SERVICE_DEDUCTIBLE` only works on certain accounts (e.g. `6553`). The error message lists valid VAT codes for the account.
- **Amounts always in øre.** 438.00 NOK = `43800`.
- **Purchase ID** is in the `Location` response header, not the JSON body.
- **`journal-entries` endpoint** returns 404 — use `transactions` instead.

---

## Folio API

**Base URL:** `https://api.folio.no/v2`
**Auth:** `Authorization: Bearer {token}`
**Docs:** https://dev.api.folio.no/v2/api

### Key Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/events?startDate=...&endDate=...` | List events for a date range |
| POST | `/events/{id}/attachments` | Upload attachment |
| POST | `/events/{id}/complete` | Mark as done |
| DELETE | `/events/{id}/complete` | Unmark completion |
| GET | `/categories/{id}` | Get category details |

### Event Structure

This is a simplified operational example, not the full canonical schema:

```json
{
  "id": "event-uuid",
  "amount": { "amount": -199.00, "currency": "NOK" },
  "cardAuthorization": {
    "merchantName": "VENDOR NAME"
  },
  "transactions": [{
    "description": "*9113 01.02 USD 20.00 VENDOR NAME Kurs: 10.5432",
    "bookingDate": "2025-02-03"
  }],
  "complete": false,
  "attachments": []
}
```

- Outgoing charges have negative `amount`
- Card charges start with `*NNNN` (last 4 digits)
- Description contains: card number, date, currency, foreign amount, vendor name, exchange rate

### Attachment Upload

Must use **raw binary body** with explicit headers:

```bash
curl -X POST "https://api.folio.no/v2/events/{id}/attachments" \
  -H "Authorization: Bearer $FOLIO_API_KEY" \
  -H "Content-Type: application/pdf" \
  -H 'Content-Disposition: attachment; filename="Invoice.pdf"' \
  --data-binary @/path/to/file.pdf
```

Using `multipart/form-data` returns HTTP 500.

### Gotchas

- **No PATCH/PUT on events.** Cannot set `ledgerCategory` via API — must use the Folio app.
- **Complete** returns HTTP 202 (Accepted), not 200. Accept 200/201/202/204 as success.
- **No search parameter on `/events` in the v2 REST API.** Fetch by date range and filter locally.
- **Prefer structured fields** such as `cardAuthorization.merchantName` when available. Use `transactions[].description` as a fallback parsing source.
- **Split large date ranges** into smaller windows for operational robustness and easier retries.
- **Folio → Fiken sync:** Folio pushes bank movements to Fiken's "Superføring" page. Creating purchases/sales in Fiken with the matching `paymentAccount` auto-reconciles these bank lines.
