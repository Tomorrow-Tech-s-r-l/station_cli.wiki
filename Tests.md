# Tests

How to run the repository’s test harnesses.

## Overview

Two layers:

1. **Node unit tests** (`tests/unit/*.test.js`, run by `npm test`) — no hardware
   needed. They run against the compiled `dist/`, so `npm test` builds first.
2. **Shell harnesses** under `tests/` that drive the built `station-cli` binary
   in `executables/` against real hardware, for integration and soak checks.

Full details for the shell harnesses live in `tests/TESTS.md` in the repo.

## Unit tests (`npm test`)

```bash
npm test          # tsc -> dist/, then node --test tests/unit/*.test.js
```

- `tests/unit/battery_info.test.js` — the powerbank charge-parameter rules: what
  counts as a usable nameplate when *reading* a pack (with the top-of-charge
  tolerance), and the stricter check applied before *writing* one.
- `tests/unit/initialize_powerbank.test.js` — drives
  `initialize-powerbank` through a stub serial service, pinning the write
  ordering (nameplate before identity), the refuse-before-writing paths, and
  that the reported values come from a read-back rather than the request.

`npm test` is also the gate in `prepublishOnly` and in every
`build:executable:*` script, so nothing is packaged without it passing.

> **Note:** `tests/power_level.test.ts` is **not** currently executed by any npm
> script — it predates the `tests/unit/` suite and needs its own TypeScript
> compile step (`tests/tsconfig.json`).

## Prerequisites
- A runnable binary in `executables/` (e.g., `station-cli-macos-arm64`, `station-cli-linux-arm64`, or `station-cli-windows-x64.exe`). Build via `npm run build:executable:<platform>` or download a release asset.
- Station connected over USB and accessible to your OS.
- Optional: `jq` for cleaner JSON output.

## Scripts (run from `tests/`)
- `interrogate_status.sh` — Repeatedly query `status` for one slot; reports successes vs timeouts. Prompts for slot, repetitions, and delay (ms).
- `interrogate_slots_all.sh` — Repeatedly call `slots`; summarizes successes/errors/timeouts. Prompts for platform, model (S1TT30/S1TT6), repetitions, delay.
- `interrogate_status_all.sh` — Runs `status` across all slots multiple times; summarizes per-slot and overall results. Prompts for repetitions and delay.
- `unlock_all.sh` — Unlocks a slot range multiple times; summarizes per-slot and overall results. Prompts for start/end slot, repetitions, delay.
- `test_convert.sh` — Exercises the `convert` command with valid frames and invalid-input checks (no hardware needed).

Usage example:
```bash
cd tests
./test_convert.sh          # frame parsing checks
./interrogate_slots_all.sh # hardware soak against slots
```
