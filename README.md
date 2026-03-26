# Corpus

A structured knowledge base for personal and professional knowledge management.

## What is a Corpus?

A Corpus is a collection of markdown files organized by convention, tracked in git. It separates **knowledge storage** from **access tooling** — you own your knowledge, tools like [Lux](https://github.com/nwshq/lux) provide search and validation.

## Getting Started

```bash
# Clone this template
gh repo create my-corpus --template nwshq/corpus-template --private
cd my-corpus

# Or fork and clone
git clone git@github.com:YOUR_ORG/my-corpus.git
```

## Structure

```
corpus/
├── explorations/           # Cross-cutting explorations
├── methodology/            # Standards and conventions
└── knowledge/
    ├── 00_infrastructure/  # Shared tooling, systems
    ├── 10_clients/         # Professional/client work
    └── 20_personal/        # Personal knowledge
```

See [STRUCTURE.md](./STRUCTURE.md) for full details.

## Integration with Lux

[Lux](https://github.com/nwshq/lux) provides:
- **Search** — Full-text search across your Corpus
- **Lint** — Validate naming and structure conventions
- **MCP Server** — AI assistant integration

```bash
# Point Lux at your Corpus
export LUX_CORPUS_PATH=/path/to/your/corpus

# Search
lux search "project planning"

# Validate conventions
lux lint
```

## Conventions

All artifacts follow naming conventions:
- **Explorations:** `YYYY-MM-DD-slug.md`
- **Payloads:** `YYYY-MM-DD-slug/` (directory with `TASKS.md`)
- **Communications:** `YYYY-MM-DD-subject.md`

See [methodology/artifact-conventions.md](./methodology/artifact-conventions.md) for details.

## License

Your Corpus is yours. This template is provided under MIT.
