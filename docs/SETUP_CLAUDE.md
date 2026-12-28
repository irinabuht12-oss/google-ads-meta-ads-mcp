# Claude Setup Guide

Connect the Google Meta Ads GA4 MCP server to Claude Desktop, Claude Code, or Gemini CLI.

---

## Claude Desktop

This is a remote OAuth server, so it is added as a custom connector in the app, not in `claude_desktop_config.json`. That file only configures local (stdio) servers that Claude Desktop launches as a process, so a `"url"` entry in it is ignored and no tools appear.

### Step 1: Add the Custom Connector

1. Open **Settings > Connectors > Add custom connector**
2. Name it `Ryze` (or `Google Meta Ads GA4`) and paste the URL `https://connector.get-ryze.ai/mcp`
3. Click **Add**

### Step 2: Sign In

Sign in with the Google account that owns the ads (Google Ads, GA4, Search Console) or the Facebook account (Meta Ads), and pick the accounts to connect.

### Step 3: Verify Connection

Type this in Claude:

```
List all my Google Ads accounts
```

If connected correctly, Claude will use the `list_accounts` tool and show your accounts.

---

## Claude Code

### Quick Setup

```bash
claude mcp add google-meta-ads-ga4 --transport http https://connector.get-ryze.ai/mcp
```

### Verify

```bash
claude mcp list
```

You should see `google-meta-ads-ga4` in the list.

---

## Gemini CLI

### Add the MCP Server

```bash
gemini mcp add --transport http google-meta-ads-ga4 https://connector.get-ryze.ai/mcp
```

Add `-s user` if you want the server available in every project instead of only the current one.

### Verify

```bash
gemini mcp list
```

On first use, run `/mcp auth google-meta-ads-ga4` inside Gemini CLI and approve the sign-in in your browser.

---

## Troubleshooting

### MCP tools not showing up

1. Make sure the config JSON is valid (no trailing commas)
2. Restart the application completely
3. Check that the MCP endpoint URL is correct and accessible

### Authentication errors

1. The server uses OAuth — you'll be prompted to connect your Google/Meta accounts on first use
2. Make sure pop-ups are not blocked when the OAuth window opens
3. Try disconnecting and reconnecting your account

### "Tool not found" errors

Make sure you're using the current tool names. Google Ads tools are e.g. `getAccountSummary`, `runRawGaql`, `generateKeywordIdeas`, `listRecommendations`; Meta Ads tools are e.g. `runRawInsights`, `runGraphRead`, `searchAdLibrary`, `listLeads`; GA4 tools are e.g. `runRawReport`, `runRealtimeReport`. Full reference: https://www.get-ryze.ai/google-ads-mcp?utm_source=github&utm_content=google-ads-meta-ads-mcp and https://www.get-ryze.ai/meta-ads-mcp?utm_source=github&utm_content=google-ads-meta-ads-mcp.

---

## Important Usage Notes

1. **Google Ads:** Always call `list_accounts` first before using any other Google Ads tools
2. **Meta Ads:** Always call `meta_get_ad_accounts` first to get your Meta ad account IDs (they start with `act_`)
3. **GA4:** Call `ga_get_account_summaries` first to see available properties
4. **Keyword data:** Always use `keyword_planner` for volume data — never guess keyword metrics
