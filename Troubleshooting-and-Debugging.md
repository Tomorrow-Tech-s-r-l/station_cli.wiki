# Troubleshooting and Debugging

## Serial port detection
- The CLI auto-selects the first compatible port containing `usbserial`, `tty.usbserial`, or `ttyUSB0`.
- S0RU30 needs **two** ports; the CLI fails early if fewer are found.
- If detection fails: confirm cables/power, close other serial tools, install drivers, then retry.

## Logging and debug data
- Add `--log` to any command to persist console output (with timestamps and log levels).
- Set `DEBUG=true` for verbose serial frames, payload bytes, CRC calculations, and request/response separation per slot.

## Common errors and fixes
- `No compatible serial port found` — Device not connected or drivers missing; verify OS permissions and reconnect.
- `slots_command_failed` / timeouts — Board not responding; check power and cabling, retry after a few seconds.
- `invalid_response` — Noise or protocol mismatch; ensure correct model token and stable connection.
- `STATUS_ERR_INTERNAL` during `status` — Suggested steps: reset device, reseat the powerbank, try another slot.
- Validation errors — Ensure slot ranges match the selected model; `--id` must be exactly 10 characters for initialization.

## Exit codes
- `0` on success, `1` on failure (details in JSON output and logs).
