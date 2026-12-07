# Step 1 — Test bench and safety

## Test bench

| Item | Role |
| --- | --- |
| Test box | Supplies the actuator with 230 V and gives access to the pilot wire and the neutral |
| Elditest GE 8100 differential probe | Scales down the measured voltage (×20 or ×200) and isolates the oscilloscope from the mains; ±700 V peak, CAT III 600 V |
| Oscilloscope | Displays the voltage between the pilot wire and the neutral |

## Wiring of the test box

![Wiring diagram](../images/01-wiring-diagram.svg)

- The switch cuts the line (L) supply of the actuator; the indicator lights up when the actuator is powered.
- The PW output of the actuator and the neutral are brought to two measurement terminals, where the probe clips are connected.

## Probe connection

| Clip | Box terminal | Probe input |
| --- | --- | --- |
| Black | Pilot wire | + |
| Yellow | Neutral | − |

- Probe range: ×200. A 230 V sine wave (±325 V peak) then gives ±1.6 V at the output.
- On the oscilloscope, the probe ratio must be set to 200:1, otherwise the displayed voltages are wrong.

## Safety rules

- The pilot wire is at mains potential: never use a standard oscilloscope probe, whose ground is connected to earth.
- Connect and disconnect the clips with the box powered off.
- The probe switches itself off after a while: check its indicator light before each measurement.

---

[← Step 0](00-actuator-and-keys.md) · [Back to the ATIM folder](../README.md) · [Step 2: registration on the network server →](02-network-server-registration.md)