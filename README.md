# Antimicrobial Susceptibility Analysis Toolkit

Python package (`cmp`) for short-time-course phenotypic antimicrobial susceptibility modeling, isolate-grouped validation, and minimum inhibitory concentration (MIC) endpoint derivation.

Release 1.0 ships with bundled demonstration datasets, precomputed ensemble predictions, and reference evaluation tables.

## Methodological overview

- **Multi-tower block-attention ensemble**: Encodes paired 8-point kinetic trajectories (30 to 135 min, baseline-centered at 15 min intervals) with 1D convolutional towers and discrete experimental conditions (bacterial species, antimicrobial agent or combination, and dilution concentration) with two-layer MLPs, fused through two-head scaled dot-product attention across five random seeds.
- **Isolate-grouped validation**: Partitions development data with five-fold outer `StratifiedGroupKFold` and nested grouped early stopping so all wells from an isolate stay within a single split; time-series standardization is fitted strictly on optimizer partitions to prevent leakage.
- **MIC endpoint derivation and off-scale comparison**: Translates binary per-well growth calls at a fixed 0.5 threshold into dilution-series MIC endpoints under replicate-consensus or triplicate-majority rules, flags non-reportable series (such as failed controls or discordant replicates), and evaluates exact and essential agreement across censored (`<=`, `>`, `>=`) reference qualifiers.

## Package layout (`src/cmp/`)

| Module | Responsibility |
| --- | --- |
| `schema.py`, `feature_schema.yaml`, `dataset.py` | Declarative column-to-block mapping, input validation, and NumPy block containers (`CMPArrays`) |
| `representations.py`, `scaling.py` | Within-well baseline centering, finite differences, and training-partition standardization |
| `models/multitower.py`, `torch_data.py` | Block-specific 1D CNN and MLP encoders, multi-head block attention fusion, and PyTorch dataset wrappers |
| `training.py`, `retrain.py` | Grouped early-stopping optimization, 30-member ensemble fitting (25 cross-validation + 5 final models), and environment checks |
| `mic_rules.py`, `evaluation.py`, `reproduce.py` | Classification metrics, dilution-series MIC rules, off-scale log2 comparisons, and the `ast-reproduce` CLI |

## Installation and reproduction

Requires Python 3.12 or later. Install from a local checkout and regenerate the evaluation tables from the saved ensemble scores:

```sh
python -m pip install .
ast-reproduce --mode saved --output outputs/demo
```

Or install the standalone wheel from [Release 1.0](https://github.com/yzdeng1417/ast-analysis-toolkit/releases/tag/1.0):

```sh
python -m pip install ast_analysis_toolkit-1.0-py3-none-any.whl
ast-reproduce --mode saved --output outputs/demo
```

Specify a non-existing `--output` directory for each run. Saved mode reproduces the files in [`tables/`](tables/):

| Output file | Contents |
| --- | --- |
| `classification.tsv` | Per-cohort binary growth classification metrics across all, drug-exposed, and no-drug control wells |
| `mic_series.tsv` | Derived MIC endpoints, quality flags, and log2 / essential-agreement comparisons per dilution series |
| `mic_counts.tsv`, `summary.json` | Cohort-level counts of total, reportable, evaluated, exact, and essential-agreement series |
| `provenance.json` | Execution mode, score source, and SHA-256 checksums of demonstration inputs |

## Retraining from scratch

CPU retraining requires PyTorch in addition to the core dependencies:

```sh
python -m pip install -r requirements-train.txt
python -m pip install .
ast-reproduce --mode train --output outputs/trained-demo
```

Training fits five seeded models per outer fold (25 models) for out-of-fold development predictions and five seeded final models on the full development cohort for held-out evaluation predictions, writing checkpoints (`models/*.pt`), per-epoch histories, `fit_summary.tsv`, and recalculated result tables.

If the active Python or package versions differ from the reference environment recorded in [`protocol.json`](src/cmp/data/demo/protocol.json), `ast-reproduce --mode train` emits a `RuntimeWarning` noting potential floating-point variation and proceeds. Pass `--strict-env` to require exact matching against the pinned versions in [`requirements-train.txt`](requirements-train.txt) (Python 3.12.11).

## Repository resources

| Path | Description |
| --- | --- |
| [`src/cmp/data/demo/`](src/cmp/data/demo/) | Demonstration feature matrices, split assignments, dilution-series links, saved scores, and relational schema notes |
| [`tables/`](tables/) | Reference classification, MIC endpoint, training summary, and provenance outputs |
| [`templates/interlaboratory-data-collection/`](templates/interlaboratory-data-collection/) | Blank multi-sheet workbook and field specifications for multi-center assay and reference recording |
| [`tests/test_demo.py`](tests/test_demo.py) | Integration tests covering schema alignment, grouped split invariants, MIC derivation, and saved-mode parity |

## License

Code, software documentation, and the blank data collection workbook are distributed under the [MIT License](LICENSE). Demonstration inputs, saved predictions, and result tables in `src/cmp/data/demo/` and `tables/` are distributed under [CC BY 4.0](licenses/CC-BY-4.0.txt); credit **yzdeng1417 and contributors** and indicate any modifications as detailed in [DATA-USE.md](DATA-USE.md). Third-party dependencies retain their respective licenses.
