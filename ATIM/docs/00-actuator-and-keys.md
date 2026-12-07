# Step 0 — Choosing the actuator and getting the keys

## What the device needs to join the network

The actuator joins the network in OTAA (*Over-The-Air Activation*). It needs three identifiers:

| Identifier | Role | Source |
| --- | --- | --- |
| DevEUI | Unique identifier of the device | Device label |
| JoinEUI (formerly AppEUI) | Identifier of the Join Server | Manufacturer, via the project supervisor |
| AppKey | Secret AES-128 key from which the session keys are derived | Manufacturer, via the project supervisor |

---

[Back to the ATIM folder](../README.md) · [Step 1: test bench and safety →](01-test-bench-and-safety.md)