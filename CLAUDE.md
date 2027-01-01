# CLAUDE.md

NuGet Workbench: a VS Code extension to browse, install, update and consolidate NuGet packages. The user documentation is `README.md`.

## Commands

```bash
npm run esbuild          # host and web bundle into dist/
npm run lint             # 0 errors required; the "any" warnings are known
npm run test-compile     # compiles the tests into out/, needed before npm test
npm test                 # runs out/**/*.test.js inside a downloaded VS Code
npm test -- --run out/common/version.test.js   # one file
npm run package          # .vsix into releases/
npm run screenshot       # regenerates the README pictures and docs/images/demo.gif after UI changes
```

Without a display prefix `npm test` with `xvfb-run -a`. CI runs build, lint, test-compile and test.

`npm run release` commits, tags and pushes, and a `v*` tag publishes to the Marketplace (`docs/publishing.md`): only on the user's request. Until then, user-visible changes go under `## Unreleased` in `CHANGELOG.md`.

## Architecture

The extension runs in two processes that share nothing but messages. `esbuild.js` builds one bundle for each:

- **Host** (Node.js, CommonJS): `src/host/extension.ts` -> `dist/extension.js`. Feeds, files, credentials and `dotnet` calls.
- **Web** (browser, ESM): `src/web/main.ts` -> `dist/web.js`. The Lit UI in a webview, without network or file access.

They talk through a typed RPC layer in `src/common/rpc/`:

- `HostAPI` in `types.ts` declares every method; `src/host/host-api.ts` implements it. The web side calls `hostApi.<method>()`.
- Every method returns `Result<T>` (`ok(value)` / `fail(error)`), it does not throw.
- The client gives up after 30 seconds, or 10 minutes for the methods in `LONG_RUNNING_METHODS` (`rpc-client.ts`). A new method that runs `dotnet`, scans all packages or waits for a dialog belongs in that set.

Web components live in `src/web/components/`; `packages-view.ts` is the main layout and holds the shared state of the tabs. The singletons `hostApi`, `router` and `configuration` are in `src/web/registrations.ts`. `@/*` resolves to `src/*`.

## Rules

- NuGet package ids and source names are case-insensitive. Compare versions with `src/common/version.ts`, feed URLs with `normalizeSourceUrl`.
- `NuGet.config` files apply as they do for `dotnet`: from the project folder up to the root, then user and machine, the closer file wins (`nuget-config-resolver.ts`).
- A failed or partial lookup is reported. It must never look like "up to date" or "no vulnerabilities".
- Feeds are reached over the NuGet v3 HTTP protocol only; local folder feeds appear in the source list but cannot be browsed (issue #4).
- Styling uses Lit `css` and VS Code CSS variables.
- Everything written is in English. Conventional Commits; unused variables get a `_` prefix; avoid `any`.

## Testing

Mocha (`suite` / `test`), Sinon and `assert`, next to the code as `*.test.ts`. Web component tests replace the host with `Object.defineProperty(registrations, 'hostApi', { value: mock })` and wait with `await element.updateComplete`.
