# Step 12 — Configuration readback

## Command sent at 10:43:27 (FPort 1)

`C1 0A 04 25 26 1E 1F 20 21 22 23 24`

| Bytes | Meaning |
| --- | --- |
| `C1` | Command (its length follows in the next byte) |
| `0A` | Length: 10 bytes |
| `04` | "Read parameters" command |
| `25 26` | Pilot wire mode, calendar default mode |
| `1E` to `24` | Programs 1 to 7 |

This command must be sent alone, without any setting in the same frame.

## Response: two frames with header `07`

| Time | Frame | Content |
| --- | --- | --- |
| 10:43:29 | `07 04 25 00 26 02 DE 07 00 24 42 4E 7F 01 03 DF …` | Modes and programs 1 to 5 |
| 10:43:34 | `07 04 E3 07 00 1E 04 38 00 03 03 E4 07 00 1E 04 38 00 03 03` | Programs 6 and 7 |

The `07` header, instead of `87`, confirms the shift expected in step 11: decoder v3 reads these frames without error.

## Configuration read back

| Parameter | Value read back |
| --- | --- |
| Pilot wire mode | 0: Calendar |
| Calendar default mode | 2: Eco |
| Program 1 | 09:40-09:50 UTC, every day, Comfort |
| Programs 2 to 7 | Disabled (days = 0, default values `08:00-18:00;0;3`) |

The configuration read back matches exactly the one sent in step 11.

## Notes

- The `06` and `07` responses are not timestamped, unlike the measurement and keep-alive frames.
- The network server sent an automatic downlink right after the first response frame.

---

[← Step 11](11-calendar-and-settings.md) · [Back to the ATIM folder](../README.md) · [Step 13: review and outlook →](13-review-and-outlook.md)