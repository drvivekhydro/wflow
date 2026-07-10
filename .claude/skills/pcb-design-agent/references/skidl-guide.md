# Generating KiCad netlists with skidl

skidl is a Python library that describes circuits in code and exports KiCad-compatible netlists.
This is how Claude produces a real, importable schematic deliverable.

## Setup in the container
```bash
pip install skidl --break-system-packages
```
Check whether real KiCad symbol libraries are installed (`/usr/share/kicad/symbols` or similar) —
if they are, **prefer real library parts over manually-defined ones** (see next section for why).
```python
lib_search_paths[KICAD7].append('/usr/share/kicad/symbols')
```

## Prefer real KiCad library parts over manually-defined ones

A prior version of this guide recommended manually-defined parts (`Part(... , dest=TEMPLATE)` +
hand-added `Pin()` objects) as "library-independent." **Don't do this if real KiCad symbol
libraries are available in the container.** Two concrete failures this produces:

1. `generate_schematic()` throws `AttributeError` on manually-defined parts — they lack the
   `pin.orientation`/`pin.x`/`pin.y` geometry the schematic generator needs. Only a parsed
   `.kicad_sym` symbol (real library or custom-authored, see below) has this.
2. Manually-typed pin numbers from memory are wrong more often than not. In one build, nearly
   every pin number for a common MCU was wrong when checked against the real library symbol
   (sourced from the vendor datasheet) — e.g. a USART TX pin typed as 17 was really 16. **Always
   instantiate the real library part and read its pins back** rather than typing pin numbers by
   hand, even when you also have the datasheet open:
   ```python
   u1 = Part('MCU_ST_STM32L4', 'STM32L412RBTx', tool=KICAD7, footprint='Package_QFP:LQFP-64_10x10mm_P0.5mm')
   for pin in u1.pins: print(pin.num, pin.name)   # verify against the datasheet, don't retype
   u1['PA2'] += some_net   # address by NAME, not number — skidl resolves it correctly either way
   ```

## When no real library symbol exists (modules, less-common ICs)

Modules (cellular, GNSS) and many analog/power ICs have no KiCad library symbol. Two options:

- **Best-effort placeholder**: a manually-defined `Part()` with only the pins actually used. Fast,
  but breaks `generate_schematic()` (see above) and every pin number is unverified-by-construction.
  Mark it loudly: `# UNVERIFIED pins - no datasheet fetched yet` and flag in design_state.md.
- **Custom `.kicad_sym` symbol** (preferred once you have real pin data, e.g. from a fetched
  datasheet or a user-provided pinout photo): hand-author a minimal symbol with real pin
  `x`/`y`/`orientation` geometry so it behaves exactly like a library part — `generate_schematic()`
  works on it, and it can be swapped for the true manufacturer symbol later with no netlist
  changes (same part name, same pin names). A ~90-line generator function covers this:
  ```python
  GRID = 2.54
  def make_symbol(name, left, right, top=None, bottom=None, ref_prefix="U"):
      """left/right/top/bottom: list of (pin_num, pin_name) tuples, one edge each.
      Pin placement matches real KiCad symbols: left-edge pins point right (angle 0) into the
      body from x=-half_w; right-edge point left (180) from x=+half_w; top-edge point down (270)
      from y=+half_h; bottom-edge point up (90) from y=-half_h. Emit an s-expression block per
      pin plus a body rectangle, write all symbols into one `(kicad_symbol_lib (version ...) ...)`
      file, and add that file's directory to lib_search_paths[KICAD7] before instantiating.
      """
  ```
  This is what makes an unverified module (e.g. a cellular modem before its datasheet is in hand)
  upgradeable in place: fix the pin list in one function, regenerate, done — no changes anywhere
  else in board.py.
  **Every pin added this way is unverified until checked against a real datasheet or pinout
  diagram.** When the user later provides one (a fetched PDF, or a photo of a printed page),
  cross-check EVERY pin already in use, not just the new one being added — the same photo/PDF
  usually reveals more than one wrong guess at once (this has repeatedly caught real bugs:
  a required power-on pin missing entirely, UART pins swapped, VBAT modeled as the wrong pin
  count). Never assign a pin number to a net from memory alone when a real pinout source exists
  or could plausibly be requested from the user — ask for the datasheet/photo instead of guessing.

## If direct datasheet fetch is blocked, try search separately before giving up
Some containers allow a hosted web-search tool (returns summarized/quoted results) while blocking
raw `web_fetch`/`curl` to arbitrary manufacturer domains via an outbound proxy allowlist — these
are genuinely different mechanisms with different network paths, so a failed fetch does NOT mean
search will also fail. Test both explicitly before telling the user "no internet access is
available" — a search-only path is usually enough to confirm real MPNs, pin tables, and electrical
specs (manufacturer part numbers, package types, VGS/VDS ratings, I2C addresses), even when the
PDF itself can't be pulled directly. This has repeatedly turned "I'm guessing from memory" into a
genuinely sourced, verified answer within the same session. Still mark anything search can't
confirm as `[UNVERIFIED - from memory, confirm against datasheet]` rather than treating a search
summary as equivalent to reading the primary source when precision matters (e.g. exact pin numbers
for a custom symbol) — prefer a user-uploaded datasheet PDF or photo over a search summary whenever
one is available, and read ALL of it (including later sections like ordering/options tables) before
concluding a spec is ambiguous or unresolved.

