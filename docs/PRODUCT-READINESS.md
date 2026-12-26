# SyncWeft product readiness

**Disposition: PACKAGE/EXTEND first; implementation and release DEFER.** Repository creation is authorized by the portfolio-wide 133-repository authorization, but that does not change the package-first product disposition or establish consumer adoption.

## Proposed shared capability

Reusable integration connector primitives: typed adapters, authentication, pagination, rate limits, retries, sync cursors/checkpoints, deduplication, conflict resolution, webhooks, and replay. Consumers own business mappings and domain semantics.

## Required evidence before implementation/release

1. Named canonical maintainer and explicit support commitment.
2. At least two confirmed consumers with maintainer evidence; planning mappings alone do not count.
3. Versioned contracts for connectors, auth, pagination, cursors/checkpoints, retries/idempotency, webhooks, replay, and errors.
4. Supported runtimes, dependency policy, compatibility, deprecation, and security-update strategy.
5. Consumer-facing conformance fixtures for pagination drift, rate limits, partial failures, retries, duplicate events, replay, and conflict resolution.
6. Credential handling, least privilege, rotation, tenant isolation, data minimization, retention, audit, and connector-specific permissions.
7. Evidence that package/SDK/adapter is the smallest suitable distribution form; no standalone service without independent deployment/versioning evidence.

## Candidate consumers and shared dependencies

The planning record maps autonomous customer operations, FMCG/customer intelligence, B2B revenue intelligence, conversational app builder, support center, regulatory/legal risk, host revenue distribution, provider verification, family health navigation, partner intelligence, trade execution, network resilience, construction procurement, seller operations, CRM, customer interaction intelligence, embedded insurance, renewable-energy settlement, freight, health documents, health-product trust, philanthropy, market sentiment, and customer interaction decisioning as potential consumers. None is a confirmed adopter. Verify contracts, maintainers, data permissions, and operational status before integration.

## Explicit non-claims

No production connector, sync engine, webhook delivery, consumer adoption, connector coverage, or hosted integration service is implemented or verified.
