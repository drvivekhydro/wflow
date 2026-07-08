# Deliverable templates and formats

All files go to /mnt/user-data/outputs. Use the xlsx skill (if present) before creating any
spreadsheet.

## Delivery format: PDF for every prose document
Every markdown-authored deliverable (architecture, HDD, pin mapping, layout guidelines, bring-up
checklist, netlist README) is written as .md first, then **rendered to PDF and delivered as the
.pdf** — markdown is the authoring format, not the delivery format. Users open these in whatever
they have, not necessarily a markdown viewer; PDF also fixes pagination, headings, and table
layout for print/review.

Conversion pipeline (verified working, no KiCad/network dependency):
```bash
pip install markdown weasyprint --quiet
```
```python
import markdown
from weasyprint import HTML, CSS

CSS_STYLE = """
@page { size: A4; margin: 18mm 16mm; @bottom-right { content: counter(page) " / " counter(pages); font-size: 8pt; color: #666; } }
body { font-family: 'DejaVu Sans', Arial, sans-serif; font-size: 10.5pt; line-height: 1.45; }
h1 { font-size: 19pt; border-bottom: 2px solid #2b3a55; padding-bottom: 6px; }
h2 { font-size: 14pt; margin-top: 22px; border-bottom: 1px solid #ccc; padding-bottom: 3px; }
table { border-collapse: collapse; width: 100%; margin: 10px 0 16px 0; font-size: 9pt; }
th, td { border: 1px solid #999; padding: 4px 6px; vertical-align: top; }
th { background: #e8ecf3; }
code { background: #f0f0f0; padding: 1px 4px; border-radius: 3px; }
pre { background: #f5f5f5; border: 1px solid #ddd; border-radius: 4px; padding: 8px; font-size: 8.5pt; }
"""

def md_to_pdf(md_path, pdf_path, title):
    with open(md_path, encoding="utf-8") as f:
        html_body = markdown.markdown(f.read(), extensions=["tables", "fenced_code", "sane_lists"])
    html = f"<html><head><meta charset='utf-8'><title>{title}</title></head><body>{html_body}</body></html>"
    HTML(string=html, base_url=".").write_pdf(pdf_path, stylesheets=[CSS(string=CSS_STYLE)])
```
Run this over each .md deliverable after writing it, and deliver the **.pdf** to the user via the
file-presentation tool (keep the .md alongside it in /mnt/user-data/outputs too — it's the
maintainable source if the user wants to edit and re-render). BOM and power_budget stay .xlsx
(they're spreadsheets, not prose). The netlist stays .py + .net (code/data, not prose) but its
README.md gets the same PDF treatment as everything else in this section.

If `pip install markdown weasyprint` fails in a given container (no network, sandboxed), fall back
to delivering the raw .md and say so plainly — do not silently skip the PDF step without telling
the user why.

## 1. architecture.md → architecture.pdf
Sections: Purpose (2-3 sentences), System block diagram (Mermaid, power tree left, signal chain
right), Rail summary table (rail, voltage, source, loads, worst-case current), Key architectural
decisions (each: decision, alternatives considered, why).

## 2. BOM.xlsx
Columns: Item#, RefDes, Qty, MPN, Manufacturer, Description, Value, Package/Footprint,
Key specs (the constraint-relevant ones), Supplier, Supplier PN, Stock qty (date checked),
Unit cost @ qty, Ext cost, Datasheet URL, Verified (Y/N/memory), Notes.
**Fill Unit cost and Ext cost with rough market-rate estimates** (~100pc distributor-class
pricing is a reasonable default tier absent a stated volume) rather than leaving them blank —
mark every estimate as such (it is not a live quote) but don't skip the column just because an
exact number isn't available; a BOM that never answers "roughly what does this cost" is
incomplete for most users asking for one. Sum to a per-unit total.
Second sheet: cost rollup by block + total, and supply-risk flags.
Third sheet ("Cost Summary"): total component cost/unit, plus a rough PCB fab + SMT assembly
estimate at 2-3 quantity tiers (matched to the fab/assembly choice from Phase 0) — bare PCB cost,
assembly setup/stencil fee (one-time, amortized), per-board placement cost. Explicitly flag any
BOM line unlikely to be in that fab's own basic/extended parts library (modules, less-common
analog/power ICs) as needing consignment or hand-soldering — this changes both cost and lead time
and is easy to omit from a rough per-board assembly number that assumes full turnkey.
Every "Verified=N" row must appear in the HDD open-items list.

