# Sentinel-Patrol-v10
Autonomous waypoint navigation and event-dispatch framework featuring camera-relative movement math, hysteresis locking, and strict resource lifecycle cleanup.
# Lifecycle-Safe State & Navigation Engine

A modular Luau automation and navigation framework combining a multi-waypoint patrol controller with a table-driven event dispatcher and strict teardown lifecycle management.

### Key Engineering Features
- **Camera-Relative Pathing & Hysteresis:** Projects target vectors onto camera axes to simulate directional movement, utilizing arrival lock zones (`lockDist`), hold-radius drift correction, and stuck-detection timeouts.
- **Table-Driven Event Dispatch:** Maps entity animation IDs to structured action rules (`{action, delay}`) with live pattern scanning and persistent file logging.
- **Strict Lifecycle Teardown:** Enforces single-instance execution via global cleanup guards (`_G` teardown hooks) that disconnect active listeners, restore input/UI states, and clean up visual instances on session exit.
