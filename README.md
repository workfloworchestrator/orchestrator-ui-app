# Orchestrator UI App

The reference implementation for the Workflow Orchestrator frontend.    
This repo contains a [Next.js](https://nextjs.org) application that is ready to 
be deployed and contains all pages to cover the basic functionality provided by
the [Workflow Orchestrator](https://workfloworchestrator.org) framework.

Most teams adopt this repo by **making a copy of it** and adding their configuration and 
possible [customizations](#customization).

---

## Table of contents
- [Quick start](#quick-start)
- [Features](#features)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Configuration](#configuration)
    - [Backend connection](#backend-connection)
    - [Authentication (OAuth2 / OIDC)](#authentication-oauth2--oidc)
    - [UI feature toggles](#ui-feature-toggles)
    - [Agent (CopilotKit)](#agent-copilotkit)
- [Project layout](#project-layout)
- [Customization](#customization)
    - [Navigation & menu items](#navigation--menu-items)
    - [Branding (logo)](#branding-logo)
    - [Translations](#translations)
    - [Adding pages](#adding-pages)
- [Scripts](#scripts)
- [Building & deploying](#building--deploying)
- [Local Keycloak for OAuth testing](#local-keycloak-for-oauth-testing)
- [Updating the component library](#updating-the-component-library)
- [Breaking changes](#breaking-changes)
- [Contributing](#contributing)
- [License](#license)

---

## Quick start
To run a development version against your running backend 

```sh
git clone git@github.com:workfloworchestrator/orchestrator-ui-app.git
cd orchestrator-ui-app

pnpm install
cp .env.example .env

# edit .env — Copying from .env.example provides these defaults. Edit to point to your backend
#   OAUTH2_ACTIVE=false
#   ORCHESTRATOR_API_HOST=<API_HOST_URL> eg. http://localhost:8080
#   ORCHESTRATOR_GRAPHQL_HOST=<GRAPHQL_HORT_URL> eg. http://localhost:8080

pnpm dev # The app is served at http://localhost:3000
```

## Features
- Subscription, workflow, task and metadata management pages
- Optional OAuth2 / OIDC login via NextAuth with refresh-token rotation
- Optional internationalization: `en-GB` (default) and `nl-NL` provided by default, both extensible
- Theme toggle (light / dark) and per-environment banners
- Standalone Next.js production output, ready to containerize

## Architecture

```mermaid
flowchart LR
    Browser["Browser"]
    UI["orchestrator-ui-app"]
    Backend["Workflow Orchestrator<br/>(REST + GraphQL + WebSocket)"]
    OIDC["OIDC Provider<br/>(e.g. Keycloak)"]

    Browser <--> UI
    UI -->|REST + GraphQL + WS| Backend
    UI -->|/api/auth/* · NextAuth| OIDC
```

The application is intentionally thin: all screens come from
`@orchestrator-ui/orchestrator-ui-components`. This repo wires those
components into the app and provides the integration glue through
- `pages/_app.tsx`
- `configuration/`
- `translations/`,
- `components/AppLogo/`

## Prerequisites

- **Node.js 20.9+** (required by Next.js 16; CI and the Docker image use Node 24)
- **pnpm** (the lockfile is `pnpm-lock.yaml`). The version is pinned in the
  `packageManager` field of `package.json`; run `corepack enable` to use it
  automatically.

## Configuration

All runtime configuration is read from environment variables.
`configuration/configuration.ts` maps them into the `OrchestratorConfig`
object that is passed to the component library;
`pages/api/auth/[...nextauth].ts` reads the OAuth/OIDC variables.

A complete starter set lives in `.env.example` — copy it to `.env` (or
`.env.local`) and adjust.

### Backend connection

| Variable                     | Description                                                   |
| ---------------------------- | ------------------------------------------------------------- |
| `ORCHESTRATOR_API_HOST`      | Base URL of the orchestrator REST API (scheme + host + port). |
| `ORCHESTRATOR_API_PATH`      | Path prefix appended to the API host (e.g. `/api`).           |
| `ORCHESTRATOR_GRAPHQL_HOST`  | Base URL of the GraphQL endpoint.                             |
| `ORCHESTRATOR_GRAPHQL_PATH`  | Path of the GraphQL endpoint (e.g. `/api/graphql`).           |
| `ORCHESTRATOR_WEBSOCKET_URL` | WebSocket URL for live updates.                               |
| `USE_WEB_SOCKETS`            | `true` to enable WebSocket-driven updates.                    |

### Authentication (OAuth2 / OIDC)

Authentication is handled by [NextAuth](https://next-auth.js.org/) with
a generic OIDC provider configured from the `wellKnown` URL. PKCE +
state checks are enabled

| Variable                                | Description                                                              |
| --------------------------------------- | ------------------------------------------------------------------------ |
| `OAUTH2_ACTIVE`                         | Set to `false` to disable login entirely.         |
| `OAUTH2_CLIENT_ID`                      | OAuth2 client ID.                                                        |
| `OAUTH2_CLIENT_SECRET`                  | Optional. Omit for public/PKCE-only clients.                             |
| `OIDC_CONF_FULL_WELL_KNOWN_URL`         | Full URL to the OIDC `.well-known/openid-configuration` document.        |
| `NEXTAUTH_PROVIDER_ID`                  | Internal NextAuth provider id (e.g. `keycloak`).                         |
| `NEXTAUTH_PROVIDER_NAME`                | Human-readable name shown on the sign-in screen.                         |
| `NEXTAUTH_AUTHORIZATION_SCOPE_OVERRIDE` | Optional. Override the requested scopes (default: `openid profile`).     |
| `NEXTAUTH_SECRET`                       | Standard NextAuth secret for signing session tokens (required in production).  |
| `NEXTAUTH_URL`                          | Public base URL of the deployed UI (required by NextAuth in production). |

### UI feature toggles

| Variable                              | Description                                                                                                                                        |
| ------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ENVIRONMENT_NAME`                    | Label shown in the top bar (e.g. `DEVELOPMENT`, `STAGING`, `PRODUCTION`).                                                                          |
| `USE_THEME_TOGGLE`                    | `true` to show the light/dark theme switcher.                                                                                                      |
| `SHOW_WORKFLOW_INFORMATION_LINK`      | `true` to show a "more info" link on workflow pages.                                                                                               |
| `WORKFLOW_INFORMATION_LINK_URL`       | Target URL of that link.                                                                                                                           |
| `ENABLE_SUPPORT_MENU_ITEM`            | `true` to add a "Support" menu item.                                                                                                               |
| `SUPPORT_MENU_ITEM_URL`               | Target URL for the support menu item.                                                                                                              |
| `ENABLE_AO_STACK_STATUS`              | `true` to show the AO-stack status indicator.                                                                                                      |
| `AO_STACK_STATUS_URL`                 | Endpoint that the stack-status widget polls.                                                                                                       |
| `START_WORKFLOW_FILTERS`              | Pipe-separated list of workflow categories to expose on the start page. Underscores are converted to spaces, e.g. `Create \| Modify \| Terminate`. |
| `SHOW_WORKFLOW_USER_GUIDE`            | `true` to render a collapsible workflow user-guide (collapsed by default see `EXPAND_WORKFLOW_USER_GUIDE_ON_START`)                                |
| `EXPAND_WORKFLOW_USER_GUIDE_ON_START` | `true` to have the workflow user-guide expanded by default (see `SHOW_WORKFLOW_USER_GUIDE`)                                                        |

## Project layout

```
.
├── components/AppLogo/        # branding override rendered in the side nav
├── configuration/             # env → OrchestratorConfig mapping
├── pages/                     # Next.js routes (pages router)
│   ├── _app.tsx               # providers, menu, auth wiring
│   ├── index.tsx              # WfoStartPage
│   ├── settings.tsx
│   ├── subscriptions/         # list + detail
│   ├── workflows/             # list, detail, "new"
│   ├── tasks/                 # list, detail, "new"
│   ├── metadata/              # products, product blocks, resource types, tasks, …
│   └── api/
│       └── auth/[...nextauth].ts   # NextAuth + OIDC provider
├── translations/              # en-GB / nl-NL message catalogs + provider
├── font/                      # Inter web font
├── public/                    # static assets (favicon, etc.)
├── .env.example               # template — copy to .env
└── next.config.js             # i18n + standalone output + transpiled deps
```

Most pages are one-liners that delegate to a component from
`@orchestrator-ui/orchestrator-ui-components`. For example:

```tsx
// pages/search.tsx
import { WfoStartPage } from '@orchestrator-ui/orchestrator-ui-components';

export default function StartPage() {
    return <WfoStartPage />;
}
```

## Customization

### Navigation & menu items
### Branding (logo)
### Translations
### Adding pages

## Scripts

| Command             | Purpose                                     |
| ------------------- | ------------------------------------------- |
| `pnpm dev`          | Start the Next.js dev server on port 3000.  |
| `pnpm build`        | Production build (emits standalone output). |
| `pnpm start`        | Serve the production build.                 |
| `pnpm tsc`          | Type-check the project without emitting.    |
| `pnpm lint`         | Run ESLint.                                 |
| `pnpm prettier`     | Check formatting.                           |
| `pnpm prettier-fix` | Apply Prettier formatting.                  |
| `pnpm test`         | Run Jest (passes with no tests).            |

A Husky `postinstall` hook is registered for pre-commit checks.

## Building & deploying

The included `Dockerfile` produces a small two-stage image:

```sh
docker build -t orchestrator-ui-app .
docker run --rm -p 3000:3000 --env-file .env orchestrator-ui-app
```

Internally it runs `next build` with `output: 'standalone'` (see
`next.config.js`) and copies only the runtime artifacts into the final
image. `node server.js` is the entry point and the container listens on
port `3000`.

For production deployments, remember to set:

- `NEXTAUTH_URL` to the public URL of the UI
- `NEXTAUTH_SECRET` to a strong random value
- the `ORCHESTRATOR_*` variables to your real backend
- `OAUTH2_*` and `OIDC_CONF_FULL_WELL_KNOWN_URL` for your IdP

## Updating the component library

If there is a new version of `@orchestrator-ui/orchestrator-ui-components` updating to the latest version adds the
new feature

```sh
pnpm update @orchestrator-ui/orchestrator-ui-components
```

See [`update-instructions.md`](./update-instructions.md) for the full
note.

## Developing with a local component library

By default, the app installs the component library from npm. To work on the
library and the app together, run:

```sh
./use-local-orchestrator-ui-components.sh
```

This clones the [orchestrator-ui-library](https://github.com/workfloworchestrator/orchestrator-ui-library)
 into the folder `./orchestrator-ui-components` and points the dependency in `package.json` to
`file:./orchestrator-ui-components`. It then runs `pnpm run dev` inside
`./orchestrator-ui-components` to rebuild the library on changes. Changes to the library are now picked up by your 
local app.

#### Note on linux:    
Pnpm hard links the library into ./orchestrator-ui-components. On Linux inotify does not report writes done through 
the other path of a hardlink. The script therefore runs `tsup --watch` with an `--onSuccess` command that replaces 
the files in the installed copy with fresh ones after every rebuild, so `next dev` notices the changes and reloads.

Changes in the `orchestrator-ui-library` folder are pointed at the 
https://github.com/workfloworchestrator/orchestrator-ui-library/ repository and can be offered as a pull request there.

The changes to `package.json`, `pnpm-lock.yaml` and `pnpm-workspace.yaml` containing local hardlinks
must not be committed. To go back to the npm release:

```sh
git checkout package.json pnpm-lock.yaml pnpm-workspace.yaml && pnpm install
```

## Breaking changes

Notable version-to-version breakage (env-var renames, prop changes,
etc.) is tracked in [`breaking-changes.md`](./breaking-changes.md). Read
it before you upgrade.

## Contributing

Pull requests are welcome. Before sending one:

```sh
pnpm lint
pnpm tsc
pnpm prettier
pnpm test
```

The Husky `pre-commit` hook will run formatting/linting on staged files
automatically.

## License

See the upstream
[Workflow Orchestrator](https://github.com/workfloworchestrator)
organization for licensing terms.
