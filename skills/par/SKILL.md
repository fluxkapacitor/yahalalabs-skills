---
name: par
description: Manage shared expenses, Quick Splits, Pay Cards, monthly budgets, recurring bills, receipts vault, tax summaries, and 2-step settlements in Par (usepar.app) via its 16-tool remote MCP server or REST webhooks.
---

# Par Agent Skill

**Par** (`https://usepar.app`) is a shared expense-splitting, monthly budgeting, and tax-tracking web app and PWA for couples, roommates, and group trips.

## Endpoints

- **Remote MCP Server (Streamable HTTP JSON-RPC 2.0):** `https://usepar.app/mcp`
- **Official MCP Registry:** `app.usepar/par`
- **Simple Expense Webhook:** `POST https://usepar.app/api/agent/ingest`
- **Natural-Language Quick-Log:** `POST https://usepar.app/api/ai/quick-log` (body: `{"text": "Dinner 64 paid by Alex"}` or `{"text": "Target refund $18.50"}`)
- **Full Onboarding Prompt:** `https://usepar.app/prompt.md`
- **Create Agent Token:** `https://usepar.app/dashboard/settings?tab=ai#settings-agents`

## Authentication (Par Plus)

1. Remote MCP, private agent tokens (`par_agt_*`), BYOK, and the Personal Email Receipt Inbox are included on **Par Plus** ($4/month or $36/year) for the subscribing account (while shared AI capture quota, 2 GB vault, Monthly Close, and Tax-Year CPA Packets cover everyone in every group the subscriber owns).
2. Ask the user to sign in at `https://usepar.app/signup` (or `https://usepar.app/login`), open **Settings → AI & assistants → Bring your AI agent (MCP & Siri)**, and click **Create access key** (select **Can view & add expenses**).
3. Send the token on every MCP or REST request as:
   `Authorization: Bearer par_agt_...`
4. Never print, echo, or commit `par_agt_*` tokens.

### Sample `mcp.json` (Claude, Muse Code, Cursor, Windsurf, Antigravity & any MCP client)

```json
{
  "mcpServers": {
    "par": {
      "url": "https://usepar.app/mcp",
      "headers": {
        "Authorization": "Bearer par_agt_YOUR_TOKEN"
      }
    }
  }
}
```

## Available MCP Tools (`POST https://usepar.app/mcp`, 16 tools — v1.3.5)

### Read Tools (8)
- `par_list_groups` — List all Par groups this account belongs to (IDs, names, currencies, plans, saved split presets, and default group).
- `par_get_balance` — Check net balances, minimum-transfer settlement list, pending 2-step settlements, and saved split presets for the active group.
- `par_search_expenses` — Filter expenses and refunds by keyword, date range (`dateFrom`, `dateTo`), category, `entryType` (`expense` or `refund`), or tax flag (totals net refunds).
- `par_get_budgets` — Inspect monthly category budgets (net of refunds) and project / tax-year totals.
- `par_get_tax_summary` — Inspect tax-year deductible totals, linked vs. missing receipt counts & items (plus category & member-share CPA rollups on Plus-covered groups).
- `par_search_receipts` — Full-text search across the group's Receipts & Invoices Vault (filename, merchant, notes, OCR text, tax year) returning metadata and linked expenses.
- `par_list_quick_splits` — List active (or past) one-off Quick Split dinner tabs, totals, diner claims, and payment progress.
- `par_get_pay_card` — Return the account's public Pay Card URL (`usepar.app/pay/<handle>`, optionally prefilled with `amountDollars` and `note`) and enabled public payment rails.

### Write Tools (8)
- `par_add_member` — Add a spouse, roommate, or trip friend by name/email/Venmo handle—or send a targeted 1-tap invite by exact Par `@handle`—and return their invite link.
- `par_upsert_category` — Create a category or set monthly budget caps and custom split percentages (e.g. `{"Alex": 60, "Sam": 40}`).
- `par_create_bucket` — Create a Trip, Project, Tax Year, or General folder (`trip`, `project`, `tax`, `general`) with target budget and currency.
- `par_add_recurring_bill` — Schedule monthly, biweekly, quarterly, or annual bills (fixed auto-post or variable prompt).
- `par_log_expense` — Log a shared expense or refund (`entryType: "refund"`, optional `parentExpenseId`; supports `paidBy: "joint"` and optional `splitBps`).
- `par_import_expenses_batch` — Bulk-import up to 50 expenses or refunds (`entryType: "expense" | "refund"`, with optional per-item `groupName` routing) in one call (ideal for Splitwise CSV or credit card statement migration).
- `par_create_quick_split` — Launch a live shareable `usepar.app/r/<token>` Quick Split check from itemized dishes, tax, tip, and optional diners (uses public payment rails only; Zelle & Apple Cash stay private).
- `par_initiate_settlement` — Create a `pending` 2-step settlement draft across Venmo, Cash App, PayPal, Zelle, Apple Cash, Wise, or Bank/ACH (recipient must still confirm received in Par).

## Recommended Onboarding Playbook

1. Call `par_list_groups`, `par_get_balance`, and `par_get_budgets` to inspect the user's groups and active ledger.
2. Ask who they are splitting with, any custom split rules (e.g. 60/40 for rent or household costs), monthly category budgets, and recurring bills.
3. Call `par_add_member`, `par_upsert_category`, `par_create_bucket`, and `par_add_recurring_bill` to configure the ledger.
4. If they paste a Splitwise CSV or recent charges, import them with `par_import_expenses_batch`.
5. Summarize what was configured and share any invite links generated for group members.

## Safety Guardrails

- Confirm amounts, split participants, and payers before logging large expenses or initiating settlements.
- Never print or exfiltrate `par_agt_*` tokens or personal financial data outside the user's session.
