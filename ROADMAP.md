# Roadmap

This roadmap describes proposed improvements to `mero-share-ipo`. Items are not implemented unless they are present in the source code. Priorities may change based on API stability, user feedback, and whether a proposed use is permitted by the service owner.

## Guiding principles

1. **Responsible use first:** do not build features that bypass access controls, rate limits, CAPTCHA, multi-factor authentication, or other service protections.
2. **Protect account holders:** secrets must never be logged, committed, or exposed in errors.
3. **Correctness before automation:** validate inputs and responses; clearly distinguish a request being sent from an application being confirmed.
4. **Test without real transactions:** use mocked HTTP responses for automated tests. Live integration checks must be explicitly opt-in and must not submit applications by default.
5. **Document API uncertainty:** MeroShare endpoints are undocumented and may change. Avoid promising compatibility or reliability that has not been verified.

## P0 — Correctness and safety baseline

- [ ] Fix the application payload's BOID mapping. The current source sets `boid: this.username`; determine the correct field from verified, permitted API behavior and use the appropriate BOID value.
- [ ] Add validation for constructor inputs and method arguments (including BOID, CRN, PIN, script, and share quantity) without logging sensitive values.
- [ ] Separate read-only examples from state-changing application submission examples.
- [ ] Make the test command safe by default: replace live submission in the default test suite with mocked HTTP tests; require an explicit opt-in for any permitted live integration test.
- [ ] Add tests for login success/failure, missing authorization header, HTTP errors, 401 re-authentication, malformed responses, missing IPOs, and application payload construction.
- [ ] Correct and document the package entry point and verify the published package artifact matches the repository release.

**Acceptance criteria:** the default test command makes no real MeroShare requests and cannot submit an application; payload mapping and validation have automated tests; package consumers can import the documented entry point.

## P1 — HTTP client reliability

- [ ] Centralize base URLs, headers, and request construction in a small internal HTTP client.
- [ ] Add configurable request timeouts and AbortSignal support.
- [ ] Add bounded retry/backoff only for appropriate transient failures and safe, idempotent requests. Never blindly retry a state-changing application submission.
- [ ] Parse non-2xx responses defensively; support non-JSON and empty error bodies.
- [ ] Introduce typed or documented error classes/codes for authentication, validation, network, rate-limit, and service errors.
- [ ] Replace direct console output with an optional logger or silent-by-default behavior.
- [ ] Add pagination support where the service API supports it and expose page/size options.

**Acceptance criteria:** callers can configure timeouts; errors are predictable and do not leak secrets; retries cannot duplicate a transaction; paginated methods document their limits.

## P2 — API design and developer experience

- [ ] Add TypeScript declarations or migrate to TypeScript while preserving CommonJS compatibility where practical.
- [ ] Document response shapes using sanitized fixtures and mark fields that are service-dependent.
- [ ] Add examples for read-only operations, report lookup, and robust error handling.
- [ ] Add explicit session lifecycle behavior, including a local token-clear method if useful and safe.
- [ ] Add a supported Node.js version declaration and a CI matrix for supported versions.
- [ ] Add linting, formatting, test coverage, and dependency/security checks to CI.
- [ ] Add a changelog and release checklist; publish only after tests and package contents are verified.

**Acceptance criteria:** package imports work in documented environments; API signatures and response examples are tested; releases are reproducible and traceable.

## P3 — Optional integrations

- [ ] Consider a read-only command-line interface for listing currently applicable IPOs and viewing application reports.
- [ ] Consider user-controlled notifications for status changes, only where permitted and without collecting unnecessary account data.
- [ ] Consider a monitoring/status page for package compatibility and known upstream API changes.
- [ ] Consider a small adapter interface so tests and future supported backends can be substituted without changing the public client API.

**Acceptance criteria:** optional integrations are disabled by default, require explicit configuration, protect account data, and comply with upstream terms and applicable law.

## Not planned without explicit authorization

- CAPTCHA, MFA, or other security-control bypass.
- Rate-limit evasion, account rotation, or stealth automation.
- Automatic repeated submission after ambiguous or failed responses.
- Collection, storage, or sharing of users' credentials or transaction PINs.

## How to contribute to the roadmap

Open a GitHub issue describing the problem, expected behavior, constraints, and evidence. For changes involving MeroShare service behavior, include sanitized examples only; never post credentials, tokens, BOIDs, CRNs, PINs, or personal account data.
