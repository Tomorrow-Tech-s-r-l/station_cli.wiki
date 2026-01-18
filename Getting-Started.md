# Getting Started

## Install options
- **Download release binaries:** Grab the latest assets from GitHub Releases. macOS users must clear Gatekeeper quarantine: `xattr -rd com.apple.quarantine /path/to/station-cli-macos-arm64`.
- **Auto-updates:** The CLI checks GitHub on each run. Production installs track tags `v*`; development installs track `dev-v*`. Failed updates keep the current binary.
- **From source:** Requires Node.js 18+. Clone the repo, run `npm ci`, then either `npm run dev -- slots` (ts-node) or `npm run build && node dist/cli.js slots`. Packaging scripts build standalone executables: `npm run build:executable:macos|linux|windows`.

## Models and slot ranges
Pass an optional model token before any command to set limits:
- `S1TT30` (default): boards 0-4, slots 1-30.
- `S1TT6`: board 0, slots 1-6.
- `S0RU6`: legacy S0 protocol, slots 1-6 (single port).
- `S0RU30`: legacy S0 protocol, slots 1-30 (two ports: slots 1-18 on the first detected port, 19-30 on the second).

## First commands
```bash
# Check slots and auto-manage charging (default model)
station-cli slots

# Use S1TT6 model
station-cli S1TT6 slots

# Unlock slot 5
station-cli unlock -i 5

# S0RUXX models
station-cli S0RU6 s0ruxx-query
station-cli S0RU30 s0ruxx-unlock -i 12
```

## Logging and debug
- Add `--log` to any command to save terminal output to `YYYY-MM-DDTHH-MM-SS-cli-logs.log` in the cwd.
- Set `DEBUG=true` to include serial frames, payloads, and CRC details in console + log files.

## Output format and exit codes
- JSON responses include `success`, `executionTimeMs`, ISO `timestamp`, and command-specific fields. Errors include `error.code` and `error.message`.
- Exit code `0` on success, `1` on failure.
