# Step 6 — Measuring the Comfort, Eco, Frost protection and Off orders

Each order is sent on FPort 1, then the signal is measured between the pilot wire and the neutral, with the [Siglent oscilloscope settings](../miscellaneous/siglent-oscilloscope.md).

| Order | Bytes | Expected signal | Measurement |
| --- | --- | --- | --- |
| Comfort | `25 01` | No signal | 52 V peak-to-peak residual, 50 Hz |
| Eco | `25 02` | Full 230 V sine wave | 684 V peak-to-peak, 50 Hz |
| Frost protection | `25 03` | Negative half-waves only | 356 V peak-to-peak, 50 Hz |
| Off | `25 04` | Positive half-waves only | 352 V peak-to-peak, 50 Hz |

## Notes

- 230 V RMS corresponds to 650 V peak-to-peak. The 684 V measured give about 242 V RMS: mains voltage on that day and probe accuracy.
- In Comfort, the output is not driven and, with no heater connected, it is left floating: the residual probably comes from capacitive coupling. It did not appear on the [reference trace](../miscellaneous/siglent-oscilloscope.md#reference-trace) taken before the first order.

## Oscilloscope traces

### Comfort (`25 01`)

![Comfort](../images/06-comfort.png)

### Eco (`25 02`)

![Eco](../images/06-eco.png)

### Frost protection (`25 03`)

![Frost protection](../images/06-frost-protection.png)

### Off (`25 04`)

![Off](../images/06-off.png)

---

[← Step 5](05-downlinks-and-class-c.md) · [Back to the ATIM folder](../README.md) · [Step 7: decoder fix →](07-decoder-fix.md)