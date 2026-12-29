# SyncWeft — Project Positioning and Repository Metadata

This document records the evidence-based product position and public discovery metadata for SyncWeft. Keep it aligned with the [README](../README.md) and [product-readiness decision](PRODUCT-READINESS.md).

## One-sentence description

SyncWeft is a proposed shared capability for reusable integration connector primitives, including typed adapters, authentication, pagination, rate limits, retries, sync cursors/checkpoints, deduplication, conflict resolution, webhooks, and replay.

**Maturity:** candidate shared capability; implementation and release are deferred. The repository is an engineering foundation, not a functioning connector platform.

## The problem space

Products often need to connect external systems with different authentication models, pagination behavior, rate limits, event semantics, and failure modes. Reimplementing these concerns in each product can create inconsistent retry behavior, fragile synchronization, and duplicated maintenance.

A shared capability may provide reusable technical primitives while leaving each consumer in control of business mappings, domain semantics, permissions, and consequential decisions. The value of that boundary must be demonstrated by actual consumers rather than assumed from a list of potential integrations.

## Proposed capability

Subject to consumer evidence and explicit contracts, SyncWeft may provide:

- Typed connector and adapter interfaces with capability/version negotiation.
- Authentication and authorization helpers that preserve consumer-owned identity and permissions.
- Pagination, rate-limit, retry, and error-handling primitives.
- Sync cursors, checkpoints, idempotency, and duplicate-event handling.
- Webhook validation, delivery, replay, and conflict-resolution primitives.

These are proposed components, not shipped features. No external connector, sync reliability, throughput, or coverage claim is currently supported by production evidence.

## Distribution and ownership

### PACKAGE/EXTEND first

The default distribution should be versioned packages, SDKs, adapters, and stable contracts embedded in consumer-owned workflows. Do not create a standalone hosted integration platform unless confirmed consumer requirements justify separate deployment and versioning.

### Consumer-owned business semantics

Consumers retain their own domain mappings, authorization decisions, tenant policies, data retention, and business outcomes. SyncWeft's possible role is limited to reusable connector and synchronization primitives.

No external system, connector, consumer integration, or shared dependency is assumed available until its maintainer, contract, version, permissions, and operational status are verified. Planning references are not confirmed adopters.

## Intended audience

Candidate users may include engineering teams building products that need multiple external-system integrations and want shared connector contracts without transferring domain policy to a central service. These are exploratory users, not confirmed customers or adopters.

The first consumer, supported systems, runtime targets, and exact integration boundary remain undecided.

## Security and reliability principles

Any future implementation must address:

- Least-privilege scopes and explicit authorization for each connector.
- Secret handling, rotation, tenant isolation, and secure configuration.
- Data minimization, retention, audit, and source-system permissions.
- Rate-limit awareness, bounded retries, idempotency, and replay safety.
- Cursor/checkpoint correctness across pagination drift and partial failures.
- Duplicate events, out-of-order delivery, conflict handling, and safe recovery.
- Versioned contracts, compatibility, deprecation, and security updates.

A successful retry or webhook acknowledgement must not be confused with a completed business action in a consumer system.

## What SyncWeft is not

- Not a currently operating connector or synchronization service.
- Not a catalogue of verified production integrations.
- Not a consumer's business mapping, authorization policy, or decision engine.
- Not a guarantee of exactly-once delivery or zero data loss.
- Not a central hosted integration platform by default.
- Not a confirmed adopter or production dependency for any mapped repository.

## Readiness gates

Implementation remains **DEFER** until:

1. A canonical maintainer and explicit support commitment are named.
2. At least two confirmed consumers provide maintainer-backed requirements.
3. Versioned contracts for connectors, authentication, pagination, cursors/checkpoints, retries/idempotency, webhooks, replay, and errors are defined.
4. Supported runtimes, dependency policy, compatibility, deprecation, and security-update strategy are approved.
5. Consumer-facing conformance fixtures cover pagination drift, rate limits, partial failures, retries, duplicate events, replay, and conflict resolution.
6. Credential handling, least privilege, rotation, tenant isolation, data minimization, retention, audit, and connector-specific permissions are documented.
7. Package/SDK/adapter distribution is shown to be the smallest suitable form; a standalone service requires independent deployment/versioning evidence.

## Deferred decisions

Do not infer the following from the repository name or engineering scaffold:

- Canonical maintainer, first consumer, and supported external systems.
- Supported languages/runtimes and dependency policy.
- Connector capability/version negotiation and compatibility rules.
- Authentication methods, permission scopes, secret ownership, and tenant boundaries.
- Cursor/checkpoint semantics, retry limits, idempotency scope, replay, and conflict resolution.
- Distribution model, support commitments, and final brand.

## Recommended GitHub About metadata

### Description

Proposed description:

> Package-first integration connector primitives for typed adapters, authentication, pagination, retries, sync checkpoints, and webhooks.

This describes the proposed capability only; it must not imply that connectors or synchronization are implemented.

### Website

Do not set a separate website until a dedicated, maintained SyncWeft documentation site or demo exists.

### Topics

Suggested focused topics:

- `integration-connectors`
- `api-integration`
- `data-synchronization`
- `webhooks`
- `idempotency`
- `developer-tools`
- `sdk`

Revisit topics when verified public capabilities change. Avoid tags implying production connector coverage or guaranteed delivery.

## Public messaging

**Short:** Proposed package-first building blocks for safer system integrations.

**Medium:** SyncWeft explores reusable typed connectors, authentication, pagination, retry/idempotency, synchronization checkpoints, and webhook primitives that consumers can extend inside their own workflows.

**Technical differentiator to validate:** Shared connector lifecycle primitives may reduce duplicated integration engineering while preserving consumer-owned permissions and business semantics. This remains a hypothesis until confirmed consumers, stable contracts, and conformance evidence exist.

## Evidence required for stronger claims

Do not claim production integrations, sync reliability, connector coverage, zero-loss delivery, consumer adoption, or hosted-service readiness without corresponding evidence. Consumer confirmation, permissioned conformance fixtures, reproducible failure/replay tests, and documented security boundaries are prerequisites.
