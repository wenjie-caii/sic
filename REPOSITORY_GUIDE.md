# SiC FTIR Thickness Inversion: Research Repository Guide

## Research question

This repository studies thickness inversion for silicon-carbide epitaxial
layers from Fourier-transform infrared (FTIR) reflectance spectra.  It compares
frequency-domain initialization, dispersion-aware estimation, and
transfer-matrix-method (TMM) full-spectrum fitting, including multi-angle
calibration and robustness checks.

## Start here

| Purpose | Entry point |
| --- | --- |
| Project summary and current result | `README.md` |
| Research context, decisions, and limits | `docs/Overview.md`, `docs/Decision Log.md`, `docs/Status.md` |
| Scripts and recorded experiment outputs | `src/`, `experiments/` |
| Final bilingual manuscript package | `deliverables/SiC_FTIR_Thickness_Paper_Integrated_2026-08-15/` |
| Earlier final paper package | [archived July manuscript](https://github.com/wenjie-caii/sic/tree/archive/pre-cleanup-20261130/deliverables/final_research_paper_2026-07-07) |

## Main result and its scope

The final evidence audit and integrated August manuscript support an epitaxial-layer thickness of **7.4–7.6 μm**, with **7.465 μm** as the constrained Dong/TMM model representative, not an independently certified truth. See [final evidence audit](experiments/final_evidence_audit_summary.md). The earlier guide's 6.9 μm estimate is not the final reported result. This edit reconciles documentation; it is not a new numerical experiment.

## Reproducibility structure

- `src/` contains the inversion and forward-model code.
- `experiments/` retains compact outputs, sensitivity analyses, and figures.
- `deliverables/` contains manuscript source and publication
  figures.
- `docs/` records methods, handoff context, and evidence decisions.

## Reproduction caveat

Historical scripts and notes may expect the original Sources/Code/Experiments directory layout. Runtime tests were not performed during this cleanup.

## Data policy

The measured FTIR source files are not redistributed where they are large,
instrument-specific, or originate from a supplied competition/research
attachment.  The repository retains the processing code, frozen experiment
outputs, figure-generation path, and manuscripts so that the analysis can be
audited.  See `DATA_AVAILABILITY.md`.
