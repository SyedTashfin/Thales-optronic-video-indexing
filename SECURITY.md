# Security policy

This is an academic prototype, not a supported production service. Do not put
real customer or operational media, browser cookies, authentication secrets,
personal information or externally restricted reports into its test environment.

## Reporting

If you find a vulnerability or potential credential exposure, use GitHub's
private vulnerability reporting option when available, or contact the repository
owner privately. Do not paste credentials, identifying records, private media or
working exploit material into a public issue or pull request.

## Scope of verification

The repository quality CI has separate blocking checks for:

- Hash-pinned, model-free Python unit-test dependencies and critical static checks.
- Lockfile-based frontend build and npm advisory audit.
- Secret-pattern scanning of the current tracked source (redacted).
- Docker Compose configuration validation.

A passing check is not a security certification. The full ML runtime is not
locked or included in the unit-test dependency audit. Historical Git revisions,
model weights, source media, OS/container packages, service authentication,
tenant isolation and end-to-end deployment are separate review surfaces.

The service is intentionally bound to loopback in the development Compose
configuration; Redis does not need to be reachable from other machines. Public
sharing links are not an authentication system. Do not deploy the prototype
publicly or treat link possession as approval to disclose data. If a previously
committed credential is identified, revoke/rotate it with its issuer before
considering coordinated history cleanup; a current-tree scan cannot establish
that historical credentials were never exposed.
