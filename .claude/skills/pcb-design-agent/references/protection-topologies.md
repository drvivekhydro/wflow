# Standard protection topologies

Every external connector and power input gets protection. Select parts via the criteria in
component-selection.md; these are the circuit patterns.

## Power input
- Reverse polarity: P-channel MOSFET high-side (gate to GND via resistor, **zener clamp
  gate-source if Vin > Vgs_max — check this arithmetically, don't skip it as "probably fine"**.
  For any source with a wide/unregulated voltage range — a solar panel especially, where the
  open-circuit voltage under no load can run 50-80% above the "nominal" rating (a "12V nominal"
  panel's Voc commonly hits 18-22V) — the gate sees close to the FULL source voltage as Vgs in
  normal on-state operation whenever only a gate-to-GND resistor is biasing it, with zero margin
  against typical PMOS Vgs(max) ratings (~±20V). This is a real field-failure mode, not a
  theoretical one: cold-start conditions, or any fault that stops the downstream load from
  drawing current, leave the panel unloaded and at full Voc. Compute the worst-case Voc for the
  actual source and compare against the actual chosen FET's Vgs(max) before deciding the zener is
  unnecessary; do not assume a bias resistor alone is sufficient just because the circuit works on
  the bench at typical operating voltage). Series Schottky acceptable only below ~100mA (loss).
- Inrush: NTC or soft-start if bulk capacitance > ~100µF on a hard source
- Overcurrent: PTC resettable (hold ≥ 1.25 × Imax, trip below wiring/track damage) or fuse
- Transient: TVS across input after the fuse/PTC; standoff ≥ Vin_max, clamp < downstream Vmax
- Order from connector: fuse/PTC → TVS → reverse-polarity FET → bulk cap → regulator

## USB
- ESD array on D+/D- (and CC for Type-C): low-cap parts (<1pF for HS), e.g. 4-channel array
  placed AT the connector
- VBUS: TVS 5V standoff; current limit switch if host port
- Type-C: **CC pull-downs (5.1k, both CC1 and CC2) are not optional on a USB2.0-only device** — a
  compliant host will not enable VBUS to the device without them. This is a commonly-missed
  requirement specifically because a USB2.0-only design has no other reason to touch the CC pins
  at all, so it's easy to wire D+/D-/VBUS/GND and forget CC exists. VBUS up to 20V possible if
  PD — protect accordingly.

## Every field-removable or user-accessible connector gets ESD protection — apply this as a
## blanket rule, not case-by-case
microSD/SIM trays, USB ports, and any connector a user or field technician plugs/unplugs by hand
are equally exposed regardless of what protocol they carry. It is easy to add ESD protection to
one such connector (because it's the most obviously "exposed" one, e.g. a microSD card) and then
add a second, functionally identical connector later (e.g. a SIM tray, or a USB port added for
firmware flashing) without protection, purely because it doesn't visually pattern-match to
"the connector I already protected." When auditing a design, list every connector the enclosure
gives a human physical access to, and confirm each one individually has its own ESD array/TVS
— do not infer coverage from "I already did the SD card" without checking every other exposed
connector by name. Also add local decoupling on any such connector's own power pin (SIM VCC,
SD VDD) if it doesn't already sit right at an IC's own decoupled pin — a connector's power pin,
being externally routed, picks up noise a fully-internal IC pin doesn't.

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

## Shared buses (I2C above all)
I2C is open-drain: **a bus with zero pull-up resistors does not degrade, it simply does not work
at all** — both lines float or sit low, and no communication happens with any device on it. This
produces no ERC warning (skidl's ERC checks electrical connectivity, not I2C semantics), so it
will not be caught by a normal build-and-check pass — it has to be checked explicitly. Add pull-ups
(typically 4.7k, tune down toward 2.2k for longer buses or faster speeds) on SCL and SDA to the
bus's logic rail as soon as the FIRST device goes on the bus, and re-confirm they're still present
every time a new device is added to that same bus later in the design — a bus started early with
correct pull-ups is still at risk of the pull-ups getting reviewed once and then forgotten as an
already-solved problem while unrelated devices keep getting added to it in later passes.

## Open-drain status/interrupt pins from modules
Many modules (cellular modems especially) expose a power-good/status/interrupt pin as open-drain,
meaning it needs an external pull-up to have a defined idle level — without one, the host MCU can
misread the pin's state whenever the module isn't actively driving it low. This is not always
obvious from a pin's name alone ("STATUS" doesn't say open-drain vs push-pull); check the module's
own reference design or hardware design guide for pins used for module-state sensing, and if the
answer isn't confirmable, add a pull-up as a best-effort default (harmless if the pin turns out to
be push-pull) rather than leaving it unpulled by default.

## Placement rule (goes into layout_guidelines.md)
Protection parts sit AT the connector, in the current path, before the protected circuit. TVS
ground return via shortest possible path to chassis/connector ground, not through the quiet
digital ground.
