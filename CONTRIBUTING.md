# Contributing

Thanks for your interest in the Solopreneur Superpowers marketplace.

## Reporting issues

Open a GitHub issue describing the plugin, what you expected, and what happened.

## Proposing changes

1. Fork and branch.
2. Make your change. Keep plugins **white-label clean** — no personal/absolute paths, no secrets, no vault- or app-specific wiring.
3. Validate locally:
   ```bash
   claude plugin validate .                 # whole marketplace
   claude plugin validate ./plugins/<name>  # a single plugin
   ```
4. Open a PR describing the change.

## Conventions

- Plugin and marketplace names are **kebab-case** (lowercase + hyphens).
- Each plugin owns its metadata in `plugins/<name>/.claude-plugin/plugin.json` (name, description, version, author, license, keywords). The marketplace catalog lists only `name`, `source`, `description`, `category` — this keeps a single source of truth and avoids version drift.
- Bump the plugin's `version` in its `plugin.json` on every release.
- **Never commit secrets or API keys.** User-supplied secrets use `userConfig` with `"sensitive": true` and are referenced as `${user_config.<key>}` — never hard-coded.

## License

By contributing you agree your contributions are licensed under the [MIT License](./LICENSE).
