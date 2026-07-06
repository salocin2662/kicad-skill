# SKILL.md — KiCad PCB Design Workflow

## Overview

This skill covers the full KiCad workflow from schematic to production-ready PCB, with emphasis on headless Python automation using the pcbnew API on Windows KiCad via WSL2.

---

## Tool Setup

### Windows KiCad Python (pcbnew)

**KiCad 10.0 bundled Python:**
```bash
KICAD_PYTHON="C:/Program Files/KiCad/10.0/bin/python.exe"
KICAD_SCRIPTING="C:/Program Files/KiCad/10.0/share/kicad/scripting"
```

**Loading pcbnew from WSL2:**
```python
import sys
sys.path.append('C:/Program Files/KiCad/10.0/share/kicad/scripting')
import pcbnew
```

**Critical path fix for WSL2:**
WSL2 paths like `/mnt/c/Users/...` must be converted to `C:/Users/...` before passing to `pcbnew.LoadBoard()`. Use `wsl_to_win_path()`.

---

## Key Tools

### kicad_tools.py (on Desktop)

**Location:** `C:/Users/user/Desktop/kicad_tools.py`

**Commands:**
```bash
# Inspect board (JSON + text report)
python kicad_tools.py inspect "/path/to/board.kicad_pcb"

# Export all layers as SVG
python kicad_tools.py export "/path/to/board.kicad_pcb" --output /output/dir

# Compare two boards
python kicad_tools.py compare board1.kicad_pcb board2.kicad_pcb
```

### kicad-sch-api (schematic generation)

**Location:** Windows KiCad's bundled Python
```bash
"C:\Program Files\KiCad\10.0\bin\python.exe" -m pip install kicad-sch-api
```
- Installs at: `C:/Users/user/AppData/Roaming/Python/Python311/site-packages/kicad_sch_api`
- Works fully headless — no GUI required
- Use `kboard-sch-api` for schematic creation; `pcbnew` for PCB operations

### kicad-diff-visualizer

**GitHub:** https://github.com/uchan-nos/kicad-diff-visualizer
- Runs on WSL2, uses kicad-cli for image generation
- Visual git diff for .kicad_pcb and .kicad_sch files
- White = no diff, Red = old only, Blue = new only
- Start: `./run_server.sh /path/to/kicad_project`

### KiCost (BOM with pricing)

**Purpose:** BOM generation with distributor pricing from Digi-Key, Mouser, LCSC
```bash
pip install kicost
kicost -i project.kicad_sch
```

### InteractiveHtmlBom

**Purpose:** Visual BOM for hand assembly — highlights components on PCB render
- Works as KiCad action plugin or command-line
- Output: browser-viewable HTML BOM

### KiBoM

**Purpose:** Intelligent BOM generation with component grouping
- KiCad native plugin or standalone

---

## Headless SVG/PNG Export

### SVG Export (pcbnew)

```python
import pcbnew, os

board = pcbnew.LoadBoard(win_path)
pc = pcbnew.PLOT_CONTROLLER(board)
po = pc.GetPlotOptions()
po.SetOutputDirectory(output_dir)
po.SetPlotFrameRef(False)
po.SetDrillMarksType(pcbnew.DRILL_MARKS_FULL_DRILL_SHAPE)
po.SetFormat(pcbnew.PLOT_FORMAT_SVG)
po.SetSvgPrecision(4)

# Proper centering (required for SVG to render correctly)
bb = board.ComputeBoundingBox()
po.SetUseAuxOrigin(True)
board.GetDesignSettings().SetAuxOrigin(bb.GetOrigin())

# Colors
sm = pcbnew.GetSettingsManager()
cs = sm.GetColorSettings("default")
po.SetColorSettings(cs)

pc.OpenPlotfile("top_copper", pcbnew.PLOT_FORMAT_SVG, "Top Copper")
pc.SetLayer(pcbnew.F_Cu)
pc.PlotLayer()
pc.ClosePlot()
```

### PNG Export

SVG → sharp for rasterization:
```python
import sharp
sharp.Sharp("input.svg").resize(width, height).withMetadata(False).toFile("output.png")
# Use density=300 for 300dpi equivalent
```

---

## Board Inspection

### Accessing Board Data

```python
board = pcbnew.LoadBoard(win_path)

# Footprints
for fp in board.Footprints():
    ref = fp.Reference().GetText()
    val = fp.Value().GetText()
    pos = fp.GetPosition()  # wxPoint in deci-microns (1e3 = 1mm)
    pos_mm = (pos.x / 1e3, pos.y / 1e3)
    rot = fp.GetOrientationDegrees()
    layer = fp.GetLayer()

# Tracks
for track in board.Tracks():
    ttype = type(track).__name__
    if "PCB_VIA" in ttype:
        drill = track.GetDrill()
        diameter = track.GetWidth()
    elif "PCB_TRACK" in ttype:
        width = track.GetWidth()
        start = track.GetStart()
        end = track.GetEnd()

# Nets
net = board.FindNet("NET_NAME")

# Bounding box
bb = board.ComputeBoundingBox()
width_mm = bb.GetWidth() / 1e3
height_mm = bb.GetHeight() / 1e3
```

