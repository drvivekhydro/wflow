# Rendering a real routed schematic when KiCad can't open skidl's output

skidl can generate a `.kicad_sch` (see skidl-guide.md), but the container's installed KiCad is
frequently a version mismatch that can't open/export it. When that happens, don't fall back to a
graphviz-style "net labels only" diagram or a plain text pin list — a real professional schematic
(actual routed wires between actual pins, ground symbols, a bordered title-blocked sheet) is
achievable directly from the netlist data with a from-scratch matplotlib renderer. This has been
the actual delivered "schematic PDF" in practice more often than skidl's own output.

## Why not graphviz / a generic auto-layout tool
Graphviz-rendered schematics with ~20+ parts and 60+ pins are illegible — overlapping labels,
no sense of "board layout," nothing like what an engineer expects a schematic to look like. Hand
placement (see below) at a size proportional to the design (a few dozen parts) is tractable in one
sitting and produces a genuinely readable result; it does not scale indefinitely, but it scales
fine to the size of design this skill typically produces.

## Data source
Extract `{parts: {ref: {value}}, nets: {netname: [[ref, pin], ...]}}` from the generated
`board.net` (KiCad s-expression netlist) via `sexpdata` — do not hand-maintain this data
separately from the netlist, or the schematic will silently drift from the real connectivity:
```python
import sexpdata
def find_all(node, tag):
    for child in node:
        if isinstance(child, list) and child and child[0] == sexpdata.Symbol(tag):
            yield child
def get_str(node, tag):
    for child in node:
        if isinstance(child, list) and child and child[0] == sexpdata.Symbol(tag):
            v = child[1]
            return v.value() if isinstance(v, sexpdata.Symbol) else str(v)
data = sexpdata.load(open('board.net'))
parts = {get_str(c, 'ref'): {'value': get_str(c, 'value')}
         for root in find_all(data, 'components') for c in find_all(root, 'comp')}
nets = {}
for root in find_all(data, 'nets'):
    for net in find_all(root, 'net'):
        conns = [[get_str(n, 'ref'), get_str(n, 'pin')] for n in find_all(net, 'node')]
        if conns:
            nets[get_str(net, 'name')] = conns
```
Re-run this extraction (and the whole render) every time board.py changes — never hand-edit the
rendered schematic's connectivity.

## Part model and hand placement
A `Part` class holds a reference designator, value, position, and per-side pin lists
(`pins_L`/`pins_R`/`pins_T`/`pins_B`, each `(pin_number, pin_name)` tuples), and computes each
pin's outer (wire) endpoint and body-edge endpoint from a fixed grid pitch. Placement (x/y per
part, and which side each pin goes on) is **hand-designed per design**, organized to mirror the
architecture diagram (power section left, MCU center, comms/peripherals right) — this is the part
that doesn't automate well and is worth the manual effort for legibility.

**Critical: pin lookup keys must be the netlist's pin NUMBER, not a human-readable name**, even
when the code that wired it in board.py used name-based access. skidl resolves
`some_part['IO1'] += net` by name internally, but the netlist FILE (and therefore the extracted
`nets` dict) records the connection by NUMBER. For real library parts (an ESD-array IC, a
connector) the number/name mapping is often non-obvious (e.g. an ESD array's "IO1" may be pin '1',
but "IO4" may be pin '5' with pin '2' being GND) — get it from an actual pin dump
(`for p in part.pins: print(p.num, p.name)`), never guess the mapping. For custom `.kicad_sym`
symbols you authored yourself, the number you chose in the generator IS the number to use, so this
class of mismatch can't occur there — it's specifically a real-library-part trap.

**Common layout bug to avoid**: if the `Part` class has any "minimum width" floor logic for
readability (e.g. `self.w = max(self.w, 14)` for parts with few pins), make sure that floor is
only applied when no explicit width was requested — not unconditionally. Applying it
unconditionally silently overrides an explicit `w=2.2` (used for slim parts like resistors/caps
placed close together) back up to the floor value, which doesn't crash anything but does cause
those parts' boxes to actually overlap their neighbors' at render time — often not visible until a
zoomed crop of that exact region is inspected. This exact bug slipped through unnoticed across
several rounds of screenshot review in one build (things looked "cluttered" but the actual
box-on-box overlap wasn't obvious until a targeted high-DPI crop was taken) — it silently ruined
spacing for every explicitly-narrow part on the sheet. If parts that were given an explicit narrow
width still look wide in a render, check this first.

## Standard schematic-drafting conventions to implement
- **Deferred wire drawing**: record every wire as `(net, x1, y1, x2, y2)` segments instead of
  drawing immediately, so a full sheet-wide crossing pass can run afterward.
- **Junction dots**: a filled circle marks a REAL electrical connection — same-net wires meeting
  or branching.
- **Hop/bridge arcs**: where two DIFFERENT nets' wires cross without connecting, the "under" wire
  gets a small semicircular bump so it reads unambiguously as "passes over, does not connect"
  instead of looking like a joint. This is the single most important convention for a multi-signal
  sheet — without it, any two wires crossing at right angles looks identical to a T-junction, and
  a design reviewer cannot tell a real connection from a coincidental crossing. Detect crossings
  by comparing every vertical segment against every horizontal segment from a DIFFERENT net:
  check both that the vertical segment's x falls within the horizontal segment's x-range
  (**inclusive** — a horizontal wire's own endpoint landing exactly on another net's vertical line
  is just as ambiguous as a clean interior crossing, and using a strict `<` here is a real bug
  that misses hops at trunk-drop columns) and that the horizontal segment's y falls strictly
  inside the vertical segment's y-range (**strict** — so the vertical segment's own two real
  endpoints are never mistaken for a crossing against themselves).
