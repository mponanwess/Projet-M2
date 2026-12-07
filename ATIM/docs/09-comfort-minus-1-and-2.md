# Step 10 — Comfort −1 °C and Comfort −2 °C orders

## Expected signal

| Order | Bytes | Signal on the pilot wire |
| --- | --- | --- |
| Comfort −1 °C | `25 05` | 230 V for 3 s, then nothing for 297 s (5-min period) |
| Comfort −2 °C | `25 06` | 230 V for 7 s, then nothing for 293 s (5-min period) |

Such a short and rare pulse cannot be followed at 10 ms/div.

## Capture methods tried

| Method | Result |
| --- | --- |
| 10 ms/div, Run/Stop during the pulse | Freezes 0.1 s of the pulse: shows its content (full sine wave, about 700 V peak-to-peak), not its duration |
| Single at 2 s/div or 50 s/div | Unreliable: the acquisition lasts up to several minutes and the screen stays empty until the end; a probe switching off or a setting changed in the meantime loses everything |
| Roll mode at 5 s/div (Acquire → Time Mode → Roll) | Works: the signal scrolls live over 50 s, and Run/Stop freezes the screen when the block is visible |

## Results (Roll mode, 5 s/div, 100 V/div)

| Order | Block width | Duration | Time observed |
| --- | --- | --- | --- |
| Comfort −1 °C | 0.6 division | About 3 s | Around 10:06:20 |
| Comfort −2 °C | 1.5 divisions | About 7 s | Start around 10:12:25 |

The block is 7 divisions high (about 700 V peak-to-peak): during the pulse, the pilot wire carries the Eco signal.

## Observations

- The first pulse comes about ten seconds after the order: `25 06` is accepted at 10:12:14, and the pulse starts around 10:12:25.
- Everything suggests that each new order restarts the 5-minute cycle. The `25 05` sent six times between 09:37 and 09:56 cost six downlinks and delayed the next pulse: an accepted order (`06 00`) must not be sent again.
- The pulse at 10:06:20 comes about 10 minutes, i.e. two periods, after the last `25 05` (09:56:19).
- Times are read from the photos of the screen, to within a few seconds.

## Oscilloscope traces

### Content of a pulse (10 ms/div)

![Pulse frozen at 10 ms/div: full sine wave](../images/10-pulse-10ms.png)

### Comfort −1 °C (Roll mode, 5 s/div)

![Comfort −1 °C: block of about 3 s](../images/10-comfort-minus-1.png)

### Comfort −2 °C (Roll mode, 5 s/div)

![Comfort −2 °C: block of about 7 s](../images/10-comfort-minus-2.png)

---

[← Step 9](09-keysight-oscilloscope.md) · [Back to the ATIM folder](../README.md) · [Step 11: calendar and settings →](11-calendar-and-settings.md)