## Basic pattern
```python
from skidl import *
lib_search_paths[KICAD7].append('/usr/share/kicad/symbols')

vdd, gnd = Net('3V3'), Net('GND')
vdd.drive = POWER
gnd.drive = POWER

u1 = Part('MCU_ST_STM32L4', 'STM32L412RBTx', tool=KICAD7, footprint='Package_QFP:LQFP-64_10x10mm_P0.5mm')
u1['VDD'] += vdd     # library part with multiple same-named pins: += grabs ALL of them
u1['VSS'] += gnd

c1 = Part('Device', 'C', tool=KICAD7, value='100nF', footprint='Capacitor_SMD:C_0402_1005Metric')
c1[1] += vdd
c1[2] += gnd

generate_netlist(file_='board.net')
```

## Rules
1. Pin numbers/names come from a real library symbol (read them back, don't retype) or a
   fetched/user-provided datasheet for custom symbols — never from memory alone.
2. Every net named meaningfully (3V3, VBAT, UART1_TX, SWDIO); no anonymous nets for anything a
   human will probe. skidl auto-names a net `N$n` when you connect two pins without ever calling
   `Net('X')` first (e.g. `partA[1] += partB[2]`) — harmless electrically, but it makes the pin
   connection table useless for that node. Give it a name if a human (or firmware) will ever refer
   to it by name.
3. Run the script in the container; fix errors and skidl warnings (unconnected pins, single-pin
   nets) until `0 errors found`. skidl's ERC catches real mistakes — do not suppress warnings
   without justifying each in a comment.
4. Mark intentionally unconnected pins: `u1['PB5'] += NC`.
5. Footprints: use standard KiCad footprint library names. If no real footprint exists for a part
   (e.g. a cellular module), use an explicit non-resolving placeholder string
   (`'PLACEHOLDER_NOT_IN_LIBRARY:...'`) rather than a plausible-looking wrong one — a wrong
   footprint that "looks right" is worse than one that obviously needs replacing.
6. Deliver BOTH the .py source and the generated .net file. The .py is the maintainable artifact.
7. Organize the script by functional block (power section, MCU section, comms section) matching
   the architecture diagram, with a header comment block giving the design name, date, and a
   pointer to the HDD. Comment every non-obvious wiring choice (e.g. why a gate goes through a
   resistor, why a return path routes through a sense resistor) — these comments are what let a
   verification pass later confirm intent instead of re-deriving it from scratch.

## generate_schematic() — real routing, not just a netlist

With every part backed by real pin geometry (library or custom symbol), skidl can generate an
actual `.kicad_sch` schematic, not just a netlist:
```python
generate_schematic(filepath='outputs/netlist', top_name='board', auto_stub=True)
```
- **Always pass `auto_stub=True`** once the design has more than a handful of parts. Without it,
  skidl attempts full point-to-point routing and can hang 5+ minutes at 100% CPU on a ~25-part
  design. `auto_stub=True` converts hard-to-route/high-fanout nets to global labels instead —
  standard practice for larger schematics, and it finishes in under 2 minutes even at 60+ parts.
- **At higher part counts (observed starting ~55-65 parts in one design), skidl's own internal
  auto-router can hit a library bug** (`KeyError: 'pop from an empty set'` in
  `skidl/schematics/route.py`'s switchbox coalescing) and crash. This is a skidl bug, not
  something fixable from board.py. **Wrap the call in try/except** so it doesn't take the whole
  script down — `generate_netlist()` (called first) already wrote the real deliverable
  (`board.net`), and `.kicad_sch` was frequently not even the thing being delivered to the user
  anyway (see next section):
  ```python
  try:
      generate_schematic(filepath='outputs/netlist', top_name='board', auto_stub=True)
  except Exception as e:
      print(f"generate_schematic() failed (skidl internal bug, not fatal - board.net "
            f"is what matters downstream): {e}")
  ```
- **Version mismatch risk**: skidl (as of 2.2.3) hardcodes a KiCad-9-era `.kicad_sch` file schema
  regardless of the `tool=` parameter passed to `Part()`. If the container's own `kicad-cli` is an
  older major version (e.g. 7.x), it cannot open or export the file skidl just wrote — confirmed
  via a minimal single-part reproduction failing to load. Check this early (try opening/exporting
  a trivial generated `.kicad_sch` with the installed `kicad-cli`) rather than assuming it will
  work. If it doesn't, see `references/schematic-rendering.md` for the from-scratch renderer that
  produces a real routed-wire schematic PDF directly from the netlist data, bypassing KiCad
  entirely — this has repeatedly been the actual delivered "schematic" in practice.

## Verification before delivery
- Cross-check every power pin of every IC is connected to a rail, AND that every IC has local
  decoupling (see the systematic per-IC audit in constraint-chains.md's Bus/decoupling chain —
  it's easy to add a new IC's core connections and forget its decoupling cap, and this has
  happened repeatedly even after being caught once for other parts in the same design).
- Cross-check every open-drain/shared bus (I2C above all) has pull-ups sized for the bus voltage —
  an I2C bus with zero pull-ups doesn't degrade, it simply does not work at all, silently, with no
  ERC warning (skidl's ERC does not know I2C semantics).
- Cross-check the pin map file against the skidl code — the two deliverables must agree exactly.
- Count decoupling caps vs power pin count.
- Run the full protection/bus/reliability checklist in constraint-chains.md before calling the
  netlist final, not just once at the end of Phase 2 — re-run it after every part added later
  (fuel gauges, EEPROMs, and other "nice to have" additions are exactly the parts most likely to
  get wired for signal/power but skipped for decoupling, since they're added in a follow-up pass
  after the main capacitor audit already happened).