### KiCad Layer Constants

```
F_Cu / B_Cu           — Top/bottom copper
F_SilkS / B_SilkS     — Top/bottom silkscreen
F_Mask / B_Mask        — Top/bottom solder mask
Edge_Cuts              — Board outline
In1_Cu ... In31_Cu    — Inner copper layers
```

---

## Component Placement Best Practices

### Priority Order

1. **First:** Mounting holes + tooling fixtures (defines board origin)
2. **Then:** Edge connectors, mechanical parts (defines board boundary)
3. **Then:** Crystals/oscillators (< 5mm from MCU pins)
4. **Then:** Decoupling capacitors (as close to power pins as possible)
5. **Then:** High-pin-count ICs (BGA, QFP — plan escape routing)
6. **Then:** Medium components, connectors
7. **Finally:** Passives, fill-in

### Thermal Management

- Hot components (regulators, LEDs): separate by ≥10mm
- Thermal vias under pads: 8-10mil drill, 20-30mil pitch, Cu-filled
- Tg ≥ 150°C for lead-free assembly compatibility

---

## Power Management Design

### Key Principles

1. **Decoupling:** 100nF within 2mm of each VDD pin
2. **Bulk caps:** 10µF+ near power entry
3. **Ferrite beads:** isolate analog/RF from digital rails
4. **TVS diodes:** on all external connectors (ESD protection)

### Battery-Powered Design

For battery applications:
- Use LDO with low quiescent current (< 10µA standby)
- TPS3831 or similar for brown-out detection
- Consider load-switch IC to completely cut power during sleep
- TPS61023 for boost converter with enable pin (allows full power cut)

### Raspberry Pi HAT Power Circuit

```
Battery+ → TP4056 (LiPo charger) → MT3608 (boost to 5V) → Pi 5V rail
                                        ↓
                               GPIO26 / gpio-poweroff overlay
                                        → enable pin control
```

---

## Drop/Fall Tolerance

### Mechanical

1. **Mounting holes:** Minimum 4x with rubber grommets
2. **Board thickness:** 1.6mm minimum for durability
3. **Corner radius:** ≥1.5mm (machined)
4. **No components within 5mm of board edge**

### PCB Flex Considerations

- Avoid routing traces near corners (high stress concentration)
- Use castellated mounting holes for module integration
- For battery packs: flexible PCB sections between rigid sections
- Minimum bend radius for flex PCB: 10x thickness

### Conformal Coating

For field-deployed boards:
- Acrylic coating (least expensive, reworkable)
- Silicone (best thermal protection, -65°C to +200°C)
- Parylene (best moisture barrier, requires specialist application)

---

## DFM Rules Quick Reference

| Parameter | Minimum | Recommended |
|-----------|---------|-------------|
| Trace/space | 5 mil | 6-8 mil |
| Via drill | 8 mil | 10 mil |
| Annular ring | 3 mil | 4-5 mil |
| Pad size (8mil drill) | 18 mil | 20-24 mil |
| Solder dam | 4 mil | 5 mil |
| Silkscreen text | 32 mil | 40-50 mil |

---

## kicad-cli (Headless Operations)

```bash
# Version check
kicad-cli --version

# ERC (requires GUI context - won't work headless)
kicad-cli sch erc project.kicad_sch  # FAILS headlessly

# Export (also requires GUI - won't work headless)
kicad-cli sch export svg project.kicad_sch  # FAILS headlessly

# DRC via pcbnew Python (works headless)
"C:/Program Files/KiCad/10.0/bin/python.exe" -c "
import sys; sys.path.append('C:/Program Files/KiCad/10.0/share/kicad/scripting')
import pcbnew
board = pcbnew.LoadBoard('board.kicad_pcb')
design_settings = board.GetDesignSettings()
drc = design_settings.GetDRC()
# Configure and run DRC
"
```

---

## Related Skills & Context

- **MEMORY.md** → KiCad WSL2 workflow, kicad-sch-api, KiCad reference data
- **TOOLS.md** → KiCad version, Python path, active project location
- **pcb_design_research/** → 10 comprehensive PCB design docs (DCR tolerances, DFM, DFT, stackup, impedance, revision control, checklists)

---

## References

- KiCad docs: https://dev-docs.kicad.org/en/python/pcbnew/
- KiCad doxygen: https://docs.kicad.org/doxygen-python/namespacepcbnew.html
- kicad-diff-visualizer: https://github.com/uchan-nos/kicad-diff-visualizer
- atomic14 pcbnew scripting: https://www.atomic14.com/2022/10/24/kicad-python-scripting-cheat-sheet
- StaticTurtle SVG rendering: https://blog.thestatic turtle.fr/rendering-svg-with-kicad-scripting-api/
- KiCad third-party tools: https://github.com/devbisme/kicad-3rd-party-tools
- pcb-pi-batman reference: https://github.com/bablokb/pcb-pi-batman (battery HAT example)
