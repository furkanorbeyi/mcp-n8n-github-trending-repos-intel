# GitHub Trending Open-Source & AI Repo Radar — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://github.com/trending` in seconds — with **zero headless browser overhead** (`cheerio` engine) and **Pay-Per-Event** pricing (`$0.006` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/github-trending-repos-intel
- **Apify Actor ID:** `furkan_orbeyi/github-trending-repos-intel`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-github-trending-repos-intel": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/github-trending-repos-intel"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

## 2. Import into n8n (1-Click)
Download `n8n-workflow.json` from this repository and import it directly into n8n (**Workflows → Import from File**). Set your `APIFY_TOKEN` environment variable and run.

## 3. Sample Live JSON Output
```json
{
  "title": "Sponsor",
  "link": "https://github.com/sponsors/Niko1221",
  "meta": "Sponsor",
  "_sourceUrl": "https://github.com/trending",
  "_extractedAt": "2026-12-06T12:28:31.599Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~github-trending-repos-intel/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
