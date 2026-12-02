---
name: integration-blueprint
description: Design, implement, or review integrations with external APIs, SaaS providers, webhooks, queues, or SDKs. Use when adding a provider adapter, authentication, request mapping, retries, timeouts, idempotency, signature verification, webhook handling, pagination, rate limits, versioning, or failure recovery. Keep application code provider-neutral and make remote failure behavior explicit.
license: MIT
compatibility: Agent Skills-compatible clients; no runtime dependency.
metadata:
  author: happycloudwtf
  version: "0.1.0"
---

# Integration Blueprint

> External systems are unreliable boundaries. Make the boundary small, observable, secure, and replaceable.

Use this skill whenever application code communicates with an API, SDK, queue, webhook sender, cloud service, or feature/configuration provider. Inspect the existing repository, official provider documentation, and current integration conventions before editing.

## Boundary and ownership

Keep the application dependent on a capability-oriented port (for example `PaymentGateway`, `ObjectStore`, or `FlagProvider`), not on vendor SDK classes. The adapter owns authentication, SDK/client construction, request/response translation, provider error mapping, pagination, rate-limit handling, version pinning, connection reuse, and lifecycle. Configuration owns endpoint, credential reference, timeout, retry budget, provider selection, and feature switches; it does not contain integration logic.

A webhook endpoint is also an integration boundary: verify authenticity before trusting payload fields, acknowledge quickly, enqueue durable work, and make processing idempotent.

## Workflow

1. **Inspect and research.** Find existing ports/adapters, HTTP clients, error types, configuration loading, queues, persistence, observability, test fakes, and dependency versions. Read the provider's official API/auth/webhook/error/rate-limit/versioning documentation. Do not infer security behavior from a blog or SDK name.
2. **Write the boundary contract.** Define operations, typed inputs/outputs, domain errors, consistency expectations, timeout/deadline semantics, idempotency requirements, pagination, rate limits, and what the caller can do when the provider is unavailable.
3. **Select authentication safely.** Prefer workload identity or short-lived credentials where supported. Keep secrets in a secret manager, pass them through the approved config boundary, scope least privilege, redact them, and define rotation/revocation. Never put a secret in source, URL query, logs, fixtures, or command-line examples.
4. **Build a thin adapter.** Translate domain types to provider requests and provider responses/errors back to stable domain types. Keep vendor fields and SDK errors inside the adapter. Centralize client construction and avoid one client per request unless the SDK requires it.
5. **Bound every call.** Set connect, read/request, and overall operation deadlines. Ensure the timeout covers DNS/TLS/connection work as appropriate for the client. Propagate cancellation. Do not let a provider call hold a request or worker indefinitely.
6. **Retry deliberately.** Retry only documented transient and retry-safe failures. Choose one retry owner; account for SDK, proxy and queue retries. Use capped attempts and exponential backoff with jitter. Honor documented rate-limit hints such as `Retry-After`; if the required wait exceeds the remaining deadline, stop or defer rather than retrying early. Enforce the caller's total deadline, including backoff.
7. **Protect side effects.** Check the provider's idempotency scope, retention and payload-matching rules. Persist and reuse the same opaque key with the same operation parameters across attempts and worker restarts. A local dedupe record alone cannot prove a timed-out remote write did not happen. If results are ambiguous and safe retry is not guaranteed, reconcile using a documented lookup or escalate; do not mint a new key and repeat the write.
8. **Handle webhooks defensively.** Bound request size and use the official verifier with raw bytes and timestamp tolerance where required. Reject invalid or stale signatures. Validate allowed event types, expected provider account/environment, and tenant authorization before acting. Durably record or enqueue valid work before acknowledging it; acknowledge already accepted duplicates without repeating the effect. Scope dedupe keys to the provider/account and use transactional or idempotent processing so a crash cannot lose an event or repeat its effects. Do not assume order; reconcile with provider state when necessary.
9. **Control data exposure.** Treat provider content as untrusted input. Validate response shape and size; bound pages/items and detect repeated cursors. Use TLS and keep certificate validation on. Allowlist authorized egress destinations and reject redirects or next-page URLs that leave the allowed scope. Never forward provider credentials to another origin.
10. **Observe without leaking.** Emit low-cardinality metrics for latency, status/error class, retries, rate limits, queue lag, and fallback. Include correlation/request IDs only in sanitized logs or traces where useful. Exclude tokens, signatures, personal data and raw payloads.
11. **Test failure, not just success.** Use a fake port for application tests and contract/integration tests for the adapter. Cover malformed responses, timeout, cancellation, documented throttling, retry exhaustion, ambiguous writes, duplicate/out-of-order webhooks, invalid signatures, replay windows, pagination, schema changes, and redaction. Use isolated sandboxes and explicit credentials; do not make verification depend on live writes.
12. **Document operations.** Record provider/version, scopes, endpoints, limits, timeout/retry policy, webhook registration and rotation, dashboards/alerts, sandbox procedure, rollback, and manual recovery/reconciliation steps.

