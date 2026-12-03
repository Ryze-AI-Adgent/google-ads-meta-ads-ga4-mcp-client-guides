# Windsurf Setup Guide

Connect Windsurf to the hosted MCP server for Google Ads, Meta Ads, and GA4.

---

## Setup

### Step 1: Open MCP Configuration

Create or edit `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "google-meta-ads-ga4": {
      "url": "https://connector.get-ryze.ai/mcp"
    }
  }
}
```

### Step 2: Restart Windsurf

Close and reopen Windsurf. The MCP tools will be available in the Cascade AI panel.

### Step 3: Verify

In Windsurf's Cascade chat, type:

```
List my Google Ads accounts
```

---

## Tips

- Use Cascade for ad management tasks that take several steps.
- Use the coding tools to build dashboards that pull live data.
- Windsurf supports tool chaining, so you can say things like:
  ```
  Get my top 5 Google Ads campaigns by spend, then check their Meta Ads equivalents
  ```
