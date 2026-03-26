# Artifact Conventions

**Status:** Active  
**Created:** 2026-02-14  
**Updated:** 2026-02-15  
**Scope:** Explorations, Implementation Payloads, Communications

---

## Overview

Work artifacts follow consistent naming and location conventions. All artifacts live in CORPUS — never in code repositories.

> **Machine-Readable Rules:** See [conventions.json](./conventions.json) for the formal rule definitions that Lux uses for validation.

---

## Core Principle

**CORPUS is the knowledge base. Code repos contain only code.**

---

## Naming Conventions

All artifacts use date-prefixed names:

| Artifact | Pattern | Example |
|----------|---------|---------|
| Exploration | `YYYY-MM-DD-slug.md` | `2026-02-15-feature-design.md` |
| Payload | `YYYY-MM-DD-slug/` | `2026-02-15-api-refactor/` |
| Communication | `YYYY-MM-DD-subject.md` | `2026-02-15-kickoff-meeting.md` |

The date is the creation date. Slug should be lowercase, hyphenated, descriptive.

---

## Location Rules

### Explorations

Explorations live in CORPUS at one of two locations:

**Cross-cutting** (no specific project):
```
CORPUS/explorations/YYYY-MM-DD-slug.md
```

**Project-scoped** (associated with a project):
```
CORPUS/knowledge/10_clients/<client>/projects/<project>/explorations/YYYY-MM-DD-slug.md
```

### Implementation Payloads

Payloads MUST be project-scoped:

```
CORPUS/knowledge/10_clients/<client>/projects/<project>/payloads/YYYY-MM-DD-slug/
├── TASKS.md           # Required
├── BRIEF.md           # Optional overview
└── *.md               # Spec documents
```

### Communications

Communications live under their client:

```
CORPUS/knowledge/10_clients/<client>/communications/YYYY-MM-DD-subject.md
```

---

## Structure Requirements

### Payloads

Every payload directory MUST contain:
- `TASKS.md` — Required, defines the work items

Optional files:
- `BRIEF.md` — Overview and context
- `*.md` — Spec documents, ADRs, etc.

---

## Validation

Lux validates against [conventions.json](./conventions.json):

```bash
lux lint --corpus /path/to/corpus
```

### Severity Levels

| Severity | Meaning |
|----------|---------|
| `error` | Must fix |
| `warning` | Should fix |

---

## Customizing Rules

Edit `conventions.json` to customize rules for your Corpus. The schema is defined by Lux at:
```
https://github.com/nwshq/lux/schemas/conventions.schema.json
```

Rules can be:
- Modified (change patterns, severity)
- Disabled (`"enabled": false`)
- Extended (add new rules following the schema)

---

## Migration

### Deprecated Locations

| Deprecated | Correct |
|------------|---------|
| `CORPUS/implementation-payloads/` | `knowledge/.../projects/<project>/payloads/` |
| Code repo `explorations/` | `knowledge/.../projects/<project>/explorations/` |
| Code repo `payloads/` | `knowledge/.../projects/<project>/payloads/` |
