<p align="center">
  <a href="https://gatedock.org">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://gatedock.org/brand/gatedock-lockup-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://gatedock.org/brand/gatedock-lockup-light.svg">
      <img src="https://gatedock.org/brand/gatedock-lockup-light.svg" alt="GateDock" width="230">
    </picture>
  </a>
</p>

<p align="center"><strong>An open-source web app portal and API gateway.</strong></p>

<p align="center">Unify internal web apps, legacy tools, and APIs behind one live <strong>Web Console</strong> and single-binary Go <strong>Gateway</strong> — with SSO, fine-grained path-based RBAC, token auth for scripts, and central audit logging built in.</p>

## How it works

**Gateway** — A single-binary Go reverse proxy and API front door for browser traffic and scripts: SSO (OIDC, SAML 2.0, local users), token auth, routing, and central audit logging.

**Web Console** — One unified, live web UI that renders Docked Apps side by side without rebuilding them.

**Docked App** — A domain backend and optional UI plugged into GateDock — proxied through the Gateway and rendered in the Web Console.

**Docking Protocol** — Docking an app is just an HTTP `GET` for JSON metadata (`/.well-known/gatedock/metadata.json`) — HTTP is the only requirement, with no static YAML manifests or SDK lock-in.

```json
{
  "name": "Billing",
  "navigation": [
    { "label": "Invoices", "path": "/apps/billing/" }
  ],
  "permissions": [
    "/Routes/billing/*"
  ]
}
```

**Three UI Modes**

- `mounted` — modern JS/React micro-frontends inside the Web Console
- `server-rendered` — legacy PHP/HTML/jQuery apps plugged in as-is
- `api-only` — headless backends for scripts and services

**Fine-grained path-based RBAC** — Pure path grants with wildcards (e.g., `/Routes/billing/*`, `/Accounting/800101`), Principals (Users, Groups, Roles, Service Accounts), scoped personal API tokens, and central audit logs. IAM Policy assigns those grants so every request through the Gateway stays within the signed-in Principal’s permissions.

> Blast radius: Compromised or malicious code in a Docked App can take any action the signed-in user is permitted to take, but it cannot escape that user’s permissions.

## Repositories

| Repository | Description |
| --- | --- |
| [`gatedock/gatedock`](https://github.com/gatedock/gatedock) | Core Go Gateway, embedded React Web Console, Core Docked Apps, and example apps. |
| [`gatedock/gatedock.org`](https://github.com/gatedock/gatedock.org) | Project website ([gatedock.org](https://gatedock.org)). |

---

<p align="center">
  <a href="https://gatedock.org">Website</a>
  ·
  <a href="https://github.com/gatedock/gatedock/blob/main/LICENSE">Apache 2.0 License</a>
</p>
