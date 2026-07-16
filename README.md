# hello-world — sample PATAPIM plugin

The canonical starter plugin for [PATAPIM](https://patapim.ai). Demonstrates the full contribution surface:

- **MCP tools** — every Claude Code / Codex session inside PATAPIM gets `plugin_hello_world_echo` and `plugin_hello_world_count_terminals`
- **Commands** — "Say hello" / "Count terminals" buttons on the plugin card
- **Instruction block** — standing context injected into your AI memory files while enabled
- **Panel** — a sandboxed UI window (`panel.html`) talking to the Local API with the plugin's scoped token

## Install

From PATAPIM: **Preferences → Local API → Marketplace → Hello World → Install** (it's in the default [community index](https://github.com/G3dar/patapim-plugins)).

Or manually:

```bash
git clone https://github.com/G3dar/patapim-plugin-hello-world ~/.patapim/plugins/hello-world
```

Then enable it in **Preferences → Local API → PATAPIM plugins** and approve its permissions.

## Docs

Writing your own plugin: [patapim-sdk → docs/plugins.md](https://github.com/G3dar/patapim-sdk/blob/main/docs/plugins.md)

MIT licensed.
