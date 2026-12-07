# ATIM ACW/LW8-PW - Pilot wire actuator

This folder describes, step by step and in chronological order, the commissioning of a LoRaWAN pilot wire actuator: registration on the network server, reception of its measurements (uplinks), sending of heating orders (downlinks) and oscilloscope check of each order.

## Hardware

| Item | Model |
| --- | --- |
| LoRaWAN pilot wire actuator | ATIM ACW/LW8-PW |
| Gateway | Laboratory LoRaWAN gateway |
| Differential probe | Elditest GE 8100 (×20 / ×200) |
| Oscilloscopes | Siglent SDS1202X-E (2026-11-23), Keysight EDUX1052A (2026-11-24) |

## Folder structure

- `docs/`: one page per step;
- `images/`: photos of the oscilloscope screens and the wiring diagram;
- `codec/`: the three versions of the decoder (ATIM codec, minified, then fixed) and the command dictionary (`commands.json`);
- `miscellaneous/`: settings of the oscilloscopes used for the measurements.

## Safety

The pilot wire is at mains potential (230 V). All measurements are made with a differential probe, whose clips are connected with the box powered off.

## Credits

The decoder in the `codec/` folder is derived from ATIM's official codec ([atim-codecs](https://github.com/ATIM-radiocommunication/atim-codecs)), released under the MIT License. The original license notice is kept at the top of the file.