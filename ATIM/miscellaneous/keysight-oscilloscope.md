# Keysight oscilloscope settings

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

![Probe off: perfectly thin line](images/probe-off.png)

![Probe on: 50 Hz residual](images/probe-on.png)

---

[Back to the ATIM folder](../README.md)