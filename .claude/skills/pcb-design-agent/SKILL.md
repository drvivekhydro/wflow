---
name: pcb-design-agent
description: >
  Agentic end-to-end PCB/embedded hardware design: MCQ requirements intake, component selection
  with live datasheet verification, constraint propagation (rails, currents, temp ratings), and
  the full engineer deliverable set (block diagram, BOM, skidl/KiCad netlist, power budget, pin
  map, design document, bring-up checklist), plus automated placement, rule-driven trace routing,
  DRC, and Gerber/drill/pick-place export for suitable boards. Use WHENEVER the user wants to
  design, route, or lay out a PCB, sensor node, dev board, power supply, or embedded product;
  select an MCU, regulator, or parts; audit a schematic or BOM; build a power tree; or produce
  Gerbers, BOMs, or netlists. Trigger even for early requests like "I want to build a device
  that does X" or "help me pick parts for Y".
---

# PCB Design Agent

An agentic workflow that takes a product idea to a complete set of embedded-hardware deliverables,
pausing at genuine architectural decision points and verifying every component against its real
datasheet.

## Honest capability boundary (state this to the user early)

Claude CAN produce: block diagrams, verified BOMs, KiCad netlists via skidl, schematic source
files, power budgets, pin maps, design documents, layout instructions, DRC pre-checks, and
fab-submission checklists. Where KiCad installs in the container (test first), Claude can ALSO
produce a scripted placement, pre-routed critical nets, an autorouted board (freerouting), a
DRC-clean .kicad_pcb, and fab-ready Gerber/drill/pick-place exports; see
`references/layout-and-gerber.md`.

Scope limits stated to the user: the automated layout path suits 2-4 layer digital/mixed boards
of low-to-moderate density. Dense BGA fanout, multi-GHz, high-power converters, and
safety-critical boards need a human layout engineer; for those, deliver netlist + layout
guidelines and offer review of the human-routed result. Autorouted boards must always ship with
the PDF render and a recommendation for visual review before ordering.

Never pretend otherwise. Never fabricate a component spec from memory.

## The prime directive: datasheets, not memory

Every electrical parameter used in a design decision (VDD range, Iout, quiescent current, temp
rating, package pinout) MUST come from a datasheet fetched during this session (web_fetch on the
manufacturer PDF, or a user-uploaded datasheet), or be explicitly marked
`[UNVERIFIED - from memory, confirm against datasheet]`. Memory-recalled pin voltages brick
boards. If a datasheet cannot be fetched, say so and mark the item as an open risk in
design_state.md.

## State tracking (mandatory)

At the start of any design, create `/home/claude/design_state.md` and update it after EVERY phase
and EVERY decision. Structure:

```markdown
# Design State: <project name>
## Requirements (locked)
## Architecture decisions (with rationale)
## BOM (running)
| Ref | Part | MPN | Key specs | Datasheet URL | Status (verified/unverified) |
## Constraint ledger
| Constraint | Source | Currently satisfied by | Verified? |
## Open items / user decisions pending
## Deliverables produced
```

This file is the single source of truth. Re-read it before every phase. When a component is
swapped, re-run the constraint ledger (see Verification Loop below).

## Phase 0 — Requirements intake (structured MCQ)

Do not start designing from a vague brief. Ask structured multiple-choice questions. If an
interactive option-selection tool is available in the environment, use it (max 3 questions per
call, so batch across 2-3 turns). Otherwise present numbered MCQs in chat.

