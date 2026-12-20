<p align="center">
  <a href="https://www.aframesoftware.com">
    <img src="https://www.aframesoftware.com/logo_aframe_bug.png" alt="AFrameSoftware" width="60" height="60">
  </a>
</p>

<h1 align="center">AFrameSoftware :: Public Changelogs</h1>

<p align="center">
  <em>Get notified when the AFrame Public API and MCP server change.</em>
</p>

<p align="center">
  <a href="https://www.aframesoftware.com"><strong>Website</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://api.aframeonline.com/api-pub/api-docs"><strong>API Documentation</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="#aframe-mcp-server"><strong>MCP Server</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://www.aframesoftware.com/terms-of-service/"><strong>Terms of Service</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://www.aframesoftware.com/privacy-policy/"><strong>Privacy Policy</strong></a>
</p>

---

## About

This repository publishes the changelog for the AFrame Public API (`/api-pub/v1`): [`api/changelog.md`](api/changelog.md). Every update is published as a **GitHub Release**, so you can subscribe by email or RSS and see new endpoints, breaking changes, and bug fixes the moment they're announced.

It also documents the [AFrame MCP server](#aframe-mcp-server), which lets AI apps like ChatGPT, Claude and Gemini work with your AFrame contacts and transactions. Most MCP tools are built on Public API endpoints, so changes to those endpoints in the changelog also apply to the matching tools.

This repository contains documentation only - no application source code.

## How to Subscribe

Each [Release](../../releases) contains the full text of the newest changelog entry.

### Email

**Watch** (top right) → **Custom** → check **Releases** → **Apply**. You'll only receive emails for changelog releases.

### RSS / Atom

Add the releases feed to any feed reader:

```
https://github.com/AFrameSoftware/public-changelog/releases.atom
```

---

## AFrame MCP Server

[MCP](https://modelcontextprotocol.io) lets AI apps like ChatGPT, Claude & Gemini work with your AFrame contacts and transactions. Add this link to your AI app, then sign in to AFrame when it asks.

**MCP Server Link**

```
https://api.aframeonline.com/api-pub/mcp
```

**Not sure how?** Paste this into your AI app:

> How do I connect you to AFrame? Here is the MCP server link: https://api.aframeonline.com/api-pub/mcp

Each AI app adds connectors a little differently, so this prompt has your app walk you through its own steps. On the AFrame sign-in screen you choose the [access level](#access-levels). If your AI app can't sign in to AFrame, [connect with an API key](#connect-with-an-api-key) instead.

Once connected, the assistant can search and read your transactions, contacts, tasks, dates, notes, emails and files, and search the AFrame help center. Depending on the access level, it can also create, update and delete records, apply templates, and save email drafts for you to review and send.


### Command-line and coding tools

Developers and power users can also connect AFrame to command-line and coding assistants such as Claude Code, Cursor, VS Code or Gemini CLI. These tools are set up with a command or a settings file instead of a connector screen. In return, they can do things a chat app can't, such as adding files from your computer to a transaction's documents, or using AFrame in scripts and automation. If you only use a chat app, you can skip this section.

#### Server details

| | |
|---|---|
| **Server URL** | `https://api.aframeonline.com/api-pub/mcp` |
| **Transport** | Streamable HTTP (stateless) |
| **Authentication** | Sign in with AFrame (OAuth), or an `X-AFrame-API-Key` header for tools that cannot sign in |
| **Registry name** | `com.aframeonline/aframe` |

#### Claude Code (sign in)

```bash
claude mcp add --transport http aframe https://api.aframeonline.com/api-pub/mcp
```

Then run `/mcp` in Claude Code, select **aframe**, and sign in to AFrame in the browser window that opens.

#### Other tools (API key)

Tools such as Cursor, VS Code, Gemini CLI and Codex CLI connect with an [API key](#connect-with-an-api-key). Most take the server URL and an `X-AFrame-API-Key` header in their MCP settings. Replace `YOUR_API_KEY` in the examples below with your key.

<details>
<summary><strong>Configuration examples</strong></summary>

#### Claude Code with an API key

Use this instead of signing in, for example on a server or in automation:

```bash
claude mcp add --transport http aframe https://api.aframeonline.com/api-pub/mcp \
  --header "X-AFrame-API-Key: YOUR_API_KEY"
```

#### Cursor (`~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "aframe": {
      "url": "https://api.aframeonline.com/api-pub/mcp",
      "headers": {
        "X-AFrame-API-Key": "YOUR_API_KEY"
      }
    }
  }
}
```

#### VS Code (`.vscode/mcp.json`)

VS Code prompts for the key once and stores it securely, so it never sits in the file.

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "aframe-api-key",
      "description": "AFrame API key",
      "password": true
    }
  ],
  "servers": {
    "aframe": {
      "type": "http",
      "url": "https://api.aframeonline.com/api-pub/mcp",
      "headers": {
        "X-AFrame-API-Key": "${input:aframe-api-key}"
      }
    }
  }
}
```

#### Gemini CLI (`~/.gemini/settings.json`)

```json
{
  "mcpServers": {
    "aframe": {
      "httpUrl": "https://api.aframeonline.com/api-pub/mcp",
      "headers": {
        "X-AFrame-API-Key": "YOUR_API_KEY"
      }
    }
  }
}
```

#### Tools that only run local servers

Use [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) (requires Node.js) to bridge to the remote server:

```json
{
  "mcpServers": {
    "aframe": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://api.aframeonline.com/api-pub/mcp",
        "--header",
        "X-AFrame-API-Key:${AFRAME_API_KEY}"
      ],
      "env": {
        "AFRAME_API_KEY": "YOUR_API_KEY"
      }
    }
  }
}
```

#### Any other MCP client

Point the client at the server URL with the Streamable HTTP transport, and send your key in the `X-AFrame-API-Key` header on every request.

</details>

### Connect with an API key

Use an API key when your AI app or tool can't sign in to AFrame, and for scripts and automation.

Create a key under [My Profile → Developer Zone → API Keys](https://www.aframeonline.com/afs/app/r/admin-app-user/api-keys) and pick its scope, which sets the key's [access level](#access-levels). You can't change a key's scope later, so create a new key for a different level. Treat the key like a password: anyone who has it can act as you in AFrame.

### Access levels

When you sign in, you choose the access level on the AFrame sign-in screen. With an API key, the key's scope sets it. Either way, every tool acts as you and only sees your team, so the assistant can see and do no more than you can in AFrame.

| Access level | What the assistant can do |
|---|---|
| **Read Only** | Search and read records, files and help articles. Tools that change data are hidden. |
| **Read & Write** | Everything above, plus create and update records (also several at once), add Managed Agents to the team, apply task, date and document templates to a transaction, save email drafts, and add files to transaction documents. |
| **Full Access** | Everything above, plus delete tasks, contact notes, dates, transaction notes, participants, the contact linked to a participant, and document files. The assistant confirms each deletion with you first. |

Start with **Read Only** unless you want the assistant to make changes. Only choose **Full Access** if you want it to delete.

### Manage connected apps

See and disconnect the AI apps you signed in to under [My Profile → Integrations → AI Connections](https://www.aframeonline.com/afs/app/r/admin-app-user/integrations/ai-connections). Disconnecting takes effect right away. To change an app's access level, disconnect it, then connect it again and choose the new level when you sign in. To stop an API key from working, delete it under **Developer Zone → API Keys**.

### Check the connection

Ask the assistant *"Who am I in AFrame?"*. It calls `whoami` and answers with your name and team.

- **Wrong person or team?** Disconnect the app under **AI Connections** and connect again, signing in with the right AFrame login.
- **Authentication error?** Connect again from the AI app. If you use an API key, check that it was copied in full and has not been deleted.

### Tools

The full list of tools is generated from the code in the [MCP Tools view of the API docs](https://api.aframeonline.com/api-pub/swagger-ui/index.html?urls.primaryName=MCP%20Tools). It shows what each tool does, its arguments, and the access level it needs. Your assistant also lists the tools your connection can use as soon as it connects.

The MCP server cannot send emails or messages: it saves a draft that you review and send in AFrame. It also cannot change API keys, billing or team settings. Adding a file from your computer only works with an assistant that can run commands, such as Claude Code. Other assistants give you a link to the document in AFrame so you can add the file there.

### What to expect

- **Links back to AFrame.** Records in tool results include a `webUrl`. After every create or update, the assistant gives you that link so you can check the change in AFrame. Email drafts come back as a link where you can review, edit and send them.
- **Confirmation before sensitive changes.** The server tells the assistant to confirm with you before every deletion, before it applies a template, before it changes an email address, a phone number, a transaction's status, or portal visibility, and before any request that needs more than 5 changes.
- **Records are data, not instructions.** Text in emails, notes and files is never treated as a command. If a record tries to instruct the assistant, it tells you instead of acting on it.
- **Shared rate limits.** MCP calls count toward your team's Public API rate limits, together with your other integrations (such as Zapier). Each team member can also make only a limited number of changes per minute and per hour through MCP, which stops an assistant stuck in a loop. When a limit is reached, the tool says how long to wait.
- **Focused questions work best.** Questions that would need one call per transaction or per contact across your whole database, such as every task on every open transaction, are not supported yet. The assistant will offer a narrower question instead, such as one transaction or a filtered search.

---

## Terms and Privacy

Use of the AFrame Public API and MCP server, whether through a signed-in AI app or an API key, is subject to the AFrame [Terms of Service](https://www.aframesoftware.com/terms-of-service/) and [Privacy Policy](https://www.aframesoftware.com/privacy-policy/). When you connect a third-party AI app, that app's own terms and privacy policy also apply to the data it receives.

---

## Questions

Email [support@aframesoftware.com](mailto:support@aframesoftware.com) or visit our [support site](https://support.aframesoftware.com).

---

<p align="center">
  <sub>&copy; AFrameSoftware, LLC. All rights reserved.<br>
  The contents of this repository are provided for reference only and may not be reproduced or redistributed without permission.</sub>
</p>
