# QuickBooks Online MCP server by LedgerHand

LedgerHand lets your AI assistant work in QuickBooks Online. It has more than 200 tools to look up, create, edit, send, void and delete records, and to run about 20 standard reports.

It works with ChatGPT, Claude, Grok, Muse, Cursor, Codex, Gemini and any other assistant that supports remote MCP with OAuth. You can connect QuickBooks Online companies in the US, Canada, the UK and Australia.

LedgerHand is a hosted, paid service, so there's nothing to install. This repository has the setup instructions. The source code isn't here.

## Connect your assistant

| | |
| --- | --- |
| Server URL | `https://ledgerhand.com/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth, in your browser |

Paste this into your assistant:

```text
Help me connect this assistant to LedgerHand so I can work with my QuickBooks companies.

Server: https://ledgerhand.com/mcp
Transport: Streamable HTTP. Authentication: OAuth.
Setup guide: https://ledgerhand.com/mcp-setup

If you can configure MCP connections in this environment, add LedgerHand to my user configuration and start authorization. Otherwise, consult current official documentation for this application and guide me through connecting it. Ask which application I am using if needed.

Use my existing LedgerHand account or invitation. Let me sign in with my email code and approve access in the browser. After I approve, verify the connection by reading a company profile.
```

If your app reads a JSON config file, add this instead:

```json
{
  "mcpServers": {
    "ledgerhand": {
      "type": "http",
      "url": "https://ledgerhand.com/mcp"
    }
  }
}
```

Your browser opens for sign-in. New users create a workspace, pay for a license and connect QuickBooks there. Then you choose which companies the assistant can use, and whether it can edit or only read.

## What to ask first

Start with read-only access and questions you already know the answer to.

- "What's the company name in QuickBooks?"
- "Which invoices are overdue, and how much is left on each?"
- "My reconciliation is off by $0.34. Can you find it?"
- "Which expense accounts rose the most from October to November, and why?"

With edit access:

- "Enter the bills in these PDFs. Skip any bill number that's already in QuickBooks."
- "Move these 11 expenses out of Uncategorized Expense to the accounts you found."
- "Post this month's entries from my prepaid expense schedule."

## What it can work with

| Area | Records |
| --- | --- |
| Sales | Invoices, estimates, sales receipts, customer payments, credit memos, refunds |
| Purchases | Bills, bill payments, expenses, checks, purchase orders, vendor credits, credit card payments |
| Accounting | Journal entries, recurring transactions, deposits, transfers, budgets, inventory adjustments, accounts, classes, locations |
| Lists | Customers, vendors, employees, products and services, terms, payment methods |
| Reports | Profit and loss, balance sheet, cash flow, trial balance, general ledger, aging, sales, inventory |

It can attach receipts and statements to transactions, and work across several companies in one request.

## Price

$19 USD per QuickBooks company per month, with unlimited team members. You bring your own AI assistant.

## More

- [How the MCP server works](https://ledgerhand.com/quickbooks-mcp)
- [LedgerHand compared with Intuit's plugins and MCP server](https://ledgerhand.com/compare/ledgerhand-vs-intuit-quickbooks-mcp)
- [A first request for each assistant](https://ledgerhand.com/quickbooks-ai-assistants)
- [QuickBooks Online guides](https://ledgerhand.com/llms.txt)
- [Security](https://ledgerhand.com/security)

Questions or problems? Email [support@ledgerhand.com](mailto:support@ledgerhand.com).

LedgerHand is a service by Cube LLC. QuickBooks is a trademark of Intuit Inc.
