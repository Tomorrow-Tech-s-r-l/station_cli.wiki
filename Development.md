# Development

## Prerequisites
- Node.js 18+
- USB access to a station for integration testing

## Setup
```bash
npm ci
npm run dev -- slots      # ts-node entrypoint
npm run build             # emit dist/cli.js (chmod +x)
npm test                  # run test suite
```

## Project layout
- `src/cli.ts` — Entry point, model token parsing, shared options.
- `src/S1TTXX/**` — S1 protocol commands, slot orchestration, charging policy.
- `src/S0RUXX/**` — Legacy S0 protocol commands, dual-port support for S0RU30.
- `src/utils/**` — Logging, debug, model limits, CLI validation, port selection.
- `executables/` — Built binaries from packaging scripts.
- `tests/` — Automated tests.

## Build and packaging
- Standard build: `npm run build`
- Executables (pkg): `npm run build:executable:macos|linux|windows` (clean + ci + **test** + pkg — the test script builds, so nothing ships untested).

## Working branch strategy
- `development` and `main` both track the current production state. Keep them aligned by fast-forwarding `main` from `development` after validation, or cherry-picking fixes from `main` back to `development` immediately.
- Prefer short-lived feature branches; merge via PR into `development`, verify, then promote the same commit to `main`.
- Keep `package.json`/`package-lock.json` versioned together with semantic versioning.
