# System Architecture & Component Specification

## 1. Road Marker Node (OptiBolt V3) [CONCEPT / PROTO]

- **Form Factor:** 75 mm diameter × 60 mm height cylindrical body with coarse buttress thread (ugur profile) for mechanical locking into epoxy/bitumen grout or threaded ground sleeves.
- **Housing:** Glass-filled polyamide PA6-GF30 (-50 °C cold rating, 15-ton compressive load rating).
- **Load-Bearing Optics:** Monolithic impact-resistant optical cone resting on a bottom shock-absorbing pad; vertical axle loads transfer directly through the cone axis into the roadbed, isolating the PCB.
- **Sensing & Radio:** Sub-GHz (433 / 868 MHz) transceiver using synchronized TDMA wake slots (3 ms RX window) to coordinate coherent running-wave animations across thousands of nodes with 4–8 byte payloads.
- **Ingress Protection:** Full two-part optically clear polyurethane potting (IP69K, zero internal air cavities).

## 2. Autonomous Drone Shelter (AeroHub) [CONCEPT]

- **Spacing:** Installed at 5 km intervals along highway corridors.
- **Energy:** Hybrid solar array + vertical-axis wind turbine (harvesting vehicle slipstream turbulence) buffered by solid-state / sodium-ion storage.
- **Turnaround:** Weather-sealed clamshell bay with 10–15 min contact/inductive fast charging and automated climate stabilization.

## 3. Three-Layer Software Stack [COTS]

1. **Perception (Edge Vision):** Lightweight object detection (YOLO class) on Jetson Orin Nano / NPU hardware classifying pedestrians, vehicles, debris, and surface icing.
2. **Reflex Engine (Python / C++):** Deterministic state machine mapping events to light patterns (pedestrian crossing alerts, black-ice blue shift, dynamic lane-closure red waves).
3. **Radio Gateway & Web Map:** Sub-GHz packet dispatcher plus browser-based diagnostic map tracking per-node voltage and fault states.