# Step 11 — Decoder v3, calendar and uplink settings

## Decoder v3

The decoder is extended before the next downlinks. The configuration readback (step 12) answers with a command frame, expected with header `07` instead of `87`. With timestamping, a response would also have bit 6 set (`46`, `47`, `48`).

```js
function decodeUplink(input) {
    var b = input && input.bytes;
    if (b && b.length > 0 && (b[0] & 0x80) === 0) {
        var type = b[0] & 0x3F;              // type, without bits 7 and 6
        if (type === 0x06 || type === 0x07 || type === 0x08) {
            var copy = [];
            for (var i = 0; i < b.length; i++) copy.push(b[i]);
            copy[0] = b[0] | 0x80;             // 06 -> 86, 47 -> C7...
            return decodeUplinkATIM({ bytes: copy, fPort: input.fPort, variables: input.variables });
        }
    }
    return decodeUplinkATIM(input);
}
```

File: [`acw-pw-codec-v3.js`](../codec/acw-pw-codec-v3.js), 30,580 bytes. The 23 ATIM examples still give the same result.

## Calendar: principle

- Up to 7 programs `HH:MM-HH:MM;days;mode`, in UTC (Paris = UTC+1 in winter).
- Days: Monday = 1, Tuesday = 2, Wednesday = 4, Thursday = 8, Friday = 16, Saturday = 32, Sunday = 64; every day = 127.
- Outside the programs, the device applies a default mode.
- The calendar applies only when the pilot wire mode is 0 (`25 00`).

## Downlink sent at 10:24:27 (22 bytes)

`0B 01 03 06 D4 03 01 0A 00 25 00 26 02 DE 07 00 24 42 4E 7F 01 03`

| Bytes | Parameter | Value |
| --- | --- | --- |
| `0B 01` | Frame timestamping | Enabled |
| `03 06` | Keep-alive period | Once a day |
| `D4 03 01 0A 00` | Datalogging period | 10 min |
| `25 00` | Pilot wire mode | Calendar |
| `26 02` | Calendar default mode | Eco |
| `DE 07 00 24 42 4E 7F 01 03` | Program 1 | Comfort, every day, 09:40-09:50 UTC (10:40-10:50 Paris time) |

Encoding of program 1: `DE` (program 1) · `07` (length) · `00` · `24 42 4E` (two times in minutes on 12 bits: 0x244 = 580 = 09:40 and 0x24E = 590 = 09:50) · `7F` (127: every day) · `01` (Comfort) · `03` (final byte).

Only one keep-alive frame per day: each one triggers a time answer from the network server, i.e. a downlink. One per hour would cost 24 per day.

## Results

| Time | Observation |
| --- | --- |
| 10:24:29 and 10:24:34 | Two keep-alive frames, already timestamped, each followed by a downlink from the network server |
| Around 10:24:35 | The pilot wire switches to Eco (default mode, outside the program) |
| 10:24:40 | Response `06 00`: the six parameters are accepted |
| 10:24:46, 10:34:35, 10:44:35 | Measurement frames every 10 min, timestamped 09:24:28, 09:34:30 and 09:44:30 UTC |
| Around 10:41 | Switch to Comfort, about one minute after the programmed time |

- Before this setting, the device sent one measurement per hour (09:24:05, then 10:24:04).
- The return to Eco, planned at 10:50, was not recorded.
- The daily keep-alive frame remains to be checked (planned on 2026-11-25).

## Oscilloscope traces (Roll mode, 50 s/div)

At 50 s/div, the Peak Detect mode (Acquire → Acq Mode) keeps the minimum and maximum of each interval: no pulse escapes the display.

### Switch to Eco when the downlink is received

![Residual, then full Eco band from 10:24:35](../images/11-calendar-eco.png)

The thin gap around 10:24:55 is the probe switching off.

### Switch to Comfort around 10:41

![Eco until around 10:41, then Comfort residual](../images/11-calendar-comfort.png)

The gap around 10:39 probably also comes from the probe.

---

[← Step 10](10-comfort-minus-1-and-2.md) · [Back to the ATIM folder](../README.md) · [Step 12: configuration readback →](12-configuration-readback.md)