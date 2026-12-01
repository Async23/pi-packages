# Async23 Pi Packages

[![License: MIT](https://img.shields.io/github/license/Async23/pi-packages?style=flat-square)](LICENSE)
[![Packages: 8](https://img.shields.io/badge/Packages-8-0969DA?style=flat-square)](#扩展包列表)
[![TypeScript](https://img.shields.io/badge/TypeScript-ESM-3178C6?style=flat-square&logo=typescript&logoColor=white)](package.json)
[![Node 20+](https://img.shields.io/badge/Node-20%2B-339933?style=flat-square&logo=node.js&logoColor=white)](package.json)

[English](./README.md) | **简体中文**

面向 [Pi 编程代理](https://pi.dev) 的多包 Monorepo，收录 8 个可独立安装、独立测试的 TypeScript 运行时扩展。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/overview-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/overview-light.svg" />
  <img alt="Async23 Pi Packages 扩展包架构总览" src="docs/assets/overview-light.svg" width="100%" />
</picture>

## 扩展包列表

| 序号 | 包名 | 入口 / 范围 | 说明 |
| --- | --- | --- | --- |
| 1 | [`@async23/pi-codex-fast`](./packages/codex-fast) | `/fast` | 通过 `/fast` 切换 OpenAI Codex Fast 模式 |
| 2 | [`@async23/pi-context-control`](./packages/context-control) | `/context` | 通过 `/context` 交互式启用或禁用 Context 指令文件 |
| 3 | [`@async23/pi-skill-control`](./packages/skill-control) | `/skills` | 展示原生 Skill 调用路径，并屏蔽或恢复已发现的 Skill |
| 4 | [`@async23/pi-mcp-control`](./packages/mcp-control) | `/mcp` | 通过 `/mcp` 管理 Agent 级 MCP 配置、连接、工具、资源与提示词 |
| 5 | [`@async23/pi-tool-control`](./packages/tool-control) | `/tools` | 通过 `/tools` 按会话分支检查并控制暴露给模型的 Tool 集合 |
| 6 | [`@async23/pi-sessions-studio`](./packages/pi-sessions-studio) | `/studio` | 本地会话可观测与复盘工作台，提供 `/studio` 与浏览器界面 |
| 7 | [`@async23/pi-notify`](./packages/notify) | macOS | macOS 原生完成通知，支持点击返回对应 Ghostty / tmux 窗格 |
| 8 | [`@async23/pi-tmux-window-wrap`](./packages/tmux-window-wrap) | tmux | 向 aipane 的 tmux 状态栏上报 Pi 运行状态 |

## 本地开发与验证

直接加载单个扩展进行本地测试：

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

预览发布包内容（dry-run）：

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

运行单元测试：

```bash
npm test
```

## 许可证

[MIT](./LICENSE)
