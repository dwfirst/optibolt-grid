# optibolt-grid

**Decentralized road neural grid: tactile optical markers, autonomous 5 km patrol drone hubs, and cloud-independent edge reflex loops.**

**Status:** System & Hardware Spec · TRL 1–2  
**Author:** Dwane Kimbrough (dwfirst)  
**Ecosystem:** Component of [COGNITIVE_HAVEN](https://github.com/dwfirst/COGNITIVE_HAVEN)

---

## Core Thesis

Conventional smart-road concepts rely on brittle cloud telemetry, high-wattage buried inductive loops, and centralized servers. **OptiBolt Grid** models a highway as a segmented, spinal-reflex nervous system divided into self-sufficient **5 km cells**:

1. **Tactile Road Layer (OptiBolt):** Low-profile, screw-anchored optical markers with 360-degree internal-reflection cones, RGBW signaling, and sub-GHz (433/868 MHz) wake-on-radio transceivers.
2. **Air Patrol Layer (AeroHub Drone):** Thermal/LiDAR quadcopters stationed every 5 km that launch on anomaly triggers (sudden braking, black ice, wildlife) and reprogram approaching road markers into dynamic red detour corridors.
3. **Spinal Edge Layer (AeroHub Cell):** Off-grid roadside compute shelters running local vision/reflex inference with zero cloud dependency; the cloud acts strictly as a passive black-box log archive.

---

## System Topology (3-Tier Reflex Loop)

- **Tier 1 · Tactile Pavement (OptiBolt):** Acoustic/thermal anomaly sensing + dynamic RGBW wave guidance (4–8 byte command packets).
- **Tier 2 · Air Verification (Patrol Drone):** Triggered dispatch (30–50 m altitude) + direct sub-GHz/V2X sector override up to 2 km ahead of hazards.
- **Tier 3 · Edge Cell (AeroHub every 5 km):** Local NPU inference (Jetson Orin class), peer-to-peer radio bridge to adjacent 5 km sectors, and 15 min fast drone turnaround.

---

## Repository Directory

- [README.md](README.md) — System overview, 3-tier topology, maturity tags, and licensing.
- [ARCHITECTURE.md](ARCHITECTURE.md) — Hardware BOM estimates, TDMA radio protocol, and edge software stack ([COTS] / [PROTO] / [CONCEPT]).
- [PHYSICS_AND_TRADEOFFS.md](PHYSICS_AND_TRADEOFFS.md) — Skeptical engineering audit: snowplow shear, polycarbonate abrasion, sub-zero battery chemistry, and power budgets.
- [LICENSE](LICENSE) — Dual License (CC BY-NC-SA 4.0 + Commercial Agreement).

---

## What This Is Not

- **Not a production civil-engineering blueprint.** Field deployment requires certified optical glass housings and cold-rated energy storage (see [PHYSICS_AND_TRADEOFFS.md](PHYSICS_AND_TRADEOFFS.md)).
- **Not a cloud-dependent IoT platform.** Every 5 km cell operates autonomously during total backbone internet outages.

---

## License & Dual Licensing

Copyright © 2026 **Dwane Kimbrough** (dwfirst). Licensed under **CC BY-NC-SA 4.0** for non-commercial study and prototyping. Commercial deployment requires direct author engagement (https://github.com/dwfirst).