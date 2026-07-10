# Standard constraint propagation chains

These are the causal chains to walk when deriving component requirements. Each arrow means
"determines a constraint on". Walk them in order; a decision upstream constrains everything
downstream.

## Power chain
Power source → nominal/min/max voltage range → regulation topology per rail:
- Vin−Vout small AND current low AND noise-sensitive → LDO (check P_diss = (Vin−Vout)×I against θJA)
- Vin−Vout large OR current high OR battery efficiency matters → synchronous buck
- Vout > Vin possible → boost or buck-boost
- Isolated / mains → flyback (usually a module for prototypes)

Per regulator, propagate:
- Iout ≥ 1.3 × worst-case downstream sum (30% margin minimum)
- Iq matters if battery-powered sleep modes exist (target Iq << sleep current budget)
- Buck → inductor slot: L per datasheet formula, Isat ≥ 1.3 × Ipeak, DCR low; input/output caps
  per datasheet with derating (X5R/X7R ceramics lose 40-80% capacitance at rated voltage —
  select caps at ≥2× rail voltage)
- Enable/sequencing: does any IC require rails up in a specific order? (FPGAs, some MCUs, PHYs do)
- UVLO needed if battery: cutoff above cell damage threshold (LiFePO4 ~2.5V/cell, Li-ion ~3.0V/cell)

## Battery chain
Chemistry → cell voltage range → pack config → charger IC (chemistry-specific charge profile!) →
protection: BMS or protection IC (OVP/UVP/OCP) → fuel gauge? → charge source (USB-PD? solar MPPT?)
Never use a Li-ion charge profile on LiFePO4 or vice versa; charge termination voltages differ
(4.2V vs 3.65V per cell).

## MCU chain
MCU selected → fetch datasheet + hardware design app note →
- VDD range and rail assignment; VDDA separate filtering (ferrite bead + caps) if ADC used
- Decoupling: typically 100nF per VDD pin + one bulk 4.7-10µF; VCAP caps for STM32 (specific
  value per family, from datasheet)
- Clock: internal RC sufficient? USB → needs crystal (accuracy); crystal → load capacitance
  C_load = 2×(C_L − C_stray), C_stray ≈ 3-5pF
- Reset circuit, boot pins (BOOT0 strapping), debug header (SWD: SWDIO/SWCLK/RESET/3V3/GND)
- Total Icc worst case (all peripherals on) → feeds back into power chain
- IO voltage vs every connected device → level shifter slots where mismatched

## Wireless chain
Module vs discrete transceiver (module = pre-certified, faster; discrete = cheaper at volume,
needs RF layout + certification) →
- Antenna type (chip / wire / u.FL to external) → keepout zone (no copper under/near antenna)
- 50Ω trace from module to antenna → stackup-dependent width → constrains layer stackup choice
- TX peak current (LoRa ~120mA, cellular bursts 2A) → feeds back into power chain and cap sizing
- Regulatory: pre-certified module strongly preferred unless volume justifies certification cost

## Analog / sensor chain
Sensor output type (voltage/current/resistance/digital) → front-end (divider, amp, bridge) →
ADC requirements (resolution, sample rate, input impedance) → reference (internal vs external
Vref, precision) → anti-alias filter → PCB implications (guard rings, separate AGND strategy,
Kelvin connections for current sense)

## Bus and decoupling chain (every IC, walked EXPLICITLY, not incidentally)
Every IC added to a design needs its own accounting on two fronts that are easy to handle for the
first few ICs and then silently stop being checked as more get added in later passes:
- **Decoupling**: every power pin of every IC — not just the MCU and the "obvious" high-current
  parts — gets local decoupling capacitance per its datasheet (100nF is a safe generic default
  for small logic/analog ICs absent a specific recommendation). When auditing, build the check as
  "list every IC in the netlist, confirm each has ≥1 decoupling cap," not "does the design have
  decoupling caps" — the latter is true as soon as the MCU has some, and stays true-sounding even
  after five more ICs get added later with none.
- **Shared bus participation**: if an IC goes on I2C/SPI/other shared bus, re-confirm the bus's
  own requirements are still met (I2C pull-ups sized correctly for the new total bus capacitance;
  SPI CS lines idle in the right state) — a bus that was correctly set up for its first device
  does not automatically stay correct as devices are added.
