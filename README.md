# Thunk.AI plugin for Claude

Build, test and analyze [Thunk.AI](https://thunk.ai) thunks (AI workflow automations) from
Claude. This repository is the `thunk-claude-marketplace` marketplace, with one plugin, `thunk-ai`: the
Thunk.AI FDA MCP (`https://postern.thunk.ai/api/builder/mcp`), the thunk-guide skill and the
other Thunk.AI skills, and `/thunk` commands in Claude Code. It is the plugin listed in Claude's
plugin directory.

## Claude Code

```bash
claude plugin marketplace add ThunkAI/thunk-claude-marketplace
claude plugin install thunk-ai@thunk-claude-marketplace
```

Then run `/mcp`, select `plugin:thunk-ai:thunk-fda`, choose **Authenticate** and sign in with
your Thunk.AI account. Turn on auto-update under `/plugin` → **Marketplaces** →
`thunk-claude-marketplace`.

Use either this plugin or `thunk-prod` from [ThunkAI/thunk-plugins](https://github.com/ThunkAI/thunk-plugins),
not both: with both, the skills load twice. For Codex, use ThunkAI/thunk-plugins.

## About this repository

The files here are generated from Thunk.AI's own repository and published automatically, so
pull requests can't be merged here. To report a problem or suggest a change, open an issue.

Licensed under the [Apache License 2.0](LICENSE).
