# astro-v6-vitest-coverage-repro

`vitest run` and `vitest run --coverage` crash with a startup error in Astro v6 projects using `getViteConfig` from `astro/config`.

## The bug

Both commands crash before any tests run:

```bash
ReferenceError: exports is not defined
    at eval (/node_modules/cookie/dist/index.js:4:23)
    at ESModulesEvaluator.runInlinedModule (vite/dist/node/module-runner.js)
    at ModuleRunner.directRequest (vite/dist/node/module-runner.js)
    ...
    at eval (/node_modules/astro/dist/core/cookies/cookies.js:1:1)
```

## Reproduce

```bash
pnpm install
pnpm test      # ReferenceError: exports is not defined
pnpm coverage  # ReferenceError: exports is not defined
```

## Root cause

`getViteConfig` returns a Vite config factory. When Vitest calls it, Vite's `command` is `"serve"`, which `getViteConfig` maps to `"dev"`. In dev mode, Astro's `createVite` adds the `astro:server` plugin.

That plugin's `configureServer` hook calls `environment.runner.import()` to bootstrap the Astro dev server. This pulls in `astro/dist/core/cookies/cookies.js`, which imports `cookie` — a pure CJS package (`exports.parse = ...`, no ESM syntax).

Vite's `ModuleRunner` inlines `cookie` rather than using native `import()`. It does this because Astro's `vitePluginEnvironment` sets `resolve.noExternal: true` on all Vite environments, which causes Vitest to set `server.deps.inline: true` globally, bypassing all externalization. When the inlined CJS code runs inside `ESModulesEvaluator`, there is no `exports` variable in scope — crash.

This fires in `vitest run` mode because `configureServer` runs eagerly. In `vitest` watch mode the server initializes lazily, so it doesn't hit the same path.

## Workaround

A fixed config is provided as `vitest-fixed.config.ts`. Use the `test:fixed` and `coverage:fixed` scripts:

```bash
pnpm test:fixed
pnpm coverage:fixed
```

`vitest-fixed.config.ts` wraps `getViteConfig`, awaits it, then filters out `astro:server`:

```ts
// vitest.config.ts
import { getViteConfig } from "astro/config";

const baseConfig = getViteConfig({ test: {} });

export default async (env: Parameters<typeof baseConfig>[0]) => {
  const config = await baseConfig(env);
  // Remove astro:server plugin — it calls environment.runner.import() in
  // configureServer which pulls in CJS modules (cookie, rollup/native, …)
  // that Vite's ModuleRunner cannot evaluate. The plugin is only needed for
  // the Astro dev server, not for running/covering unit tests.
  // this ultimately prevents "ReferenceError: exports is not defined" when
  // running vitest coverage in an Astro project v6
  config.plugins = (config.plugins ?? []).filter((plugin) => {
    if (plugin && typeof plugin === "object" && "name" in plugin) {
      return plugin.name !== "astro:server";
    }

    return true;
  });
  return config;
};
```

## Possible fix in Astro

The crash originates in `packages/astro/src/config/index.ts`, where `getViteConfig` maps Vite's `command: "serve"` to `cmd: "dev"`. That causes `createVite` to include `vitePluginAstroServer`, which is the plugin that triggers the crash.

One option would be to check `process.env.VITEST` at that point and avoid the `"dev"` path entirely:

```ts
const cmd = process.env.VITEST
  ? "build"
  : command === "serve"
    ? "dev"
    : "build";
```

A more complete solution might be a dedicated `"test"` command in `createVite` so that integrations can distinguish a test run from a build or dev server through their plugin hooks — but that's a bigger change and there are probably other ways to approach it too.

## Environment

| Package               | Version           |
| --------------------- | ----------------- |
| `astro`               | `6.0.2`           |
| `vitest`              | `4.0.18`          |
| `@vitest/coverage-v8` | `4.0.18`          |
| `vite`                | resolved by astro |
| Node.js               | `>=22`            |
