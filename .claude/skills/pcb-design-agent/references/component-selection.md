# Component selection criteria and traps, by category

For every category: fetch the datasheet, extract the parameters listed, record them with the
datasheet URL in the BOM. Present a trade-off table to the user when candidates differ
architecturally, not merely in price.

## MCU
Extract: VDD range, max Icc (all-on) and sleep currents, flash/RAM, peripherals count vs need,
package options, temp grade suffix, unit price at qty, STOCK (chip shortages recur; check
supplier stock before committing).
Traps: peripheral pin conflicts (two needed functions on the same pin — check the alternate
function table, not just the peripheral count); "industrial" temp grade is a different part
number; errata sheets (fetch and skim — some peripherals are broken in early silicon revisions).
When user has no preference: shortlist 2-3 across price tiers, present trade-offs.

## Voltage regulators
LDO extract: Vin max, dropout at target current, Iq, PSRR, package θJA.
Buck extract: Vin range, Iout, switching frequency (higher = smaller L but more loss/EMI),
Iq, sync vs non-sync, integrated FETs?, package.
Traps: LDO thermal — a 12V→3.3V 300mA LDO dissipates 2.6W and will burn in SOT-23; ceramic
output cap stability requirements (some older LDOs need ESR); buck minimum on-time limiting
max Vin:Vout ratio at high fsw; enable pin logic level vs available control signal.

## Capacitors
MLCC DC bias derating is the #1 trap: a 10µF 0805 X5R at 5V may deliver 4µF. Select ceramics at
≥2× working voltage. X7R/X5R only for decoupling; never Y5V. Bulk: polymer or tantalum (tantalum
needs 50% voltage derating). -40°C: avoid aluminum electrolytics if possible.

## Inductors (for switchers)
Extract: L, Isat (must exceed peak inductor current with margin), Irms (thermal), DCR, shielded
vs unshielded (shielded for EMI near analog). Trap: Isat spec method varies by manufacturer
(20% vs 30% inductance drop).

## Connectors
Current rating per pin, mating cycles, locking (vibration environments need locking), pitch vs
assembly method, keying to prevent reverse insertion. Trap: connector footprints are the most
common footprint error — always verify against the connector's own drawing, not a library guess.

## Crystals/oscillators
Extract: frequency tolerance (ppm) vs protocol need (USB needs ±500ppm at runtime; RTC 32.768k
±20ppm typical), load capacitance, ESR max (MCU oscillator drive level must handle it), temp
range (-40°C ppm shift). Trap: C_load mismatch shifts frequency; compute external caps properly.

## Wireless modules
Extract: certifications held (FCC/CE/BIS IDs), TX current peak, sleep current, host interface,
antenna options, firmware/AT-command vs hostless. Prefer certified modules for any product
shipping < ~50k units/yr.

## MOSFETs
Extract: Vds ≥ 2× rail, Vgs(th) vs available drive voltage (logic-level FET if driven from 3.3V
GPIO), Rds(on) AT the actual Vgs used (not the headline 10V number), gate charge if switching
fast, package thermal. **Vgs(max) drives any gate-clamp zener sizing** — if a gate protection
zener/clamp was originally sized against a generic assumption (e.g. "~20V Vgs(max) is typical"),
re-check it against the ACTUALLY chosen real part's datasheet once an MPN is picked; a real
low-voltage-gate small-signal FET can have a materially lower Vgs(max) (e.g. ±12V) than the generic
figure the clamp was sized for, and a clamp that's too loose defeats its own purpose. When a
generic library symbol's pin-order convention is used for a real part (e.g. skidl's `Q_PMOS_GSD`
assuming Gate/Source/Drain in that physical order), confirm the real chosen part's actual pinout
matches that convention before finalizing — do not assume a generic symbol's ordering is correct
for the specific MPN without checking, even if it happens to match (verify, don't infer from the
symbol name alone).

## Protection parts
TVS: standoff voltage ≥ signal max, clamp voltage < protected IC absolute max, per-line
capacitance (USB HS needs <1pF parts). PTC: hold current ≥ normal max, trip < harm threshold.

## Sourcing decision order
1. Fab-assembler stocked "basic" parts (no setup fee, e.g. JLCPCB basic library)
2. Assembler extended library (setup fee per part number — consolidate values)
3. Major distributors (Mouser/Digikey/LCSC) consigned
4. Anything with <1000 units stock or single-source: flag as supply risk in design_state.md

## Trade-off table format (for STOP points)
| Criterion | Option A | Option B |
|---|---|---|
| Architecture implication | | |
| Efficiency / key spec | | |
| BOM cost + part count | | |
| Availability / stock | | |
| Complexity / risk | | |
Then a one-sentence recommendation with reasoning, and ask.
