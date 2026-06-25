# Commands

All commands accept an optional model token (`S1TT30` default) before the command name. Slot indexes are 1-based; boards are 0-based.

## Common mappings

- Slot → board (S1TT30): slots 1-6 → board 0, 7-12 → 1, 13-18 → 2, 19-24 → 3, 25-30 → 4.
- S0RU30 dual ports: slots 1-18 use the first detected port; 19-30 use the second.

## User commands (S1TTXX)

- `slots` — Get all slots. Enforces **one charging powerbank per board**: it keeps a unit that is already charging (`PB_STATUS_CHARGING`), otherwise charges the lowest-charge unit among plugged-in (`PB_STATUS_PLUGGED_IN`) packs. Units that finished charging (`PB_STATUS_IDLE`) and packs in `PB_STATUS_CUTOFF` are not auto-charged — recover those manually with `charge`. Returns any board-level errors. Each slot's `powerBank` includes `status`, `packVoltageMv`, and a `lowVoltage` boolean (true when the pack reports CUTOFF or its voltage is below the cutoff threshold); `isCharging` reflects whether this run selected the slot to charge. Each slot also includes `isPowerbankPresent` (boolean from the lock sensor).
- `unlock -i <index>` — Eject the powerbank in a slot. Disables charging on that slot and waits ~300 ms (make-before-break) before firing the solenoid; other slots keep charging. Response includes board/slot mapping. See [`unlock` response](#unlock--i-slot) for the full payload.
- `charge -i <index> -e <true|false>` — Manually enable/disable charging for a slot. This is the only way charging is started — including for low-voltage/recovery packs.
- `status -i <index>` — Detailed powerbank info for a slot. If the slot is empty, returns a `powerBank: null` payload instead of failing. The `powerBank` payload includes `status`, `packVoltageMv`, and `lowVoltage`. Includes `isPowerbankPresent` from the lock sensor.
- `initialize-powerbank -i <index> --id <serial10> [--total-charge mAh] [--current-charge mAh] [--cutoff-charge mAh] [--cycles count]` — Writes powerbank metadata (serial must be exactly 10 chars) and battery gauge info. Defaults: total 13925, current 11625, cutoff 10625, cycles 0.
- `firmware -b <board>` — Read firmware version from a board (0-4 for S1TT30, 0 for S1TT6).
- `convert [hex...]` — Decode a hex frame for S1TTXX: shows command name, description, CRC validity, and expected response format. Accepts spaced or unspaced hex.

### `unlock -i <slot>`

Ejects the powerbank in the given 1-based slot.

Before firing the eject solenoid the CLI disables charging on that slot and
waits ~300 ms (`CHARGE_DISABLE_SETTLE_MS`) for current to decay, so the
contacts separate unloaded (prevents arc erosion). Only the target slot is
affected; other slots keep charging. If charge-off can't be confirmed the
unlock still proceeds and a warning is printed to **stderr**.

**stdout (JSON):**

| field | type | notes |
|-------|------|-------|
| `success` | boolean | eject command accepted |
| `executionTimeMs` | number | includes the ~300 ms settle delay |
| `timestamp` | string | ISO 8601 |
| `slotIndex` | number | requested 1-based slot |
| `boardAddress` / `slotInBoard` | number | decoded position |
| `chargeDisabledBeforeUnlock` | boolean | *(since 0.2.2)* charge confirmed off before eject |
| `error` | object \| null | `{ code, message }` when `success` is false |

## Diagnostics & telemetry (S1TTXX)

- `pb-firmware -i <index>` — Get the running application firmware version (`name`, `version`) of the powerbank docked in a slot. Non-disruptive: does **not** enter the bootloader.
- `pb-link-stats -b <board> [--reset]` — Per-slot powerbank link retry telemetry (attempts, retries, final timeouts). `--reset` clears the counters after reading.
- `stats -b <board> [--reset]` — Per-slot solenoid usage counters. `--reset` clears the counters after reading and flushes to flash.

## Firmware updates

Two flash flows: the **station** (over USART1 / RS-485, addressed by board) and a **powerbank** (over the pogo line, addressed by slot). Each follows enter-bootloader → hello → flash → exit. The `*-update` commands run the whole sequence; the individual steps are exposed for debugging.

### Station (`-b <board>`)

- `firmware-update -b <board> --image <path> [--app-version <hex>] [--verbose] [--inter-chunk-delay <ms>]` — Flash a new application image onto the station via USART1 (RS-485). `--image` is the `.bin` (typically `build/zephyr/zephyr.bin`). `--app-version` is stamped into the header as `(major<<16)|(minor<<8)|patch` (default `0x00000000`). `--inter-chunk-delay` adds extra wait between `FWU_DATA` chunks for slow links (default 0; the transport already inserts 50 ms per frame).
- `fwu-enter -b <board>` — Tell the station app to reset into its bootloader (`CMD_FWU_ENTER 0x60`).
- `fwu-hello -b <board>` — Query the station bootloader for version + slot info (`CMD_FWU_HELLO 0x61`).
- `fwu-exit -b <board>` — Tell the station bootloader to reset back into the app (`CMD_FWU_EXIT 0x66`).

### Powerbank (`-i <index>`)

- `pb-firmware-update -i <index> --image <path> [--app-version <hex>] [--verbose]` — Flash a new application image onto a powerbank via the pogo line. `--image` is the `.bin` (typically `build/P1TT2C-firmware.bin`). `--app-version` defaults to `0x00040000`.
- `pb-enter-boot -i <index>` — Tell the powerbank app to reset into the bootloader (`CMD_PB_ENTER_BOOT 0x10`).
- `pb-fwu-hello -i <index>` — Query the powerbank bootloader for version + slot info (`CMD_PB_FWU_HELLO 0x11`).
- `pb-fwu-exit -i <index>` — Tell the powerbank bootloader to reset back into the app (`CMD_PB_FWU_EXIT 0x16`).

## User commands (S0RUXX)

Prefix the model with `S0RU6` or `S0RU30`:

- `s0ruxx-query` (alias `s0-query`) — Query all slots (`{0@CQ,0,0,0000}`).
- `s0ruxx-unlock -i <index>` (alias `s0-unlock`) — Unlock a slot (`{0@FB,0,<timestamp>,1,0000}`); routes to the correct port automatically for S0RU30.

## Logging and debugging

- `--log` saves console output plus structured JSON to a timestamped file.
- `DEBUG=true` adds serial TX/RX frames, payload bytes, and CRC details to console + log.
