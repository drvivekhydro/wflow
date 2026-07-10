# Automated layout, routing, and Gerber generation

This pipeline produces a routed board and fab-ready Gerbers programmatically. It is legitimate
for simple-to-moderate digital boards; critical nets are hand-scripted first, the autorouter
handles the rest, and DRC must pass before anything is delivered.

## Environment setup (run and verify each step)
```bash
apt-get update -qq && apt-get install -y kicad     # provides kicad-cli + python3 pcbnew module
python3 -c "import pcbnew; print(pcbnew.Version())"
kicad-cli version
java -version                                       # needed for freerouting
# Freerouting jar (autorouter):
wget -q https://github.com/freerouting/freerouting/releases/latest/download/freerouting-executable.jar -O /home/claude/freerouting.jar || \
  echo "FETCH FAILED — check releases page for current asset name and retry"
```
If kicad fails to install (network/apt issues), fall back to netlist-only delivery and say so
plainly; never deliver unverified Gerbers.

## Pipeline overview
```
skidl netlist (.net)
  → pcbnew script: new board, import netlist, set design rules + net classes
  → pcbnew script: place components (placement algorithm below)
  → pcbnew script: PRE-ROUTE critical nets by hand-coded traces
  → export Specctra DSN (pcbnew API)
  → freerouting headless: routes remaining nets respecting net classes
  → import .ses session back into board
  → copper pours (GND zones), via stitching
  → kicad-cli pcb drc → MUST be 0 errors (iterate until clean)
  → kicad-cli pcb export gerbers + drill + pos
```

## Step details

### 1. Board setup and design rules (pcbnew Python)
```python
import pcbnew
board = pcbnew.NewBoard("/home/claude/board/board.kicad_pcb")
ds = board.GetDesignSettings()
ds.m_TrackMinWidth   = pcbnew.FromMM(0.15)   # from fab-rules.md for chosen fab
ds.m_ViasMinSize     = pcbnew.FromMM(0.45)
ds.m_MinClearance    = pcbnew.FromMM(0.15)
```
Net classes: create one per rule group from layout_guidelines.md — e.g. `PWR` (0.5-1.0mm wide by
current: ~1mm per 1A external layer as a first pass, verify with IPC-2152 for >2A), `DIFF_USB`
(90Ω pair, width/gap from the fab's stackup calculator), `RF_50` (50Ω single-ended), `DEFAULT`
(signal). Assign every net to a class programmatically.

### 2. Netlist import
KiCad 7 pcbnew API lacks a clean netlist-import call; two working options:
(a) generate the board file with footprints directly from the skidl data (walk skidl's parts
list, `pcbnew.FootprintLoad(lib_path, fp_name)`, append, set reference + net assignments), or
(b) shell out: create a minimal .kicad_pro/.kicad_sch-less flow using `kicad-cli` is NOT possible
for netlist import, so option (a) is the standard path. Footprint libraries live under
/usr/share/kicad/footprints (verify path exists after install).

### 3. Placement (scripted, deterministic)
Order: board outline first (Edge.Cuts polygon), then:
1. Connectors at fixed user-specified edges
2. Regulator blocks: switcher IC, then its input cap IMMEDIATELY adjacent (this loop is the
   #1 EMI source), inductor, output caps, in the datasheet's suggested arrangement
3. MCU centered on its section; each 100nF decoupling cap within 2mm of its VDD pin
4. Crystal within 5mm of MCU osc pins
5. Analog block spatially separated from switchers (>10mm where board allows)
6. Antenna/RF at board edge with keepout zone (no copper, defined as rule area)
Grid-align everything (0.5mm grid), no overlaps (check courtyards programmatically).

### 4. Pre-route critical nets by script (BEFORE autorouting)
Hand-code `pcbnew.PCB_TRACK` segments for: buck converter hot loop, crystal traces, USB/RF
differential pairs (or at minimum lock their layer + give the autorouter tight rules), and any
high-current path. Then set these locked so freerouting won't rip them up.

### 5. Autoroute with freerouting (headless)
```bash
# Export DSN from python: pcbnew.ExportSpecctraDSN(board, "board.dsn")
java -jar /home/claude/freerouting.jar -de board.dsn -do board.ses -mp 100 -us global
# Import: pcbnew.ImportSpecctraSES(board, "board.ses")
```
freerouting respects the net-class widths/clearances embedded in the DSN. If it fails to
complete (unrouted nets remain), report which nets, increase pass count, or flag them for
manual routing rather than shipping an incomplete board silently.

### 6. Pours and stitching
Add GND zone on bottom layer (2-layer) or dedicated plane (4-layer) via `pcbnew.ZONE`; refill
zones; add via stitching under RF/power sections.

### 7. DRC gate (non-negotiable)
```bash
kicad-cli pcb drc --exit-code-violations board.kicad_pcb --output drc.json
```
Parse drc.json. Zero errors required; warnings each reviewed and justified in the HDD or fixed.
Iterate placement/routing until clean. NEVER export Gerbers from a board with DRC errors.

### 8. Gerber + drill + placement export
```bash
kicad-cli pcb export gerbers --output gerbers/ board.kicad_pcb
kicad-cli pcb export drill  --output gerbers/ board.kicad_pcb
kicad-cli pcb export pos --format csv --units mm --output cpl.csv board.kicad_pcb
```
Zip gerbers/ for fab upload. Reformat cpl.csv and BOM to the fab's column convention
(fab-rules.md). Also export a PDF/SVG render (`kicad-cli pcb export pdf`) so the user can
visually inspect the layout before ordering.

## Honesty requirements for this pipeline
Tell the user, in the delivery summary:
- Which nets were script-pre-routed vs autorouted
- DRC result (errors/warnings counts)
- The standing recommendation: visually review the PDF render and, for any board with switching
  power, RF, or precision analog, have the layout reviewed before ordering; autorouters do not
  understand return current paths
- Boards this pipeline is suited for: 2-4 layer digital/mixed boards of low-moderate density.
  Boards it is NOT suited for: dense BGA fanout, multi-GHz, high-power converters, safety-critical.
