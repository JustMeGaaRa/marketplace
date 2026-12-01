# justmegaara

A Claude Code plugin marketplace for the plugins and skills built by [JustMeGaaRa](https://github.com/JustMeGaaRa).

## Install

Add the marketplace once, then install any plugin from it:

```shell
claude plugin marketplace add JustMeGaaRa/marketplace
claude plugin install librarian@justmegaara
```

## Update

```shell
claude plugin marketplace update justmegaara
claude plugin update librarian@justmegaara
```

## Plugins

| Plugin | What it does | Source |
|---|---|---|
| `librarian` | Capture, recall and tidy notes in an Obsidian vault | [librarian-skills](https://github.com/JustMeGaaRa/librarian-skills) |

## Adding a plugin

1. Add an entry to `.claude-plugin/marketplace.json`. A plugin can live in its own repository or in `plugins/<name>/` here.
2. Leave `version` out of the entry. The plugin's `plugin.json` sets it, and installed copies update only when it changes.
3. Add a row to the table above.
4. Run `claude plugin validate .` before committing.
