# WorldForge V5.3

A single-file browser planetary evolution sandbox. Open `index.html` in a modern browser, or publish the repository with GitHub Pages.

## Included systems

- Planet setup, star class, orbit, impacts, geology, crust, heat, tectonic activity, volcanism and magnetic-field indices.
- Climate controls for axial tilt, rotation, oceans, cloud cover, rainfall and wind.
- A generated 12 × 8 regional surface map with editable terrain, elevation and moisture.
- Atmospheric and environmental indices, including carbon, oxygen, nitrogen, greenhouse influence, albedo and stellar flux diagnostics.
- Simplified water, carbon, soil, nutrient, groundwater, runoff, erosion and weathering cycles.
- Ice storage, drought stress, storminess and long-term climate/geological event records.
- Biosphere and species designer, genetic traits, mutation, lineage branching, speciation, population changes and extinction.
- Representative individual creatures with movement, energy, health, memory, curiosity, sociability and experience values.
- Producer, consumer and decomposer communities; simplified food availability, nutrient recycling, ecological pressure and stability checks.
- Separate planetary records with their own evolving age, temperature, water, atmosphere and habitability estimates.
- Civilization potential milestones, research journal, family tree, fossil/event archive, analytics and alternate timeline snapshots.
- ARIA offline command helper for reports, time advancement, environmental interventions, species creation, ecosystem actions and save/load.
- Browser-local saves, JSON export/import, autosaving, snapshots and recovery checkpoints.

## ARIA commands

Try: `help`, `report`, `advance 1000`, `add water 5`, `add co2 2`, `create species Glassback`, `add producers`, `add decomposers`, `randomize surface`, `earth report`, `biosphere report`, `health report`, `run selection`, `list planets`, `save`, and `load`.

## Scientific scope and limitations

WorldForge is an educational/creative sandbox, not a validated planetary science or biological research model. Many values are dimensionless indices or simplified heuristics. Its climate and geochemistry are not a coupled general circulation or geochemical solver; terrain tiles are abstract regions, not a GIS elevation model; representative organisms are lightweight agents, not full animal cognition; population and food-web interactions are simplified; and the additional planets have independent climate estimates but not complete independent biospheres or N-body orbital mechanics. Civilization, fossils and discovery events are also abstract.

The radiative-balance display is an approximate diagnostic. It should not be used to predict real planetary climates. For scientific use, replace the simplified subsystems with validated numerical models and documented parameters.

## Saving and accounts

- Local saves live in the current browser's local storage.
- JSON export/import can move a save between browsers manually.
- Supabase cloud accounts, Google sign-in, cross-device synchronization and server-side save security are **not connected** in this repository yet. They require a separately configured backend and authentication settings; no private keys should be placed in public browser code.
- GitHub Pages must be enabled in the repository settings before the game has a public Pages URL.
