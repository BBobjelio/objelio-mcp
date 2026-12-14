# Objelio MCP Server – German real-estate listings for AI assistants

Objelio (https://www.objelio.de) is a German real-estate platform for apartments, houses and building plots **for sale**, listed by real estate agents. This remote MCP server lets AI assistants such as Claude or ChatGPT search Objelio listings, compare them and estimate purchase costs.

- **Remote server (Streamable HTTP):** `https://www.objelio.de/mcp`
- **Authentication:** none (read-only, no personal data)
- **Official MCP Registry:** `de.objelio/immobiliensuche`
- **Docs (German):** https://www.objelio.de/ki-assistenten

Listings for sale only, no rentals. Coverage: Germany, with a focus on Hamburg and Paderborn.

## Tools

| Tool | What it does |
|---|---|
| `search_listings` | Find apartments, houses and plots for sale by place, price, size, rooms and features (free text or filters) |
| `get_listing` | Key details of one listing with a link to its listing page and the contact form for the agent |
| `compare_listings` | Two or three listings side by side |
| `explain_criteria` | Shows how a search request is understood |
| `calculate_purchase_costs` | Estimate of purchase costs (transfer tax, notary, land register, broker commission) |
| `calculate_affordable_price` | Estimate of an affordable purchase price from equity and monthly rate |
| `get_search_alert_link` | Link to subscribe to new matching listings by e-mail |

Estimates are not financial advice. Inquiries go to the agent through the listing page on objelio.de; the server does not handle contact details.

## Connect

**Claude:** Settings → Connectors → Add custom connector → URL `https://www.objelio.de/mcp`

**Any MCP client (config):**

```json
{
  "mcpServers": {
    "objelio": {
      "type": "http",
      "url": "https://www.objelio.de/mcp"
    }
  }
}
```

## Example prompts

- "Find a 3-room apartment for sale in Hamburg-Eimsbüttel up to 600,000 €."
- "Compare these two houses near Paderborn and estimate the purchase costs."
- "Wohnung mit Balkon in Hamburg bis 400.000 € kaufen – was gibt es?"

---

Objelio · Bastian Benteler Immobilienservice · Krukenhorst 12, 33161 Hövelhof, Germany · https://www.objelio.de
This repository only describes the public server; the server itself is operated by Objelio.
