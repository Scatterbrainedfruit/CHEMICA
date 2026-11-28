# CHEMICA — Industrial Works v0.6.0

A browser-based, tile-based chemical factory management prototype. This is an educational management-game model; its process calculations are simplified and are not suitable for real plant design.

## Run locally

Open `index.html` in a modern browser. The game saves locally in that browser using localStorage. Use **New site** to start a fresh factory.

## v0.6 additions

- **Rotation fix:** the selected directional machine is rotated directly from its inspector or with `R`; the placement rotation button remains for newly placed machinery. Rotation updates the directional ports and connection checks and is no longer blocked by the simulation running.
- **Pressure model:** pressure falls with line length and rises with active booster pumps; flow capacity includes a simple line-resistance factor.
- **Inline isolation valves:** place a valve directly on a pipe or conveyor tile. Closing it separates the connected network into isolated sections; reopening it reconnects them. Demolishing a valve removes only the valve, not the underlying line.
- **Pressure sensors and alarms:** adjustable high-pressure alarm threshold, live pressure/flow readouts and alarm events in the site log.
- **Automatic pressure controllers:** an adjustable setpoint starts/stops booster pumps with hysteresis to avoid rapid switching.
- **Heating and cooling utilities:** process heaters and coolers gradually change the temperature of adjacent fluid networks. Evaporator performance and estimated thermal duty respond to feed temperature.
- **Grid import management:** adjust the site grid limit between 40 and 120 kW at the substation; insufficient power is shared proportionally through the simplified power factor.
- Existing three production chains, separate pipe/conveyor materials, contracts, sandbox operation, storage, road dispatch and autosave are retained.

## Controls

- Click a construction tool, then click or drag on the site grid to build.
- Select **Inspect** and click a machine to see its connections and controls.
- Press `R` to rotate the selected directional machine. If no rotatable machine is selected, `R` rotates the next machine to be placed.
- Use the **Rotate placement** button to set the orientation for future machines.
- Space pauses/resumes; use the speed controls for 1×, 2× and 4×.
- Mouse wheel or zoom buttons change the board zoom.
- Right-click a player-built tile to demolish it. If it contains an inline valve, the first demolition removes the valve only.

## Notes and limitations

Pressure, flow, heat duty, temperature mixing, alarms and automatic control are deliberately simplified. The simulation does not model detailed fluid dynamics, pipe friction correlations, phase equilibrium, electrical cable networks or validated process safety. Closed valves isolate at the tile level. Controller logic is a basic on/off controller with hysteresis, not a PID controller.
