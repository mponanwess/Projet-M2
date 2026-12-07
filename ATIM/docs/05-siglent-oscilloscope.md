# Step 5 — Setting up the Siglent oscilloscope

## Settings (Siglent SDS1202X-E)

| Setting | Value | Reason |
| --- | --- | --- |
| Input | CH1, DC coupling, 1 MΩ | BNC output of the differential probe |
| Probe | 200X | Same ratio as the probe (×200) |
| Vertical scale | 100 V/div | ±325 V peak fit in the 8 vertical divisions |
| Time base | 10 ms/div | 5 periods of 50 Hz on screen |
| Trigger | Rising edge on CH1, 40 V level, Auto mode | Trace visible even without a signal |
| Measurements | Pk-Pk, period, frequency | Shown at the bottom of the screen |

## Trigger status

With no voltage on the pilot wire, no edge crosses 40 V: the status alternates between Arm, Ready and Auto, and the oscilloscope triggers by itself. This is normal. As soon as an order produces a voltage, the trigger becomes stable.

## Reference trace

Before the first order, the trace is flat: 8 V Pk-Pk, i.e. measurement noise.

![Siglent set up, before the first order](../images/05-siglent-reference.png)

---

[← Step 4](04-minified-decoder.md) · [Back to the ATIM folder](../README.md) · [Step 6: first downlinks →](06-downlinks-and-class-c.md)