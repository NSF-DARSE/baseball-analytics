# pitching workflow

Python code for the paper *A reproducible component-based framework for evaluating pitching
performance in collegiate baseball*. The workflow builds pitch-level run values, computes
Stuff+ and Location+ scores for four-seam fastballs, and evaluates pitcher-season reliability
and associations with next-season performance.

The reported analysis uses licensed TrackMan game files. Reproducing the paper's results
requires authorized access to the same data snapshot. The software license
applies to the code. TrackMan access and sharing are governed by the data agreement.

## Repository layout

```text
pitching-workflow/
├── README.md
├── environment.yml
├── .gitignore
├── preprocessing/
│   ├── Helpers.py
│   ├── generate_gamestate_summary.py
│   └── target_and_calculated_pipeline.py
├── analysis/
│   ├── fair_criterion.py
│   ├── league_strength.py
│   ├── variance_components.py
│   ├── reliability_curves.py
│   ├── 01_fair_criterion_anchors.py
│   ├── 02_location_gate.py
│   ├── 03_location_plus.py
│   ├── 04_reliability_decomposition.py
│   └── 05_reliability_vs_sample_size.py
└── notebooks/
    ├── Plots.ipynb
    └── rcparams.py
```

| File | Role |
| --- | --- |
| `preprocessing/Helpers.py` | Resolves game-file revisions and reconstructs pitch game states. |
| `preprocessing/generate_gamestate_summary.py` | Estimates pooled run expectancy by pre-pitch game state. The supplied copy exposes a callable function. |
| `preprocessing/target_and_calculated_pipeline.py` | Applies the shared run-expectancy table and writes the pitch-level CSV used by the analyses. |
| `analysis/fair_criterion.py` | Shared data loading, run-value adjustments, Stuff+ regression, Location+ lookup, and aggregation helpers. |
| `analysis/01_fair_criterion_anchors.py` | Produces the criterion reliability comparison and writes the pitch caches. |
| `analysis/02_location_gate.py` | Optional year-to-year diagnostic for plate-location traits. Its pooled map is for that diagnostic. |
| `analysis/03_location_plus.py` | Evaluates a training-season Location+ map and reports a sequence of predictor blends and paired comparisons. |
| `analysis/12_reliability_decomposition.py` | Uses two overlapping pair caches to estimate three-season variance components. |
| `analysis/13_reliability_vs_sample_size.py` | Writes pitch-count curve data and related tables. Include this analysis in the paper release if the paper reports it. |
| `notebooks/PLotsRerun.ipynb` | Generates the paper figures and additional comparisons, including the Stuff+ feature ablation. |

## Environment

From the repository root, run:

```bash
conda env create -f environment.yml
conda activate pitching-workflow
python -m ipykernel install --user --name pitching-workflow --display-name "Python (pitching-workflow)"
```
The plotting helper enables Matplotlib's external LaTeX rendering by default. Install a working system TeX setup
for PDF figures and check that `latex` is available on your PATH.

## Regenerate the analysis

Run the shell commands from the repository root. Use a fresh work directory for each new input
snapshot because a valid cache can be reused without checking whether the source CSV changed.

### 1. Set the input and output locations

```bash
export TRACKMAN_ROOT="/absolute/path/to/trackman-snapshot"
export PAPER_WORK="/absolute/path/to/paper-work"
export STUFFPLUS_WORKDIR="$PAPER_WORK"
export STUFFPLUS_DATA="$PAPER_WORK/Final_Target_Calc_2024_2026.csv"
export STUFFPLUS_ADJ_METHOD=global
unset STUFFPLUS_LEVEL
mkdir -p "$PAPER_WORK"
```

The game-file resolver expects `TRACKMAN_ROOT/<fetch-year>/<month>/<day>/CSV/<game>.csv`.
It keeps the newest available copy of each eligible game filename and interprets a leading
`YYYYMMDD` in the filename as the game date. The run-expectancy builder pools every eligible
game under the input root. Use the intended 2024–2026 reference snapshot, including any
revisions used in the study, and record its identifier with the paper release.

### 2. Build the run-expectancy table and pitch-level CSV

Use the callable entry point for the supplied summary script. This writes a fixed output
filename instead of selecting among timestamped files.

```bash
PYTHONPATH="$PWD/preprocessing" python - "$TRACKMAN_ROOT" "$PAPER_WORK" <<'PY'
import sys
from pathlib import Path
from tempfile import TemporaryDirectory

from generate_gamestate_summary import build_gamestate_summary_all_years

data_root, workdir = sys.argv[1:]
with TemporaryDirectory(dir=workdir) as temp_dir:
    summary = build_gamestate_summary_all_years(data_root, temp_dir)
    if summary.empty:
        raise SystemExit("No game states were produced. Check the TrackMan snapshot.")
    output = next(Path(temp_dir).glob("GameState_Summary_*.csv"))
    output.replace(Path(workdir) / "game_state_2024_2026.csv")
PY

python preprocessing/target_and_calculated_pipeline.py \
  --base-path "$TRACKMAN_ROOT" --years 2024,2025,2026 \
  --summary-path "$PAPER_WORK/game_state_2024_2026.csv" \
  --out-dir "$PAPER_WORK" --out-name Final_Target_Calc_2024_2026.csv
```

### 3. Run the paired-season analyses

```bash
python analysis/01_fair_criterion_anchors.py --years 2024,2025
python analysis/01_fair_criterion_anchors.py --years 2025,2026
python analysis/03_location_plus.py --years 2024,2025

# Optional pooled-map diagnostic
python analysis/02_location_gate.py --years 2024,2025
```