Do this as a named, explicit pass over the FULL current part list, run again after every batch of
new components — not only immediately after adding the part that needed it. In one build, a fuel
gauge and an EEPROM were both added in a single follow-up pass and both shipped with zero
decoupling, immediately after the SAME class of gap had already been found and fixed once for a
charger IC and two regulators earlier in the same session — the earlier fix did not generalize
into "check every future IC too" without this being a named, repeatable step.

## Inter-chip connection / crossing chain (run once every part's OWN pin table is verified)
Verifying each part's pin table against its real datasheet (see skidl-guide.md) only proves that
part's own pin assignments are individually correct — it does NOT prove two verified parts are
wired to each other correctly. A UART, I2C bus, or control-line pair between two independently
correct parts can still be miswired at the joint (TX-to-TX instead of TX-to-RX, SCL-to-SDA instead
of SCL-to-SCL). Run this as its own explicit pass, separate from and after the per-part pin audit:
- For every cross-chip link (UART, SPI, I2C, control/handshake lines like PWRKEY/RESET/STATUS),
  look up BOTH endpoints' pin FUNCTIONS from their already-confirmed real pin tables and confirm
  the electrical roles actually match — a TX must land on the peer's RX (not its TX); a bus clock
  must land on the peer's clock pin (not its data pin); a "drive" GPIO must land on the peer's
  "sense" input, not another drive output.
- **Net naming is not proof of correct wiring, in either direction.** A net named
  `MCU_TX_MODEM_RX` can still carry the wrong signal if it was actually wired backwards, and
  conversely a net can be wired perfectly correctly while its name reads as backwards or confusing
  (this has happened: functionally-correct TX/RX crossing, but the net names for a UART link were
  inconsistent with the naming convention used elsewhere in the same design). Audit the actual
  pin-to-pin connection from the netlist data, never the net's name alone — flag a misleading-but-
  correct name as a documentation issue distinct from a wiring bug, so the user can tell the two
  apart in the report.
- **skidl auto-names nets you never explicitly created.** Any `partA['PIN'] += partB['PIN']`
  connection made without first assigning to a `Net('NAME')` variable gets an auto-generated
  `N$n` name in the netlist — common for point-to-point links like a SIM connector to a modem's
  USIM pins. When auditing "does net X connect the right things," first confirm X is actually the
  net's real name in the current netlist (it can silently stop existing after a refactor, or never
  have existed under that name at all) — if a direct name lookup returns nothing, trace outward
  from one endpoint's already-confirmed pin instead (e.g. list every net touching the connector's
  ref designator) rather than assuming the link is missing.
- Do this for every cross-chip link in the design, not just the ones that look complicated —
  simple direct links (a fixed I2C address pin tied to GND, a shield pin tied to GND) are cheap to
  confirm and are exactly the kind of connection that silently no-ops (rather than erroring) when
  wrong.

## Reliability chain (any always-on / field-deployed / infrequently-serviced design)
"Robust" as a stated priority implies specific, checkable circuit decisions, not just component
temperature ratings:
- **Watchdog**: an independent watchdog (own clock source, not derived from the main system clock
  that might itself be the thing that hung) that gets kicked only after a confirmed-successful
  completion of the design's core duty cycle (e.g. "logged and stored one reading"), not
  unconditionally once per main loop — an unconditional kick defeats the watchdog's ability to
  catch a hang inside the very routine it's meant to protect.
- **Brown-out reset**: configure the MCU's brown-out threshold so a sagging supply forces a clean
  reset instead of running in an undefined low-voltage state that can corrupt in-progress writes
  (flash, external storage).
- **Persistent last-known-good timestamp**: if the MCU has backup registers/domain that survive a
  power interruption (often paired with a small backup cell), record a timestamp on every
  successful duty-cycle completion. On boot, compare against current time — a gap larger than the
  expected cycle interval means the unit was down or stalled longer than the watchdog alone
  would explain (e.g. a brownout that outlasted several watchdog windows), and this is what turns
  "silently missed a scheduled action" into a detectable, reportable event.
