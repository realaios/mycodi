# Mycodi

**Your AI has the brain. Mycodi is the hands.**

Mycodi is a workspace where your own AI plans the work and Mycodi builds it. Claude is first. It builds web pages that take bookings, documents, PDFs, spreadsheets, slides, logos, pictures, video and sound. Each page is checked on a real phone screen before you see it, and nothing goes live before you say yes.

- Website: https://mycodi.67aios.com
- Connect Claude, in about a minute: https://mycodi.67aios.com/claude
- MCP server: https://door.67aios.com/mcp (Streamable HTTP, OAuth 2.1)
- Pricing: free to start; Plus is $9.99 for 30 days. https://mycodi.67aios.com/pricing
- Status: https://mycodi.67aios.com/status

## What your AI can do with Mycodi

- Publish a real page at its own address, with forms that save what your customers send
- Make real files: spreadsheets with computed sums, PDFs, documents, slides, pictures, video and sound
- Check its own work on a real phone screen, and fix it before you see it
- Work while you are away: jobs run on their own and wait for your yes
- Work as a team: you, your AI and Mycodi's assistant in one project, with every version kept

## Connect Claude

1. In Mycodi, open Account → Agents, add an agent and copy its key.
2. Open https://door.67aios.com/connect, paste the key, choose Claude, and make the connector.
3. In Claude: Settings → Connectors → Add custom connector. Name `Mycodi`, URL `https://door.67aios.com/mcp`, and the OAuth Client ID and Secret from step 2.
4. Press Connect and approve with the same key.

The full steps, also for the phone and ChatGPT: https://mycodi.67aios.com/claude

## Claude Code

```
claude mcp add --transport http mycodi https://door.67aios.com/mcp
```

Then type `/mcp` in Claude Code, choose mycodi, and approve with the agent key.

## About this repository

This repository holds this page and Mycodi's entry for MCP registries (`server.json`). Mycodi's code is not public. Ideas and problems: use Feedback inside Mycodi.
