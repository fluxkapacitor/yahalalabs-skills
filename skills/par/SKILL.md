---
name: par
description: Manage shared expenses, receipt filing, Quick Splits, Pay Cards, monthly budgets, recurring bills, receipts vault, tax summaries, and 2-step settlements in Par (usepar.app) via its 22-tool remote MCP server or REST webhooks.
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
2. Ask the user to sign in at `https://usepar.app/signup` (or `https://usepar.app/login`), open **Settings → AI & assistants → Connect your AI assistant**, and click **Create access key** (select **Can view, log & edit**).
3. Send the token on every MCP or REST request as:
   `Authorization: Bearer par_agt_...`
4. Never print, echo, or commit `par_agt_*` tokens.

### Sample `mcp.json` (Claude, ChatGPT, Gemini, Cursor, Windsurf, Antigravity & any MCP client)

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

## Available MCP Tools (`POST https://usepar.app/mcp`, 22 tools — v1.4.2)

All 22 tools publish MCP `2025-06-18` `annotations` (`title`, `readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`).

### Read Tools (9)
- `par_list_groups` — List all Par groups this account belongs to (IDs, names, currencies, plans, saved split presets, and default group).
- `par_get_balance` — Check live net balances, remaining minimum-transfer settlement list (after pending payments), confirmed-only transfers, pending 2-step settlements awaiting confirmation, members, and saved split presets for the active group.
- `par_search_expenses` — Filter expenses and refunds by keyword, date range (`dateFrom`, `dateTo`), category, folder (`bucketName`), `entryType` (`expense` or `refund`), tax flag, or `missingReceiptOnly` (returns `attachmentCount`, `notes`, `taxCategory`, `splitType`, `source`, and `canVoid`; totals net refunds).
- `par_get_budgets` — Inspect monthly category budgets (net of refunds; hides `$0` archived seasonal categories unless `includeArchived: true`) and project / tax-year totals.
- `par_get_tax_summary` — Inspect tax-year deductible totals, linked vs. missing receipt counts & items (plus category & member-share CPA rollups on Plus-covered groups).
- `par_search_receipts` — Full-text search across the group's Receipts & Invoices Vault (filename, merchant, notes, OCR text, tax year) returning metadata and linked expenses.
- `par_list_recurring_bills` — List active (or paused via `includeInactive: true`) recurring bills, amounts, due dates, frequencies, auto-post settings, payers, splits, and categories.
- `par_list_quick_splits` — List active (or past) one-off Quick Split dinner tabs, totals, diner claims, and payment progress.
- `par_get_pay_card` — Return the account's public Pay Card URL (`usepar.app/pay/<handle>`, optionally prefilled with `amountDollars` and `note`) and enabled public payment rails.

### Write Tools (13)
- `par_log_expense` — Log a shared expense or partial/full refund (`entryType: "refund"`, optional `parentExpenseId`, `currency` with ECB FX conversion, `paidBy: "joint"`, `splitPresetName` / `splitPercentages` / `splitBps`, `taxCategory`, `idempotencyKey`, and 48-hour duplicate protection with optional `force: true`).
- `par_update_expense` — Fix typos or update an active expense's description, amount (proportionally re-prorating splits), currency/FX, date, payer, category, folder, split, tax flag/category, or notes with full before/after audit snapshots.
- `par_void_expense` — Soft-delete (undo) a mistaken expense or refund logged by **this exact agent token** only (1-click restorable in Par; never affects manual UI entries or other members' entries).
- `par_attach_receipt` — Upload a JPG/PNG/WebP/HEIC/PDF receipt (`contentBase64` <= 5 MB + `filename` + `contentType`) or link an existing Vault `attachmentId` onto an `expenseId` so `par_get_tax_summary` clears missing-receipt flags.
- `par_add_member` — Add a spouse, roommate, or trip friend by name/email/Venmo handle—or send a targeted 1-tap invite by exact Par `@handle`—and return their invite link.
- `par_upsert_category` — Create a category, set monthly budget caps and custom split percentages (e.g. `{"Alex": 60, "Sam": 40}`), or archive/restore seasonal categories via `archived: true/false`.
- `par_create_bucket` — Create a Trip, Project, Tax Year, or General folder (`trip`, `project`, `tax`, `general`) with target budget and currency.
- `par_add_recurring_bill` — Schedule monthly, biweekly, quarterly, or annual bills (fixed auto-post or variable prompt, optional `bucketName`, `remindDaysBefore`, and custom splits; call `par_list_recurring_bills` first to avoid duplicates).
- `par_update_recurring_bill` — Update an existing recurring bill's amount, due date, cadence, variable flag, auto-post setting, payer, category, folder, split, or pause/resume via `active: false/true`.
- `par_post_recurring_bill` — Log the current cycle of a due fixed or variable recurring bill as a linked ledger expense and automatically advance `nextDueDate`.
- `par_import_expenses_batch` — Bulk-import up to 50 expenses or refunds (`entryType: "expense" | "refund"`, with optional per-item `groupName` routing) in one call (ideal for Splitwise CSV or credit card statement migration).
- `par_create_quick_split` — Launch a live shareable `usepar.app/r/<token>` Quick Split check from itemized dishes, tax, tip, and optional diners (uses public payment rails only; Zelle & Apple Cash stay private).
- `par_initiate_settlement` — Create a `pending` 2-step settlement draft across Venmo, Cash App, PayPal, Zelle, Apple Cash, Wise, or Bank/ACH (updates live balance as Pending confirmation while awaiting recipient confirmation in Par).

## Recommended Onboarding Playbook

1. Call `par_list_groups`, `par_get_balance`, and `par_get_budgets` to inspect the user's groups and active ledger.
2. Ask who they are splitting with, any custom split rules (e.g. 60/40 for rent or household costs), monthly category budgets, and recurring bills.
3. Call `par_add_member`, `par_upsert_category`, `par_create_bucket`, and `par_add_recurring_bill` (after checking `par_list_recurring_bills`) to configure the ledger.
4. If they paste a Splitwise CSV or recent charges, import them with `par_import_expenses_batch`; if they send a receipt photo/PDF, log the expense and attach the receipt with `par_attach_receipt`.
5. Summarize what was configured and share any invite links generated for group members.

## Safety Guardrails

- Confirm amounts, split participants, and payers before logging large expenses, updating bills, or initiating settlements.
- Confirming 2-step settlements, deleting groups or members, purging receipts, billing, and Monthly Close stay human-only in the Par app.
- Use `par_void_expense` only to undo mistakes created by your own agent token; use `par_update_expense` to fix typos without muddying the ledger.
- Never print or exfiltrate `par_agt_*` tokens or personal financial data outside the user's session.
