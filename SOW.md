# Statement of Work: Wave Function Collapse Tile Prototype 🧩

## 1. Project Summary 🎯

Build and preserve a single-file HTML prototype that demonstrates a simplified Wave Function Collapse (WFC) tile-placement system using grass, sand, and water terrain tiles.

The prototype is intended for experimentation, debugging, and future processing by another tool or repository. It includes a visual board, tile inventory sliders, entropy-based collapse behavior, edge validation, and basic test cases.

## 2. Current Prototype Scope ✅

The current version supports:

- A browser-only HTML/CSS/JavaScript demo.
- A selectable board size: `4×4`, `6×6`, `8×8`, and `10×10`.
- Three pure terrain tile types:
  - Grass
  - Sand
  - Water
- Tile inventory sliders that define target counts for center tile types.
- WFC-style collapse:
  - Finds the lowest entropy cell.
  - Chooses a tile from allowed options.
  - Propagates edge constraints to neighbors.
- Edge matching:
  - North must match south.
  - East must match west.
  - Grass connects only to grass.
  - Sand connects only to sand.
  - Water connects only to water.
- Contradiction detection when remaining cells cannot satisfy constraints.
- Edge validation button.
- Test runner button.

## 3. Important Design Decision ⚠️

The current prototype uses only pure terrain tiles.

This means a mixed inventory such as:

```text
Board: 4×4
Grass: 15
Sand: 1
Water: 0
```

is expected to fail.

Reason: one isolated pure sand tile cannot touch surrounding pure grass tiles because sand edges do not match grass edges.

This is not a bug in the current pure-tile model. It is a correct contradiction.

## 4. Known Limitation 🧱

The current prototype does not include transition tiles.

Examples of transition tiles that may be added later:

- Grass center with one sand edge.
- Sand center with one grass edge.
- Water center with sand edge.
- Corner transition pieces.
- Shoreline pieces.
- Path/river pieces.

Once transition tiles are added, the inventory model should separate:

```text
center terrain inventory
edge terrain inventory
transition tile inventory
```

Without this separation, transition tiles can make the counters misleading.

## 5. Acceptance Criteria ✅

The prototype should be accepted when:

1. The HTML file opens in a browser without syntax errors.
2. The board renders correctly.
3. Board size changes reset the grid.
4. Inventory sliders update target counts.
5. `Run collapse` attempts a WFC collapse.
6. Contradictions are visibly shown with a red cell.
7. `Validate edges` reports whether all collapsed neighbor edges match.
8. `Run tests` shows:
   - Target totals equal the board tile count.
   - Pure grass cannot connect to pure sand.
   - The `15 grass / 1 sand / 0 water` case contradicts.

## 6. Recommended Next Phase 🚀

The next development phase should add explicit transition tile support.

Recommended changes:

- Add a tile catalog with tile categories:
  - Pure tiles
  - Edge transition tiles
  - Corner transition tiles
  - Water/shore tiles
- Add a toggle for:
  - Pure terrain mode
  - Transition terrain mode
- Add separate counters:
  - Center tile count
  - Edge coverage count
  - Total tile count
- Improve tests so known impossible cases and known possible cases are both covered.

## 7. Suggested Repository Structure 📁

```text
wfc-tile-prototype/
├── index.html
├── SOW.md
├── README.md
└── tests/
    └── test-cases.md
```

For now, `index.html` and `SOW.md` are enough to preserve the current working state.

## 8. Suggested Git Commit Message 🛠️

```bash
docs: preserve WFC tile prototype and statement of work
```

## 9. Image Generation Prompt 🎨

Create four clean pixel-art UI mockups for a Wave Function Collapse tile prototype: one showing pure grass, sand, and water terrain tiles; one showing a 4×4 WFC board with entropy markers; one showing a contradiction case where one sand tile cannot connect to surrounding grass tiles; and one showing a future transition-tile mode with shorelines, grass paths, and mixed terrain edges. Use a dark game-development interface style with readable labels.
