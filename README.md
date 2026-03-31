```
 ██████╗██╗      █████╗ ██╗   ██╗██████╗ ███████╗     ██████╗ ██████╗ ██████╗ ███████╗
██╔════╝██║     ██╔══██╗██║   ██║██╔══██╗██╔════╝    ██╔════╝██╔═══██╗██╔══██╗██╔════╝
██║     ██║     ███████║██║   ██║██║  ██║█████╗      ██║     ██║   ██║██║  ██║█████╗
██║     ██║     ██╔══██║██║   ██║██║  ██║██╔══╝      ██║     ██║   ██║██║  ██║██╔══╝
╚██████╗███████╗██║  ██║╚██████╔╝██████╔╝███████╗    ╚██████╗╚██████╔╝██████╔╝███████╗
 ╚═════╝╚══════╝╚═╝  ╚═╝ ╚═════╝ ╚═════╝ ╚══════╝     ╚═════╝ ╚═════╝ ╚═════╝ ╚══════╝
```

> **Anthropic's official agentic coding assistant — source code.**

[![npm](https://img.shields.io/npm/v/@anthropic-ai/claude-code)](https://www.npmjs.com/package/@anthropic-ai/claude-code)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## What is Claude Code?

Claude Code is an AI-powered coding agent that lives in your terminal. It understands your entire codebase, runs commands, edits files, and iterates autonomously — all through natural language.

Built with **TypeScript**, **React (Ink)**, and **Zod**, the source is structured around:

- **Commands** — slash-command system (`/stickers`, `/help`, etc.)
- **Hooks** — extensible event-driven plugin architecture (pre/post tool calls, shell hooks, async hooks)
- **Schemas** — Zod-validated configuration and settings types
- **Notifications** — in-terminal toast/notification context with priority levels

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) v18+
- An [Anthropic API key](https://console.anthropic.com/)

### Install

```bash
npm install -g @anthropic-ai/claude-code
```

### Run

```bash
export ANTHROPIC_API_KEY=your_api_key_here
claude
```

### One-off command

```bash
claude -p "refactor this file to use early returns"
```

---

## Project Structure

```
src/
├── commands/        # Slash commands (local & global)
├── hooks/           # React hooks — notifications, model warnings, state
├── schemas/         # Zod schemas for hooks, settings, and plugin configs
├── utils/           # Shell providers, model utils, lazy schemas
├── context/         # React context providers (notifications, etc.)
└── entrypoints/     # Agent SDK types and bootstrap state
```

---

## Hook System

Claude Code supports lifecycle hooks that run shell commands at specific events (e.g. before/after tool calls). Hooks are configured via Zod-validated schemas and support:

| Feature         | Description                                        |
|-----------------|----------------------------------------------------|
| `type: command` | Execute a shell command                            |
| `if`            | Permission rule syntax to filter when a hook runs  |
| `shell`         | `bash` (default) or `powershell`                   |
| `timeout`       | Per-hook timeout in seconds                        |
| `async`         | Run in background without blocking                 |
| `once`          | Run once and auto-remove                           |

---

## Development

```bash
# Install dependencies
npm install

# Build
npm run build

# Run locally
node dist/cli.js
```

---

## Resources

- [Claude Code Docs](https://docs.anthropic.com/en/docs/claude-code)
- [Anthropic Console](https://console.anthropic.com/)
- [npm package](https://www.npmjs.com/package/@anthropic-ai/claude-code)

---

## License

MIT — © Anthropic
