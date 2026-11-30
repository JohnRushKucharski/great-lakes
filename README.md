# great_lakes

Case-study tooling built on `hydropattern` for the Great Lakes Framework Study and the
Great Lakes Coastal Resiliency Study. It has three layers:

- **Analysis** (`workflows/analysis/`): **data products** (cleaning, scenario completion,
  figures and gates for the avg (average monthly lake level) and swl (storm water level)
  data) and **data analysis** (statistics that describe those products).
- **Evaluation** (`workflows/evaluation/`): workflows that apply resource rules to those
  data, as **single-resource** (stubs) and **batch-resources** (implemented) runs. Each has
  its own README.
- **Case studies** (`case-studies/`): worked examples using the tooling (Long Tail Point
  overtopping and habitat).

See [`GLOSSARY.md`](./GLOSSARY.md) for the domain vocabulary (**resource**, **resources
sheet**, **config sheet**, **subdirectory structure**) used throughout this document.

## Getting started (Windows)

Follow these steps once to prepare this repository on your computer. The commands below
are for **PowerShell**. To open it in the right folder, open the repository folder in
File Explorer, right-click an empty area, and choose **Open in Terminal**. If you use
Visual Studio Code, you can instead choose **Terminal > New Terminal**. The folder is the
repository root if it contains both `README.md` and `pyproject.toml`.

