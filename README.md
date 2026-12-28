# Sound in Drama

Data and code to reproduce the results of the article

> Guhr, S., Pagel, J. & Reiter, N., (2027). “What Does Drama Sound Like? Sound Analysis of GerDraCor”, Journal of Computational Literary Studies 6(2). doi: [10.48694/jcls.3605](https://doi.org/10.48694/jcls.3605)

An earlier version appeared in the conference reader of the Second Workshop on Computational Drama Analysis at the DraCor Summit 2025, doi: [10.5281/zenodo.16814034](https://doi.org/10.5281/zenodo.16814034).

## Contents

```
├── code/
│   ├── 01_augment_stage_directions.py        insert sagt/sagen into elliptical stage directions
│   ├── 02_postprocessing.ipynb               clean raw predictions
│   ├── 03_evaluation.ipynb                   score predictions against the gold standard
│   ├── 04_reverse_augmentation.py            remove the inserted verbs
│   ├── 05_sound_event_density.ipynb          sound event density, trends, authors, literary movements
│   └── 06_stage_direction_correlation.ipynb  sound event density and stage direction density
├── data/
│   ├── gold_original/                        12 annotated plays, non-augmented (1,747 sound events)
│   ├── gold_augmented/                       the same 12 plays, augmented (1,828 sound events)
│   ├── training_prose/                       sound-annotated prose texts (Guhr 2026)
│   ├── corpus_predictions/                   650 GerDraCor plays with predicted sound events, post-processed
│   ├── metadata/                             GerDraCor metadata, genres, stage counts, fold split
│   └── frequent_false_positives.txt          phrase list used in 02
├── evaluation/
│   ├── predictions/                          raw and post-processed predictions for the 12 plays, by experiment
│   └── scores/                               scores reported in the article, by experiment
└── figures_interactive/                      interactive density plots (HTML, open in any browser)
```

Sound events are encoded with the inline tags `<character_sound>` and `<ambient_sound>`.

## Installation

Requires Python 3.10 or newer. The tested package versions are listed in `requirements-lock.txt`.

```bash
pip install -r requirements.txt
python -m spacy download de_core_news_sm
python -m nltk.downloader punkt_tab
```

## Reproducing the results

Please run all files from inside `code/`. New results are written to `output/`, and the archived data remain unchanged.

| Result in the article | Run |
|---|---|
| Evaluation tables | `03`, once per `CONFIG` and `STAGE` (set in the configuration cell) |
| Effect of post-processing | `02`, then compare with `evaluation/predictions/<CONFIG>/postprocessed` |
| Sound event density over time, correlation with text length and number of speakers, authors, literary movements | `05` |
| Correlation with stage direction density, density by period, correlation matrix | `05`, then `06` |

The experiment names follow the article. `Exp_0_prime` to `Exp_4_prime` stand for Exp. 0' to Exp. 4'. Experiments trained and tested on original plays (`Prose_only_original`, `Exp_0`, `Exp_1`) are scored against `gold_original`, all others against `gold_augmented`. In each fold, four plays are held out (see `data/metadata/folds.csv`), and the model is trained on the remaining eight plays and the respective number of prose texts.

## Scope and limitations

- The models were fine-tuned and applied in the NEISS NTEE environment. The model files are not included, and reproduction therefore starts from the archived predictions.
- For Exp. 0, the scores are archived without the underlying predictions.
- The augmented texts in this repository are the versions used in the experiments. Running `01` again yields slightly different insertions.
- `frequent_false_positives.txt` was completed for this release by comparing raw and post-processed predictions. With this list, `02` reproduces 95 of the 96 archived post-processed files exactly.
- Gamma is estimated by random sampling, so reruns can deviate by about 0.01 from the archived scores.
- Notebook `05` counts each distinct wording of a sound event once per play.
- Predictions are available for 650 of the 731 plays in GerDraCor at commit [`4ae2f85`](https://github.com/dracor-org/gerdracor/tree/4ae2f85bded0dd9586ee24db44204dbdc7d2f86f/tei) (June 11, 2025). The remaining 81 plays are listed in `data/metadata/plays_without_predictions.txt`. The metadata table was retrieved later and lists 768 plays.
- The augmentation changes whitespace and line breaks, so the annotated plays are not byte-identical to the GerDraCor source.

## License

This repository is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The GerDraCor source files are released under CC0 1.0. Their TEI headers additionally name the license of the underlying digital source, in most cases CC BY 3.0 DE and in two cases (`collin-coriolan.xml`, `kotzebue-der-schutzgeist.xml`) CC BY-NC 3.0 DE.

## Use of AI tools

The large language model systema Claude Sonnet 4.6 and Opus 5.6 (Anthropic) were used to assist with code development and with the preparation of this repository for archiving (restructuring files, adapting file paths, and completing the documentation for simplified reuse). The author takes full responsibility for the content of this repository.

## Funding

This project was partly funded through the DFG SPP 2207 Computational Literary Studies (CLS) Young Researcher Visiting Programme for Svenja Guhr's stay at the University of Cologne, Department of Digital Humanities, between March and July 2025.
