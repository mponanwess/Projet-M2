# Step 8 — Restart of the box

On the morning of 2026-11-24, the box is powered on again and the device joins the network again. The network server shows:

| Time | Event | Details |
| --- | --- | --- |
| 09:19:46 | Join accepted | New DevAddr: 260BC62D (260B0A5D the day before) |
| 09:19:55 | Test frame | SF12 |
| 09:20:53 to 09:23:54 | 4 test frames, one per minute | SF7: the static ADR is applied |
| 09:23:59 | Keep-alive frame | 3.344 V idle; 3.339 V under load |
| 09:24:05 | Measurement frame | 20.31 °C; 46.44 % |

Each test frame and the keep-alive frame received a downlink from the network server, in response to the time request of the device. This restart therefore cost 6 downlinks: a large share of the daily allowance on networks that limit downlinks (10 per day on the public network used for the tests).

From this step on, the measurements are made with a Keysight EDUX1052A oscilloscope ([settings](../miscellaneous/keysight-oscilloscope.md)).

---

[← Step 7](07-decoder-fix.md) · [Back to the ATIM folder](../README.md) · [Step 9: Comfort −1 °C and Comfort −2 °C →](09-comfort-minus-1-and-2.md)