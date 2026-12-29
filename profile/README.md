<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ferriskey/.github/main/profile/assets/banner-dark.svg">
  <img src="https://raw.githubusercontent.com/ferriskey/.github/main/profile/assets/banner-light.svg" alt="FerrisKey, open source identity, written in Rust" width="100%">
</picture>

<br>

FerrisKey is an identity and access management server that you host yourself. It signs your users in with OpenID Connect and OAuth 2.0, keeps each tenant in its own realm, and can answer access requests for your own applications.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ferriskey/.github/main/profile/assets/console-dark.jpg">
  <img src="https://raw.githubusercontent.com/ferriskey/.github/main/profile/assets/console-light.jpg" alt="The clients page of the FerrisKey console: the applications of a realm, with their type, protocol and status" width="100%">
</picture>

<p align="center"><sub>The console, with sample data.</sub></p>

## One server for every identity

| | Who | What they get |
|:-:|---|---|
| <img src="https://raw.githubusercontent.com/ferriskey/.github/main/profile/assets/users.svg" width="32" alt=""> | **Users** | Single sign-on, passkeys, one-time codes, magic links, and sign-in through Google, GitHub or any OpenID Connect provider. |
| <img src="https://raw.githubusercontent.com/ferriskey/.github/main/profile/assets/apps.svg" width="32" alt=""> | **Applications** | Their own client, roles and scopes, and a service account to call other services. |
| <img src="https://raw.githubusercontent.com/ferriskey/.github/main/profile/assets/agents.svg" width="32" alt=""> | **AI agents** | Sign-in for MCP clients, tokens that name who they act for, and policies on the tools they may call. |

## How it works

```mermaid
flowchart LR
    app[Your application] -->|signs users in<br>OpenID Connect| ferriskey[FerrisKey]
    api[Your API or MCP server] <-->|allowed?<br>AuthZEN| ferriskey
    ferriskey <-->|federates| idp[Identity providers]
    ferriskey --> pg[(PostgreSQL)]
```

- **Realms are isolated.** Each one has its own users, clients, roles and settings.
- **Access rules are written in Cedar.** What no policy permits is denied. This module is off until you enable it.
- **Security events are recorded,** and you can read them in the console.
- **There is no enterprise edition.** Everything is in the open source version, and contributors sign no CLA.

## Repositories

| Repository | What it does | Built with |
|---|---|---|
| [`ferriskey`](https://github.com/ferriskey/ferriskey) | The server, the admin console and the Helm chart | Rust, TypeScript, React |
| [`operator`](https://github.com/ferriskey/operator) | Runs FerrisKey on Kubernetes from one resource | Rust |
| [`terraform-provider-ferriskey`](https://github.com/ferriskey/terraform-provider-ferriskey) | Manages realms, clients, users and roles as code | Go |
| [`ferriskey-cli`](https://github.com/ferriskey/ferriskey-cli) | `ferris-ctl`, the command line, with imports from Keycloak, Zitadel and Supabase | Rust |
| [`ferriskey-go`](https://github.com/ferriskey/ferriskey-go) | The Go SDK | Go |
| [`zengate`](https://github.com/ferriskey/zengate) | OpenID AuthZEN toolkit: ask for access decisions, or serve them | Rust |
| [`scimitar`](https://github.com/ferriskey/scimitar) | SCIM 2.0 toolkit for user provisioning | Rust |

## Try it

```bash
git clone https://github.com/ferriskey/ferriskey
cd ferriskey
docker compose --profile registry up -d
```

Open <http://localhost:5555> and sign in with `admin` / `admin`. These credentials are for local use only.

Then read the [documentation](https://docs.ferriskey.rs/en/discover/what-is-ferriskey), ask a question in the [discussions](https://github.com/ferriskey/ferriskey/discussions), or [sponsor the project](https://github.com/sponsors/ferriskey).

The projects above are licensed under Apache 2.0.
