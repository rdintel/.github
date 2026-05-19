# rdintel

Agentic threat intelligence. API-first, MCP-native CVE intelligence, exploit tracking, and automated detection for security teams.

**[rdintel.com](https://rdintel.com)** · [API docs](https://rdintel.com/docs/) · [Get an API key](https://rdintel.com/account/api-keys/) · [Support](https://rdintel.com/support/)

---

## Projects

| Repo | What it is |
|------|------------|
| [**rdintel-cli**](https://github.com/rdintel/rdintel-cli) | Command-line client for the rdintel.com CVE intelligence API. Look up a CVE, search the corpus with filters, browse CVEs by vendor. |

## Quickstart

```sh
go install github.com/rdintel/rdintel-cli@latest

export RDINTEL_API_KEY="your-key"
rdintel id CVE-2024-3400
rdintel search --severity CRITICAL --since 7d
rdintel vendor cisco --limit 50
```

Full install options, flag reference, and JSON output examples: [rdintel-cli README](https://github.com/rdintel/rdintel-cli#readme).
