# Developer Notes

A growing, practical reference library for software engineering, backend development, system design, databases, infrastructure, and production engineering.

These notes are written for repeated use: start with the concepts, follow the examples, and return to the troubleshooting and revision sections when implementing or debugging real systems.

## Contents

### Software engineering workflows

#### [Git & GitHub Master Notes](git_github_master_notes.md)

A practical handbook for everyday version control and collaborative development:

- Git's working tree, staging area, commits, and repository internals
- Branching, merging, rebasing, cherry-picking, and conflict resolution
- Reset, revert, reflog, stash, and recovery workflows
- Remote repositories, authentication, tags, releases, and GitHub CLI
- Pull requests, reviews, collaboration workflows, and GitHub Actions
- Common errors, troubleshooting, and end-to-end command examples

### Backend, data, and system design

#### [Domains and DNS System Design Notes](domains_dns_system_design_notes.md)

A conceptual and troubleshooting guide to how domains connect users to applications:

- Domain registration, registrars, DNS hosting, and application hosting
- DNS hierarchy, delegation, nameservers, and glue records
- A, AAAA, CNAME, MX, TXT, NS, CAA, and other DNS records
- DNS resolution, caching, TTL, propagation, and troubleshooting
- HTTPS, TLS certificates, redirects, and certificate validation
- CDNs, load balancing, failover, email DNS, and disaster recovery

#### [Neo4j & Cypher Notes](neo4j.md)

A hands-on reference for graph databases and querying connected data:

- Graph database concepts, nodes, relationships, and properties
- Cypher syntax, patterns, filtering, aggregation, and ordering
- Creating, matching, updating, and deleting graph data
- Data modelling, constraints, indexes, and query planning
- Importing data and practical graph-query examples
- Common query patterns and revision notes

### Infrastructure, containers, and observability

#### [Docker & Docker Desktop Notes](docker.md)

A scenario-driven guide to containerization, Docker internals, and production workflows:

- Images, containers, Dockerfiles, and the container lifecycle
- Docker Engine architecture: CLI, API, dockerd, containerd, shims, runc, and the kernel
- Image layers, copy-on-write, content addressing, cache invalidation, and layer sharing
- Registry push/pull internals, OCI manifests, digests, and multi-platform images
- OverlayFS, containerd snapshotters, volumes, bind mounts, and storage lifecycle
- Linux namespaces, cgroups, networking internals, DNS, NAT, and port publishing
- BuildKit, LLB, external cache, multi-stage builds, and build secrets
- Security boundaries, daemon configuration, Compose, Swarm, Kubernetes, and production operations

#### [OpenTelemetry & Observability Notes](opentelemetry_observability_notes.md)

A detailed engineering handbook for instrumenting, collecting, and investigating telemetry:

- Observability fundamentals, monitoring, and reliability metrics
- Metrics, logs, traces, and profiling
- OpenTelemetry API, SDK, resources, instrumentation, and exporters
- Java automatic and manual instrumentation examples
- Metric instruments, aggregation, cardinality, spans, and trace context
- W3C Trace Context, propagators, baggage, and log correlation
- Semantic conventions and telemetry naming
- Collector receivers, processors, exporters, extensions, connectors, and pipelines
- Agent and gateway deployment patterns
- Batching, queues, retries, sampling, scaling, and data-loss considerations
- Debugging workflows, production checklist, and quick revision tables

## How to use this repository

- **Learn:** Begin with the fundamentals and architecture sections before moving to implementation.
- **Implement:** Use the code, command, and configuration examples as starting points; adapt them to the versions and environment in use.
- **Debug:** Use the troubleshooting sections as structured investigation checklists.
- **Revise:** Use comparison tables, summaries, and quick-reference sections to refresh concepts.

## Notes and examples

- Examples are illustrative unless explicitly stated otherwise. Replace placeholder values before running commands.
- Check the official documentation for the exact versions of tools, SDKs, frameworks, and services used in a project.
- Infrastructure and production configuration should be validated in a safe environment before deployment.
- Avoid committing credentials, tokens, private keys, personal data, or other secrets to notes or example configurations.

## Repository structure

The repository keeps each major subject in its own Markdown file so that notes can grow without making one oversized document. The README acts as the navigation index; topic-specific explanations, examples, diagrams, and troubleshooting guidance belong in their respective files.
