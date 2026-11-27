# To see the web-interface:

https://mum0n.github.io/agentsnowcrab/

(note this is a simplified version of TethysBio)

# AgentSnowCrab

React/Electron port of TethysBio (snow crab IBM). Runs in any supported browser via Vite, or as a desktop Electron app. All data is stored internally (Zustand state + local JSON export/import); no external services.

## Features (aligned with TethysBio)
- **Tab 1: Controls & AOI Setup** — Scotian Shelf bathymetry AOI selector and seasonal bottom temperature climatology.
- **Tab 2: Simulation & Habitat** — spatial habitat & organism distribution, abundance trajectories, environmental distributions, exclusion zones, and simulation parameter controls.
- **Tab 3: Demographics & Growth** — stage structure, maturity ogives, size-frequency distributions, and biological summary.
- **Tab 4: Assessment & Calibration** — annual production summary, stock-recruitment fits, macro-ecological fits, and multi-attribute criteria.

## Model
- Snow-crab (*Chionoecetes opilio*) IBM aligned with `TethysBio`:
  - Hiatt logarithmic growth increment with terminal-molt penalty, condition modifier, and mass-conserving ecdysis coupling ($\Delta W$ deducted directly from `energy_reserve`).
  - Boltzmann-Arrhenius physiological rate factor (`arrheniusRate`) and degree-day progression (`arrheniusDegreeDayIncrement`, anchored at $4.5^\circ\text{C}\cdot\text{d/day}$ at $T_{\text{ref}} = 3.0^\circ\text{C}$) governing basal metabolic maintenance (`calculateEnergyChange`) and ecdysis gating (`moltProbability`).
  - Sex-specific size- and temperature-dependent maturity ogives (`maturityProbability`), competing-risks multi-hazard daily mortality (`mortalityHazards` including soft-shell vulnerability, trait heterogeneity, and $C^0$-bilinear $B \times B$ localized crowding feedback), and 9-point Moore habitat taxis with 8-direction inhospitable escape probes.
  - Commercial fishery harvest gate (`legal_size_male` $\ge 95\text{ mm}$) parameterized by finite annual harvest rate ($F_{\text{daily}} = -\ln(1 - H_{\text{annual}}) / D_{\text{season}}$) outside active MPA exclusion zones.
- Configs: `default` and `snowcrab` overlays in `src/config/`, verified for parity via `TethysBio/scripts/check_js_parity.jl`.

## Run

Requires Node.js (v18+ recommended).

```powershell
cd agentsnowcrab
npm install
npm run dev            # browser dev server at http://localhost:5173
npm run electron:dev   # desktop Electron window with live Vite server
```

To open the prebuilt standalone HTML dashboard directly without running a server:

```powershell
Start-Process index.html
```

## Rebuilding

Whenever source files under `src/` are modified, rebuild both `dist/` and the self-contained `index.html` bundle:

```powershell
cd agentsnowcrab
npm install            # required once or after dependency changes
npm run build          # runs `vite build && node scripts/make_standalone.mjs`
```

`npm run build` compiles the Vite bundle into `dist/` and inlines the generated JS and CSS into `dist/index.html` and the root `index.html` so it can be opened directly via `file://` without CORS issues.

To run the unit test suite or build the packaged Electron desktop installer:

```powershell
npm test               # runs Vitest (`vitest run`)
npm run electron:build # builds Vite bundle and Electron desktop package
```

Data store: internal only. Use "Export run (JSON)" / file import to persist runs locally.

