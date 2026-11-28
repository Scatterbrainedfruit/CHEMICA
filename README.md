# CHEMICA: Industrial Works — v0.5.0

A single-file browser factory-management prototype. Open `index.html` in a modern desktop browser, or publish the folder using GitHub Pages.

## v0.5 changes
- **Rotation repair:** select a ported machine in Inspect mode and use its Rotate 90° button, or press `R`. The simulation must be paused. The machine's directional port marker, port connections and inspector orientation update together. Installed machines can be reoriented at any time while paused.
- **Clean sandbox mode:** after choosing Continue in sandbox, the customer contract is replaced by an open-ended sandbox status. Contract progress and the commissioning checklist are hidden; no previous contract objective remains on the checklist.
- **Separate construction tools:** Pipes carry liquids and wastewater; Conveyors carry solids and packaged goods. They have distinct visual treatments.
- **Explicit material selection:** choose a route material before building. This removes ambiguous auto-detection when laying adjacent/parallel runs of different materials. Each material remains on its own network and cannot cross-contaminate another.
- Existing v0.4 browser saves are retained and migrated automatically.

## Controls
- Space: pause/resume
- 1× / 2× / 4×: simulation speed
- Mouse wheel or +/-: zoom
- R: rotate selected machine in Inspect mode, otherwise rotate placement orientation
- B: select Pipes; C: select Conveyors
- Right-click: demolish a player-built tile

## Notes
CHEMICA is a simplified management/learning game. Its process models are approximations for gameplay, not real-world process-design or operating instructions.
