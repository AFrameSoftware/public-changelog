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

It also documents the [AFrame MCP server](#aframe-mcp-server), which lets AI assistants such as Claude, ChatGPT, Cursor and VS Code work with your AFrame data. Most MCP tools are built on Public API endpoints, so changes to those endpoints in the changelog also apply to the matching tools.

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

The [Model Context Protocol](https://modelcontextprotocol.io) (MCP) is an open standard for connecting AI assistants to outside tools and data. The AFrame MCP server lets an assistant search and read your transactions, contacts, tasks, dates, notes, emails and files, and search the AFrame help center. Depending on the access you give it, it can also create, update and delete records, apply templates, and save email drafts for you to review and send.

| | |
|---|---|
| **Server URL** | `https://api.aframeonline.com/api-pub/mcp` |
| **Transport** | Streamable HTTP (stateless) |
| **Authentication** | Sign in with AFrame (OAuth). An `X-AFrame-API-Key` header is also accepted for clients that cannot sign in. |
| **Registry name** | `com.aframeonline/aframe` |

Most people should connect by signing in from their AI app (step 1). You don't need an API key for that. API keys are for tools and scripts that cannot sign in (see [Connect with an API key](#connect-with-an-api-key)).

### 1. Connect your AI app

#### Claude (claude.ai, Claude Desktop and the Claude mobile apps)

1. Open [AFrame in the Claude Connectors Directory](https://claude.ai/directory/connectors/aframe).
2. Click **Connect**, sign in to AFrame, and choose the access level (see below).
3. Start a chat and try *"Show me my open transactions."*

If AFrame isn't listed in your directory and your Claude plan allows custom connectors, go to **Settings → Connectors → Add custom connector**, enter the server URL above, and sign in when asked.

#### ChatGPT and other apps that add MCP servers as connectors

Add a custom connector (it may be called an app or an MCP server) with the server URL above. When the app asks, sign in to AFrame and choose the access level.

#### Claude Code

```bash
claude mcp add --transport http aframe https://api.aframeonline.com/api-pub/mcp
```

Then run `/mcp` in Claude Code, select **aframe**, and sign in to AFrame in the browser window that opens.

#### Access levels

You choose the access level on the AFrame sign-in screen. Every tool acts as you and only sees your team, so the assistant can see and do no more than you can in AFrame.

| Access level | What the assistant can do |
|---|---|
| **Read Only** | Search and read records, files and help articles. Tools that change data are hidden. |
| **Read & Write** | Everything above, plus create and update records (also several at once), add Managed Agents to the team, apply task, date and document templates to a transaction, save email drafts, and add files to transaction documents. |
| **Full Access** | Everything above, plus delete tasks, contact notes, dates, transaction notes, participants, the contact linked to a participant, and document files. The assistant confirms each deletion with you first. |

Start with **Read Only** unless you want the assistant to make changes. Only choose **Full Access** if you want it to delete.

#### Manage connected apps

See and disconnect your connected AI apps in AFrame under [My Profile → Integrations → AI Connections](https://www.aframeonline.com/afs/app/r/admin-app-user/integrations/ai-connections). Disconnecting takes effect right away. To change an app's access level, disconnect it, then connect it again and choose the new level when you sign in.

### 2. Check the connection

Ask the assistant *"Who am I in AFrame?"*. It calls `whoami` and answers with your name and team.

- **Wrong person or team?** Disconnect the app under **AI Connections** and connect again, signing in with the right AFrame login.
- **Authentication error?** Connect again from the AI app. If you use an API key, check that it was copied in full and has not been deleted.

### Connect with an API key

Use an API key only when your client cannot sign in, such as scripts, automation, or clients configured with a fixed header. An API key works the same way as a signed-in app, except that the key's scope sets the access level.

#### Create a key

Create a key under [My Profile → Developer Zone → API Keys](https://www.aframeonline.com/afs/app/r/admin-app-user/api-keys). Pick its scope: **Read Only**, **Read & Write** or **Full Access**. These match the [access levels](#access-levels) above. A key's scope cannot be changed later, so create a new key for a different level. Treat the key like a password: anyone who has it can act as you in AFrame.

Replace `YOUR_API_KEY` with your key in the examples below.

<details>
<summary><strong>Claude Code, Cursor, VS Code, and other clients</strong></summary>

#### Claude Code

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

#### Clients that only run local servers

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
