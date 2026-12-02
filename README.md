# AADML plugins

AADML's official plugin marketplace for [AADML Code](https://aadml.com). Each plugin adds skills, slash commands,
agents, hooks or MCP servers to the agent. The format is Claude Code's (`.claude-plugin/marketplace.json` and
`.claude-plugin/plugin.json`), so these plugins also install in Claude Code.

## Use it

AADML Code lists this marketplace by default. To add it by hand:

```
/plugin marketplace add aadml/aadml-plugins
```

Then `/plugin` to browse and install. Installing shows everything a plugin brings, including the exact commands its
hooks and MCP servers run, and asks you first. A plugin does nothing until you turn it on.

## What is here

Plugins reviewed by AADML. Each plugin folder carries its own licence. This repository holds plugin manifests and
plugin folders only.

Report a problem with a plugin at https://github.com/aadml/aadml-code/issues.
