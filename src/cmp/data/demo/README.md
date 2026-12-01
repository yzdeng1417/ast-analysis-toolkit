# Demonstration inputs

Bundled demonstration tables and protocol metadata used by `ast-reproduce`. See [DATA-USE.md](../../../../DATA-USE.md) for licensing and attribution terms.

| File | Contents |
| --- | --- |
| `development.tsv`, `evaluation.tsv` | Paired 8-point time-series channels, one-hot experimental conditions, and binary `growth` labels |
| `wells.tsv` | Per-well metadata (`row_id`, `cohort`, `row_index0`, `group_id`, `species`, `drug_context`, `concentration`, `growth`) |
| `split_manifest.tsv` | Grouped `optimizer`, `early_stop`, and `outer_validation` role assignments across outer folds and ensemble seeds |
| `series.tsv` | Concentration-series keys (`cohort`, `group_id`, `drug_context`) and reference MIC qualifiers/values |
| `series_wells.tsv` | Many-to-many mapping between `row_id` wells (including shared no-drug controls) and concentration series |
| `scores.tsv` | Precomputed five-seed ensemble growth probabilities (`arm = full`) |
| `protocol.json` | Model hyperparameters, grouped cross-validation settings, classification threshold, and reference training environment |
| `prediction_provenance.json` | Input and score SHA-256 checksums for the bundled ensemble predictions |

## Relational keys and cohort conventions

- `row_index0` gives the zero-based row position of each well inside its cohort feature matrix (`development.tsv` or `evaluation.tsv`).
- `row_id` uniquely identifies each well across cohorts and joins `wells.tsv`, `scores.tsv`, and `series_wells.tsv`.
- Shared no-drug control wells (`concentration = 0`) appear once per isolate or specimen in well-level classification metrics and can link to multiple antimicrobial series for the same group in `series_wells.tsv`.
- `Example_Strain_*` denotes isolate groups in the `development` cohort (evaluated with `replicate_consensus`), and `Example_Specimen_*` denotes specimen groups in the `evaluation` cohort (evaluated with `triplicate_majority`). See [`mic_rules.py`](../../mic_rules.py) for endpoint derivation and off-scale comparison definitions.
- Combination regimens join component codes with `+`. Concentrations and comparison endpoints are recorded in discrete dilution steps (µg/mL); blank reference fields indicate that no comparator MIC is available.