If you do not have a copy of the repository yet, open the
[GitHub repository](https://github.com/JohnRushKucharski/great-lakes), choose **Code >
Download ZIP**, and extract the ZIP file. You do not need to use Git to download the
repository this way.

### 1. Install uv

`uv` installs the Python tools and packages this repository needs. In PowerShell, copy
and run:

```powershell
winget install --id=astral-sh.uv -e
```

If Windows asks you to confirm, follow the prompt. When the installation finishes, close
PowerShell and open it again so Windows can find `uv`. If `winget` is not available, use
the [official uv installer for Windows](https://docs.astral.sh/uv/getting-started/installation/):

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Close and reopen PowerShell after installing uv. Check that it is available:

```powershell
uv --version
```

PowerShell should print a version number.

### 2. Install this repository's requirements

In PowerShell, go to the repository root as described above, then run:

```powershell
uv sync --group test --group dev
```

This may take several minutes. It creates a private `.venv` folder for this repository's
packages and finds or downloads a compatible Python version; it does not replace your
computer's Python installation. Keep the computer connected to the internet while it
runs. When it finishes, setup is complete. You only need to repeat this command if the
repository's dependencies change.

For development instructions—including cloning the repository, working on a branch,
checking the Python environment, running tests, and opening a pull request—see
[CONTRIBUTING.md](CONTRIBUTING.md).

### If setup does not work

- **`uv` is not recognized as a command:** Close and reopen PowerShell, then try
  `uv --version` again. If it still fails, use the official installer above. On a
  work-managed computer, an installation may be blocked by organization settings; ask
  your IT team for help rather than changing security settings.
- **`uv sync` says it cannot find `pyproject.toml`:** PowerShell is in the wrong folder.
  Open a terminal from the folder that contains `README.md` and `pyproject.toml`, then
  run `uv sync --group test --group dev` again.
- **The install says Git is missing or it cannot download a GitHub dependency:** This
  repository downloads two of its packages from GitHub. Install
  [Git for Windows](https://git-scm.com/download/win), close and reopen PowerShell, and
  repeat the sync command. If the message instead mentions a network or connection
  failure, check your internet connection; a work network may need IT to allow access to
  GitHub and the Python package index.
- **uv cannot find or download a compatible Python version:** Run
  `uv python install 3.12`, then run `uv sync --group test --group dev` again. If the
  download is blocked, ask your IT team about the network restriction.
- **A later `uv run` command fails with “Failed to canonicalize script path”:** Use the
  repository's local Python directly instead. For example, run
  `.\.venv\Scripts\python.exe -m pytest` to run the tests, or
  `.\.venv\Scripts\python.exe workflows/analysis/data-products/avg/scripts/clean.py --help`
  to check a workflow script's options.

## How the pieces fit

```mermaid
flowchart LR
    raw["data/raw<br/>(read-only)"] --> avgp["workflows/analysis/data-products/avg"]
    raw --> swlp["workflows/analysis/data-products/swl"]
    avgp --> avg[("data/avg")]
    swlp --> swl[("data/swl<br/>clean, complete")]
    avg --> swlp
    avg --> avgstat["workflows/analysis/data-analysis/avg-statistics"]
    avg --> aavg["workflows/evaluation/avg/batch-resources"]
    swl --> aswl["workflows/evaluation/swl/batch-resources"]
    avg --> ot["case-studies/long-tail-point/overtopping"]
    swl --> ot
    aswl --> ot
    aavg --> ot
    avgstat --> ot
    avg --> hab["case-studies/long-tail-point/habitat"]
```

avg and swl are separate datasets and are never mixed. Overtopping uses both; habitat uses
avg only. The two case studies share no drafts, memos or scripts. Planned evaluation
workflows (`resources-report`, avg and swl `single-resource`) are stubs. Every
`methods/` note is listed in [`docs/methods-index.md`](docs/methods-index.md); data folders
are described in [`data/README.md`](data/README.md).

## Directory layout

```
├── README.md                  <- this file
├── GLOSSARY.md                <- domain glossary
├── docs/
│   ├── data_pipelines.md         <- end-to-end run order, raw data to outputs
│   ├── methods-index.md          <- every methods/ note, with type and status
│   ├── plans/                    <- reorg_plan.md and the two LTP memo plans
│   └── adr/                      <- decisions already made
├── src/great_lakes/              <- library code (logic lives here; scripts stay thin)
│   ├── batch/                       <- avg.py, swl.py (per-row processing), runner.py (shared
│   │                                   run_batch loop), run_readme.py, assess.py,
│   │                                   template_avg.py, template_swl.py
│   ├── paths.py                     <- Layout: every data/ and workflows/ location
│   ├── cleaning/                    <- avg.py, swl.py (data/raw/ -> data/avg, data/swl/clean)
│   ├── units.py                     <- m<->ft and IGLD85<->NAVD88 conversions (separate steps)
│   ├── lakes.py                     <- lake names, avg filenames, centroid save points
│   ├── ari.py                       <- ARI constants and formatting
│   ├── avg_ari.py                   <- avg ARI response surfaces (Poisson method)
│   ├── avg_figures.py               <- avg mean-level figures (all 5 lakes)
│   ├── avg_stats.py                 <- generic avg statistics (annual maxima, window shares, ...)
│   ├── swl_method_quality.py        <- swl~avg regression and leave-one-out checks
│   ├── avg_scenario_stats.py        <- scenario avg change, persistence, Poisson examples
│   ├── scenario_grid.py             <- shared scenario-grid helpers and drawing
│   ├── swl/                         <- sheets.py, naming.py, contours.py, complete.py (fill +
│   │                                   extrapolate), figures.py, gates.py, effects.py
│   ├── build_dashboard.py            <- builds a self-contained results dashboard (import-only)
│   ├── dashboard_package.py          <- zips the dashboard and the files it links
│   ├── overtopping.py                 <- overtopping-specific memo figures/tables (T1, F4, runup)
│   └── memo/                          <- to_docx.py (Markdown -> .docx), from_docx.py (.docx ->
│                                         Markdown), sync.py (draft vs recovered-draft diff)
├── data/                       <- tracked data (inputs to everything else); see data/README.md
│   ├── raw/                    <- source Excel workbooks (read-only, never edited)
│   ├── avg/                    <- cleaned avg csvs (5 lakes) + figures/<lake>.png
│   └── swl/
│       ├── clean/              <- 5 known scenarios per lake + figures/<lake>.png
│       └── complete/           <- all 17 scenarios per lake + figures/<lake>.png
├── workflows/                  <- each workflow folder has its own README
│   ├── evaluation/                <- applying resource rules to data
│   │   ├── resources-report/         <- stub
│   │   ├── avg/
│   │   │   ├── single-resource/      <- stub
│   │   │   └── batch-resources/      <- batch resource evaluation against avg (hydropattern)
│   │   └── swl/
│   │       ├── single-resource/      <- stub
│   │       └── batch-resources/      <- batch resource evaluation against swl
│   └── analysis/                  <- producing / describing data products
│       ├── data-products/
│       │   ├── avg/   {inputs, scripts, methods, outputs}
│       │   └── swl/   {inputs, scripts, methods, outputs}
│       └── data-analysis/
│           └── avg-statistics/       <- avg ARI response surfaces
│       (each: {scripts, methods, inputs, outputs}; outputs/ is gitignored)
└── case-studies/
    └── long-tail-point/
        ├── overtopping/            <- {inputs, scripts, methods, outputs, deliverables}
        └── habitat/                <- {inputs, scripts, methods, outputs, deliverables}
```

`workflows/**/outputs/` and `case-studies/*/*/outputs/` are
gitignored (regenerable), except the memo figures and `dashboard.html`/`manifest.js` of
the overtopping case study and the figures and reliability tables of the habitat case study.
Everything under `data/` is tracked, including the summary figures. Each README says how
to regenerate its outputs:

| Folder | README |
| --- | --- |
| avg data product | [`workflows/analysis/data-products/avg`](workflows/analysis/data-products/avg/README.md) |
| swl data product | [`workflows/analysis/data-products/swl`](workflows/analysis/data-products/swl/README.md) |
| avg statistics | [`workflows/analysis/data-analysis/avg-statistics`](workflows/analysis/data-analysis/avg-statistics/README.md) |
| avg batch-resources | [`workflows/evaluation/avg/batch-resources`](workflows/evaluation/avg/batch-resources/README.md) |
| swl batch-resources | [`workflows/evaluation/swl/batch-resources`](workflows/evaluation/swl/batch-resources/README.md) |
| avg single-resource (stub) | [`workflows/evaluation/avg/single-resource`](workflows/evaluation/avg/single-resource/README.md) |
| swl single-resource (stub) | [`workflows/evaluation/swl/single-resource`](workflows/evaluation/swl/single-resource/README.md) |
| resources report (stub) | [`workflows/evaluation/resources-report`](workflows/evaluation/resources-report/README.md) |
| Long Tail Point overtopping | [`case-studies/long-tail-point/overtopping`](case-studies/long-tail-point/overtopping/README.md) |
| Long Tail Point habitat | [`case-studies/long-tail-point/habitat`](case-studies/long-tail-point/habitat/README.md) |

## Rebuilding data products

You only need to re-run the data-product scripts if the raw source workbooks in
`data/raw/` change (see each product's README for options such as `--units`/`--datum`):

```powershell
uv run python workflows/analysis/data-products/avg/scripts/clean.py --overwrite
uv run python workflows/analysis/data-products/avg/scripts/plot_figures.py
uv run python workflows/analysis/data-products/swl/scripts/clean.py --overwrite
uv run python workflows/analysis/data-products/swl/scripts/complete.py --overwrite
uv run python workflows/analysis/data-products/swl/scripts/plot_figures.py
```

## Data analysis and evaluation

After the data products are built (see each workflow README for options):

```powershell
uv run python workflows/analysis/data-analysis/avg-statistics/scripts/plot_ari_surfaces.py
uv run python workflows/evaluation/avg/batch-resources/scripts/assess.py --resources my_run.xlsx
uv run python workflows/evaluation/swl/batch-resources/scripts/assess.py --resources my_swl_run.xlsx
```

Without `--resources`, the assess scripts run the blank template in the workflow's
`inputs/templates/`. Copy the template to make your own worksheet; never edit it in place.

## Long Tail Point overtopping

After the data products above are built, run from the repository root:

```powershell
uv run python case-studies/long-tail-point/overtopping/scripts/make_figures.py
uv run python case-studies/long-tail-point/overtopping/scripts/run_assessments.py
uv run python case-studies/long-tail-point/overtopping/scripts/build_dashboard.py
uv run python case-studies/long-tail-point/overtopping/scripts/package_dashboard.py
```

`make_figures.py` regenerates F2-F4, T1-T2, the swl~avg regression and leave-one-out tables
in `outputs/figures/`; `run_assessments.py` runs the two resource worksheets;
`build_dashboard.py` and `package_dashboard.py` build the results dashboard and its zip. The
inputs are `data/avg/michiganhuron_avg.csv`, `data/swl/complete/michigan_swl.xlsx` and the
tracked worksheets in `inputs/`.

The memo is `deliverables/longtailpoint_memo_261030.docx`, edited by hand in Word (the final
text). `build_memo_docx.py` builds a docx from the Markdown draft into `outputs/`;
`sync_draft_from_docx.py` brings the draft back in line with the final docx. See the
[workflow README](case-studies/long-tail-point/overtopping/README.md).

## Long Tail Point habitat

Dead Horse Bay habitat resilience to the avg scenarios (avg only; no swl). From the
repository root:

```powershell
uv run python case-studies/long-tail-point/habitat/scripts/musky_runs.py
uv run python case-studies/long-tail-point/habitat/scripts/pondweed_runs.py
uv run python case-studies/long-tail-point/habitat/scripts/figure_lake_movement.py
```

The run scripts need `hydropattern` 0.3 or later, which the pin satisfies; the figure scripts (F1, F3-F9) are
listed in the [workflow README](case-studies/long-tail-point/habitat/README.md), which also
covers the reliability tables, memo build and sync. The inputs are
`data/avg/michiganhuron_avg.csv` and the tracked files in `inputs/`; the memo is
`deliverables/LTP_habitat_resilience_memo-261112.docx`, edited by hand in Word.