**Refdes drift across incremental edits — rebuild, don't spot-fix.** A BOM edited incrementally
across many separate follow-up passes (each adding/removing a few parts) accumulates stale refdes
labels and duplicates, because skidl reassigns refdes in file-declaration order and inserting a
part mid-file shifts everything after it (see schematic-rendering.md's re-sync section). The
symptom is a whack-a-mole pattern: fixing one spotted mismatch (e.g. a row still labeled "C39" for
what the netlist now calls "C40") reveals more elsewhere, because the same drift affected every row
after the earliest insertion point. Once this pattern appears, stop spot-fixing and rebuild the
whole BOM sheet from the current netlist ground truth using the same net-signature matching
technique as the schematic renderer (match by value + connected-net-name signature, not by
carrying forward old refdes strings), then verify programmatically — 0 duplicate refdes, 0 parts
in the netlist missing from the BOM, 0 BOM rows referencing a refdes no longer in the netlist
(besides genuinely BOM-only lines like a mounting hardware line item) — before delivering.

## 3. power_budget.xlsx
One sheet per rail: each load, typical mA, worst-case mA, duty cycle, source datasheet ref.
Summary sheet: rail totals, regulator rating, margin %, regulator dissipation and junction temp
estimate (P × θJA + Tamb_max), pass/fail vs 125°C (or part limit). Include an explicit
**always-on quiescent floor** line (deepest MCU sleep current + every always-powered IC's own
quiescent draw, summed, before any duty-cycled active load) — for a design that's mostly asleep,
this floor is frequently the actual long-runtime driver and deserves its own line rather than
being folded invisibly into a single blended "average current" figure.
Battery designs: sleep/active current profile, duty assumptions, battery capacity derated for
temperature and aging (use 70-80% of nameplate), computed runtime.

## 4. netlist deliverable
Directory with: board.py (skidl source, block-organized, datasheet-cited pin comments),
board.net (generated, ERC-clean), README.md → README.pdf (how to import into KiCad, KiCad
version notes).

## 5. pin_mapping.md → pin_mapping.pdf
Table: MCU Pin # | Pin name | Alternate function used (AFx) | Net name | Connects to | Direction |
Notes (pull-up value, level, 5V-tolerant?). Plus: boot pin strapping table, debug connector
pinout, and a "reserved for future" list of free pins.

## 6. hardware_design_document.md → hardware_design_document.pdf
Sections: Overview and requirements (from design_state.md, locked version); Power architecture
(per rail: topology choice rationale, part, margins); Per-block design description (what, why
this part, key datasheet constraints honored); Protection strategy; **Reliability strategy**
(watchdog window and kick condition, brown-out threshold, persistent-timestamp/gap-detection
mechanism if backup power exists, per-peripheral recovery paths — required for any always-on or
field-deployed design, see constraint-chains.md's Reliability chain); **Firmware-loading
procedures** (MCU: primary + secondary path; any module with its own firmware: its official
flashing path plus any field/OTA update path — required whenever the design has an MCU alongside
a module that runs separate firmware, see constraint-chains.md's Firmware-loading chain);
Compliance considerations; Known risks and open items (every UNVERIFIED spec, every supply risk,
every deferred decision); Revision log.

## 7. layout_guidelines.md → layout_guidelines.pdf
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

## 8. bringup_checklist.md → bringup_checklist.pdf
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
At the end of Phase 4, render every prose .md to .pdf (see "Delivery format" above), then present
all files via the file-presentation tool in one call — deliver the .pdf for prose documents (not
the raw .md), BOM.xlsx/power_budget.xlsx as-is, and the netlist directory (board.py + board.net +
README.pdf) — netlist or HDD first, with a 3-4 sentence summary of what was delivered and what
remains open. Do not paste file contents into chat.
