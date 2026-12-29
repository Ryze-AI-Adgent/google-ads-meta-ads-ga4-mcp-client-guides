# Connect Claude to Ryze AI

Manage connected accounts in the [Ryze AI](https://www.get-ryze.ai/) browser app or connect Claude to the hosted MCP. Live reports require a Ryze plan or trial and permission to access the account.

## Claude and Claude Desktop

Open the [Ryze AI connector in Claude](https://claude.ai/directory/ryze-ai). Alternatively, go to Customize > Connectors, add a custom connector named Ryze AI, and use `https://connector.get-ryze.ai/mcp`. Sign in to Ryze, select the workspace, and approve only the ad or analytics platforms you want to use. See the [Ryze setup guide](https://help.get-ryze.ai/claude/connect).

## Claude Code

```bash
claude mcp add ryze --transport http https://connector.get-ryze.ai/mcp
```

Open `/mcp` in Claude Code and finish signing in. Ask Claude to list your connected Google Ads or Meta Ads accounts without making changes. Select the account before requesting a report or proposing a change. Keep tool approval on in Claude and check each write there: Ryze runs it as soon as Claude sends it.

## Work from exports

To analyze local files, export the same date range from each platform and use the read-only prompts with those files. Identify any missing data.
