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
