> Russian version: [auth-sdk.ru.md](auth-sdk.ru.md)

# auth-sdk — spec (draft)

> Status: draft
> Draft. Implementation begins once the spec is approved. Length — one page.
> Statuses: draft → approved (set by the maintainer once the spec is approved) → tests-ready
> (after the tests are committed). The hooks read this line — see specs/project.md.

## Purpose
Check access to the operations of a Rust service by Microcore Auth rules and tell the
handler who is calling: an account or another service.

## What it does
| Part (folder of the original) | What it does |
|---|---|
| `authorizer` | Checks a request in order: policy of the operation, token, roles, MFA, token type. On success puts the token data into the context. |
| `authorizer/policies` | Keeps a snapshot of the access policies and finds the one for an operation. |
| `authorizer/roles` | Keeps a snapshot of the roles and matches their rules (patterns) against an operation. |
| `context` | Holds the data of a checked token and returns the actor: account or service. |
| `grpc/interceptor` | Runs the check for unary and streaming gRPC calls. |
| `messaging/middleware` | Runs the same check for bus messages. |
| `tokens/projection` | Keeps a snapshot of the service tokens and answers whether a token exists. |
| `policies` | Reads access policies from `.proto` descriptors. |

Snapshots are requested once at start through the `auth:sync` channel and updated from
`auth:sync:{policies,roles,tokens}:snapshot`. Settings are the original's:
`AUTH_JWT_ACCESS_PUBLIC_KEY` (required, an Ed25519 key in base64) and `AUTH_JWT_ISSUER`
(default `Microcore`). An invalid key is an
error at start that carries the configuration exit code.

## What it takes from the runtime
- a request context that carries typed data from one layer to the next;
- a custom gRPC interceptor and a bus middleware with its own state, access to request metadata and message headers;
- the bus: a shared manager, a router with a raw handler, a message with an empty body;
- telemetry (a span around the check), configuration, logging, errors, the shutdown exit reason.

Besides the runtime: `controller-sdk` (the current operation). The original also takes from
`auth-service` the types of policies, roles and tokens, the token validation and the policy
parser; see the open questions.

## Public interface (sketch)
Not fixed in this draft: it depends on the runtime's interface spec. Signatures are added
here once that spec is approved, before this one is approved.

## What it does not do
- It does not issue tokens and does not store accounts or roles — that is the auth service, it stays in Go.
- It does not determine the operation — that is `controller-sdk`, its layer runs first.

## Hidden / exposed
Exposed: the authorizer, the context with the actor, the interceptor and the middleware, as
in the original. Hidden: the snapshot format, the channels and the pattern and token libraries.

## Open questions
1. **Crate split.** The plan is a crate per folder plus an umbrella crate, as in the runtime.
2. **Parts of `auth-service`.** The types and the token validation are needed here; where
   they live (inside this SDK or a crate of their own) is settled before approval.
3. **`policies`.** In the original it delegates to `auth-service`. Port it now, or leave it
   until a Rust service needs it.

## Scenarios (Gherkin)
```gherkin
Feature: access check

  Scenario: a permitted call
    Given a protected operation and a valid token whose role allows it
    When a request arrives
    Then the handler runs and sees the actor in the context

  Scenario: a public operation
    Given the policy of the operation is public
    When a request arrives without a token
    Then the handler runs

  Scenario: no token
    Given a protected operation
    When a request arrives without a token
    Then it is refused with Unauthenticated and the code INVALID_TOKEN

  Scenario: the role does not allow the operation
    Given a protected operation and a valid token without the needed role
    When a request arrives
    Then it is refused with PermissionDenied and the code INSUFFICIENT_PERMISSIONS

  Scenario: the snapshot has not arrived yet
    When a request arrives before the first policy snapshot
    Then it is refused with PermissionDenied and the code AUTHORIZER_NOT_READY
```

> Expected values in the tests are taken from the behavior of the original (Microcore, Go).
