---
name: generate-architecture-doc
description: >
  Templates for component diagrams, sequence diagrams, and API reference docs
  for Spring Boot microservices. Auto-loaded when documentation-agent runs
  or when creating technical documentation for any feature.
---

# Generate Architecture Documentation

## Component Diagram (ASCII)
```
┌───────────────────────────────────────┐
│           REST Client                 │
└─────────────────┬─────────────────────┘
                  │ HTTP/JSON
┌─────────────────▼─────────────────────┐
│        <Entity>Controller             │
│        /api/v1/<entities>             │
└─────────────────┬─────────────────────┘
                  │
┌─────────────────▼─────────────────────┐
│  <Entity>Service → ServiceImpl        │
└──────────┬────────────────────────────┘
           │ JPA
┌──────────▼────────────────────────────┐
│       <Entity>Repository              │
└──────────┬────────────────────────────┘
           │ SQL
┌──────────▼────────────────────────────┐
│            Database                   │
└───────────────────────────────────────┘
```

## Sequence Diagram Template
```
Client   Controller   ServiceImpl   Repository   DB
  │           │             │            │         │
  │─POST─────►│             │            │         │
  │           │─create(r)──►│            │         │
  │           │             │─save()────►│         │
  │           │             │            │─INSERT─►│
  │           │             │            │◄─saved──│
  │           │◄─Response───│            │         │
  │◄─200──────│             │            │         │
```

## docs/ Folder Convention
```
docs/
  architecture.md      — component diagram + layer table
  api.md               — endpoint reference with request/response examples
  sequence-diagram.md  — request flow diagrams for key scenarios
```