Required intake (adapt wording, skip what's already answered in the brief):

1. Application domain: IoT sensor / industrial control / consumer / power electronics / RF-comms / mixed-signal instrument / other
2. Power source: Li-ion or LiFePO4 battery (which config?) / USB / mains adapter / solar+battery / PoE / harvesting
3. MCU: specific family preferred / open to suggestion / no MCU (analog or power board)
4. Connectivity: none / UART-RS485 / CAN / USB / Ethernet / LoRa / BLE / WiFi / cellular / multiple
5. Analog needs: none / basic ADC / precision ADC (bits? channels?) / DAC / sensor front-end
6. Environment: indoor commercial (0-70°C) / industrial (-20 to 85°C) / extended (-40 to 85°C) / outdoor sealed (IP rating?)
7. Fab + assembly target: JLCPCB economy / JLCPCB standard / PCBWay / local fab / hand assembly
8. Board constraints: max size, layer budget (2/4/6), unit cost target at what volume
9. Compliance: none / CE / FCC / BIS / medical / automotive
10. Timeline pressure: prototype-fast (prefer stocked basic parts) vs optimized (best part regardless)

Record all answers in design_state.md under "Requirements (locked)". Confirm the summary with the
user before Phase 1.

## Phase 1 — Architecture block diagram

Produce a Mermaid block diagram: power tree on one side, signal chain on the other. Every block
becomes a component slot to fill in Phase 2. Deliver as a file (`architecture.md` with embedded
Mermaid). Get user sign-off on architecture BEFORE selecting parts; an architecture change after
BOM construction wastes all downstream work.

## Phase 2 — Constraint propagation + component selection loop

This is the core agentic loop. For each unfilled slot, in dependency order (MCU and major ICs
first, since they generate the constraints; passives and protection last):

1. Derive the constraint set for the slot from design_state.md (e.g. "buck converter: Vin 10-18V,
   Vout 3.3V, Iout ≥ 600mA, Iq < 50µA if battery, -40°C rated, JLCPCB basic/extended part").
2. Search for candidates (web_search: "synchronous buck converter 18V input 3.3V JLCPCB", supplier
   sites, manufacturer parametric pages).
3. Fetch the datasheet of the leading candidate (web_fetch the PDF). Extract and record the exact
   parameters into the BOM table with the datasheet URL.
4. Check every parameter against the constraint ledger.
5. Decision rule:
   - ONE candidate clearly satisfies all constraints → add to BOM, mark verified, move on.
   - 2-3 candidates with different architectural trade-offs (LDO vs buck; module vs discrete;
     integrated vs external PHY) → STOP and present a trade-off table (efficiency, cost, BOM
     count, complexity, availability), ask the user to choose.
   - Constraint conflict (nothing satisfies) → STOP, explain the conflict plainly, propose which
     constraint to relax, ask the user.
   - Stackup conflict: if any propagated constraint (controlled impedance for RF/USB/Ethernet,
     ground-plane needs from switcher + precision analog coexistence, routing density) contradicts
     the user's stated layer budget → STOP. Present the trade-off with the cost delta at the
     user's fab and volume (e.g. 2-layer accepted with named risks vs 4-layer at +$X), and record
     the chosen stackup as a locked architecture decision before any layout work.
   - Datasheet unfetchable → mark UNVERIFIED, log as open risk, continue but flag loudly.
6. Propagate: adding a part may create new constraints (a buck needs an inductor with specific
   saturation current; an MCU needs a crystal with specific load capacitance; a LoRa module needs
   a 50Ω matched trace and antenna keepout). Add these to the constraint ledger and as new slots.

Read `references/constraint-chains.md` for the standard propagation chains (power, MCU, wireless,
analog, protection) before starting this phase.
Read `references/component-selection.md` for per-category selection criteria and common traps.

## Phase 3 — Verification loop (run after Phase 2, after ANY part swap, AND after any later
## follow-up addition to an already-delivered design — see the note at the end of this phase)

Walk the entire constraint ledger top to bottom. For each constraint, confirm the currently
selected part still satisfies it, citing the datasheet value. Specifically re-check:
- Power budget: sum worst-case currents per rail; each regulator's Iout and thermal headroom
  (P_diss = (Vin-Vout)×I for LDOs; check θJA against ambient max).
- Voltage domain consistency: every IC's IO voltage vs what's connected to it; flag level shifts.
- Temperature: every part's rated range vs environment requirement.
- Fab compatibility: every package vs assembly capability (no BGA on hand-assembly, etc.).
- **Every IC has decoupling** — walk the full current part list by name, not by impression (see
  constraint-chains.md's Bus and decoupling chain).
- **Every shared bus (I2C above all) has correctly-sized pull-ups**, and every open-drain
  status/interrupt pin from a module has a pull (constraint-chains.md's Bus chain,
  protection-topologies.md's Shared buses section).
- **Every field-removable/user-accessible connector has ESD protection AND its own power pin
  decoupled** — enumerate every such connector by name, don't infer coverage from having done one
  of them (protection-topologies.md).
- **Every protection topology in protection-topologies.md that applies to this design is actually
  present in the netlist**, not just documented as a pattern to follow — cross-check circuit by
  circuit (e.g. a reverse-polarity FET's gate needs BOTH a bias resistor AND a Vgs clamp when the
  source range is wide; confirm the actual netlist has both, don't assume documenting the pattern
  once means it was applied every time it's relevant).
- **Reliability and firmware-loading chains** (constraint-chains.md) if the design is always-on,
  field-deployed, or includes an MCU + any module with its own firmware.
- **Inter-chip connection correctness** (constraint-chains.md's Inter-chip connection/crossing
  chain) — once every part's OWN pin table is individually verified against its real datasheet,
  separately audit every cross-chip link (UART, SPI, I2C, control/handshake lines) for correct
  electrical crossing (TX→RX not TX→TX, clock→clock not clock→data), tracing actual netlist
  connections rather than trusting net names, which can be misleading in either direction even
  when the underlying wiring is correct.

Log the result as a pass/fail table in design_state.md.

**Re-run this full checklist after every later addition, not just at the initial Phase 3.** New
components added in a follow-up pass (e.g. answering "what else are we missing") are exactly the
ones most likely to skip decoupling/bus/protection checks, because the instinct is to verify only
the thing just added rather than re-walking the whole checklist. When a user explicitly asks for a
fresh full-circuit verification ("check the whole thing again," "any errors or vulnerabilities"),
treat it as this entire Phase 3 checklist re-run against every part in the current netlist, not a
review of only the most recent changes.

## Phase 4 — Deliverables generation

Produce actual files in /mnt/user-data/outputs, not chat text. Read
`references/deliverables.md` for templates, exact formats, and the markdown-to-PDF conversion
pipeline. The standard set (prose documents are authored as .md, then delivered as .pdf — see
"Delivery format" in references/deliverables.md):

1. `architecture.md` → **architecture.pdf** — block diagram + design rationale (from Phase 1, finalized)
2. `BOM.xlsx` — Ref des, MPN, description, qty, package, key specs, supplier, unit cost,
   stock status, datasheet URL, verified flag. (Read the xlsx skill first if available.) **Fill
   unit cost and ext cost with rough market-rate estimates** (flagged clearly as estimates, not a
   live quote) rather than leaving them blank — a BOM with every cost column empty doesn't answer
   the question a user asking about cost actually has. Add a "Cost Summary" sheet: total component
   cost/unit, plus a rough PCB fab + SMT assembly estimate at a couple of quantity tiers (the
   chosen fab's pricing class from Phase 0), with an explicit caveat for any part unlikely to be
   in that fab's standard parts library (modules, less-common ICs) needing consignment or
   hand-soldering — this is easy to miss in a rough assembly estimate.
3. `power_budget.xlsx` — per-rail current summation, worst case and typical, regulator margins,
   battery-life estimate if applicable. Include an explicit **always-on quiescent floor** line
   (MCU deepest sleep + every always-powered IC's own quiescent draw, before any active/duty-cycled
   load) — for a design duty-cycled to mostly-sleep, this floor is often the real long-runtime
   driver and is easy to leave implicit inside a single "average current" estimate instead of
   calling it out on its own line.
4. `netlist/` — skidl Python script that generates the KiCad netlist, plus the generated .net
   file, plus a README → **README.pdf**. Read `references/skidl-guide.md` before writing skidl
   code; run the script in the container and fix errors until it executes cleanly. If a visual
   schematic is wanted and skidl's own `.kicad_sch` output can't be opened by the container's
   KiCad (common — see skidl-guide.md), read `references/schematic-rendering.md` and produce a
   from-scratch rendered PDF instead; deliver it as a multi-page PDF (routed sheet + trace-free
   pin-reference sheet + paginated pin connection table) per that file's standard pattern.
5. `pin_mapping.md` → **pin_mapping.pdf** — MCU pin → peripheral function → net name → connected
   device, with alternate function numbers, so firmware work can start immediately.
6. `hardware_design_document.md` → **hardware_design_document.pdf** — power tree description,
   per-block design decisions with rationale, protection strategy, known risks and open items.
   For any always-on/field-deployed design or one with an MCU + a module running its own firmware,
   include dedicated **Reliability strategy** and **Firmware-loading** subsections (see
   constraint-chains.md's Reliability chain and Firmware-loading chain) — not folded into general
   prose, since these need their own sourced rationale (watchdog window choice, which pins carry
   which recovery function) that a reader will want to find without re-deriving it.
7. `layout_guidelines.md` → **layout_guidelines.pdf** — stackup recommendation, placement order,
   routing rules specific to THIS design (which pairs are differential, which nets are noisy,
   keepouts, thermal), DRC settings for the chosen fab.
8. `bringup_checklist.md` → **bringup_checklist.pdf** — ordered power-on procedure: visual
   inspection, resistance checks before power, rail-by-rail verification with expected voltages,
   smoke-test current limits, then peripheral-by-peripheral tests.

Not every project needs all eight; confirm the wanted set with the user at the start of Phase 4.
Deliver the rendered .pdf (keep the .md alongside as the editable source) — users shouldn't have
to open a markdown viewer to read a design document. If PDF rendering is unavailable in a given
container (e.g. `pip install markdown weasyprint` fails with no network), fall back to the raw
.md and say so plainly.

## Phase 4b — Automated layout and Gerbers (optional, when requested and feasible)

If the user wants a routed board and Gerbers directly, and the board fits the suitability limits
(2-4 layer, low-moderate density, no dense BGA / multi-GHz / high-power), run the pipeline in
`references/layout-and-gerber.md`: install and verify KiCad tooling, generate the board from the
skidl data, apply net classes encoding every trace rule (width by current, clearance by voltage,
differential/RF impedance from the fab stackup), script the placement, PRE-ROUTE critical nets
(switcher hot loops, crystal, diff pairs) before autorouting the rest with freerouting, then gate
on `kicad-cli pcb drc` with zero errors before exporting Gerbers, drill, and pick-place files.
Deliverables added: `board.kicad_pcb`, `gerbers.zip`, `cpl.csv`, PDF render, DRC report. The
delivery summary must state which nets were pre-routed vs autorouted and recommend visual review
of the render before ordering.

## Phase 5 — Post-layout support (when the user returns with files)

When the user uploads their routed KiCad project or Gerbers:
- If kicad-cli is installable in the container (`pip`/`apt`), run ERC/DRC and Gerber export
  programmatically. Try; if the environment doesn't allow it, fall back to manual review.
- Review the layout against layout_guidelines.md, the fab's rules
  (`references/fab-rules.md`), and the bring-up risks.
- Generate the fab submission checklist: Gerber layer set, drill files, pick-and-place CSV format
  for the chosen assembler, BOM format the assembler requires.

## Interaction discipline

- One decision at a time at STOP points; never dump five open questions at once.
- Every user answer gets recorded in design_state.md before proceeding.
- At the end of every session turn that changed the design, state in one line what changed and
  what phase is next.
- If the user says "just pick for me", pick, but record the rationale and mark it as
  Claude-decided in the decisions log so it can be revisited.

## Reference files

- `references/constraint-chains.md` — standard constraint propagation chains; READ before Phase 2
- `references/component-selection.md` — per-category selection criteria and traps; READ before Phase 2
- `references/skidl-guide.md` — netlist generation with skidl; READ before writing any skidl
- `references/schematic-rendering.md` — from-scratch routed-schematic PDF renderer for when
  skidl's own `.kicad_sch` can't be opened locally; READ when a visual schematic is wanted and
  that mismatch occurs
- `references/deliverables.md` — templates for each deliverable; READ before Phase 4
- `references/fab-rules.md` — JLCPCB/PCBWay/OSHPark design rules and part-library notes
- `references/protection-topologies.md` — ESD/TVS/reverse-polarity/EMI standard circuits, plus
  shared-bus pull-up and field-exposed-connector rules
- `references/layout-and-gerber.md` — automated placement, routing, DRC, and Gerber export pipeline; READ before Phase 4b
