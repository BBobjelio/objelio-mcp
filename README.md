# Objelio MCP server: German real estate for sale

[![Objelio Immobiliensuche MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/de.objelio/immobiliensuche/badges/score.svg)](https://glama.ai/mcp/connectors/de.objelio/immobiliensuche)

Remote MCP server of [Objelio](https://www.objelio.de), a German property platform. It lets AI assistants (Claude, ChatGPT, Le Chat and any other MCP client) search real listings for sale from real estate agents in Germany, look at single listings, compare them and estimate purchase costs.

**Endpoint:** `https://www.objelio.de/mcp` (Streamable HTTP, no sign-in, read-only)

This repository holds the description and the registry metadata. The server itself runs at objelio.de; there is no code to install.

## What you can find

- Apartments, houses and building plots for sale in Germany
- Multi-family houses (Mehrfamilienhäuser), mixed-use residential and commercial buildings (Wohn- und Geschäftshäuser) and rented properties for investors (Kapitalanlagen)
- For sale only. No rentals, no valuations, no properties outside Germany.

All listing data comes from the offering agents. Fields without information are returned as `null`, never estimated. Every listing has a link to its page on objelio.de and a link to the contact form of the agent.

## Tools

| Tool | What it does |
|---|---|
| `search_listings` | Search by town, district, radius, price, living area, rooms, property type (e.g. `mehrfamilienhaus`) and features. Free text in German or English also works. With few or no results it returns broader searches with the counted number of real listings. |
| `get_listing` | Key details of one listing: description, features, energy certificate, commission (Courtage), agent and link. |
| `compare_listings` | Two or three listings side by side, including price per m² and estimated purchase costs. |
| `explain_criteria` | Shows how a request is understood as structured criteria before searching. |
| `calculate_purchase_costs` | Estimate of the additional costs of buying (transfer tax by federal state, notary, land register, commission). |
| `calculate_affordable_price` | Estimate of the affordable purchase price from equity and monthly rate. |
| `get_search_alert_link` | Link to a page on objelio.de where the user can subscribe to e-mail alerts for new matching listings. |

Calculations are estimates, not financial advice. The server does not handle personal contact data; inquiries go through the agent's contact form on objelio.de.

## Connect

**Claude** (Settings → Connectors → Add custom connector): `https://www.objelio.de/mcp`

**Claude Code**
```bash
claude mcp add --transport http objelio https://www.objelio.de/mcp
```

**Cursor, Windsurf, VS Code and other clients** (`mcp.json`)
```json
{
  "mcpServers": {
    "objelio": { "url": "https://www.objelio.de/mcp" }
  }
}
```

**Clients that only start local servers**
```json
{
  "mcpServers": {
    "objelio": { "command": "npx", "args": ["-y", "mcp-remote", "https://www.objelio.de/mcp"] }
  }
}
```

## Try it on Glama

The [Glama listing](https://glama.ai/mcp/connectors/de.objelio/immobiliensuche) lets you browse the tools, check the quality score and test the server online with the [MCP Inspector](https://glama.ai/mcp/inspector), no installation needed.

## Example requests

- "Mehrfamilienhaus als Kapitalanlage bis 3 Mio. € in Brandenburg"
- "Multi-family houses for sale in Germany between 2 and 20 million euros"
- "3-Zimmer-Wohnung mit Balkon in Hamburg bis 450.000 €"
- "What are the purchase costs for a 400,000 € house in Bavaria?"

## Deutsch

Objelio ist eine Immobilienplattform für Kaufobjekte von Maklern in Deutschland. Über diese Schnittstelle suchen KI-Assistenten Wohnungen, Häuser, Grundstücke, Mehrfamilienhäuser, Wohn- und Geschäftshäuser und Kapitalanlagen zum Kauf, vergleichen Angebote und schätzen Kaufnebenkosten. Alle Angaben stammen von den Maklern; fehlende Angaben bleiben leer. Mehr: [objelio.de/ki-assistenten](https://www.objelio.de/ki-assistenten)

## Links

- Website: https://www.objelio.de
- For AI assistants: https://www.objelio.de/ki-assistenten
- Official MCP Registry: `de.objelio/immobiliensuche`
- Glama: https://glama.ai/mcp/connectors/de.objelio/immobiliensuche
- Contact: kontakt@objelio.de

Operator: Bastian Benteler Immobilienservice, Hövelhof, Germany. [Imprint](https://www.objelio.de/impressum) · [Privacy](https://www.objelio.de/datenschutz)
