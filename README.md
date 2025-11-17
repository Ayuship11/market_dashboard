# Cross-Asset Market Monitor

Interactive Streamlit dashboard that tracks bonds, equities, currencies, and commodities in a single workspace. The project blends public macro data (FRED, Yahoo Finance, etc.) with curated datasets to deliver actionable performance, risk, and correlation analytics.

---

## Why It’s Useful

- **Unified market view:** Compare asset classes side-by-side with consistent styling and color palettes.
- **Macro overlays:** Toggle regime shading and a status badge that surfaces the current macro regime.
- **Actionable visuals:** Orange/grey gradients, descriptive subtitles, and compact cards make key moves stand out immediately.
- **Downloadable data:** Every tab exposes tidy tables and CSV exports for offline analysis.

---

## Quick Start

### 1. Prerequisites

- Python 3.10+
- `pip` (or another package manager)
- Internet access for live data refreshes

### 2. Setup

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt  # If the file is missing, install core deps manually
```

Essential packages (if you need to install by hand):

```bash
pip install streamlit pandas numpy plotly requests
```

### 3. Run

```bash
streamlit run dashboard.py
```

The dashboard launches in wide mode. Use the sidebar to choose instruments, tweak date ranges, show/hide regime overlays, and refresh data.

---

## Tabs & Highlights

| Tab | What you get | Key extras |
| --- | --- | --- |
| **Bonds** | Treasury & OECD yields, daily changes, curve spreads, volatility surface | Gradient yield snapshots, orange-toned spreads, regime-aware overlays |
| **Equities** | Normalized performance, 30D rolling vol, drawdowns, correlation heatmap | Subtitle callouts, Top Gainers cards, custom heatmap palette |
| **Currencies** | Global FX dashboard with regime tools | Cached FX datasets, scenario captions, color-consistent heatmap |
| **Commodities** | Metals, energy, ags with volatility/drawdown tracking | Orange-grey theme, snapshot tables, CSV exports |

---

## Data Caching Strategy

- `data/` — semi-static datasets (e.g. FX, commodities) pulled from Yahoo Finance; refreshed daily or on request.
- `data_cache/` — per-series yield caches from FRED for quick reloads without hammering the API.

Each loader uses `@st.cache_data` with clear TTLs so you can trade off freshness vs. responsiveness. Delete any file inside these directories to force a hard refresh.

---

## Configuration & Customization

- **Theme & Palette:** Update `.streamlit/config.toml` or tweak `COLOR_PALETTE` / `HEATMAP_COLOR_SCALE` constants in each view to align with your branding.
- **Default selections:** Each tab declares `DEFAULT_SELECTION` (or similar) near the top. Adjust them to change the instruments that load on first render.
- **Regime visuals:** `views/common.py` centralizes regime shading and the status card. Modify `REGIME_COLORS`, `REGIME_ACCENTS`, or `REGIME_DESCRIPTIONS` to tailor the narratives.
- **Tooltips & subtitles:** Plot titles now include non-bold subtitles. Modify them directly in the relevant `update_layout` calls if you want different copy.

---

## Development Notes

- **Static checks:** Run `python -m compileall dashboard.py views` to catch syntax errors quickly.
- **Data hygiene:** Inspect `data_cache/` timestamps if dashboards feel stale; rerun with `use_live=True` flags (already wired in each loader) to rebuild caches.
- **Extending a tab:** Follow the existing pattern—add constants for default selections, reuse helper functions in `views/common.py`, and keep color assignments centralized.
- **Testing ideas:** Pytest-style smoke tests for loaders and caching logic, plus snapshot tests for Plotly figure metadata, will help keep regressions in check.

---

## Troubleshooting

| Issue | Things to try |
| ----- | ------------- |
| Missing dependencies | Recreate the venv and reinstall requirements |
| Slow loads / timeouts | Toggle off live refresh, check network connectivity, or increase cache TTLs |
| Empty charts | Verify the selected tickers offer data for the chosen date window |
| Corrupted cache | Delete affected files under `data/` or `data_cache/` and rerun |

---

## Roadmap Ideas

- Saved “views” (e.g. Risk-On, Recession Watch) that auto-select instruments.
- Alerts when spreads invert or vol spikes.
- Shared API or scheduled job to precompute heavy metrics.

Contributions, feature requests, and bug reports are always welcome. Enjoy exploring the markets! 🚀
