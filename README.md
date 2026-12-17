# QM_FUKISHIMA
Notebooks created for our Fukushima-Daichi research project 
## fading faster than physics? fukushima radiation vs caesium decay
BASC0005 quantitative methods 2, UCL, group project

question --> after fukushima, did radiation on the ground fall faster than caesium decay alone would predict, and was it faster near the plant?

data = safecast citizen radiation readings (CC0), 2011-2026, cut to a box round fukushima prefecture

## the notebooks
run them in order. 01 only ever needs running once, after that each one just loads files from drive

| | notebook | what it does | makes |
|---|---|---|---|
| 01 | `01_get_data` | download safecast, cut to the fukushima box, clean (sahaana), zeros, quality control (route 3: tube register, per tube conversion, flags) | `safecast_fukushima_slim.parquet`, `safecast_fukushima_clean.parquet`, `safecast_route3_flagged.parquet` |
| 02 | `02_physics_benchmark` | the physics only counterfactual (Cs-134 + Cs-137 decay from 1 jul 2011) + first look at real data vs physics | benchmark + step 3 figures |
| 03 | `03_main_model` | plan A --> square fixed effects model of dose / physics over time, near vs far at the same start dose, robustness grid (25 runs), feedback fixes | `data/planA/` tables, `figures/planA/` |
| 04 | `04_figures` | list of every figure + where its made, then sahaanas mapping notebook (dead periods, square-year table, all the maps) | `figures/maps/` |

02, 03 and 04 all only need the flagged file from 01 so they can be run in any order after it

## where the data lives
everything is in the shared google drive folder **QM2 Fukushima project** (add a shortcut to your drive first: right click > organise > add shortcut to drive). every notebook mounts drive and uses

`SHARED = '/content/drive/MyDrive/QM2 Fukushima project'`

```
QM2 Fukushima project/
├── notebooks/        01-04 + this readme
├── archive/          old exploration notebooks (zeros, route 3 trials, old mapping + cleaning versions)
├── data/
│   ├── safecast_fukushima_box_20261123.csv.gz   (1.63 GB, every column, the box)
│   ├── safecast_fukushima_slim.parquet          (555 MB, 7 columns)
│   ├── safecast_fukushima_clean.parquet         (37.5m rows, part 2 of 01)
│   ├── safecast_route3_flagged.parquet          (USE THIS ONE)
│   ├── dead_blocks.parquet, device_kinds.parquet, device_days_*.parquet   (from 04)
│   └── planA/                                   (from 03)
├── figures/          step3_*, planA/, maps/, route3/
└── results_log.csv   one row per mapping run (04)
```

the raw safecast download (32 GB csv) is NOT on drive, its too big. 01 part 1 downloads it again if ever needed

## key choices (so everyone uses the same)
- t = 0 on **1 jul 2011** --> after I-131 (8 day half-life) had gone
- dose weights on that date: Cs-134 0.715, Cs-137 0.285 (Saito et al. 2012 coefficients, IAEA half-lives)
- keep `qc_flag IN ('ok', 'step_review')`, use `usv_r3` (per tube factor: 334 for LND7317, 120 for the small tubes)
- car data = `source IN ('mobile', 'no_id')` --> main analysis. fixed sensors only as a check
- background 0.04 uSv/h taken off the **square-year median** not each reading (0.03 / 0.06 as robustness)
- near = under 20 km from the plant, far = 20-80 km
- 1 km squares in EPSG:6691 (metres)

## running it
- google colab, free tier is fine but 01 part 4 might need high RAM
- big files get read with **duckdb** not pandas (pandas runs out of memory)
- colab wipes its disk overnight so anything not saved to drive goes
- packages: pandas, numpy, matplotlib, duckdb, statsmodels, scipy, pyproj, pyarrow (all already in colab)

## who did what
- data + cleaning: sahaana + siena
- physics + stats: siena
- maps: sahaana
- context + sources, website: (fill in)

AI (claude) was used as a helper for debugging and some code, logged in the QM log google doc
