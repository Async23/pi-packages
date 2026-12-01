# Async23 Pi Packages

[![License: MIT](https://img.shields.io/github/license/Async23/pi-packages?style=flat-square)](LICENSE)
[![Packages: 8](https://img.shields.io/badge/Packages-8-0969DA?style=flat-square)](#packages)
[![TypeScript](https://img.shields.io/badge/TypeScript-ESM-3178C6?style=flat-square&logo=typescript&logoColor=white)](package.json)
[![Node 20+](https://img.shields.io/badge/Node-20%2B-339933?style=flat-square&logo=node.js&logoColor=white)](package.json)

**English** | [简体中文](./README_CN.md)

A monorepo of independently installable runtime extensions for the [Pi coding agent](https://pi.dev).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/overview-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/overview-light.svg" />
  <img alt="Async23 Pi Packages monorepo architecture overview" src="docs/assets/overview-light.svg" width="100%" />
</picture>

## Packages

| # | Package | Command / Scope | Description |
| --- | --- | --- | --- |
| 1 | [`@async23/pi-codex-fast`](./packages/codex-fast) | `/fast` | Toggle OpenAI Codex Fast mode with `/fast` |
| 2 | [`@async23/pi-context-control`](./packages/context-control) | `/context` | Enable or disable Context instruction files with `/context` |
| 3 | [`@async23/pi-skill-control`](./packages/skill-control) | `/skills` | Show native Skill availability and block or unblock discovered Skills |
| 4 | [`@async23/pi-mcp-control`](./packages/mcp-control) | `/mcp` | Manage Agent-scoped MCP configs, connections, tools, resources, and prompts with `/mcp` |
| 5 | [`@async23/pi-tool-control`](./packages/tool-control) | `/tools` | Inspect and control the LLM Tool selection per Session Branch with `/tools` |
| 6 | [`@async23/pi-sessions-studio`](./packages/pi-sessions-studio) | `/studio` | Local session observability workbench with `/studio` |
| 7 | [`@async23/pi-notify`](./packages/notify) | macOS | Native macOS completion notifications with Ghostty/tmux click-to-focus |
| 8 | [`@async23/pi-tmux-window-wrap`](./packages/tmux-window-wrap) | tmux | Report Pi agent activity to aipane's tmux status indicator |

## Development

Test a package directly from the repository:

```bash
pi --no-extensions -e ./packages/codex-fast
pi --no-extensions -e ./packages/context-control
pi --no-extensions -e ./packages/skill-control
pi --no-extensions -e ./packages/mcp-control
pi --no-extensions -e ./packages/tool-control
pi --no-extensions -e ./packages/pi-sessions-studio
pi --no-extensions -e ./packages/notify
pi --no-extensions -e ./packages/tmux-window-wrap
```

Inspect the files that would be published:

```bash
npm pack --workspace packages/codex-fast --dry-run
npm pack --workspace packages/context-control --dry-run
npm pack --workspace packages/skill-control --dry-run
npm pack --workspace packages/mcp-control --dry-run
npm pack --workspace packages/tool-control --dry-run
npm pack --workspace packages/pi-sessions-studio --dry-run
npm pack --workspace packages/notify --dry-run
npm pack --workspace packages/tmux-window-wrap --dry-run
```

Run package tests:

```bash
npm test
```

## License

[MIT](./LICENSE)
