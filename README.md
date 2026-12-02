# Integration Blueprint

Universal, agent-agnostic AI skill for designing secure, resilient, replaceable integrations with external systems.

> **Small boundary. Explicit failure. Safe recovery.**

## What it does

- separates provider adapters from application/domain code;
- defines typed ports, stable errors, and request/response mappings;
- handles auth, secrets, timeouts, retries, backoff, jitter, rate limits, and idempotency;
- treats webhooks as untrusted, duplicated, delayed, and out-of-order input;
- verifies signatures, deduplicates events, acknowledges durable acceptance quickly;
- keeps logs and telemetry useful without leaking secrets or payloads;
- verifies adapters with contract, failure, sandbox, and operational tests.

## Installation

This repository is local pending publication. From the project where you want to use the skill, install it with the `skills` CLI (requires Node.js):

```powershell
npx skills add "E:\OTHER\CODDING\skills\integration-blueprint"
```

Or copy [SKILL.md](SKILL.md) into a location supported by your agent, for example:

```text
.claude/skills/integration-blueprint/SKILL.md
.agents/skills/integration-blueprint/SKILL.md
.github/skills/integration-blueprint/SKILL.md
```

Once published, the intended installation command will be:

```bash
npx skills add happycloudwtf/integration-blueprint
```

## Activation

Use explicitly:

```text
Use Integration Blueprint to design the provider adapter and webhook flow before implementing this API integration.
```

It should also activate for SDK/API clients, webhooks, queues, auth, signing, rate limits, retries, idempotency, external providers, and integration failure handling.

## Scope

Use this skill for **provider-specific behavior at the external boundary**. Use Configuration Blueprint for **the deploy-time values, defaults, and secret references the adapter consumes**. Both skills work independently.

## Manual scenario checks

Use these checks on a project applying the skill, with fakes or an isolated provider sandbox.

1. **Timeout:** force DNS/connect/read or provider delay and verify deadlines cancel work and return a stable domain error.
2. **Retry classification:** verify transient 5xx/rate-limit responses use capped exponential backoff with jitter, while 4xx validation/auth errors do not retry.
3. **Ambiguous side effect:** timeout after a create request and verify reconciliation/idempotency prevents a duplicate.
4. **Webhook acceptance:** against a local test endpoint, use provider test fixtures to check that invalid or stale deliveries do not enqueue work. Fail the durable store and verify no success acknowledgement; deliver an accepted event twice and verify a single business effect.
5. **Out-of-order delivery:** deliver related test events in reverse order and verify state reconciliation does not assume event order.
6. **Secret hygiene:** confirm headers, tokens, signatures, raw payloads, and personal data are absent from logs and fixtures.
7. **Provider outage:** disable the provider and verify the documented fallback or fail-closed behavior.

## Sources

- [AWS Builders' Library: Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
- [AWS Secrets Manager best practices](https://docs.aws.amazon.com/secretsmanager/latest/userguide/best-practices.html)
- [OpenFeature provider specification](https://openfeature.dev/specification/sections/providers/)
- [OpenFeature flag evaluation](https://openfeature.dev/specification/sections/flag-evaluation/)
- [Stripe: Idempotent requests](https://docs.stripe.com/api/idempotent_requests)
- [Stripe: Webhooks](https://docs.stripe.com/webhooks)
- [Agent Skills specification](https://agentskills.io/specification)
- [Blueprint collection](https://github.com/happycloudwtf/codebase-blueprint/blob/main/BLUEPRINTS.md)

## License

MIT. See [LICENSE](LICENSE).
