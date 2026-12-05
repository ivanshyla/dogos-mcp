# DogOS by CleanWhale — Poland Dog Services & Places MCP Server

Public, zero-auth **Streamable HTTP MCP server** and **OpenAPI 3.1 REST API** for discovering **1,627+ dog services and dog-friendly places across 20 cities in Poland** (Warsaw, Kraków, Wrocław, Poznań, Gdańsk, Łódź, Katowice, Szczecin, Lublin, Gdynia, Toruń, Bydgoszcz, Rzeszów, Kielce, Białystok, Olsztyn, Sopot, Piaseczno, Pruszków, Ząbki).

- **Live Web Directory:** https://cleanwhale.pl/dogos/
- **MCP Endpoint (Streamable HTTP JSON-RPC 2.0):** `https://cleanwhale.pl/dogos/api/mcp`
- **MCP Server Card:** `https://cleanwhale.pl/dogos/.well-known/mcp/server-card.json`
- **OpenAPI 3.1 Spec (ChatGPT Custom GPT Actions / REST):** `https://cleanwhale.pl/dogos/openapi.json`
- **LLM Directory (`llms.txt`):** `https://cleanwhale.pl/dogos/llms.txt`
- **Authentication:** None required for search/discovery.

## Categories Covered
- Dog groomers (`groomer`) — haircut, bath, stripping/trymowanie
- Veterinary clinics & 24h emergency vets (`vet`, tag `całodobowo`)
- Dog hotels & daycare (`hotel`)
- Petsitters & dog walkers (`petsitter`)
- Dog trainers & behaviorists (`trainer`)
- Pet shops & food delivery (`shop`)
- Fenced dog parks, dog-friendly cafés & restaurants (`friendly`)
- Animal shelters & adoption (`shelter`)
- Dog insurance comparison in Poland (`insurance`)

## Quick Connect

### Claude (Custom Connector)
One-click install: [Add DogOS to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=DogOS&connectorUrl=https%3A%2F%2Fcleanwhale.pl%2Fdogos%2Fapi%2Fmcp)

### Gemini CLI
```bash
gemini mcp add --transport http dogos https://cleanwhale.pl/dogos/api/mcp
```

### Cursor / VS Code / Windsurf (`mcp.json`)
```json
{
  "mcpServers": {
    "dogos": {
      "url": "https://cleanwhale.pl/dogos/api/mcp"
    }
  }
}
```

### Perplexity / ChatGPT Developer Mode / Grok
- Transport: `Streamable HTTP`
- URL: `https://cleanwhale.pl/dogos/api/mcp`
- Auth: `None`

## Available MCP Tools
| Tool | Description |
|---|---|
| `list_places` | Filter places by `city`, `district`, `type`, `tag`, `q`, `limit` (default 25, max 100) |
| `get_place` | Full profile of a place by `slug`: services, prices, opening hours, address, official sources |
| `get_slots` | Check available appointment slots for verified bookable services |
| `book_appointment` | Start an appointment request (requires customer phone verification) |
| `request_stay` | Start a dog hotel stay request |
| `check_booking` | Check booking status by private token |
| `cancel_booking` | Cancel a future booking by private token |

## Example curl Check
```bash
curl -sS https://cleanwhale.pl/dogos/api/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"list_places","arguments":{"city":"Kraków","type":"groomer","limit":5}}}'
```

## License
MIT — Maintained by [CleanWhale Poland](https://cleanwhale.pl).
