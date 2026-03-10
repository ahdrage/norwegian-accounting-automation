# Norwegian Accounting Automation

AI agent skill for automating Norwegian small business accounting with:

- `Fiken` API
- `Folio` API
- `Google Workspace CLI (gws)` for Gmail invoice search

The skill is designed for workflows such as:

- searching Gmail for invoices and receipts
- downloading PDF attachments
- matching Folio card transactions to invoices
- uploading attachments to Folio events
- marking Folio events complete
- creating purchases and sales in Fiken
- handling Norwegian VAT / MVA patterns for SaaS, local VAT, and foreign goods
- reconciling card charges and payment-service settlements

The actual agent instructions live in `SKILL.md`. This `README.md` is for humans browsing the GitHub repo.

## Install

Install from GitHub with:

```bash
npx skills add https://github.com/ahdrage/norwegian-accounting-automation
```

If you want to install it manually as a personal skill:

```bash
mkdir -p ~/.cursor/skills
cd ~/.cursor/skills
git clone https://github.com/ahdrage/norwegian-accounting-automation.git
```

Depending on your agent setup, the installer may place the skill in a shared location such as `~/.agents/skills/`.

## Requirements

You will typically want:

- a `Fiken` API token
- a `Folio` API token
- `gws` installed and authenticated for Gmail access

Install `gws`:

```bash
npm install -g @googleworkspace/cli
gws auth setup
gws auth login -s gmail
```

The repo includes more setup details in:

- `SKILL.md`
- `references/gws-setup.md`
- `references/api-reference.md`
- `references/automation-patterns.md`

## What The Skill Covers

- booking expenses in Fiken with the correct payment account
- attaching PDFs to Fiken purchases
- fetching and filtering Folio events
- uploading raw-binary PDF attachments to Folio
- marking Folio events complete
- creating Fiken sales for settlement-based flows
- batch classification and booking of card charges
- deduplication strategies when multiple transactions have the same date and amount

## Example Prompts

Try prompts like:

- `Help me automate accounting with Folio and Fiken`
- `Use Gmail, Folio, and Fiken to process invoices automatically`
- `How should I book Folio card charges in Fiken?`
- `Create a workflow for matching email invoices to card transactions`
- `How do I handle Norwegian VAT for SaaS and foreign goods in Fiken?`

## Notes

- This skill is a practical automation guide, not accounting or legal advice.
- Always review generated bookings before using them in production accounting.
- Fiken and Folio API behavior can change over time, so verify critical flows against the current API docs.
