# TSSM-FCABP Experiment — Quickstart

Computational scripts and simulation utilities for the **Thermodynamic State-Space Model (TSSM)** and the **Forced-Choice Asymmetric Betting Paradigm (FCABP)**, developed by **Benjamin Ruby**.

## Overview

This repository explores how bounded metabolic reserves, executive cost load ($C$), and precision weighting ($\gamma(C)$) shape belief commitment, withholding, and phase transitions across sequential choices and social/epistemic settings.

- **Research Hub & Interactive Explorer:** [benjaminruby.com](https://benjaminruby.com/)
- **ORCID:** [0009-0005-4568-8800](https://orcid.org/0009-0005-4568-8800)
- **PhilPeople:** [philpeople.org/profiles/ben-ruby](https://philpeople.org/profiles/ben-ruby)

## Related Preprints & Releases

- **TSSM-FCABP Software Release (v1.1.6):** DOI `10.5281/zenodo.24433514` ([Zenodo Record](https://zenodo.org/records/24448288))
- **TSSM Core Solver (v0.2.0):** DOI `10.5281/zenodo.24347540` ([Zenodo Record](https://zenodo.org/records/24412993))
- **Metabolic Phase Collapse in High-Stakes Sequential Judgment:** DOI `10.5281/zenodo.24541911` ([Zenodo Record](https://zenodo.org/records/24541912))
- **The Agnostic's Wager:** DOI `10.6084/m9.figshare.35147710` ([Figshare](https://doi.org/10.6084/m9.figshare.35147710))

## Quickstart (60 Seconds)

1. **Clone the repository and enter the project directory:**
   ```bash
   git clone https://github.com/benrubixcubed/tssm-fcabp-experiment.git
   cd tssm-fcabp-experiment
   ```

2. **Create and activate a clean Python environment (recommended):**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. **Install dependencies (if a `requirements.txt` or `pyproject.toml` is present):**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the repository's entry script or test suite:**
   Check the repository root for the main simulation script or notebook (for example, `python3 main.py` or `pytest`), and inspect any generated output files or summary metrics in the working directory.

## Core Model Intuition

In the precision-cost formulation explored across the TSSM work:

$$\gamma(C) = \frac{1}{1 + \exp\big(\lambda (C - C_{\text{crit}})\big)}$$

- **$C$**: Accumulated executive / metabolic cost load.
- **$C_{\text{crit}}$**: Critical threshold where precision transitions through $\gamma = 0.50$.
- **$\lambda$**: Steepness of the transition across cost regimes.

You can test parameter regimes interactively in the browser on [benjaminruby.com/#interactive](https://benjaminruby.com/#interactive).

## Feedback, Critiques & Collaboration

Questions about model assumptions, parameter regimes, empirical/EEG-fMRI/behavioral paradigms, or simulation extensions are welcome via GitHub issues, [PhilPeople](https://philpeople.org/profiles/ben-ruby), or [benjaminruby.com](https://benjaminruby.com/).
