The Bun lockfile now resolves patched versions of Zod, cross-spawn, Effect, TOML and js-yaml. The SDK and plugin packages still pin older transitive dependencies, so the project overrides them during installation.

Use Node 22.24.0, 24.24.0 or 26.15.0 or a later patch in the same release line for the [December Node security fixes](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases). CI and release jobs that select Node 22 use 22.24.0. Upgrade and restart the actual Node host separately. Source checkouts should run `bun install --frozen-lockfile` before building. No plugin configuration changes are needed.

For Bun hosts and source builds, use [Bun 1.4.5](https://bun.sh/blog/bun-v1.4.5) or later to pick up the HTTP/3, TLS and DNS fixes. Upgrade the runtime used by the host and restart it.

Published JavaScript already bundles the plugin helper. OpenCode's plugin and SDK packages are now optional peers, so downstream npm installs can avoid the old transitive pins. TypeScript projects using the published declarations should provide compatible `@opencode-ai/plugin` and `@opencode-ai/sdk` types from their OpenCode workspace. If you install these packages separately, check their transitive dependencies in your own lockfile. npm only applies overrides from the root manifest.
