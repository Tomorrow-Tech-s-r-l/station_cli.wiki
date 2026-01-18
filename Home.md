# Station CLI Wiki

Station CLI is a cross-platform tool for managing station boards and powerbanks (S1TTXX and S0RUXX protocols). Use this wiki to install the CLI, run commands, and keep development and releases healthy.

- Quick start: download a release binary, connect the station over USB, then run `station-cli slots` (default model S1TT30). Add `--log` to save the session.
- Models (positional token before any command): `S1TT30` (default, boards 0-4, slots 1-30), `S1TT6` (board 0, slots 1-6), `S0RU6` (S0 protocol, slots 1-6), `S0RU30` (S0 protocol, slots 1-30 across two ports: slots 1-18 on the first port, 19-30 on the second).
- Commands return JSON with `success`, `executionTimeMs`, timestamps, and command-specific data; exit code 0 on success, 1 on error.

## Contents
- [Getting Started](Getting-Started)
- [Protocols](Protocols)
- [Commands](Commands)
- [Troubleshooting and Debugging](Troubleshooting-and-Debugging)
- [Tests](Tests)
- [Development](Development)
- [Release Process](Release-Process)
