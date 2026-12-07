# Appendix — Command dictionary (hexadecimal → JSON)

Each command is sent on FPort 1. The JSON column is the readable form of the same command: it is the input of the `encodeDownlink` function of the ATIM codec, which produces exactly the bytes of the Hexadecimal column. The raw dictionary is in [`codec/commands.json`](../codec/commands.json).

## Pilot wire mode

| Hexadecimal | JSON | Effect |
| --- | --- | --- |
| `25 00` | `{"setPilotWireMode": 0}` | Follow the calendar |
| `25 01` | `{"setPilotWireMode": 1}` | Comfort |
| `25 02` | `{"setPilotWireMode": 2}` | Eco |
| `25 03` | `{"setPilotWireMode": 3}` | Frost protection |
| `25 04` | `{"setPilotWireMode": 4}` | Off |
| `25 05` | `{"setPilotWireMode": 5}` | Comfort −1 °C |
| `25 06` | `{"setPilotWireMode": 6}` | Comfort −2 °C |

## Calendar default mode

| Hexadecimal | JSON | Mode applied outside the programs |
| --- | --- | --- |
| `26 01` | `{"setPilotWireCalendarDefaultMode": 1}` | Comfort |
| `26 02` | `{"setPilotWireCalendarDefaultMode": 2}` | Eco |
| `26 03` | `{"setPilotWireCalendarDefaultMode": 3}` | Frost protection |
| `26 04` | `{"setPilotWireCalendarDefaultMode": 4}` | Off |
| `26 05` | `{"setPilotWireCalendarDefaultMode": 5}` | Comfort −1 °C |
| `26 06` | `{"setPilotWireCalendarDefaultMode": 6}` | Comfort −2 °C |

## Calendar programs

The first byte identifies the program: `DE` for program 1, up to `E4` for program 7.

| Hexadecimal | JSON | Effect |
| --- | --- | --- |
| `DE 07 00 1E 04 38 1F 01 03` | `{"setProgram1": "08:00-18:00;31;1"}` | Program 1: Comfort from Monday to Friday, 08:00-18:00 UTC |
| `DF 07 00 1E 04 38 00 03 03` | `{"setProgram2": "08:00-18:00;0;3"}` | Program 2 disabled (days = 0) |

## Keep-alive frame

| Hexadecimal | JSON | Period |
| --- | --- | --- |
| `03 00` | `{"setKeepAlivePeriod": "Disable"}` | Disabled |
| `03 04` | `{"setKeepAlivePeriod": "Once every 10 mins"}` | Every 10 min |
| `03 05` | `{"setKeepAlivePeriod": "Once every hour"}` | Every hour |
| `03 0A` | `{"setKeepAlivePeriod": "Once every 2 hours"}` | Every 2 h |
| `03 0B` | `{"setKeepAlivePeriod": "Once every 4 hours"}` | Every 4 h |
| `03 0C` | `{"setKeepAlivePeriod": "Once every 8 hours"}` | Every 8 h |
| `03 06` | `{"setKeepAlivePeriod": "Once every day"}` | Once a day |
| `03 0D` | `{"setKeepAlivePeriod": "Once every 2 days"}` | Every 2 days |
| `03 0E` | `{"setKeepAlivePeriod": "Once every 3 days"}` | Every 3 days |
| `03 0F` | `{"setKeepAlivePeriod": "Once every 4 days"}` | Every 4 days |
| `03 07` | `{"setKeepAlivePeriod": "Once every week"}` | Once a week |
| `03 08` | `{"setKeepAlivePeriod": "Once every month (30 days)"}` | Once a month (30 days) |

The codec also accepts the French labels ("Tous les jours"…), which give the same bytes.

## Datalogging and timestamping

| Hexadecimal | JSON | Effect |
| --- | --- | --- |
| `D4 03 01 0A 00` | `{"setDataloggingPeriod": 10}` | Datalogging every 10 min |
| `D4 03 01 3C 00` | `{"setDataloggingPeriod": 60}` | Datalogging every 60 min |
| `D4 03 01 2C 01` | `{"setDataloggingPeriod": 300}` | Datalogging every 300 min |
| `0B 00` | `{"setTimestamp": 0}` | Timestamping disabled |
| `0B 01` | `{"setTimestamp": 1}` | Timestamping enabled |

The datalogging period is in minutes, on two bytes, least significant byte first: 300 = 0x012C is written `2C 01`.

## Configuration readback

| Hexadecimal | JSON | Effect |
| --- | --- | --- |
| `C1 0A 04 25 26 1E 1F 20 21 22 23 24` | `{"getPilotWireConfiguration": 1}` | Reads back the modes and the 7 programs; must be sent alone |

## Grouped command (step 10)

Several settings fit in a single downlink: the JSON keys are grouped in one object, and the bytes follow each other.

`0B 01 03 06 D4 03 01 0A 00 25 00 26 02 DE 07 00 24 42 4E 7F 01 03`

```json
{
  "setTimestamp": 1,
  "setKeepAlivePeriod": "Once every day",
  "setDataloggingPeriod": 10,
  "setPilotWireMode": 0,
  "setPilotWireCalendarDefaultMode": 2,
  "setProgram1": "09:40-09:50;127;1"
}
```

## Sending a command in JSON

1. On the network server, set the **downlink** payload codec of the end device to the same file as the uplink one ([`acw-pw-codec-v3.js`](../codec/acw-pw-codec-v3.js)). The uplink and downlink codecs are configured separately.
2. Schedule a downlink on FPort 1 with a JSON payload, for example `{"setPilotWireMode": 2}`.

The network server then turns the JSON into bytes with `encodeDownlink`, exactly as in this dictionary.

Tested on 2026-12-02: `{"setPilotWireMode": 2}` was sent as `25 02`, and the device answered `06 00`. Without a downlink codec, the same JSON was sent as a single `00` byte, which the device ignored without any answer.

---

[← Step 11](11-configuration-readback.md) · [Back to the ATIM folder](../README.md)