# Step 8 — Decoder fix for the `06 00` response

## Problem

After each configuration downlink (for example `25 02`), the device answers with a `06 00` uplink on FPort 5. Decoder v1 does not recognise it:

```json
{ "frame_type": "Type de trame inconnu", "errors": ["Unknown frame type for payload 0600"] }
```

The ATIM codec expects `86 00`: in the current ATIM format, bit 7 of the header is set. The device sends this response with bit 7 cleared, and the codec takes it for a frame from an older product.

## Fix (v2)

The original `decodeUplink` function is renamed `decodeUplinkATIM`. A new `decodeUplink` function reads the `06` header as `86` before calling the ATIM codec:

```js
function decodeUplink(input) {
    var b = input && input.bytes;
    if (b && b.length > 0 && b[0] === 0x06) {
        var copy = [];
        for (var i = 0; i < b.length; i++) copy.push(b[i]);
        copy[0] = 0x86;
        return decodeUplinkATIM({ bytes: copy, fPort: input.fPort, variables: input.variables });
    }
    return decodeUplinkATIM(input);
}
```

The file is then minified as in step 4: [`acw-pw-codec-v2.js`](../codec/acw-pw-codec-v2.js), 30,472 bytes. The 23 ATIM examples still give the same result.

## Result

With decoder v2 installed on the network server, the response reads:

```json
{ "frame_type": "Réponse à une trame de configuration", "configuration_acceptee": 1, "parametres_refuses": [] }
```

The labels are in French because this codec is based on ATIM's French version.

## Reading the response

The first byte indicates a response to a configuration frame. The following bytes form a mask of the rejected parameters, numbered from 1 in the order of the frame sent.

| Response | Meaning |
| --- | --- |
| `06 00` | All parameters are accepted |
| `06 05` | Parameters 1 and 3 rejected (bits 0 and 2) |

---

[← Step 7](07-four-orders.md) · [Back to the ATIM folder](../README.md) · [Step 9: Keysight oscilloscope →](09-keysight-oscilloscope.md)