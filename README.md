# CHEMICA: Industrial Works — v0.4.0

A standalone 2D tile-based chemical factory management game. Open `index.html` in a modern browser, or publish the file as the root `index.html` of a static web host such as GitHub Pages.

## What's new in v0.4

### Three production chains

1. **Salt:** brine spring → evaporator → salt packer → salt dispatch dock.
2. **Bottled water:** freshwater intake → water filter → bottler → water dispatch dock.
3. **Mineral powder:** limestone quarry → crusher → grinding mill → powder bagger → mineral dispatch dock.

All three chains can be constructed on the same site. The salt chain is the opening contract path; later campaign contracts introduce bottled water and mineral powder.

### Process engineering foundations

- One Process Line construction tool auto-classifies a connected run from compatible machine ports, sources and existing material lines.
- Material identities remain separate: raw water cannot mix with purified water, and ore, aggregate, powder and packaged products are distinct inventories.
- Filters, crushers and mills create reject streams/fines that can be routed to wastewater treatment.
- Mass splits are accounted for in the simplified process models.
- A shared 70 kW site electricity limit is applied.
- The salt evaporator displays an estimated thermal duty and has an adjustable temperature setpoint.
- Pumps, isolation valves and pressure gauges attach to a nearby process network. In this release these are intentionally simplified network-level pressure/flow models, not pipe-by-pipe fluid dynamics.

### Preserved features

- Starts paused; pause state is clearly visible.
- Zoom with mouse wheel or the +/- controls.
- Rotate machinery before use; operating equipment cannot be reoriented.
- Exponential salvage recovery as equipment ages.
- Road-connected truck dispatch; up to 30 kg per truck.
- Product-specific market prices and commissioning contracts.
- Browser autosave and migration of earlier save formats.

## Controls

- **Space:** pause/resume.
- **1× / 2× / 4×:** simulation speed.
- **Mouse wheel / +/-:** zoom.
- **R:** rotate the selected unused machine, or rotate the next placement when a building tool is active.
- **B:** select the Process Line tool.
- **O:** select the salt dispatch dock tool.
- **Right-click:** demolish a player-built tile.
- **Escape:** return to Inspect mode.

## Starting the site

The site begins paused with $5,000. Use the first contract to establish the salt operation, then reinvest earnings into the water and mineral chains. Every dispatch dock needs a continuous road connection to the highway gate on the east edge of the map. Each machine's inspector lists whether its ports are connected.

## Limitations in v0.4

This is an intentionally simplified management simulation. Chemistry, heat duty, pressure, machine behaviour and market dynamics are approximations for gameplay, not validated process design or engineering software. Electrical supply is site-wide rather than individually cabled, and accessories affect a connected network as a whole. A richer thermodynamic and instrumentation model is planned for later releases.

## Publishing

For GitHub Pages, put `index.html` in the repository root and enable Pages for the chosen branch/folder. No build step or server-side code is required.
