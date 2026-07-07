# Generating KiCad netlists with skidl

skidl is a Python library that describes circuits in code and exports KiCad-compatible netlists.
This is how Claude produces a real, importable schematic deliverable.

## Setup in the container
```bash
pip install skidl --break-system-packages
# KiCad symbol libraries may not be installed; skidl works without them if parts are
# defined manually with explicit pins (preferred here — no library dependency).
export KICAD_SYMBOL_DIR=/usr/share/kicad/symbols  # only if kicad libs exist
```

## Pattern: define parts explicitly (library-independent)
```python
from skidl import *

# Define a part with explicit pins — robust, no library needed
mcu = Part(name='STM32G031K8', tool=SKIDL, dest=TEMPLATE,
           ref_prefix='U', footprint='Package_QFP:LQFP-32_7x7mm_P0.8mm')
mcu += Pin(num='1', name='VDD', func=Pin.types.PWRIN)
mcu += Pin(num='32', name='VSS', func=Pin.types.PWRIN)
mcu += Pin(num='30', name='PA13_SWDIO', func=Pin.types.BIDIR)
# ... every pin used, from the DATASHEET pinout table, double-checked

u1 = mcu()  # instantiate

# Nets
vdd, gnd = Net('3V3'), Net('GND')
vdd.drive = POWER
gnd.drive = POWER

# Connections
u1['VDD'] += vdd
u1['VSS'] += gnd

# Decoupling
c1 = Part(name='C', tool=SKIDL, ref_prefix='C', value='100nF',
          footprint='Capacitor_SMD:C_0402_1005Metric')
c1 += Pin(num='1'), Pin(num='2')
c1[1] += vdd
c1[2] += gnd

generate_netlist(file_='board.net')
```

## Rules
1. Pin numbers come from the fetched datasheet pinout table for the EXACT package variant.
   Pin 1 of LQFP48 ≠ pin 1 of QFN48 for the same die. Cite the datasheet page in a code comment.
2. Every net named meaningfully (3V3, VBAT, UART1_TX, SWDIO); no anonymous nets for anything
   a human will probe.
3. Run the script (`python board.py`) in the container; fix errors and skidl warnings (unconnected
   pins, single-pin nets) until clean. skidl's ERC catches real mistakes — do not suppress
   warnings without justifying each in a comment.
4. Mark intentionally unconnected pins: `u1['PB5'] += NC`.
5. Footprints: use standard KiCad footprint library names (Package_QFP:, Capacitor_SMD:, etc.)
   so the netlist imports into KiCad pcbnew cleanly.
6. Deliver BOTH the .py source and the generated .net file. The .py is the maintainable artifact.
7. Organize the script by functional block (power section, MCU section, comms section) matching
   the architecture diagram, with a header comment block giving the design name, date, and a
   pointer to the HDD.

## What to tell the user
The .net imports into KiCad: open pcbnew → File → Import Netlist, then place and route. Schematic
capture in KiCad's eeschema is not produced by this flow (netlist-driven workflow); if the user
wants a visual schematic, they can also use skidl's `generate_svg()` for a rough visual, or
recreate in eeschema using pin_mapping.md and the HDD as the guide.

## Verification before delivery
- Cross-check every power pin of every IC is connected to a rail.
- Cross-check the pin map file against the skidl code — the two deliverables must agree exactly.
- Count decoupling caps vs power pin count.
