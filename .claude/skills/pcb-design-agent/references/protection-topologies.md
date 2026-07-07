# Standard protection topologies

Every external connector and power input gets protection. Select parts via the criteria in
component-selection.md; these are the circuit patterns.

## Power input
- Reverse polarity: P-channel MOSFET high-side (gate to GND via resistor, zener clamp gate-source
  if Vin > Vgs_max). Series Schottky acceptable only below ~100mA (loss).
- Inrush: NTC or soft-start if bulk capacitance > ~100µF on a hard source
- Overcurrent: PTC resettable (hold ≥ 1.25 × Imax, trip below wiring/track damage) or fuse
- Transient: TVS across input after the fuse/PTC; standoff ≥ Vin_max, clamp < downstream Vmax
- Order from connector: fuse/PTC → TVS → reverse-polarity FET → bulk cap → regulator

## USB
- ESD array on D+/D- (and CC for Type-C): low-cap parts (<1pF for HS), e.g. 4-channel array
  placed AT the connector
- VBUS: TVS 5V standoff; current limit switch if host port
- Type-C: CC pull-downs (5.1k UFP) or CC controller IC; VBUS up to 20V possible if PD — protect
  accordingly

## RS-485 / CAN (field wiring — highest stress)
- TVS bidirectional on A/B (or CANH/L), rated for the common-mode range (RS-485: -7 to +12V min)
- Optional: series PTCs on lines, common-mode choke, isolated transceiver for long runs or
  ground-potential differences
- Termination 120Ω at bus ends only; bias resistors for RS-485 idle state

## Ethernet
- Magnetics (integrated jack or discrete) provide isolation; Bob Smith termination (75Ω + 1nF/2kV)
  on unused pairs/center taps; TVS on PHY side if harsh environment

## GPIO to the outside world
- Series resistor (100Ω-1k) + TVS or dual clamp diodes to rails; consider digital isolator or
  optocoupler for anything leaving the enclosure in industrial settings

## Battery
- Cell protection IC or BMS: OVP, UVP, OCP, short-circuit; chemistry-correct thresholds
  (LiFePO4: OV ~3.8V/cell, UV ~2.5V/cell; Li-ion: OV 4.25V, UV ~2.8V)
- Thermistor input to charger for temperature-inhibited charging (mandatory for outdoor cold)
- Fuse as last-resort backup even with BMS

## Antenna/RF
- ESD: high-pass or shunt inductor topology at antenna port for outdoor antennas (DC-ground the
  antenna line through an inductor that is RF-open at operating frequency), or specific RF-rated
  low-cap TVS

## Placement rule (goes into layout_guidelines.md)
Protection parts sit AT the connector, in the current path, before the protected circuit. TVS
ground return via shortest possible path to chassis/connector ground, not through the quiet
digital ground.
