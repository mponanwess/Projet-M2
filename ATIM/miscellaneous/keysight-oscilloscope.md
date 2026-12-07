# Step 9 — Keysight oscilloscope and restart of the box

On 2026-11-24, the Siglent oscilloscope is replaced by a Keysight EDUX1052A.

## Settings (Keysight EDUX1052A)

| Setting | Command | Value |
| --- | --- | --- |
| Reset | Default Setup | Clears the previous settings (FFT on, 10 V/div, 2 s/div) |
| Probe ratio | Key 1 → Probe → Entry knob | 200:1 (1-2-5 steps: 10, 20, 50, 100, 200) |
| Vertical scale | Channel 1 scale knob | 100 V/div |
| Time base | Large Horizontal knob | 10 ms/div |
| Trigger | Default values | Rising edge on CH1, 0 V, Auto mode |

On this model, a single set of vertical knobs controls the selected channel.

## Is the probe off or on?

The differential probe switches itself off after a while. The trace shows it:

| Trace | Meaning |
| --- | --- |
| Perfectly thin line | Probe off |
| Small 50 Hz ripple, about 50 V peak-to-peak | Probe on, no signal on the pilot wire (residual) |

![Probe off: perfectly thin line](../images/09-probe-off.png)

![Probe on: 50 Hz residual](../images/09-probe-on.png)

## Restart of the box

Powered on again in the morning, the box joins the network again. The network server shows:

| Time | Event | Details |
| --- | --- | --- |
| 09:19:46 | Join accepted | New DevAddr: 260BC62D (260B0A5D the day before) |
| 09:19:55 | Test frame | SF12 |
| 09:20:53 to 09:23:54 | 4 test frames, one per minute | SF7: the static ADR is applied |
| 09:23:59 | Keep-alive frame | 3.344 V idle; 3.339 V under load |
| 09:24:05 | Measurement frame | 20.31 °C; 46.44 % |

Each test frame and the keep-alive frame received a downlink from the network server, in response to the time request of the device. This restart therefore cost 6 downlinks: a large share of the daily allowance on networks that limit downlinks (10 per day on the public network used for the tests).

---

[← Step 8](08-decoder-fix.md) · [Back to the ATIM folder](../README.md) · [Step 10: Comfort −1 °C and Comfort −2 °C →](10-comfort-minus-1-and-2.md)