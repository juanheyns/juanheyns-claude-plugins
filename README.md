# juanheyns-claude-plugins

Personal Claude Code plugin marketplace. Curated set of plugins maintained by [@juanheyns](https://github.com/juanheyns).

## Install the marketplace

```bash
# From inside Claude Code
/plugin marketplace add juanheyns/juanheyns-claude-plugins
```

## Available plugins

| Name | Description |
|---|---|
| [`socketchat`](https://github.com/juanheyns/claude-channel-socketchat) | Unix-socket channel for Claude Code — host-local IPC for orchestrators, approval gates, and sidecars. |

## Install a plugin

```bash
/plugin install socketchat@juanheyns-claude-plugins
```

## Updating

Changes to this marketplace (new plugins, version bumps) propagate to users when they run:

```bash
/plugin marketplace update juanheyns-claude-plugins
```

Or when Claude Code auto-updates on startup.

## Contributing

This is a personal collection. For individual plugin issues, file them on the plugin's own repository. Marketplace-level issues (catalog entries, metadata) can be filed here.

## License

[MIT](./LICENSE)
