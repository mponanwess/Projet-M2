# Step 2 — Registration on the network server

## Settings

On the network server, the device is added to an application as a new end device, with its settings entered manually:

| Setting | Value |
| --- | --- |
| Frequency plan | Europe 863-870 MHz (EU868) |
| LoRaWAN version | 1.0.4 |
| Regional Parameters version | RP002 1.0.3 |
| Activation mode | OTAA |
| DevEUI | Device label |
| JoinEUI and AppKey | Manufacturer, via the project supervisor |

## What the versions mean

| Version | What it defines |
| --- | --- |
| LoRaWAN 1.0.4 | The device protocol. The DevNonce of each join request is a counter: the network server rejects a value that has already been used, which prevents an old request from being replayed. |
| RP002 1.0.3 | The regional parameters: frequencies, data rates and frame sizes allowed in Europe (EU868). |

Both versions must match what the device implements (ATIM documentation).

## Note

A DevEUI / JoinEUI pair can be registered only once on a given network server. To start over, the end device must be deleted first.

---

[← Step 1](01-test-bench-and-safety.md) · [Back to the ATIM folder](../README.md) · [Step 3: join and first frames →](03-join-and-first-frames.md)