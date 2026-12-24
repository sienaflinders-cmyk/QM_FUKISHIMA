# QM_FUKISHIMA
Notebooks created for our Fukushima-Daichi research project 
**The research can be found at:** https://11snarasinghe2.wixsite.com/website

## Beyond decay: how Fukushima’s radiation fell, 2011 to 2025
BASC0005 quantitative methods 2, UCL, group project

question --> Since 2011, has radiation along roads around Fukushima fallen faster than radioactive decay alone predicts, and was this extra fall larger closer to the power plant?

## Fukushima Daiichi, Hypotheses
- ⁠H0 Decay only → “Radiation fell exactly as caesium decay predicts.” Rejected.
- ⁠H1 --> supported for roads that started at least 0.2 µSv/h above background: ~1%/yr extra (far), ~2%/yr (near) from 2013 on average, most of it before mid 2016. far roads are positive in 23/25 runs and statistically clear in 19 (7 of the 13 that start in 2013). at a background of 0.03 the far result almost disappears
- ⁠H2 --> partly supported. at the same start dose, roads within 20 km fell ~10% further below decay than 20-80 km on average. only 10 blocks hold near squares, so a stricter test gives p of about 0.06-0.07 (0.25 for the year by year test without 2022) --> suggestive, not proven. we also find a gap between 20-35 and 35-80 km, so its not specific to the 20 km line
## the notebooks
run them in order. 01 only ever needs running once, after that each one just loads files from drive (will need access to QM_FUKISHIMA shared google drive)

| | notebook | what it does | makes |
|---|---|---|---|
| 01 | `01_get_data` | download safecast, cut to the fukushima box, clean (sahaana), zeros, quality control (route 3: tube register, per tube conversion, flags) | `safecast_fukushima_slim.parquet`, `safecast_fukushima_clean.parquet`, `safecast_route3_flagged.parquet` |
| 02 | `02_physics_benchmark` | the physics only counterfactual (Cs-134 + Cs-137 decay from 1 jul 2011) + first look at real data vs physics | benchmark + step 3 figures |
| 03 | `03_main_model` | plan A --> square fixed effects model of dose / physics over time, near vs far at the same start dose, robustness grid (25 runs), feedback fixes | `data/planA/` tables, `figures/planA/` |
| 04 | `04_figures` | list of every figure + where its made, then sahaanas mapping notebook (dead periods, square-year table, all the maps) | `figures/maps/` |

02 and 03 only need the flagged file from 01. run 03 before 04, because 04 also uses the square tags and town borders that 03 makes

## where the data lives
everything is in the shared google drive folder **QM2 Fukushima project** every notebook mounts drive and uses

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
- google colab, some have pretty slow cells 
- big files get read with **duckdb** not pandas (pandas runs out of memory)
- colab wipes its disk overnight so anything not saved to drive goes (data/figures in seperate folders within shared drive)
- packages: pandas, numpy, matplotlib, duckdb, statsmodels, scipy, pyproj, pyarrow (all already in colab)


## what we found (short version, numbers in 03)
- H1 --> yes, dose along roads fell faster than caesium decay alone: ~1%/yr extra (far), ~2%/yr (near) from 2013, and much faster before mid 2016 (6-9%/yr). direction holds in 19/25 robustness runs, size depends on the background we take off
- biggest + most robust result --> squares that started higher fell faster (all 25 runs)
- H2 --> at the same start dose, roads within 20 km fell ~10% further below physics than 20-80 km. survives leaving out each block, plume controls and a higher background. BUT the same thing shows up between 20-35 and 35-80 km --> its a gradient towards the plant, not a 20 km step. cleanup timing fits but isn't conclusive
- fixed sensors --> as a group they fell slower than decay after 2015 (0.75 of the 2015 level by 2026, decay predicts 0.46). that line mixes different sensors in different years, so we dont test H1 with it, but it doesnt back H1 up either
- safe return --> 3.8 µSv/h: every road square already under. 0.23 µSv/h: the hottest squares get there ~2028-2032 if the post-2016 trend carries on, decades later if its decay only

## what changed after the presentation feedback (15 dec)
| feedback | what we did | where |
|---|---|---|
| distance tangled with the NW plume | 5 plume runs (sector control, sector dropped, wide quarter, real cleanup area) | 03 10e |
| get cleanup timing / location | MOE cleanup finish dates per town --> event study + town table | 03 10e-0b, 10f, 10g |
| swap the t-test for obs/predicted over time | year-by-year diff-in-diff vs 2013 at the same start dose | 03 10a, 10b, 10c |
| safe return needs uncertainty | 1000 coefficient draws + backgrounds 0.03/0.04/0.06 + physics-only scenario, 0.18 road check | 03 10d |
| timeline + who does what | this section + the QM log | README, QM log |
extra checks before sign-off --> leave one block out, common support, placebo, background 0.06 (03 10h, C2)

## who did what
- data download + cleaning (01) --> Sahaana + Siena
- zeros investigation + route 3 quality control (01) --> Siena + Sahaana
- physics benchmark (02) --> Siena
- main model, robustness, event study, safe return, sign-off checks (03) --> Siena
- plume + cleanup fixes (03 10e-10g) --> Sahaana
- mapping + all maps (04) --> Sahaana
- literature review  --> Ella, Sandali
- website design --> Sandali, Siena 
- write up ---> Sahaana, Siena, Sandali, Maya
- research/sources--> Siena, Sandali, Maya, Ella

full log --> we kept a shared log on google drive as we worked (the QM log), the summary is on our website under project journey

## how we used AI
we used claude (anthropic) throughout, on purpose and carefully

- **what for** --> it wrote a lot of the code (mostly the main model in 03), explained methods + errors, suggested checks, and helped draft text and references
- **what we did** --> ran everything on the real data, made the final cleaning choices, decided what to test and what we could claim
- **how we kept it honest** --> tested the main model code on made up data with a known answer first, reported all 25 versions of the model, and used our profs feedback + published studies as outside checks

where questioning it changed the project:
- it said to delete the 1.6 million zeros --> we asked why they were there first --> found broken sensors, so we flag bad readings instead of deleting them
- it called the near-plant result a "one-off extra drop" --> we asked for an audit + ran a placebo test --> similar gap further out, so 20 km isnt a special line
- it said nobody had published a decay-only curve --> we asked it to check again --> wrong, mikami et al. (2019) had

AI bias we watched for: it can overstate results, agree with you too easily and get sources wrong. it also cant properly mark its own work
