# Protocols

How the Station CLI speaks to the hardware for both protocol families.

## S1TTXX (binary frames)
- Transport: 115200 baud, 8N1. Frames end when 5 ms pass without a byte; the CLI pauses 50 ms between commands and waits up to 5 s for responses.
- Frame layout: `<0xEA><boardAddress><command + payload><CRC16 little-endian>`. CRC is MODBUS over `boardAddress + payload`.
- Response layout (after stripping SF/CRC): `<command><status>[payload]`. Status codes: `0x00` OK, `0x01` timeout, `0x02` invalid command, `0x03` invalid args, `0x04` internal error, `0x80` invalid response.
- Slot addressing: boards are 0-based; slots on a board are 0-5. User-facing slot indexes (1-30) are mapped automatically (1-6→board 0, 7-12→1, 13-18→2, 19-24→3, 25-30→4).
- Common opcodes: `0x01` status, `0x02` set charge, `0x03` reset, `0x04` set PDO, `0x05` slots, `0x06` unlock, `0x07` set LED, `0x08` set powerbank info, `0x09` set battery info, `0x50` firmware version.
- Example requests (board 0):
  - Slots scan: `ea 00 05 c1 b3`
  - Unlock slot 1 (slot 0 on board 0): `ea 00 06 00 72 60`
  - Status slot 1 (slot 0 on board 0): `ea 00 01 00 70 50`
- Tip: `station-cli convert <hex...>` decodes S1TTXX frames (command name, CRC validity, expected response format).

## S0RUXX (ASCII frames)
- Transport: 115200 baud, 8N2. Frames are ASCII strings wrapped in `{...}`; the CLI appends `\r\n` on send.
- Frame layout: `{<board>@<command>,<field1>,<field2>,...}`. For S0RU30 the CLI opens two ports and routes slots 1-18 to the first port, 19-30 to the second.
- Query slots: `CQ` (returns `AC` report). Example request: `{0@CQ,0,0,0000}`. Example response body (inside `{}`): `0@AC,<deviceId>,<fw>,<slotCount>,<status1>,<status2>,<status3>,<slotEntries...>,<checksum?>`.
- Slot entry format: `<slot>:<fill>:<serial|NULL>:<powerLevel>:<status>`. Status bits `ABC`: A=charging (1 charging), B=contact (0 in contact), C=lock (1 locked). The CLI converts these to `available`/`charging`/`isPowerbankPresent` flags in its JSON (`isPowerbankPresent` comes from the `fill` field; `available` combines contact + lock + serial presence).
- Unlock: `{0@FB,0,<timestamp>,<slot>,0000}`. The timestamp is a monotonically increasing integer; unlock is fire-and-forget (no response expected).
