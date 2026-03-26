# Clients

Professional and client work organized by client/organization.

## Structure

Each client gets a directory:

```
10_clients/
└── <client-name>/
    ├── README.md           # Client overview, contacts, context
    ├── communications/     # Emails, meetings, calls
    └── projects/
        └── <project>/
            ├── README.md       # Project overview
            ├── explorations/   # Project explorations
            └── payloads/       # Implementation payloads
```

## Adding a New Client

```bash
cp -r _template <client-name>
# Edit README.md with client details
```

## Naming

Use lowercase, hyphenated names:
- `acme-corp/`
- `nwshq/`
- `personal-consulting/`
