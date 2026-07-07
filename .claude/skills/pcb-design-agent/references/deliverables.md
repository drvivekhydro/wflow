# Deliverable templates and formats

All files go to /mnt/user-data/outputs. Use the xlsx skill (if present) before creating any
spreadsheet.

## 1. architecture.md
Sections: Purpose (2-3 sentences), System block diagram (Mermaid, power tree left, signal chain
right), Rail summary table (rail, voltage, source, loads, worst-case current), Key architectural
decisions (each: decision, alternatives considered, why).

## 2. BOM.xlsx
Columns: Item#, RefDes, Qty, MPN, Manufacturer, Description, Value, Package/Footprint,
Key specs (the constraint-relevant ones), Supplier, Supplier PN, Stock qty (date checked),
Unit cost @ qty, Ext cost, Datasheet URL, Verified (Y/N/memory), Notes.
Second sheet: cost rollup by block + total, and supply-risk flags.
Every "Verified=N" row must appear in the HDD open-items list.

## 3. power_budget.xlsx
One sheet per rail: each load, typical mA, worst-case mA, duty cycle, source datasheet ref.
Summary sheet: rail totals, regulator rating, margin %, regulator dissipation and junction temp
estimate (P × θJA + Tamb_max), pass/fail vs 125°C (or part limit).
Battery designs: sleep/active current profile, duty assumptions, battery capacity derated for
temperature and aging (use 70-80% of nameplate), computed runtime.

## 4. netlist deliverable
Directory with: board.py (skidl source, block-organized, datasheet-cited pin comments),
board.net (generated, ERC-clean), README.md (how to import into KiCad, KiCad version notes).

## 5. pin_mapping.md
Table: MCU Pin # | Pin name | Alternate function used (AFx) | Net name | Connects to | Direction |
Notes (pull-up value, level, 5V-tolerant?). Plus: boot pin strapping table, debug connector
pinout, and a "reserved for future" list of free pins.

## 6. hardware_design_document.md
Sections: Overview and requirements (from design_state.md, locked version); Power architecture
(per rail: topology choice rationale, part, margins); Per-block design description (what, why
this part, key datasheet constraints honored); Protection strategy; Compliance considerations;
Known risks and open items (every UNVERIFIED spec, every supply risk, every deferred decision);
Revision log.

## 7. layout_guidelines.md
Specific to THIS design, not generic advice:
- Recommended stackup (layer count, which layer is GND, impedance targets if any with computed
  trace widths for that stackup)
- Placement order: 1. connectors (mechanically fixed) 2. switching regulators (input cap loop
  first) 3. MCU + decoupling 4. crystal (short, guarded) 5. analog front-end (away from
  switchers) 6. antenna keepout
- Per-net routing rules table: net | rule (width, length match, impedance, keepout, guard)
- Critical current loops to minimize (buck input loop is #1 EMI source)
- Thermal: copper pour requirements under power parts, via stitching counts
- Fab DRC settings to load (from references/fab-rules.md for chosen fab)

## 8. bringup_checklist.md
Ordered, checkbox format:
1. Visual inspection (solder bridges, orientation of polarized parts, IC pin-1 marks)
2. Pre-power resistance: each rail to GND (record expected range — dead short = stop)
3. First power: current-limited bench supply, limit set (state the mA), expected idle current
4. Rail-by-rail voltage check table: test point, expected V ± tolerance
5. Clock verification (scope on crystal or MCO output)
6. Debug connect: SWD attach, read device ID
7. Peripheral-by-peripheral: minimal firmware test per interface, expected observation
8. Power modes: sleep current measurement vs budget
Each step: what to measure, where, expected value, what a failure implies.

## Presentation
At the end of Phase 4, present all files via the file-presentation tool in one call, netlist or
HDD first, with a 3-4 sentence summary of what was delivered and what remains open. Do not paste
file contents into chat.
