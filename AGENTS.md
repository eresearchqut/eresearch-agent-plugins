# AGENTS.md

This repo is a public plugin marketplace for users of QUT eResearch services.
GitHub Copilot CLI is the primary target. The layout is Copilot-canonical with
compatibility metadata for Claude Code and Codex CLI when that does not
compromise Copilot.

## Repo conventions

- No em-dashes in plugin content.
- Keep Copilot metadata authoritative. When adding or changing a plugin, update
  secondary metadata after the Copilot marketplace and plugin manifests.
- Use full `./plugins/<plugin>` marketplace source paths.
- MCP plugins define `mcpServers` in `plugin.json` and keep `.mcp.json` at the
  plugin root.

## Validate before publishing

`copilot plugin marketplace add .` is the priority validation. Also validate
any secondary surface whose metadata changed, such as Codex plugin marketplace
loading.
