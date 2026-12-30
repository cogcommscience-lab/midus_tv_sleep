# midus_tv_sleep

Analysis code for Kee, Huskey, & Blozis, a preregistered study of whether
daily TV viewing predicts that night's sleep duration in adults, using
daily diary data from three MIDUS samples: MIDUS 2, MIDUS 3, and the MIDUS
Refresher 1.

- **Preregistration:** <https://osf.io/a42dg/overview>
- **Preprint:** coming soon

## What's here

```
data/                     where the ICPSR data files go (not included; see below)
scripts/
├── midus_2/              MIDUS 2
├── midus_3/              MIDUS 3
├── midus_refresher/      MIDUS Refresher 1
├── cross_wave/           analyses that combine waves
├── paper_tables/         values reported in the manuscript's tables
└── paper_figures/        manuscript figures (script and figures/)
```

Each script is an R Markdown file (`.Rmd`), posted alongside its knitted
output (`.html`), so you can read the code and results without running
anything. In each wave folder:

- `*_data_structuring`: builds the analysis datasets from the ICPSR files,
  including the subsamples used by the supplementary analyses.
- `*_modeling_fulltime_standard`: the primary, preregistered analysis
  (full-time, standard-shift workers; RQ1 and RQ2).

The supplementary analyses rerun the same models with one change each:

| Script | Change | Samples |
|---|---|---|
| `*_modeling_no_health_conditions` | Excludes participants reporting a head injury, a neurological disorder, or a chronic sleep problem (partly preregistered: secondary analysis 3 names brain injury) | all three |
| `*_modeling_fulltime_standard_firstday` | Adds a first-diary-day indicator | all three |
| `*_modeling_tv_watchers` | Keeps only diary days with TV viewing | all three |
| `*_modeling_no_sibtwin` | Excludes the sibling and twin subsamples | MIDUS 2, MIDUS 3 |
| `*_modeling_one_per_family` | Keeps one randomly selected participant per family | MIDUS 2, MIDUS 3 |

Apart from the brain injury criterion (preregistered secondary analysis
3), the supplementary analyses were not preregistered.

Each `*_modeling_fulltime_standard` script also includes three analyses
that were not preregistered: Model 2b refit with log-transformed TV
(log1p), 10-fold cross-validation alongside LOO (because many
observations had Pareto k > 0.7), and Model 2b refit with missing TV
values imputed within the model (`mi()`).

In `cross_wave/`:

- `Model3_stability_m2_m3`: cross-wave stability of each person's average
  sleep and day-to-day sleep variability, for participants eligible at both
  MIDUS 2 and MIDUS 3 (preregistered; RQ3).
- `Model3_stability_m2_m3_all_available`: the same models using everyone
  eligible at either wave (supplement).
- `Model3_cohort_m2_mr`: cohort comparison of MIDUS 2 and MIDUS Refresher 1,
  comparing average sleep and between-person variances in average sleep and
  day-to-day sleep variability, shared vs. cohort-specific (preregistered;
  RQ3).
- `Model4_cross_cohort`: cross-cohort comparisons of the TV–sleep
  association (preregistered; RQ4).
- `Reliability_sleep_tv`: ICCs and the reliability of each participant's
  mean sleep duration and mean TV viewing across the diary week, in each
  sample (not preregistered). Uses the saved sleep Model 1b fits.

The figure script is a plain R script (`paper_figures.R`); its outputs
(PDF and PNG figures) are in `paper_figures/figures/`.

## Data

MIDUS data are distributed by ICPSR and can't be redistributed, so this
repository contains no raw data, analysis datasets, or fitted models. To
reproduce the analyses, download the R (`.rda`) versions of these files
from ICPSR and put them in `data/`:

| Sample | ICPSR study | File |
|---|---|---|
| MIDUS 2 survey | [04652 v8](https://doi.org/10.3886/ICPSR04652.v8) | `04652-0001-Data.rda` |
| MIDUS 2 daily diary | [26841 v2](https://doi.org/10.3886/ICPSR26841.v2) | `26841-0001-Data.rda` |
| MIDUS 2 Milwaukee (restricted use) | [22840 v7](https://doi.org/10.3886/ICPSR22840.v7) | `22840-0001-Data-REST.rda` |
| MIDUS 3 survey | [36346 v7](https://doi.org/10.3886/ICPSR36346.v7) | `36346-0001-Data.rda` |
| MIDUS 3 daily diary | [38529 v1](https://doi.org/10.3886/ICPSR38529.v1) | `38529-0001-Data.rda` |
| MIDUS 3 Milwaukee (restricted use) | [37120 v5](https://doi.org/10.3886/ICPSR37120.v5) | `37120-0001-Data-REST.rda` |
| MIDUS Refresher 1 survey | [36532 v4](https://doi.org/10.3886/ICPSR36532.v4) | `36532-0001-Data.rda` |
| MIDUS Refresher 1 daily diary | [37083 v2](https://doi.org/10.3886/ICPSR37083.v2) | `37083-0001-Data.rda` |

The restricted-use Milwaukee files require an ICPSR restricted-data
agreement. They supply three health variables for Milwaukee participants;
without them the scripts still run, and only the sample that excludes
participants with those health conditions changes.

## Running the code

Knit the scripts in R (models use `brms`). All paths are relative to each
script's folder, so nothing needs editing.

1. Knit each wave's `*_data_structuring.Rmd` first.
2. Then knit that wave's modeling scripts, and then the `cross_wave/`
   scripts. Knit `Model3_stability_m2_m3.Rmd` before
   `Model3_stability_m2_m3_all_available.Rmd`, which compares its estimates
   with the panel-only fits when they exist.
3. Knit `paper_tables/paper_tables.Rmd` (needs only step 1).
4. Run `paper_figures/paper_figures.R` from its folder
   (`Rscript paper_figures.R`). It reads the fitted models from step 2.

Fitted models are cached next to the scripts, so re-knitting reloads them
instead of refitting. A first run of a modeling script can take several
hours. R and package versions are listed at the end of each HTML (for the
figures, in `paper_figures/figures/session_info.txt`).

## License

See [LICENSE](LICENSE).
