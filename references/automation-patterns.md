# Automation Patterns

## Batch Booking Card Charges

The most efficient automation: classify all card charges and book them in Fiken in one batch.

### Algorithm

```python
import json, subprocess, re, time

def classify_vendor(description):
    """Map card charge description to Fiken account and vendor name."""
    rules = [
        # (keyword_in_description, fiken_account, display_name)
        ('GOOGLE*ADS', '7321', 'Google Ads'),
        ('GOOGLE *ADS', '7321', 'Google Ads'),
        ('POSTNORD', '6100', 'PostNord'),
        # Add physical goods vendors with appropriate accounts:
        # ('VENDOR', '6800', 'Vendor Name'),   # office supplies
        # ('VENDOR', '1200', 'Vendor Name'),   # equipment
        # Default: SaaS/software
        ('MONGODB', '6553', 'MongoDB'),
        ('SHOPIFY', '6553', 'Shopify'),
        ('VERCEL', '6553', 'Vercel'),
        # ... add more vendors ...
    ]
    desc_upper = description.upper()
    for keyword, account, name in rules:
        if keyword.upper() in desc_upper:
            return account, name
    return '6553', 'Unknown'

def extract_currency(event):
    """
    Prefer structured Folio fields when present.
    Fall back to parsing transactions[].description.
    """
    card_auth = event.get('cardAuthorization') or {}
    if card_auth.get('currency'):
        return card_auth['currency']

    transactions = event.get('transactions') or []
    description = transactions[0].get('description', '') if transactions else ''
    match = re.match(r'\*\d{4}\s+\d{2}\.\d{2}\s+([A-Z]{3})\s+', description)
    if match:
        return match.group(1)
    return 'NOK'

def get_vat_type(event, account):
    """Determine VAT type from event data and target account."""
    currency = extract_currency(event)
    if currency == 'NOK':
        return 'HIGH', True
    if account in ('6800', '1200'):
        return 'NONE', False
    return 'HIGH_FOREIGN_SERVICE_DEDUCTIBLE', False
```

### Deduplication

Match existing Fiken purchases against Folio charges by `(date, amount_in_øre)`:

```python
from collections import defaultdict

booked = defaultdict(int)
for purchase in existing_fiken_purchases:
    for payment in purchase.get('payments', []):
        if payment['account'] == CARD_PAYMENT_ACCOUNT:
            booked[(purchase['date'], payment['amount'])] += 1

# When processing a charge:
key = (booking_date, amount_ore)
if booked[key] > 0:
    booked[key] -= 1  # consume one match
    continue  # skip, already booked
```

Use counting (not a simple set) to handle multiple charges with identical date and amount (e.g. multiple shipping charges on the same day).

### Rate Limiting

Add `time.sleep(0.15)` between Fiken API calls to avoid rate limits. For large batches (100+ items), print progress every 20 items.

## Gmail Invoice Processing

### Pattern: Search → Download → Upload → Mark Complete

```python
def process_gmail_invoices(vendor_query, folio_keyword):
    """
    1. Search Gmail for vendor invoices
    2. Download PDF attachments
    3. Match to Folio events by date/amount
    4. Upload PDFs to matching Folio events
    5. Mark Folio events as complete
    """
    # Search Gmail
    messages = gws_search(vendor_query)
    
    for msg in messages:
        # Get message details and find PDF attachment
        parts = get_message_parts(msg['id'])
        pdf_part = find_pdf_attachment(parts)
        if not pdf_part:
            continue
        
        # Download and decode attachment
        attachment = download_attachment(msg['id'], pdf_part['attachmentId'])
        pdf_bytes = decode_urlsafe_base64(attachment['data'])
        
        # Extract date from email headers
        date = extract_date(msg)
        
        # Find matching Folio event
        event = find_folio_event(folio_keyword, date)
        if not event:
            continue
        
        # Upload to Folio and mark complete
        upload_to_folio(event['id'], pdf_bytes, filename)
        complete_folio_event(event['id'])
```

### Matching Strategies

**By date:** Match invoice date to Folio `bookingDate` (allow ±3 day tolerance for foreign transactions).

**By amount:** When dates are ambiguous, match on the NOK amount. For foreign invoices, parse the foreign amount from the PDF and, if needed, from structured Folio fields or `transactions[].description`.

**By both:** For best accuracy, match on both date proximity AND amount.

## Vipps Settlement Processing

For Vipps accounts that auto-import into Fiken, no action needed.

For manual Vipps accounts, parse the settlement CSV and create one `external_invoice` per settlement:

```python
# Parse settlement-report.csv
# SettlementInfo lines: date, ID, gross, fee, net, num_transactions
for settlement in settlements:
    gross_ore = round(float(settlement['gross']) * 100)
    net_ore = round(gross_ore / 1.25)
    vat_ore = gross_ore - net_ore
    
    sale = {
        'date': settlement['date'],
        'kind': 'external_invoice',
        'currency': 'NOK',
        'lines': [{
            'description': f"Settlement {settlement['id']}",
            'netPrice': net_ore,
            'vat': vat_ore,
            'account': '3000',
            'vatType': 'HIGH'
        }],
        'customerId': VIPPS_CUSTOMER_ID,
        'paid': True,
        'totalPaid': gross_ore,
        'paymentAccount': VIPPS_PAYMENT_ACCOUNT,
        'paymentDate': settlement['date']
    }
    create_fiken_sale(sale)
```

## Error Handling

### Common Fiken API errors

| HTTP Code | Cause | Fix |
|-----------|-------|-----|
| 400 | Invalid VAT type for account | Check error message for valid VAT codes |
| 400 | Missing `totalPaid` | Add `totalPaid` field when `paid: true` |
| 401 | Bad/expired token | Refresh API key |
| 405 | DELETE not supported | Use Fiken UI for deletions |

### Common Folio API errors

| HTTP Code | Cause | Fix |
|-----------|-------|-----|
| 500 | Used multipart/form-data for attachment | Use raw binary body instead |
| 202 | Not an error — this is success for `/complete` | Accept 200-204 as success |

### Unicode issues

Fiken API may return non-UTF-8 bytes in error messages (Norwegian characters). Use `errors='replace'` when decoding:

```python
output = response.stdout.decode('utf-8', errors='replace')
```
