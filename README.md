# Harbor Fleet

Package registry for the [Harbor CLI](https://github.com/SailorWebFramework/Harbor-CLI). Each package definition tells Harbor how to install, configure, and run tooling for a given dependency.

## Adding a Package

Create a JSON file in `packages/` following the schema, then add an entry to `registry.json`.

## Package Schema

| Field | Description |
|-------|-------------|
| `name` | Package identifier used with `harbor install <name>` |
| `spm` | Swift Package Manager dependency info (url, version, target) |
| `head` | HTML `<head>` entries to inject at build/serve time |
| `tooling` | Optional CLI tooling to run alongside dev server |
