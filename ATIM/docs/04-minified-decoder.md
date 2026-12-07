# Step 4 — Minified decoder

## Problem

ATIM's official codec ([atim-codecs](https://github.com/ATIM-radiocommunication/atim-codecs), folder `fr/environnement/acw-pw`, MIT License) is 65,272 bytes long. Some network servers limit the size of a codec: the one used for the tests rejects codecs larger than 40,960 bytes.

## Solution: minification

The code is minified with [terser](https://github.com/terser/terser) into ES5 JavaScript, which any codec engine can run. ATIM's MIT License is copied at the top of the file.

```js
const fs = require('fs');
const { minify } = require('terser');

const src = fs.readFileSync('acw-pw-codec.js', 'utf8');
const license = fs.readFileSync('LICENSE', 'utf8');   // ATIM's MIT License

minify(src, {
  ecma: 5,
  compress: { passes: 2 },
  mangle: true,
  format: { comments: false, preamble: '/*\n' + license + '*/' }
}).then(r => fs.writeFileSync('acw-pw-codec-min.js', r.code));
```

| File | Size |
| --- | --- |
| Original ATIM codec | 65,272 bytes |
| Minified codec (v1) | 30,122 bytes |

Check: the 23 examples provided by ATIM (`examples.json`) give the same result with the original and the minified codec.

## Installation on the network server

1. In the end device settings, open the uplink payload codec.
2. Choose a custom JavaScript codec.
3. Paste the content of the file, then save.

## Test

In the codec test tool of the network server, enter a real frame: payload `85 08 08 BA 09 13 0E`, FPort 5.

```json
{ "frame_type": "Trame de test", "temperature0": 22.34, "humidity0": 48.78 }
```

The labels are in French because this codec is ATIM's French version. Testing with an empty payload gives the error "Unknown frame type for payload 00": this is not a decoder fault.

The three versions of the decoder are in [`codec/`](../codec/): v1 (this step), v2 (step 8) and v3 (step 11).

---

[← Step 3](03-join-and-first-frames.md) · [Back to the ATIM folder](../README.md) · [Step 5: Siglent oscilloscope →](05-siglent-oscilloscope.md)