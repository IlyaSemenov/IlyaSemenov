# Ilya Semenov

I'm a software engineer working mostly with TypeScript/Node.js, PostgreSQL, and Vue/Nuxt. Most of my open-source libraries and tools grew out of problems I encountered in real projects.

Here's what I've built:

## TypeScript and Node.js

### Kern

PostgreSQL toolkit for TypeScript:

- [`kern-orm`](https://github.com/IlyaSemenov/kern-orm) — Fully typed relational query builder for PostgreSQL with ambient transactions and single-query relation loading.
- [`kern-jobs`](https://github.com/IlyaSemenov/kern-jobs) — Type-safe PostgreSQL job queue with transactional enqueue, deduplication, debouncing, batching, sequential queues, and lease-based recovery.
- [`kern-migrations`](https://github.com/IlyaSemenov/kern-orm/tree/main/packages/migrations) — Write PostgreSQL migrations with schema helpers, SQL, or TypeScript functions, ship them in a package, and test them.
- [`kern-db`](https://github.com/IlyaSemenov/kern-orm/tree/main/packages/db) — The database layer under the other kern packages: ambient transactions, typed SQL queries, and test transactions.
- [`@kern-orm/pagination`](https://github.com/IlyaSemenov/kern-orm/tree/main/packages/pagination) — Bidirectional cursor and page-number pagination for kern-orm queries.
- [`@kern-orm/reorder`](https://github.com/IlyaSemenov/kern-orm/tree/main/packages/reorder) — Move a kern-orm record to a position among the records of a query, such as a task inside a board column.
- [`@kern-orm/orchid-interop`](https://github.com/IlyaSemenov/kern-orm/tree/main/packages/orchid-interop) — Run Orchid ORM and kern-orm queries in the same transactions while moving an application to kern-orm.

### General-purpose libraries

- [`ripple-di`](https://github.com/IlyaSemenov/ripple-di) — Next-generation dependency injection for TypeScript: override one dependency, and only what depends on it is rebuilt.
- [`wortlaut`](https://github.com/IlyaSemenov/wortlaut) — Type-safe i18n for TypeScript, React, Vue, and Nuxt, where each message in the code is its own translation key.
- [`fehler`](https://github.com/IlyaSemenov/fehler) — Typed errors for TypeScript: expected failures as values, unexpected failures as exceptions.
- [`attempt-limiter`](https://github.com/IlyaSemenov/attempt-limiter) — Declarative, outcome-aware rate limiting for TypeScript.
- [`sort-fns`](https://github.com/IlyaSemenov/sort-fns) — Composable, type-safe comparators for native `sort()` and `toSorted()`.
- [`namekit`](https://github.com/IlyaSemenov/namekit) — Parse a free-form personal name into its parts and infer its grammatical gender.
- [`swearkit`](https://github.com/IlyaSemenov/swearkit) — Detect and censor profanity in text, with word forms, compounds, and obfuscated spellings, without flagging ordinary words that only look profane.
- [`msg-tag`](https://github.com/IlyaSemenov/msg-tag) — Compose a message once with a tagged template literal and render it as Mattermost Markdown, Telegram HTML, or plain text.
- [`masked-uuid`](https://github.com/IlyaSemenov/masked-uuid) — Short, reversible URL slugs for UUIDs that keep the UUIDv7 creation time private.
- [`async-dedupe`](https://github.com/IlyaSemenov/async-dedupe) — Deduplicate concurrent calls to an async function.
- [`json-mark`](https://github.com/IlyaSemenov/json-mark) — Serialize custom types in JSON with tagged strings.
- [`intl-formats`](https://github.com/IlyaSemenov/intl-formats) — Functional wrappers around `Intl.DateTimeFormat`, `Intl.NumberFormat`, and `Intl.DurationFormat` for formatting dates, numbers, and durations.
- [`valibotx`](https://github.com/IlyaSemenov/valibotx) — Tree-shakeable extensions for Valibot.

<details>
<summary><strong>Earlier work</strong></summary>

- [`node-data-cleaner`](https://github.com/IlyaSemenov/node-data-cleaner) (`data-cleaner`, `data-cleaner-koa`) — **Abandoned.** Async validation and transformation toolkit, superseded in my projects by Valibot and `valibotx`.
- [`node-unpickle`](https://github.com/IlyaSemenov/node-unpickle) — Read Python 3 pickle data from Node.js.
- [`dayjs-isodate`](https://github.com/IlyaSemenov/dayjs-isodate) — Add `toISODate()` to Day.js.

</details>

### Databases and ORMs

- [`pg-event-bus`](https://github.com/IlyaSemenov/pg-event-bus) — Typed real-time events over PostgreSQL `LISTEN`/`NOTIFY` for cache invalidation and live updates.
- [`pg-advisory-lock`](https://github.com/IlyaSemenov/pg-advisory-lock) — Coordinate exclusive work across application instances with PostgreSQL session-level advisory locks.
- [`graphile-worker-tasks`](https://github.com/IlyaSemenov/graphile-worker-tasks) — Organize, collect, and test Graphile Worker tasks.
- [`graphile-worker-orchid`](https://github.com/IlyaSemenov/graphile-worker-orchid) — Use Graphile Worker with Orchid ORM.
- [`orchid-pagination`](https://github.com/IlyaSemenov/orchid-pagination) — Page-number and cursor pagination helpers for Orchid ORM.
- [`rake-db-testing`](https://github.com/IlyaSemenov/rake-db-testing) — Verify rake-db migration history and data migration scenarios on PostgreSQL.
- [`orchid-graphql`](https://github.com/IlyaSemenov/graphql-orm/tree/master/packages/orchid) — Resolve GraphQL queries against Orchid ORM tables and relations.
- [`objection-graphql-resolver`](https://github.com/IlyaSemenov/graphql-orm/tree/master/packages/objection) — Resolve GraphQL queries against Objection.js models and relations.

<details>
<summary><strong>Earlier work</strong></summary>

- [`objection-reorder`](https://github.com/IlyaSemenov/objection-reorder) — Reorder PostgreSQL-backed rows through Objection.js.

</details>

### HTTP and APIs

- [`image-renditions`](https://github.com/IlyaSemenov/image-renditions) — On-demand image transformations that persist every result to durable storage and keep app servers stateless.
- [`graphql-define-resolvers`](https://github.com/IlyaSemenov/graphql-define-resolvers) — Collect strongly typed GraphQL query and mutation resolvers across modules.
- [`trpc-multiplex`](https://github.com/IlyaSemenov/trpc-multiplex) — Run many tRPC subscriptions over one HTTP stream per tab, or per browser through a shared worker.
- [`h3-errors`](https://github.com/IlyaSemenov/h3-errors) — Assertion and error helpers for HTTP 4xx/5xx responses in H3.
- [`h3-jwt-auth`](https://github.com/IlyaSemenov/h3-jwt-auth) — Basic JWT authentication helpers for H3 and Nuxt.
- [`h3-websocket-request`](https://github.com/IlyaSemenov/h3-websocket-request) — H3 WebSocket handlers that can request additional client-side data while processing a request.

<details>
<summary><strong>Earlier work</strong></summary>

- [`koa-mount-final`](https://github.com/IlyaSemenov/koa-mount-final) — Prevent matched but unhandled Koa sub-routes from falling through to later middleware.

</details>

### Vue and Nuxt

- [`vue-form-submit`](https://github.com/IlyaSemenov/vue-form-submit) — Small Vue 3 composables for form submission and optional Standard Schema validation.
- [`vue-router-navigation`](https://github.com/IlyaSemenov/vue-router-navigation) — Navigation helpers for deeply nested Vue Router paths.
- [`vue-grab-scroll`](https://github.com/IlyaSemenov/vue-grab-scroll) — Vue composable and directive that scroll a container when the user drags it with the mouse.
- [`orpc-vue`](https://github.com/IlyaSemenov/rpc-vue/tree/main/packages/orpc-vue) — oRPC integration for Vue and Nuxt with TanStack Vue Query composables.
- [`trpc-vue`](https://github.com/IlyaSemenov/rpc-vue/tree/main/packages/trpc-vue) — tRPC integration for Vue and Nuxt with TanStack Vue Query composables.
- [`nuxt-request-context`](https://github.com/IlyaSemenov/nuxt-request-context) — Provide typed request-specific data to Nuxt before the initial render.
- [`nuxt-surface`](https://github.com/IlyaSemenov/nuxt-surface) — Serve several sites from one Nuxt app, each with its own pages at the same URLs.
- [`nuxt-multi-app`](https://github.com/IlyaSemenov/nuxt-multi-app) — Run several independent Nuxt applications behind one HTTP server.
- [`nuxt-hydration-gate`](https://github.com/IlyaSemenov/nuxt-hydration-gate) — Nuxt hydration marker for CSS, scripts, and E2E tests.
- [`nuxt-vitest-shared-app`](https://github.com/IlyaSemenov/nuxt-vitest-shared-app) — Run Nuxt component tests in Vitest on one shared app per worker, with per-test cleanup.
- [`nuxt3-class-component`](https://github.com/IlyaSemenov/nuxt3-class-component) — Class-component support for Nuxt 3/4 and a migration path from `nuxt-property-decorator`.
- [`nuxt-update`](https://github.com/IlyaSemenov/nuxt-update) — Detect deployed Nuxt application updates and notify or refresh clients.
- [`nuxt-vite-legacy`](https://github.com/IlyaSemenov/nuxt-vite-legacy) — Legacy-browser support for Nuxt 3 through Vite's legacy plugin.

<details>
<summary><strong>Earlier work</strong></summary>

- [`nuxt-stash`](https://github.com/IlyaSemenov/nuxt-stash) — Expose server-generated Nuxt context to Vue components without a full Vuex setup.
- [`vue-observable-persist`](https://github.com/IlyaSemenov/vue-observable-persist) — Persist Vue observable state to `localStorage` or compatible storage.
- [`ream-typescript`](https://github.com/IlyaSemenov/ream-typescript) — TypeScript support for Ream.js.

</details>

### Telegram libraries

- [`grammy-scenes`](https://github.com/IlyaSemenov/grammy-scenes) — Scene-based conversations for grammY.
- [`grammy-pseudo-update`](https://github.com/IlyaSemenov/grammy-pseudo-update) — Inject manually generated `Update` objects into grammY middleware.

### Solana

- [`h3-websocket-anchor-wallet-request`](https://github.com/IlyaSemenov/h3-websocket-anchor-wallet-request) — Request client-side Anchor Wallet transaction signing from an H3 server handler.

## Coding agents

- [`withagent`](https://github.com/IlyaSemenov/withagent) — Run Claude Code, Codex, OpenCode, and pi through a single CLI and TypeScript API.
- **[bb](https://getbb.app) plugins**:
  - [`bb-plugin-git-plus`](https://github.com/IlyaSemenov/bb-plugin-git-plus) — Keyboard-first Git client to review your agent's changes as it works, stage what you approve with a keypress, and commit and push without leaving the thread.
  - [`bb-plugin-terminal-plus`](https://github.com/IlyaSemenov/bb-plugin-terminal-plus) — Terminal tabs in a thread's side panel, split into panes iTerm2-style.
  - [`bb-plugin-empty-thread`](https://github.com/IlyaSemenov/bb-plugin-empty-thread) — Create threads without sending an initial message to an agent.
- **Skills**:
  - [`top-down-review-skill`](https://github.com/IlyaSemenov/top-down-review-skill) — Code review that starts from the task, not the diff: purpose, target solution, then implementation.
  - [`agent-review-skill`](https://github.com/IlyaSemenov/agent-review-skill) — Iterative code, diff, and plan reviews through another CLI coding agent.
  - [`pi-transcript-skill`](https://github.com/IlyaSemenov/pi-transcript-skill) — Extract clean conversational transcripts from pi.dev session files.

## Applications and integrations

- [`webhook-telegram-bot`](https://github.com/IlyaSemenov/webhook-telegram-bot) — Forward GitHub, GitLab, and Sentry webhook events to Telegram, including workflows, pipelines, and branch filtering.
- [`terneo-ha`](https://github.com/IlyaSemenov/terneo-ha) — Local Home Assistant integration for Terneo thermostats, without a cloud dependency.
- [`wikipedia-word-frequency`](https://github.com/IlyaSemenov/wikipedia-word-frequency) — Generate multilingual word-frequency datasets from Wikipedia dumps.

## Development tooling

- [`bunlock-dedupe`](https://github.com/IlyaSemenov/bunlock-tools/tree/main/packages/dedupe) — Analyze and deduplicate dependencies in `bun.lock`.
- [`bun-nested-workspace`](https://github.com/IlyaSemenov/bunlock-tools/tree/main/packages/nested-workspace) — Embed a checkout of another Bun workspace repository and keep the host `package.json` and `bun.lock` in sync with it.
- [`vite-plugin-module-boundaries`](https://github.com/IlyaSemenov/vite-plugin-module-boundaries) — Fail Vite builds when imports cross configured filesystem boundaries.
- [`oxc-config`](https://github.com/IlyaSemenov/oxc-config) — Reusable oxlint, oxfmt, and ESLint configurations for projects I develop or oversee.
- [`eslint-config`](https://github.com/IlyaSemenov/eslint-config) — Reusable ESLint configuration for projects I develop or oversee.
- [`eslint-plugin-import-remap`](https://github.com/IlyaSemenov/eslint-plugin-import-remap) — Remap imports with ESLint autofixes.
- [`stylelint-config`](https://github.com/IlyaSemenov/stylelint-config) — Reusable Stylelint configuration for projects I develop or oversee.
- [`tsconfig-vite-node`](https://github.com/IlyaSemenov/tsconfig-vite-node) — Opinionated TSConfig for Node applications run with `vite-node` or built with Vite.
- [`npm-package-starter`](https://github.com/IlyaSemenov/npm-package-starter) — Scaffold and synchronize production TypeScript npm packages from reusable conventions.
- [`changesets-local`](https://github.com/IlyaSemenov/changesets-local) — Release Changesets packages and monorepos from your terminal, without a Version pull request or CI publishing.
- [`sops-env`](https://github.com/IlyaSemenov/sops-env) — Print the env section of a SOPS-encrypted file as `KEY=VALUE` lines, optionally with base64-encoded values.
- [`gitlab-ci-git-push`](https://github.com/IlyaSemenov/gitlab-ci-git-push) — Push repository changes from GitLab CI.
- [`vitepress-comparison`](https://github.com/IlyaSemenov/vitepress-comparison) — Feature comparison matrix for VitePress sites that shows how your library and its alternatives support each feature, with notes and links to evidence.

<details>
<summary><strong>Earlier work</strong></summary>

- [`dokku-static-site`](https://github.com/IlyaSemenov/dokku-static-site) — Static-site deployment on Dokku.
- [`dokku-refuse-unknown-domains`](https://github.com/IlyaSemenov/dokku-refuse-unknown-domains) — Reject unknown hostnames in Dokku.
- [`dokku-solr`](https://github.com/IlyaSemenov/dokku-solr) — Solr service integration for Dokku.
- [`nfs-provisioner-chart`](https://github.com/IlyaSemenov/nfs-provisioner-chart) — Helm chart for an NFS provisioner.

</details>

## Python, Django, and aiohttp

<details>
<summary><strong>Earlier work</strong></summary>

- [`django-modelsettings`](https://github.com/IlyaSemenov/django-modelsettings) — Database-backed, typed application settings editable through Django admin.
- [`django-templates-admin`](https://github.com/IlyaSemenov/django-templates-admin) — Manage editable templates through Django admin.
- [`django-everlasting-sessions`](https://github.com/IlyaSemenov/django-everlasting-sessions) — Long-lived Django sessions.
- [`django-sequential-pagination`](https://github.com/IlyaSemenov/django-sequential-pagination) — Sequential pagination helpers for Django.
- [`django-minimal-abstract-user`](https://github.com/IlyaSemenov/django-minimal-abstract-user) — Minimal abstract Django user model with admin and permissions support.
- [`django-object-utils`](https://github.com/IlyaSemenov/django-object-utils) — Race-safe helpers for reloading, updating, and locking Django model objects.
- [`django-uuid-upload`](https://github.com/IlyaSemenov/django-uuid-upload) — UUID-based upload paths for Django.
- [`python-edost`](https://github.com/IlyaSemenov/python-edost) — Python integration for the eDost delivery service.
- [`aiohttp_session_flash`](https://github.com/IlyaSemenov/aiohttp_session_flash) — Flash messages for aiohttp sessions.

</details>
