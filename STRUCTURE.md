# Corpus Structure

Quick reference for directory layout and conventions.

## Directory Layout

```
corpus/
│
├── explorations/                       # Cross-cutting explorations
│   └── YYYY-MM-DD-slug.md              # Not tied to a specific project
│
├── methodology/                        # Standards and conventions
│   └── artifact-conventions.md         # Naming & location rules
│
└── knowledge/
    │
    ├── 00_infrastructure/              # Shared infrastructure
    │   └── ...
    │
    ├── 10_clients/                     # Client/professional work
    │   └── <client>/
    │       ├── README.md               # Client overview
    │       ├── communications/         # Emails, meetings, calls
    │       │   └── YYYY-MM-DD-subject.md
    │       └── projects/
    │           └── <project>/
    │               ├── README.md       # Project overview
    │               ├── explorations/   # Project explorations
    │               │   └── YYYY-MM-DD-slug.md
    │               └── payloads/       # Implementation payloads
    │                   └── YYYY-MM-DD-slug/
    │                       └── TASKS.md
    │
    └── 20_personal/                    # Personal knowledge
        ├── learning/                   # Courses, books, research
        ├── interests/                  # Hobbies, side projects
        ├── health/                     # Health tracking
        ├── finance/                    # Financial planning
        ├── relationships/              # People, networks
        └── reflections/                # Journal, retrospectives
```

## Numbering Convention

| Prefix | Category | Purpose |
|--------|----------|---------|
| `00_` | Infrastructure | Shared tooling, cross-cutting systems |
| `10_` | Clients | Professional/client work |
| `20_` | Personal | Personal knowledge and life |
| `30_+` | Reserved | Future expansion |

## Artifact Conventions

| Type | Pattern | Location |
|------|---------|----------|
| Cross-cutting exploration | `YYYY-MM-DD-slug.md` | `explorations/` |
| Project exploration | `YYYY-MM-DD-slug.md` | `knowledge/.../projects/<name>/explorations/` |
| Implementation payload | `YYYY-MM-DD-slug/` | `knowledge/.../projects/<name>/payloads/` |
| Communication | `YYYY-MM-DD-subject.md` | `knowledge/.../clients/<name>/communications/` |

## Adding New Content

### New Client
```bash
cp -r knowledge/10_clients/_template knowledge/10_clients/acme-corp
# Edit README.md with client details
```

### New Project
```bash
cp -r knowledge/10_clients/_template/projects/_template \
      knowledge/10_clients/acme-corp/projects/web-app
# Edit README.md with project details
```

### New Exploration
```bash
# Cross-cutting
touch explorations/2026-02-15-my-idea.md

# Project-scoped
touch knowledge/10_clients/acme/projects/web-app/explorations/2026-02-15-feature.md
```

### New Payload
```bash
mkdir knowledge/10_clients/acme/projects/web-app/payloads/2026-02-15-feature
touch knowledge/10_clients/acme/projects/web-app/payloads/2026-02-15-feature/TASKS.md
```
