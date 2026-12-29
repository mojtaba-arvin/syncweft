# SyncWeft

**Status: candidate shared capability — product implementation and release readiness are deferred.**

SyncWeft is a proposed home for reusable integration connector primitives: typed adapters, authentication, pagination, rate limits, retries, sync cursors and checkpoints, deduplication, conflict resolution, webhooks, and replay.

**Distribution principle: PACKAGE/EXTEND first.** Prefer versioned libraries, SDKs, adapters, and stable contracts consumed inside product-owned workflows. Do not create a standalone hosted integration platform unless independent deployment/versioning is justified by confirmed consumer needs.

This repository is a prepared engineering foundation only. It does not currently implement production connectors, sync engines, webhook delivery, authentication providers, or external-system integrations. No confirmed consumer adoption, production credential model, connector conformance suite, or benchmark is connected.

## Proposed shared capability

Potential reusable components include:

- Typed connector and adapter contracts with explicit capability/version negotiation.
- Authentication and authorization helpers that preserve consumer-owned identity and permissions.
- Pagination, rate-limit, retry, and error-handling primitives.
- Sync cursors, checkpoints, idempotency, and duplicate-event handling.
- Webhook validation, delivery, replay, and conflict-resolution primitives.

These are candidate capabilities, not implemented features or reliability claims.

## Ownership and consumer boundaries

Consumers own their business mappings, domain semantics, permissions, and consequential decisions. SyncWeft may provide reusable transport, authentication, synchronization, and connector lifecycle primitives, but it must not decide consumer-specific business outcomes.

No external system, connector, or consumer integration is assumed available until its maintainer, contract, version, permissions, and operational status are verified. Planning consumer mappings are not confirmed adopters.

## Readiness gates

Implementation and release remain deferred until:

1. A canonical accountable maintainer and support commitment are named.
2. At least two actual consumers confirm the shared capability and requirements.
3. Versioned connector, authentication, pagination, cursor/checkpoint, retry/idempotency, webhook, replay, and error contracts are defined.
4. Supported runtimes, dependency policy, compatibility, deprecation, and security-update strategy are approved.
5. Consumer-facing conformance fixtures cover pagination drift, rate limits, partial failures, retries, duplicate events, replay, and conflict resolution.
6. Credential handling, least privilege, secret rotation, tenant isolation, data minimization, retention, audit, and connector-specific permissions are documented.
7. Evidence demonstrates that a package/SDK/adapter is the smallest suitable distribution form; no standalone service without independent deployment/versioning evidence.

See [product readiness](docs/PRODUCT-READINESS.md) and [project positioning](docs/project-positioning.md) for the current decision and evidence requirements.

## Explicit non-claims

SyncWeft does not currently claim:

- Production connector or external-system integrations.
- A working synchronization engine or webhook delivery service.
- Connector coverage, sync reliability, or benchmarked performance.
- Confirmed consumer adoption or production credential handling.
- A hosted integration platform or consumer-specific business logic.

## Repository and engineering foundation

The repository includes a shared engineering baseline and agent guidance inherited from the GitHub Repository Bootstrap template. Those files provide repository governance and development scaffolding; they are not SyncWeft product capabilities. Product-specific documentation and decisions remain repository-owned.

For contribution and repository workflow requirements, start with [AGENTS.md](AGENTS.md). Do not interpret engineering scaffolding, templates, or Skills as evidence of implemented connector or synchronization functionality.
