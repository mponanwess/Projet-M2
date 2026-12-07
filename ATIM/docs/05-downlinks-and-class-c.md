# Step 6 — First downlinks: blocked queue, class C and static ADR

## Sending a downlink

From the network server, a downlink is scheduled for the end device:

| Field | Value |
| --- | --- |
| FPort | 1 (uplinks arrive on FPort 5) |
| Payload | Bytes `25 02` (Eco mode) |

## Problem: blocked downlinks

| Time | Downlink | What the network server showed |
| --- | --- | --- |
| 11:20:57 | `25 02` (Eco) | Downlink received by the network server, but never scheduled for transmission |
| 11:38:21 | `25 01` (Comfort) | Same: the order stays in the downlink queue |

Restarting the box released the queue, but this was only a workaround.

## Causes

1. **Class C not declared**: class C support was not enabled for the end device. The network server treated the device as class A and waited for an uplink to deliver the downlink.
2. **Dynamic ADR**: the network server was sending LinkADRReq commands. The device answers them only in its next uplink, and the network server holds the downlinks while a MAC command is waiting for its answer.

## Solution

In the network settings of the end device (reload the page first: a page left open may show outdated settings):

| Setting | Value |
| --- | --- |
| Class C support | Enabled |
| Class C timeout | 300 s |
| ADR | Static |
| Data rate | DR5 (SF7BW125) |
| TX power index | 0 |
| Number of transmissions | 1 |

Save, then restart the device once.

## Result

The downlink is sent within a second, and the device answers `06 00` about one second later. Decoding this answer is the subject of step 8.

---

[← Step 5](05-siglent-oscilloscope.md) · [Back to the ATIM folder](../README.md) · [Step 7: measuring the four orders →](07-four-orders.md)