## Non-negotiable defensive patterns

- A timeout is not a retry policy; configure and test both.
- A successful HTTP response does not prove the requested domain effect; reconcile when the provider is eventually consistent.
- A timeout after a side effect is ambiguous. Use only a documented lookup or reconciliation path before creating again.
- Do not retry authentication failures, validation errors, permission errors, or deterministic conflicts unless the provider explicitly documents otherwise.
- Do not trust a webhook's event type, account/tenant, or object fields before signature verification and authorization checks.
- Do not assume event order, exactly-once delivery, or a single active signing secret during rotation.
- Do not acknowledge an event before it is durably queued or stored.
- Pin provider API/SDK versions and test schema compatibility before upgrading.
- Where the product permits it, use a clearly marked, bounded-staleness fallback for low-risk reads. Do not silently approve access or represent an unconfirmed payment as successful.
- Use Configuration Blueprint for deploy settings, secret references and defaults if available; this skill does not require it.

## Example: a payment request times out

Keep the local operation `pending_confirmation`, not `failed` or `paid`. If the pinned provider API allows safe retries, repeat the same request within the deadline and idempotency window using the persisted key. Otherwise reconcile against the original provider resource or approved operation reference; escalate unresolved cases rather than charging again. Stripe's API v1 can return the original result, including a `500`, for the same key, so another identical response is not evidence that no side effect occurred. Treat this as a provider-specific behavior, not a general HTTP rule.

## Output shape

When proposing or implementing an integration, report:

1. port/adapter boundary and ownership;
2. auth and secret-handling plan;
3. request/response/error mapping;
4. timeout, retry, backoff, jitter, rate-limit, and idempotency policy;
5. webhook/event authenticity, dedupe, ordering, and acknowledgement behavior;
6. observability and data-redaction rules;
7. tests, sandbox/manual scenarios, and operational recovery;
8. sources consulted, prioritizing official provider docs.

## Sources

- AWS Builders' Library, Timeouts, retries, and backoff with jitter: https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/
- AWS Secrets Manager best practices: https://docs.aws.amazon.com/secretsmanager/latest/userguide/best-practices.html
- OpenFeature provider and flag-evaluation specifications: https://openfeature.dev/specification/sections/providers/ and https://openfeature.dev/specification/sections/flag-evaluation/
- Stripe official idempotent requests: https://docs.stripe.com/api/idempotent_requests
- Stripe official webhooks: https://docs.stripe.com/webhooks
- Agent Skills specification: https://agentskills.io/specification
- Blueprint collection: https://github.com/happycloudwtf/codebase-blueprint/blob/main/BLUEPRINTS.md

## Documentation and context continuity

Keep documentation current during the work, not in a final cleanup pass. When a change affects behavior, structure, contracts, data, operations, security, or user-visible behavior, update the nearest authoritative project document in the same slice and record the verification result. If no documented claim changed, do not create noise.

Use the project's existing instruction entry point for agent navigation. Prefer one shared root `AGENTS.md` when the project uses it; for Claude Code, respect the existing `CLAUDE.md` and use `@AGENTS.md` only when supported and appropriate; for OpenCode and other clients, follow their documented instruction-file discovery. Do not create duplicate instruction files merely because several clients exist.

In that entry point, maintain a short routing table with concrete links: the exact skill name and URL/path to its `SKILL.md`, the relevant project document path/section, and when to consult it. Link to the actual checked-out file for project-local skills and to a reviewed repository URL or pinned revision for external skills. Links route context; they do not imply that a client will automatically load another skill.

Before handoff or expected context compaction, update the existing issue, plan, PR, or task record with: objective and non-goals; decisions and reasons; exact changed paths; relevant skill/document links; commands and results; unresolved questions; and one concrete next action. Never put secrets, private prompts, or unverified assumptions in these records. On resume, read the project instruction entry point, then the task record and only the linked sources needed for the next action. Confirm important facts against the current files and diff; treat summaries as pointers, not authority.

