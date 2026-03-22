# Commands

All commands accept an optional model token (`S1TT30` default) before the command name. Slot indexes are 1-based; boards are 0-based.

## Common mappings
- Slot → board (S1TT30): slots 1-6 → board 0, 7-12 → 1, 13-18 → 2, 19-24 → 3, 25-30 → 4.
- S0RU30 dual ports: slots 1-18 use the first detected port; 19-30 use the second.

## User commands (S1TTXX)
- `slots` — Get all slots; also enforces **one charging powerbank per board**, prioritizing an already-charging unit, else the lowest charge among plugged-in units. Turns LEDs on for slots where a powerbank is present and returns any board-level errors. Each slot includes `isPowerbankPresent` (boolean from the lock sensor) indicating whether a powerbank is physically present in the slot.
- `unlock -i <index>` — Unlock a slot; turns off its LED after unlocking. Response includes board/slot mapping.
- `charge -i <index> -e <true|false>` — Manually enable/disable charging for a slot.
- `status -i <index>` — Detailed powerbank info for a slot. If the slot is empty, returns a `powerBank: null` payload instead of failing. Includes `isPowerbankPresent` from the lock sensor.
- `initialize-powerbank -i <index> --id <serial10> [--total-charge mAh] [--current-charge mAh] [--cutoff-charge mAh] [--cycles count]` — Writes powerbank metadata (serial must be exactly 10 chars) and battery gauge info. Defaults: total 13925, current 11625, cutoff 10625, cycles 0.
- `led -i <index> -e <true|false>` — Toggle the LED for a slot.
- `firmware -b <board>` — Read firmware version from a board (0-4 for S1TT30, 0 for S1TT6).
- `convert [hex...]` — Decode a hex frame for S1TTXX: shows command name, description, CRC validity, and expected response format. Accepts spaced or unspaced hex.

## User commands (S0RUXX)
Prefix the model with `S0RU6` or `S0RU30`:
- `s0ruxx-query` (alias `s0-query`) — Query all slots (`{0@CQ,0,0,0000}`).
- `s0ruxx-unlock -i <index>` (alias `s0-unlock`) — Unlock a slot (`{0@FB,0,<timestamp>,1,0000}`); routes to the correct port automatically for S0RU30.

## Logging and debugging
- `--log` saves console output plus structured JSON to a timestamped file.
- `DEBUG=true` adds serial TX/RX frames, payload bytes, and CRC details to console + log.
