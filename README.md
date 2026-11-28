# CHEMICA: Industrial Works — v0.7.0

A standalone browser factory-management game prototype.

## Run locally
Open `index.html` in a modern browser. No server or dependencies are required.

## Deploy
Upload `index.html` to a static host such as GitHub Pages. The game uses browser local storage for autosaves.

## v0.7 features
- Expanded site: 28 × 18 tiles (older 24 × 16 saves are expanded when loaded).
- Eight sequential customer contracts covering salt, bottled water and mineral powder.
- Supplier procurement costs: brine $0.035/kg, raw water $0.025/kg and limestone ore $0.045/kg.
- Four asset departments: Production, Utilities, Logistics and Environment, with assignable equipment and department asset counts.
- Scheduled maintenance can be enabled per asset; it is triggered at 35% condition and charged automatically.
- Finished-goods warehouse: 1,200 kg of additional product-specific storage beside a packaged-product conveyor.
- Freight-bay upgrade: $1,800 for a 300 kg dock buffer and 90 kg heavy-goods truck.
- Retains v0.6 process controls, valves, sensors, heaters/coolers and adjustable grid import.

## Notes
This is a game simulation, not a process-engineering design tool. Chemistry, pressure, temperature, market demand, supplier pricing and freight are simplified for gameplay. Department assignment is an organisational feature; it does not yet create separate budgets or staff systems.
