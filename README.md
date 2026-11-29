# Mary Had a Little Lambda

**Lambda Dissipation & Spectral Gap Dashboard.** This interactive React dashboard explores a continuous, memory-weighted dissipation model across several physical and biological domains.

The quantity at the center of the app is the accumulated dissipation **Λ(t)**:

```
Λ(t) = K_c ∫₀ᵀ Φ(t) · (−dU/dt) dt
```

| Symbol | Meaning |
| --- | --- |
| `U(t)` | Potential (voltage, stress, temperature…) as it discharges over time |
| `−dU/dt` | Instantaneous dissipation rate |
| `Φ(t)` | Memory weight, which decays with half-life `T½` |
| `K_c` | Coupling constant |
| `Λ(t)` | Accumulated, memory-weighted dissipation |

The memory half-life is tied to a quantum-style **spectral gap**, `γ = ln 2 / T½`. Changing the gap in the UI updates the half-life to match.

## Features

- **Benchmark domains.** Each domain comes with preset metrics and milestone data:
  - Neuroscience: Synaptic Plasticity (STDP)
  - Rheology & Polymer Viscoelasticity
  - Fracture Mechanics & Dynamic Fatigue
  - Thermal Physics: Phase Change Memory
- **Interactive sandbox.** Tune the initial potential, half-life, coupling constant, spectral gap, duration and step count, then watch the simulation re-run live.
- **Decay models.** Exponential, power-law and stretched-exponential memory kernels.
- **Stimulus types.** Step drop, pulse train, linear ramp and double spike.
- **Visualizations.** Time-series charts (Recharts), a spectral gap visualizer, KPI cards, a cross-domain comparison and KaTeX-rendered formulas.
- **Milestone table.** Values at 0–100% of the run, with notes you can add to each row.
- **PDF report export.** Generates a summary report with jsPDF and html2canvas.

## Tech stack

React 19 · TypeScript · Vite 6 · Tailwind CSS 4 · Recharts · KaTeX · Motion · lucide-react · jsPDF

## Getting started

**Prerequisites:** Node.js 18+ (or [Bun](https://bun.sh), since a `bun.lock` is included).

1. Install dependencies:

   ```bash
   npm install
   ```

2. (Optional) Copy the example env file:

   ```bash
   cp .env.example .env.local
   ```

   The project was scaffolded in Google AI Studio, so `.env.example` lists `GEMINI_API_KEY` and `APP_URL`. The current source doesn't call the Gemini API, so the app runs without them.

3. Start the dev server at http://localhost:3000:

   ```bash
   npm run dev
   ```

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite dev server on port 3000 |
| `npm run build` | Build for production into `dist/` |
| `npm run preview` | Preview the production build |
| `npm run lint` | Type-check with `tsc --noEmit` |
| `npm run clean` | Remove build output |

## Project structure

```
src/
├── App.tsx                  # App state, domain switching, layout
├── main.tsx                 # Entry point
├── types.ts                 # DomainMetrics, MilestonePoint, SimulationParams
├── data/
│   └── domains.ts           # Benchmark domain presets
├── utils/
│   ├── physicsEngine.ts     # Memory kernels, potential curves, Λ integration
│   └── pdfGenerator.ts      # PDF summary report generation
└── components/
    ├── Header.tsx
    ├── KPIGrid.tsx
    ├── MathFormulaCard.tsx
    ├── SpectralGapVisualizer.tsx
    ├── TimeSeriesChart.tsx
    ├── DomainComparison.tsx
    ├── MilestoneTable.tsx
    ├── InteractiveSandbox.tsx
    ├── ImplicationsGuide.tsx
    └── PdfReportModal.tsx
```

## License

[MIT](LICENSE) © 2026 Nicholas Reid Angell
