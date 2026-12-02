# Google Workspace extension in the Agent Stack

> Guide written by **Chaitanya Dhamdhere** for [Agent Stack](https://github.com/chaitu0608/agent-stack).
> Upstream project: [gemini-cli-extensions/workspace](https://github.com/gemini-cli-extensions/workspace) by Google (Gemini CLI extensions) · License: Apache-2.0 (see LICENSE).

**Layer:** Hands — How agents act: code, issues, deploys, cloud resources, email and docs.

## What it is

A Gemini CLI extension (MCP server) that signs in with your Google account and exposes Workspace as tools: search and draft mail, read and edit Docs and Sheets, create Slides, manage Calendar events and Chat messages.

## Its job in a swarm

The office hands. A reporting agent writes the weekly summary to Docs and drafts the email — you approve and send.

## Install

```bash
gemini extensions install https://github.com/gemini-cli-extensions/workspace
```

## Quick start

```bash
gemini extensions install https://github.com/gemini-cli-extensions/workspace
gemini
> summarise my unread mail from today and draft replies (don't send)
```

## Wiring it in, step by step

1. Install Gemini CLI and the extension.
2. Sign in when prompted (OAuth).
3. Ask for drafts, never auto-send.
4. Scope what the agent can touch.

## Works well with

- **Conductor** — Spec-driven development: project context lives in the repo, so every agent starts out knowing it. ([mirror](https://github.com/chaitu0608/conductor))
- **Mem0** — A memory layer so agents remember users, decisions and past runs. ([mirror](https://github.com/chaitu0608/mem0))

## Check it is connected

Run `npx github:chaitu0608/agent-stack doctor` — it runs `gemini extensions list` and reports this tool on the Agent Stack dashboard.

## Official documentation

https://github.com/gemini-cli-extensions/workspace