- **Staggered bend points**: when multiple 2-pin nets connect the same pair of parts, do not let
  every wire bend at the same x-coordinate — they will visually merge into what looks like a
  single fat wire or a short. Group nets by the unordered `(part_a, part_b)` pair and interpolate
  each wire's bend-x across the gap between the parts.
- **Bus pin ordering**: when routing a multi-wire "ribbon" between two parts (e.g. an MCU's SPI
  pins to a connector's matching pins), sort the pin order on BOTH sides to match each other's
  actual physical sequence (computed from the real netlist, not guessed) — mismatched order
  produces a bus that visually crosses itself even though every individual connection is correct,
  which reads as a wiring error even when it isn't.
- **Individual ground symbols** (3-bar), one per GND pin, not a single shared bus bar — matches
  what engineers expect from a professional sheet.
- **Pin destination labels** (when the user wants to see, at a glance, where each pin actually
  goes without cross-referencing the connection table): draw each pin's own function name as
  usual, plus a second small label (different color/style, e.g. blue italic "→ NETNAME") showing
  the net it connects to, skipped when the two would be identical or the pin has no net. Build
  this from a reverse lookup dict (`(ref, pin) -> netname`) constructed from the same `nets` dict
  used everywhere else — never a second hand-maintained mapping. Two-line pin labels need
  measurably more vertical room per pin than single-line ones: widen the pin pitch constant
  (roughly 1.5-1.8×) before adding this feature, or busy parts (a 40+ pin MCU) will render with
  overlapping label text that's easy to miss in a full-sheet screenshot and only obvious in a
  zoomed crop of the busiest part.
- **Bordered sheet with a title block**: grid reference zones (numbered columns, lettered rows)
  along the border, and a title block (title, sheet size, drawing number, revision, date, sheet
  N of M, source file) in the bottom-right corner — standard drafting practice, and the "sheet N
  of M" + revision fields are what make a multi-page delivery (see below) look intentional rather
  than accidental.

## Multi-page delivery pattern
A single routed sheet answers "how does everything connect" but is hard to use for two other real
tasks: checking one specific pin in isolation, and looking up everything on one net. Deliver the
schematic as a multi-page PDF (`matplotlib.backends.backend_pdf.PdfPages`) with:
1. **The fully routed sheet** — wires, junction dots, hop bridges, as above.
2. **A trace-free "pin reference" sheet** — the identical part placement, but skip the
   wire-drawing pass entirely (draw parts only). Each part's own pin-number and net-name labels
   are drawn as part of the part itself regardless of whether long-distance wires are drawn, so
   this sheet answers "what net is this pin on" for one part at a time without visual interference
   from routing anywhere else on the sheet.
3. **A paginated pin connection table** — one row per net (sorted alphabetically), listing every
   `Ref.Pin` on that net, word-wrapped and paginated by accumulated row height (a few high-fanout
   nets like GND or a shared power rail can have 40-60+ endpoints and need multiple wrapped
   lines — budget for this rather than assuming one line per net). This is the fastest way to
   answer "what else is on this net" without touching the drawing at all, and is a plain text
   table, not something requiring the schematic renderer at all — build it directly from the same
   extracted `nets` dict.

Update the title block's "Sheet N of M" and subtitle per page so the multi-page structure reads as
intentional.

## Re-running after every netlist change
Because refdes are auto-assigned by skidl in declaration order, inserting new components anywhere
in board.py **shifts every refdes declared after that point** — this happens on essentially every
non-trivial addition to an existing design, not just occasionally. After any board.py edit:
1. Regenerate `board.net`, re-extract `nets`/`parts` data.
2. Diff the new part list against the renderer's hand-placed `parts{}` dict by MEANING (what each
   part physically is), not by refdes string match — a `D3` in the old render might be a
   completely different physical part than the new `D3`. Rename/re-key methodically rather than
   assuming refdes stability. At more than a handful of parts, do this with an automated
   **signature match** rather than by eye: build a signature per part as
   `(value, sorted(tuple(connected net names)))` from the freshly extracted netlist data, compute
   the same signature for each entry in the renderer's old `parts{}` dict, and match old-ref →
   new-ref wherever exactly one candidate shares a signature (flag ties or non-matches for manual
   resolution — usually a part whose neighboring nets also changed in the same edit). This scales
   cleanly across repeated growth rounds (confirmed working at 100+ parts across two separate
   growth passes in one design) where hand-tracking every shifted refdes is not tractable.
   Apply the rename as a two-pass text substitution (old-ref → unique temporary token → new-ref)
   so that overlapping rename pairs (e.g. old `C5`→new `C9` and old `C9`→new `C12` in the same
   batch) don't clobber each other by a naive single-pass find-replace.
   **Check your rename regex actually covers every call site that embeds a ref**, not just the
   obvious `Part('X', ref='...')` / `parts['X']` forms — a helper function that wraps part
   creation (e.g. a `vcap(ref, ...)` or `vres(ref, ...)` convenience wrapper) passes the ref as
   a plain positional argument that a pattern tuned for the direct forms will silently skip,
   leaving stale refs in exactly the parts that use the helper. Verify with a pass that lists every
   ref string appearing anywhere in the renderer script and confirms each also appears as a dict
   key (or vice versa) — 0 mismatches, not "looks right on a skim" — before trusting the rename.
3. Re-run and visually re-audit: take a full-sheet screenshot AND targeted high-DPI crops of any
   area touched by the diff (see the layout bug note above — full-sheet screenshots at normal
   resolution can hide box overlaps that are only visible zoomed in). Do this even when the script
   runs with zero Python errors — a clean run only proves every pin lookup resolved, not that the
   layout is legible or that new parts don't overlap old ones.
