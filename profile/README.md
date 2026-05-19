<p align="center">
  <img alt="rdintel" src="https://raw.githubusercontent.com/rdintel/.github/main/profile/avatar-256.png" width="128">
</p>

<p align="center">
  <b>Agentic threat intelligence.</b><br/>
  API-first, MCP-native CVE intelligence, exploit tracking, and automated detection for security teams.
</p>

<p align="center">
  <a href="https://rdintel.com">Website</a> ·
  <a href="https://rdintel.com/features/">Features</a> ·
  <a href="https://rdintel.com/pricing/">Pricing</a> ·
  <a href="https://docs.rdintel.com">Docs</a> ·
  <a href="https://rdintel.com/api/docs/">API</a> ·
  <a href="https://blog.rdintel.com">Blog</a> ·
  <a href="https://news.rdintel.com">News</a>
</p>

<p align="center">
  <img alt="License MIT" src="https://img.shields.io/badge/license-MIT-2563eb">
  <img alt="API" src="https://img.shields.io/badge/API-OpenAPI%203.1-2563eb">
  <img alt="MCP" src="https://img.shields.io/badge/MCP-48%20tools-2563eb">
  <img alt="Integrations" src="https://img.shields.io/badge/integrations-9-2563eb">
  <img alt="CVEs" src="https://img.shields.io/badge/CVEs-340K%2B-2563eb">
</p>

<p align="center">
  <img alt="rdintel banner" src="https://raw.githubusercontent.com/rdintel/.github/main/profile/banner.png" width="100%">
</p>

---

## See it the day it moves, not the day the catalog blesses it.

A threat-intelligence platform that scores CVEs by what attackers are actually doing, keeps watching after the first alert, and plugs into every tool your team already runs.

<p>
  <a href="https://rdintel.com/signup/"><b>Start free →</b></a>
  &nbsp;·&nbsp;
  <a href="https://rdintel.com/pricing/">View pricing</a>
</p>

---

## Platform

<table>
<tr>
<td width="50%" valign="top">

### Threat Score
CVSS says how bad a vulnerability could be. Our threat score says how dangerous it actually is right now.

</td>
<td width="50%" valign="top">

### CVE Radar
Active monitoring surface for diving into one CVE or many — origin, capability, references, signals, adjacent batches.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### RDI — Ranked Disclosure Intelligence
Not every vulnerability gets a CVE. Many real fixes land as silent commits. RDI catches them the day they land: triage every candidate commit, reject the noise, tier survivors P0–P3 with a 0–100 threat score.

</td>
<td width="50%" valign="top">

### Pre-CVE / Pre-NVD
Find CVEs before the mainstream catalogs publish them.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Malicious PoC Detection
Spot malicious PoCs before you run them. Red teams pull exploits every day. Some of them are backdoored.

</td>
<td width="50%" valign="top">

### Detection Rules
Nuclei, Sigma, YARA. Indexed per CVE.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Remediation Playbooks
Written for the specific product, not a template. Every critical CVE ships with a prescriptive playbook.

</td>
<td width="50%" valign="top">

### Your Stack
Product inventory and exposure tracking — know which of the things you run are at risk today.

</td>
</tr>
</table>

---

## MCP Server

48 tools. Drop it into your agent. Works with Claude Desktop, Cursor, Windsurf, and any MCP-compatible client over stdio.

```sh
pipx install rdintel-mcp
export RDINTEL_API_KEY="your-key"
```

→ [github.com/rdintel/rdintel-mcp](https://github.com/rdintel/rdintel-mcp) · [Setup guide](https://rdintel.com/mcp/)

---

## Integrations

Nine destinations. One API key. Slack, Discord, Teams, email, Jira, Linear, PagerDuty, Splunk, or a signed outbound webhook.

→ [Integrations overview](https://rdintel.com/integrations/)

---

## Open source

<table>
<tr>
<td width="33%" valign="top">

### [rdintel-cli](https://github.com/rdintel/rdintel-cli)
Command-line client for the rdintel.com API. Look up a CVE, search the corpus with filters, browse CVEs by vendor. Table or JSON output for piping into `jq`.

```sh
go install \
  github.com/rdintel/rdintel-cli@latest
```

</td>
<td width="33%" valign="top">

### [rdintel-mcp](https://github.com/rdintel/rdintel-mcp)
MCP server exposing 48 rdintel tools over stdio. Drops into Claude Desktop, Cursor, Windsurf, or any MCP-compatible client.

```sh
pipx install rdintel-mcp
```

</td>
<td width="33%" valign="top">

### Integration adapters
Per-destination adapters for Slack, Jira, Splunk, and the rest. Coming to this org.

</td>
</tr>
</table>

---

## Quickstart — CLI

```sh
go install github.com/rdintel/rdintel-cli@latest

export RDINTEL_API_KEY="your-key"

rdintel id CVE-2024-3400
rdintel search --severity CRITICAL --since 7d --kev
rdintel vendor cisco --limit 50
rdintel search --product fortios --has-poc -j | jq '.results[]'
```

Generate an API key at [rdintel.com/account/api-keys/](https://rdintel.com/account/api-keys/).

---

## Quickstart — API

```sh
curl -H "Authorization: Api-Key $RDINTEL_API_KEY" \
  https://rdintel.com/api/v1/cve/CVE-2024-3400/
```

Full OpenAPI schema: [rdintel.com/api/docs/](https://rdintel.com/api/docs/) · [rdintel.com/api/schema/](https://rdintel.com/api/schema/)

---

## Contact

- **Support** — [rdintel.com/support/](https://rdintel.com/support/)
- **Security disclosures** — [rdintel.com/responsible-disclosure/](https://rdintel.com/responsible-disclosure/)
- **Status** — [rdintel.com/status/](https://rdintel.com/status/)
- **Blog** — [blog.rdintel.com](https://blog.rdintel.com)

<sub>© rdintel. <a href="https://rdintel.com/terms/">Terms</a> · <a href="https://rdintel.com/privacy/">Privacy</a> · <a href="https://rdintel.com/impressum/">Impressum</a></sub>
