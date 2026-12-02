# Security Policy

## Reporting a Vulnerability

Please report (suspected) security vulnerabilities to **security@coralogix.com**. If the issue is confirmed, we will release a patch as soon as possible depending on complexity.

**Do not open a public GitHub issue for a security vulnerability.**

This covers the Coralogix MCP server and anything this repository documents. Please include the affected component, steps to reproduce, and the impact you believe it has.

## Scope

**In scope** — the hosted MCP server (`api.<region>.coralogix.com/mgmt/api/v1/mcp`): authentication and authorization, tenant isolation, token handling, tool authorization.

**In scope for this repository** — documentation that would lead a user into an insecure configuration. Report those as normal GitHub issues; they are not vulnerabilities in the service.

**Out of scope** — vulnerabilities in third-party MCP clients. Report those to their maintainers.

## Security model, in brief

- **Credentials.** OAuth 2.1 with OIDC, or a Coralogix API key as a bearer token. A **Personal** key carries the permissions of the user who created it. A **Team** key is not tied to a user and carries the permissions attached to the key itself, so it keeps working when people leave the team. Keys can be rotated and revoked at any time. Tokens and keys are validated by live introspection against Coralogix identity on every request, so revocation is immediate.
- **Authorization.** A session inherits exactly the permissions behind the credential: the user's permissions for OAuth and Personal keys, the key's own permissions for Team keys. MCP grants no access the credential does not already have. Appearing in `tools/list` is not a permission grant — calls are authorized individually. The [permissions reference](https://coralogix.com/docs/user-guides/mcp-server/permissions/) lists the Coralogix permission each management tool needs.
- **Tenancy.** Team and tenant scope is resolved from the credential, not from client-supplied parameters. There is no parameter that reaches another team's data.
- **Data residency.** The server runs inside the same regional cluster as the data it queries. See [Regions](docs/regions.md).

## Using MCP safely

- **Prefer OAuth.** It ties activity to a human identity and puts no long-lived secret in a config file.
- **Scope API keys down.** A Personal key inherits its creator's permissions; a Team key has exactly the permissions you attach to it. For automations, use a Team key with a read-only role unless the agent genuinely needs to write. For a person's own client, use OAuth or a Personal key.
- **Load only the toolsets you need.** Send the `mcp-toolsets` header with the product areas the agent works on. A client that never manages alerts should not see `manage_alerts`. See [Headers and versioning](docs/headers-and-versioning.md).
- **Keep keys out of version control.** MCP config files usually live in project directories. Use environment variables where the client supports them.
- **Keep approval prompts on for destructive tools.** Every `manage_*` tool (23 in the current surface, covering alerts, dashboards, views, cases, SLOs, parsing rules, enrichments, integrations, notification routing, TCO policies, quota rules, recording rules, custom roles and AI Center configuration) is annotated `destructiveHint: true` so clients can prompt. Do not blanket-approve them. The full list is in the [tool catalog](docs/tools.md).
- **Treat telemetry as untrusted input.** Log and span content originates outside your system and flows into a model's context. Standard prompt-injection caution applies — do not let an agent act on instructions found in log data.
