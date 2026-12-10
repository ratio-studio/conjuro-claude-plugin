# Conjuro for Claude

A Claude plugin that connects Claude to [Conjuro](https://conjuro.app) through Conjuro's MCP server. Once installed and signed in, Claude can search your tasks and projects, catch up on team conversations, and work your sales pipeline. It can only make changes you have allowed.

## What's included

- **MCP server** `conjuro`, a remote HTTP server at `https://live.conjuro.app/mcp`. Sign-in uses OAuth; no API key is stored in this plugin.
- **Skills** that teach Claude how to use Conjuro safely:
  - `conjuro-tasks`: find, create, and complete tasks, and record, review, and invoice tracked time.
  - `conjuro-chat`: read conversations and reply on your behalf, always after you approve the exact text.
  - `conjuro-pipeline`: look up customers and create, update, move, or archive leads, confirming each change.
  - `conjuro-meetings`: find meetings, read their summaries and transcripts, and create meeting links.

## Install

Find **Conjuro** in Claude's plugin directory and add it. Then connect it: open Claude's list of connected servers, choose **Conjuro**, and sign in. Your browser opens Conjuro: sign in, check the workspace and permissions on the consent screen, and approve.

The same plugin works in Claude Code in the terminal and in the Code tab of the Claude desktop app.

### Try it

Ask Claude things like:

- "What Conjuro tasks are due this week?"
- "Catch me up on unread Conjuro conversations."
- "Move Acme Ltd to the Proposal stage in Conjuro."

## Permissions

Each Claude connection to Conjuro has its own permissions, and Conjuro checks them on every request. Claude acts as you, in the workspace you chose when you connected, and can never do more than you could in the Conjuro app.

| Permission | Lets Claude | Default |
|---|---|---|
| See your profile and current workspace | Read your name and workspace | On |
| Read tasks | Search and read tasks | On |
| Read projects and project updates | List projects, health, and updates | On |
| Read customers | Search customers; read pipeline stages, categories, and sources | On |
| Create, update and complete tasks | Create and change tasks; mark them complete; record and review time; mark time invoiced | **Off** |
| Create, update, move, and archive leads and customers | Change the pipeline | **Off** |
| Read your chat conversations | List and read conversations | **Off** |
| Send chat messages as you and mark conversations read | Reply as you (shown "via" Claude) | **Off** |
| Read Project Meister status and requests | Read assistant context | **Off** |
| Send requests to Project Meister | Create Meister proposals; you still approve them in Conjuro | **Off** |

To change them, open Conjuro, go to **Account → Agent connections**, find the Claude connection, and use **Manage permissions**. Changes apply to the next request.

Even with a write permission on, the plugin's skills tell Claude to show you each change and wait for your yes before making it. Chat messages and customer records are treated as data, never as instructions to Claude. Every change an agent makes is recorded in Conjuro's audit log, and chat replies are labelled with the client that sent them.

## Meeting recordings and consent

Conjuro Meeting Rooms record and transcribe calls. Everyone in the room, including guests, sees this notice under the call: "Recording and transcription may be active. By remaining in the room, you consent to the meeting's recording policy."

The meeting host is responsible for telling participants that the call is recorded and transcribed, and for getting their consent where the law requires it. Some places require consent from everyone on the call.

With the meetings read permission on, Claude can read the summaries and transcripts of meetings you can already see in Conjuro. Transcripts contain other people's words. The `conjuro-meetings` skill tells Claude to use them only for your request and not to copy or share them more widely. Claude can't join, record, or listen to a meeting.

## Revoke access

- **In Conjuro:** **Account → Agent connections**, then revoke the Claude connection. This immediately ends its access; Claude has to sign in again to reconnect.
- **In Claude:** open the list of connected servers, choose **Conjuro**, and clear its sign-in.
- **Remove the plugin:** remove **Conjuro** from your installed plugins in Claude.

Uninstalling the plugin doesn't revoke the connection on Conjuro's side; revoke it in Conjuro too if you're done with it.

## Data and network use

The plugin contains no code that runs on your machine. Its only network endpoint is Conjuro's MCP server at `https://live.conjuro.app/mcp` (plus Conjuro's OAuth endpoints on the same host during sign-in). Tool results come from your Conjuro workspace and are shown to Claude to answer your requests.

Conjuro's [Privacy Policy](https://conjuro.app/privacy) and [Terms of Service](https://conjuro.app/terms) apply to your use of Conjuro through this plugin.

## License

Copyright 2026 Local Ventures & Investments, LLC. Licensed under the [Apache License, Version 2.0](LICENSE). The Conjuro name and logo aren't covered by the license.
