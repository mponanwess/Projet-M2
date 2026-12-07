# Step 7 — Measuring the Comfort, Eco, Frost protection and Off orders

Each order is sent on FPort 1, then the signal is measured between the pilot wire and the neutral, with the settings of step 5.

| Order | Bytes | Expected signal | Measurement |
| --- | --- | --- | --- |
| Comfort | `25 01` | No signal | 52 V peak-to-peak residual, 50 Hz |
| Eco | `25 02` | Full 230 V sine wave | 684 V peak-to-peak, 50 Hz |
| Frost protection | `25 03` | Negative half-waves only | 356 V peak-to-peak, 50 Hz |
| Off | `25 04` | Positive half-waves only | 352 V peak-to-peak, 50 Hz |

## Notes

- 230 V RMS corresponds to 650 V peak-to-peak. The 684 V measured give about 242 V RMS: mains voltage on that day and probe accuracy.
- In Comfort, the output is not driven and, with no heater connected, it is left floating: the residual probably comes from capacitive coupling. It did not appear on the reference trace of step 5.

## Oscilloscope traces

### Comfort (`25 01`)

![Comfort](../images/07-comfort.png)

### Eco (`25 02`)

![Eco](../images/07-eco.png)

### Frost protection (`25 03`)

![Frost protection](../images/07-frost-protection.png)

### Off (`25 04`)

![Off](../images/07-off.png)

---

[← Step 6](06-downlinks-and-class-c.md) · [Back to the ATIM folder](../README.md) · [Step 8: decoder fix →](08-decoder-fix.md)