# Fab and assembly rules (verify current values on fab site before finalizing — these change)

IMPORTANT: These numbers drift. Before writing layout_guidelines.md, web_fetch the fab's current
capability page and update. Values below are typical baselines for sanity-checking.

## JLCPCB (standard 2-4 layer)
- Min trace/space: 5/5 mil (0.127mm) standard; 3.5/3.5 mil on 4+ layer advanced
- Min via: 0.3mm hole / 0.45mm pad (0.2/0.35 on advanced)
- Min hole-to-hole: 0.5mm; board edge clearance: 0.3mm (routed)
- Standard stackups published per layer count with impedance calculator (JLC04161H-7628 etc.);
  use their stackup tool numbers for controlled impedance
- Assembly: Economic (limited: single side, basic parts bias) vs Standard (both sides, more
  packages). Basic parts = no loading fee; Extended = ~$3 fee per unique part number → consolidate
  values aggressively.
- Part library: search JLCPCB/LCSC part numbers (C-numbers) during BOM construction; record the
  C-number in the BOM.
- Deliverables they want: Gerbers (RS-274X), drill (Excellon), BOM CSV (their column format:
  Comment, Designator, Footprint, LCSC Part #), CPL/pick-place CSV (Designator, Mid X, Mid Y,
  Layer, Rotation). Rotation conventions differ from KiCad defaults for some packages — warn user
  to check the assembly preview render.

## PCBWay
- Similar baseline: 5/5 mil, 0.3mm via standard; finer on advanced service
- Assembly: broader package support (BGA fine), consigned or turnkey
- Wants: Gerbers, centroid file, BOM xls; more flexible formats than JLC

## OSHPark
- 6/6 mil, 13 mil drill (2-layer); 5/5, 10 mil (4-layer); purple, ENIG, US-made, no assembly
- Accepts KiCad board files directly

## General DRC settings to encode in layout_guidelines.md
- Set clearance rules to fab minimum + margin (e.g. fab 5 mil → design at 6/6 unless density forces)
- Voltage-based clearance: >30V nets need spacing per IPC-2221 (B2 external: ~0.6mm at 100V,
  1.5mm at 300V; verify table for the actual voltage class)
- Annular ring ≥ fab minimum + 1 mil margin
- Solder mask expansion: fab default usually fine; tighten for fine-pitch

## Submission checklist (Phase 5)
- [ ] Gerbers: all copper layers, mask, silk, paste (if stencil), board outline layer present
- [ ] Drill file(s): plated and non-plated separated or merged per fab preference
- [ ] Board outline closed contour, no silk over pads, fiducials if assembly
- [ ] BOM in fab's exact column format, part numbers matched to fab library where possible
- [ ] Pick-place with correct origin, units, and rotation convention
- [ ] Loaded fab's DRC profile and passed before export
