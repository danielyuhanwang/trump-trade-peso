# The Trump Trade: 2024 Polymarket election odds and the Mexican peso

Did the peso weaken as Trump's 2024 win probability rose? A daily regression of USD/MXN returns on changes in Trump's
Polymarket probability, Sept 4 – Nov 5, 2024 (44 FX trading days), estimated five times with different dollar-index
controls: none, the advanced-economies (AFE) index, the broad index excluding Mexico, the emerging-market (EME) index
excluding Mexico, and AFE plus EME excluding Mexico. The two ex-Mexico indices are built from the Fed's trade weights.

| File | What it is |
|---|---|
| `trump_trade.ipynb` | The analysis: data retrieval, cleaning, statistics, charts, regressions, interpretation |
| `memo.tex` / `memo.pdf` | Full research memo in LaTeX (8 pages, NeurIPS-style layout: data, charts, index construction, all models, sensitivity analysis) and the compiled PDF |
| `memo_overleaf.zip` | `memo.tex` plus the three figures it uses, ready for Overleaf (New Project → Upload Project) |
| `memo_onepage.tex` / `memo_onepage.pdf` | The earlier one-page version of the memo |
| `figures/` | `fig1_timeseries.png`, `fig2_scatter.png`, `fig3_volatility.png` (+ a compact scatter for the memo) |
| `output/` | Regression table for the five models (`.csv`, `.tex`, `.txt`), robustness table |
| `data/raw/` | Raw downloads: Polymarket 12-hourly prices, FRED H.10 series, the Fed's dollar-index trade weights |
| `data/trump_peso_daily.csv` | The merged daily dataset |

## Run

```bash
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace trump_trade.ipynb
```

```bash
pdflatex memo.tex
```

The notebook reads the cached CSVs in `data/raw/`. Set `REFRESH = True` in the setup cell to download from Polymarket
and FRED again. No API keys are needed. The memo needs `figures/fig1_timeseries.png`, `fig2_scatter.png` and `fig3_volatility.png`, which the notebook
writes. Its numbers are typed into `memo.tex`, so update them by hand if the analysis changes.

## Data notes

- **Polymarket**: Gamma API for the market's "Yes" token, then `data-api.polymarket.com/v2/prices-history`
  (at most 15 days per request). For this resolved market only 00:00 and 12:00 UTC prices exist. The notebook
  uses the 12:00 UTC price, about 4 hours before FRED's noon New York fix. A noon-interpolated version is a
  robustness check.
- **FRED**: `DEXMXUS` (dependent variable), `DTWEXAFEGS`, `DTWEXBGS` and `DTWEXEMEGS` (dollar indices), `DEXCAUS`
  and `DEXJPUS` (comparison currencies), and the other 14 H.10 currencies in the broad index (checks and the H.10-only indices), via the
  keyless `fredgraph.csv` download. FRED sometimes answers 403 when requests come too fast, so the download retries.
- **Ex-Mexico indices**: each Fed dollar index moves by the weighted sum of its currencies' daily log changes, so the
  notebook takes Mexico out of the published broad and EME indices with the 2024 weights from the Fed's
  [H.10 currency weights page](https://www.federalreserve.gov/releases/h10/weights/) (Mexico: 14.8% of the broad
  index, 29.2% of the EME index). Rebuilding the AFE index from its seven currencies reproduces the published one to
  0.0001 pp a day, which checks the method.
