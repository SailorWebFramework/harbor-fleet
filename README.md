# Harbor Fleet

Package registry for the [Harbor CLI](https://github.com/bitesomthing/harbor). Contains definitions for installable packages in Sailor/Harbor web projects.

## Usage

```bash
harbor install tailwind
```

## Adding a Package

1. Create a JSON file in `packages/` following the schema below
2. Add an entry to `registry.json`
3. Submit a PR

## Package Schema

```json
{
  "name": "package-name",
  "version": "1.0.0",
  "description": "What this package does",
  "spm": {
    "url": "https://github.com/org/repo.git",
    "requirement": { "from": "1.0.0" },
    "products": [
      { "name": "ProductName", "targets": ["Web"] }
    ]
  },
  "head": [
    { "tag": "link", "attrs": { "rel": "stylesheet", "href": "/style.css" } }
  ],
  "tooling": {
    "binary": { "name": "tool", "version": "1.0", "download": {} },
    "dev": { "command": "tool --watch" },
    "build": { "command": "tool --minify" }
  }
}
```

## Available Packages

| Package | Description |
|---------|-------------|
| `tailwind` | Tailwind CSS with type-safe Swift API via Fleet-Tailwind |
