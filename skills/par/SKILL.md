---
name: par
description: Manage shared expenses, bill splits, monthly budgets, recurring bills, tax buckets, and 2-step settlements in Par (usepar.app) via its remote MCP server or REST webhooks.
---

# Par Agent Skill

**Par** (`https://usepar.app`) is a shared expense-splitting, monthly budgeting, and tax-tracking web app and PWA for couples, roommates, and group trips.

## Endpoints

- **Remote MCP Server (Streamable HTTP JSON-RPC 2.0):** `https://usepar.app/mcp`
- **Official MCP Registry:** `app.usepar/par`
- **Simple Expense Webhook:** `POST https://usepar.app/api/agent/ingest`
- **Natural-Language Quick-Log:** `POST https://usepar.app/api/ai/quick-log` (body: `{"text": "Dinner 64 paid by Alex"}`)
- **Full Onboarding Prompt:** `https://usepar.app/prompt.md`
- **Create Agent Token:** `https://usepar.app/dashboard/settings?tab=ai#settings-agents`

## Authentication (Par Plus)

1. Remote MCP and private agent tokens (`par_agt_*`) are included on **Par Plus** ($4/month or $36/year, covering everyone in every group the subscriber owns).
2. Ask the user to sign in at `https://usepar.app/signup` (or `https://usepar.app/login`), open **Settings → AI & assistants → Bring your AI agent (MCP & Siri)**, and click **Create key** (select **Can view & add expenses**).
3. Send the token on every MCP or REST request as:
   `Authorization: Bearer par_agt_...`
4. Never print, echo, or commit `par_agt_*` tokens.

### Sample `mcp.json` (Claude Code, Cursor, Windsurf, Antigravity)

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

## Available MCP Tools (`POST https://usepar.app/mcp`, 11 tools)

- `par_list_groups` — List all Par groups this account belongs to (IDs, names, currencies, plans, and default group).
- `par_get_balance` — Check net balances, minimum-transfer settlement list, and pending 2-step settlements.
- `par_search_expenses` — Filter expenses by keyword, date range (`dateFrom`, `dateTo`), category, or tax flag.
- `par_get_budgets` — Inspect monthly category budgets and project / tax-year totals.
- `par_add_member` — Add a spouse, roommate, or trip friend by name/email/Venmo handle and return their invite link.
- `par_upsert_category` — Create a category or set monthly budget caps and custom split percentages (e.g. `{"Alex": 60, "Sam": 40}`).
- `par_create_bucket` — Create a Project, Trip, Event, or Tax Year bucket with target budget and currency.
- `par_add_recurring_bill` — Schedule monthly, biweekly, quarterly, or annual bills (fixed auto-post or variable prompt).
- `par_log_expense` — Log a shared expense (supports `paidBy: "joint"` and optional `splitBps`).
- `par_import_expenses_batch` — Bulk-import up to 50 expenses in one call (ideal for Splitwise CSV migration).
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
