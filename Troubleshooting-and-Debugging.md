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

### Powerbank charge parameters

- `Slot N: invalid battery parameters (total=..., current=..., cutoff=...) — resetting.`
  Printed to **stderr** by `slots` (it never pollutes the JSON on stdout). The
  pack's stored nameplate leaves no usable window between cutoff and total, so it
  would report 0% forever and never charge; `slots` rewrites it with the factory
  values and re-reads, and the pack charges on that same run. The reading is
  confirmed by a second status read before anything is written, so a single
  garbled frame no longer triggers it. If one slot prints this on **every** poll,
  the pack's flash really does hold bad values — let the reset run, then confirm
  with `status -i <slot>`.
- `Refusing to write battery info: ...` / `Refusing to initialize powerbank: ...`
  The request was rejected **before any byte reached the pack** — nothing was
  written, and the JSON says so (`failedStage: "validation"`,
  `batteryInfoWritten: false`, `powerbankInfoWritten: false`). The charge triple
  must satisfy: `cutoff < total`, `total - cutoff >= 100` mAh (the powerbank
  firmware's own minimum span), `current <= total`, each field `0..65535`, and
  `total >= 1000`. Note `--total-charge 0` is an error, not a request for the
  default — omit the flag to get the default.
- `initialize-powerbank` reported `success: false` — check `batteryInfoWritten`
  and `powerbankInfoWritten` to see which of the two firmware writes landed. The
  nameplate is written first and the identity second, so a refused nameplate
  leaves the pack's serial untouched. `null` on those fields means the command
  failed mid-flight and the pack's state is unknown — re-read with
  `status -i <slot>`.

## Exit codes
- `0` on success, `1` on failure (details in JSON output and logs).
