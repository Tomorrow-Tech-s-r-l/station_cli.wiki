# Tests

How to run the repository’s test harnesses.

## Overview
- Tests are shell scripts under `tests/` that exercise the built `station-cli` binary in `executables/`.
- There is no Node-based `npm test` suite; use these scripts for integration/soak checks against real hardware.
- Full details live in `tests/TESTS.md` in the repo.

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
