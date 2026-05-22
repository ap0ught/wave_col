# Test Cases

Run these from the **Run tests** button in `index.html`.

## 4×4 targets total exactly 16

- Board size: 4×4 (16 cells)
- Inventory weights map to 15 grass, 1 sand, 0 water
- Asserts target counts sum to board tile count

## Pure grass cannot edge-match pure sand

- Uses pure tile edge rules
- Grass and sand must not connect on east/west or north/south edges

## Screenshot case becomes a valid contradiction

- Board: 4×4 with 15 grass / 1 sand / 0 water
- Pure-tile model cannot satisfy this inventory
- Collapse should stop with a contradiction or incomplete board
