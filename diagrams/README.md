## CQRS Microservice Architecture Diagrams

This folder contains vendor-neutral diagrams for a microservice using the CQRS pattern.

- `cqrs-architecture.mmd`: Mermaid source
- `cqrs-architecture.puml`: PlantUML source

### Render Mermaid

Prerequisites:
- Node.js 18+

Install Mermaid CLI:

```bash
npx --yes @mermaid-js/mermaid-cli -V | cat
```

Render to SVG/PNG/PDF:

```bash
# SVG
npx --yes @mermaid-js/mermaid-cli -i diagrams/cqrs-architecture.mmd -o diagrams/cqrs-architecture.svg

# PNG
npx --yes @mermaid-js/mermaid-cli -i diagrams/cqrs-architecture.mmd -o diagrams/cqrs-architecture.png

# PDF
npx --yes @mermaid-js/mermaid-cli -i diagrams/cqrs-architecture.mmd -o diagrams/cqrs-architecture.pdf
```

### Render PlantUML

Option A: Docker (recommended)

```bash
docker run --rm -v "$PWD":/workspace -w /workspace plantuml/plantuml -tpng diagrams/cqrs-architecture.puml
docker run --rm -v "$PWD":/workspace -w /workspace plantuml/plantuml -tsvg diagrams/cqrs-architecture.puml
```

Option B: Local Java + PlantUML

```bash
# Requires Java 11+ and Graphviz (dot)
plantuml -tpng diagrams/cqrs-architecture.puml
plantuml -tsvg diagrams/cqrs-architecture.puml
```

### Diagram Notes

- Command side handles writes: `Command API` → `Command Handler` → `Aggregate` → `Write DB` and `Event Store`.
- Outbox pattern publishes domain events to `Message Broker` reliably.
- Query side builds read models via `Projector` into `Read DB` and serves via `Query API` (+ optional `Cache`).
- `Saga/Process Manager` orchestrates long-running workflows across services.
- Observability taps show where logs, metrics, and tracing instrumentation typically attach.