- **Peripheral-specific recovery**: for any peripheral capable of hanging independently of the MCU
  (a cellular/wireless module especially), use its own power-control pins (power key, hardware
  reset, status sense) to recover just that peripheral without forcing a full MCU reset that would
  interrupt whatever else is in progress.
- **Physical status indication**: at minimum a heartbeat LED (toggles on successful cycle
  completion) and a fault LED (lit on detected stall/error) — the cheapest possible field
  diagnostic, letting a technician assess a deployed unit's state without a laptop or probe.
Document this as its own explicit section in the HDD (see deliverables.md) — it needs its own
sourced rationale (watchdog window length choice, threshold values), not a single line saying
"has a watchdog."

## Firmware-loading chain (every design with an MCU, and separately for every module with its own
## firmware, e.g. a cellular modem)
Two independent questions, answered separately for the MCU and for any module that runs its own
firmware:
- **MCU**: primary path is the debug connector (SWD/JTAG). Always also provide a secondary,
  debug-probe-independent path — for parts with a UART ROM bootloader, this means the boot-mode
  strap pin (e.g. BOOT0) wired with a default-safe pull (boots to user flash) plus a jumper or
  test point to force the alternate boot mode, so a bricked or SWD-inaccessible unit is still
  field-recoverable via nothing more than a USB-serial adapter.
- **Any module with its own firmware** (cellular modems particularly): the module's own official
  flashing tool typically talks over USB — if the design doesn't already expose a USB connector
  for another reason, decide explicitly whether to add one dedicated to that module, and check
  whether the MCU's own USB peripheral (if any) shares pins with something already committed
  elsewhere in the design (e.g. a UART peripheral's flow-control pins) before deciding whether the
  MCU also needs USB — conflicting pin claims are a real, easy-to-miss failure mode when a
  peripheral's pins get assigned by whichever function was designed first. Also check whether the
  module supports firmware delivery over its own communication link (delta OTA over cellular, for
  instance) as the field-update path once deployed, separate from the bench/production USB path.
Document both as their own subsection in the HDD.

## Protection chain (every design)
Every external connector → ESD protection (TVS diode array rated below IC damage threshold,
above signal level) → USB/CAN/RS485/Ethernet each have standard protection parts.
Power input → reverse polarity (P-FET preferred over series diode at >100mA) → inrush (if large
bulk capacitance) → overcurrent (fuse/PTC sized 1.5-2× normal max) → input TVS.
See references/protection-topologies.md for circuits.

## Temperature chain
Environment min/max → EVERY component's rated range audited (electrolytic caps and crystals are
the usual failures at -40°C; crystals lose ppm, electrolytics lose ESR) → derate further: use
parts rated at least 10°C beyond requirement. Battery chemistry temp limits: Li-ion charging
below 0°C causes plating; LiFePO4 similar. Heater or charge-inhibit needed for cold outdoor
charging.

## Stackup / layer-count chain
User's layer budget (Phase 0) is a starting constraint, not a decision. Re-derive after major
parts are chosen:
- Any 50Ω RF trace (LoRa, BLE, GNSS, WiFi) → needs a close reference plane; on 2-layer 1.6mm FR4
  a 50Ω microstrip is ~2.9mm wide, usually impractical → pushes 4-layer (or 2-layer 0.8mm as a
  compromise, trace ~1.5mm, verify with fab stackup calculator)
- USB HS (90Ω diff) / Ethernet (100Ω diff) → same pressure toward 4-layer
- Switching regulator + precision ADC/analog on the same board → uninterrupted GND plane wanted
  → 4-layer strongly preferred
- Routing density: QFP ≤ 64 pins generally fine on 2-layer; ≥100 pins or any BGA → 4+ layer
- Pure low-speed digital, relaxed analog → 2-layer acceptable
If the derived need exceeds the stated budget → STOP (see Phase 2 decision rules), quote the
fab's actual cost delta, and lock the decision before layout. The chosen stackup then fixes:
impedance-controlled trace widths (fab calculator for that exact stackup), net class definitions,
and which layers freerouting may use.

## Fab/assembly chain
Fab choice → min trace/space, min via, layer options → assembly service → package restrictions
(economy assembly: no BGA/QFN sometimes, single side only, basic-part fee structure) → prefer
stocked "basic" parts to cut per-part setup fees → BOM consolidation (same value caps merged).
