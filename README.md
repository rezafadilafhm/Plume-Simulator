# Plume Simulator · 煙流擴散模擬器

An AERMOD-inspired, bilingual (English / 繁體中文) web app for screening-level air dispersion analysis in Taiwan. Built as a single self-contained HTML file with no dependencies.

![Overview](img/f01_overview.png)

## Run it
Open `index.html` in any modern browser. Nothing to install.

## Features
- Continuous stack release or one-time ground-level dump, with several common industrial pollutants
- "Estimate for me": Taiwan weather by region, month and hour of day
- Multiple stacks and receptors
- Side view, top-down map, 3D view and ground-level concentration graph
- Comparison with Taiwan and WHO air quality standards
- Buildings (wake and cavity effects) and hills
- Step-by-step tutorial and tooltips on every input
- **Windy**, a scoped assistant that only answers questions about this app

![Windy](img/f02_chat.png)

## Method (summary)
Gaussian plume with ground reflection and mixing-height images, Briggs sigma curves (urban and rural, stability classes A-F), Briggs buoyancy plume rise, power-law wind profile, stack-tip downwash, and a Gaussian puff for one-time releases. Building wake and cavity effects use a Wilson-type cavity length; hills are Gaussian bumps with a terrain-following factor. This is a screening tool inspired by AERMOD, not a regulatory model.

## Note on Windy
Windy's live AI answers work inside the claude.ai artifact version. When the page is opened elsewhere (for example from GitHub Pages or locally), Windy automatically uses its built-in keyword answer library.

## Documentation
Full development record: [`docs/Plume_Simulator_Development_Record.pdf`](docs/Plume_Simulator_Development_Record.pdf)

## Author
Reza Fadila Fahmi · National Cheng Kung University (NCKU)
