# Step 3 — Join and first frames

## Join (OTAA)

When powered on, the device sends a join request. The exchange is as follows:

| Step | Meaning |
| --- | --- |
| Join request | The device asks to join the network |
| Join accept | The network server accepts the request, assigns a network address (DevAddr) and sends its answer to the device through the gateway |
| First uplink | The device sends its first frame, encrypted with the new session keys |

## Timing of the first frames

| When | Frame | Header |
| --- | --- | --- |
| For about 5 min after the join | Test frame, one per minute | `85` |
| Then | Keep-alive frame (supply voltages of the device) | `81` |
| Then | Measurement frame (temperature, humidity) | `A0` |

Each test frame and keep-alive frame carries a time request (DeviceTimeReq MAC command): the network server answers each one with a downlink.

## Manual decoding

Test frame received on FPort 5: `85 08 08 BA 09 13 0E`

| Bytes | Meaning |
| --- | --- |
| `85` | Header: test frame (bit 7 set: current ATIM frame format) |
| `08` | Measurement type: temperature |
| `08 BA` | 0x08BA = 2234, i.e. 22.34 °C |
| `09` | Measurement type: humidity |
| `13 0E` | 0x130E = 4878, i.e. 48.78 % |

---

[← Step 2](02-network-server-registration.md) · [Back to the ATIM folder](../README.md) · [Step 4: minified decoder →](04-minified-decoder.md)