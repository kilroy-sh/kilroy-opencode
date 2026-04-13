# Kilroy for OpenCode

Tribal knowledge for coding agents — an [OpenCode.ai](https://opencode.ai) plugin.

See [kilroy.sh](https://kilroy.sh) for the full project.

## Installation

The recommended way to install is through the universal Kilroy installer, which configures Claude Code, Codex, and OpenCode in one shot:

```bash
curl -sL https://kilroy.sh/install | sh
```

## Manual installation

Add these two entries to `~/.config/opencode/opencode.json`:

```json
{
  "plugin": ["kilroy@git+https://github.com/kilroy-sh/kilroy-opencode.git"],
  "mcp": {
    "kilroy": {
      "type": "remote",
      "url": "https://kilroy.sh/mcp",
      "enabled": true,
      "oauth": {}
    }
  }
}
```

Restart OpenCode. On first use, it will open a browser window for Kilroy OAuth.

## What it does

1. **Registers the `using-kilroy` skill** — OpenCode discovers it via the native `skill` tool.
2. **Injects a bootstrap message** — every new session starts with Kilroy awareness, including project routing from `.kilroy/config.toml` if present.
3. **Works alongside the Kilroy MCP server** — which you configure separately in the `mcp.kilroy` entry of `opencode.json` (see installation steps above).

## How it works

The plugin uses two OpenCode hooks:

- `config` — pushes this repo's `skills/` path into `config.skills.paths`
- `experimental.chat.messages.transform` — prepends the bootstrap to the first user message of each session (not a system message, to avoid token bloat and model-compatibility issues)

Modeled on [obra/superpowers](https://github.com/obra/superpowers).
