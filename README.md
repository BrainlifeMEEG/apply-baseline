<h1 align="center">Apply Baseline Correction</h1>

<p align="center">
  Applies baseline correction to epoched MEG/EEG data with MNE-Python Epochs.apply_baseline over a tmin-tmax window and saves the corrected epochs.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.744"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.744-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Applies baseline correction to epoched MEG/EEG data with MNE-Python Epochs.apply_baseline over a tmin-tmax window and saves the corrected epochs.**

For each channel and epoch, subtracts the mean signal over the baseline window [`tmin`, `tmax`] (seconds relative to the epoch time 0) using `mne.Epochs.apply_baseline`, and saves the result as `out_dir/meg-epo.fif`. Use it after epoching, before averaging or time-frequency analyses. `tmin` and `tmax` are required, `tmin` must be smaller than `tmax`, and the window must lie within the epoch time range. The App also writes a `product.json` with a success or error message.

| | |
|---|---|
| **Inputs** | `neuro/meeg/mne/epochs` |
| **Outputs** | `neuro/meeg/mne/epochs` |
| **Container** | `brainlifemeeg/mne:1.12.1` |
| **Resources** | 1 CPU · 10 GB memory · 0.5 h walltime |
| **Run it** | [doi.org/10.25663/brainlife.app.744](https://doi.org/10.25663/brainlife.app.744) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `epochs` | `neuro/meeg/mne/epochs` | yes | Epoched MEG/EEG data in MNE format (`-epo.fif`). |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `neuro/meeg/mne/epochs` | Baseline-corrected epochs (`meg-epo.fif`). |

<details>
<summary><b>Parameters</b> (2)</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| `tmin` | number | `required` | Start time (s), relative to epoch time 0, of the baseline window. |
| `tmax` | number | `required` | End time (s), relative to epoch time 0, of the baseline window (must be greater than `tmin`). |

</details>

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

Open the App at [doi.org/10.25663/brainlife.app.744](https://doi.org/10.25663/brainlife.app.744), choose the epoched data (`epochs`, `neuro/meeg/mne/epochs`) from your project, set `tmin` and `tmax` and press **Execute**. The baseline-corrected epochs are saved to your project as `neuro/meeg/mne/epochs`.

### Locally

You need [Singularity/Apptainer](https://apptainer.org/) (the App runs in `brainlifemeeg/mne:1.12.1`).

1. Clone this repository:

   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/apply-baseline.git
   cd apply-baseline
   ```

2. Create `config.json` with the path to your input and the parameters:

   ```json
   {
       "epochs": "/path/to/sub-01_task-example_epo.fif",
       "tmin": -0.1,
       "tmax": 0
   }
   ```

3. Run `./main`.

## Configuration Parameters

| key | type | default | description |
|---|---|---|---|
| `tmin` | number | `required` | Start time (s), relative to epoch time 0, of the baseline window. |
| `tmax` | number | `required` | End time (s), relative to epoch time 0, of the baseline window (must be greater than `tmin`). |

Both keys are required by the code (no default). The brainlife.io form is pre-filled with `tmin` = -0.1 and `tmax` = 0, but these are registration pre-fills, not defaults applied by the App.

## Limitations

- `tmin` and `tmax` are both required; if either is missing the App stops and writes the error to `product.json`.
- `tmin` must be less than `tmax`; otherwise the App stops with an error of the form "Invalid baseline window: tmin (<tmin>) must be less than tmax (<tmax>)", written to `product.json`.
- The baseline window must lie within the time range of the epochs, otherwise `mne.Epochs.apply_baseline` raises an error.

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Apply Baseline Correction. brainlife.io App. [doi:10.25663/brainlife.app.744](https://doi.org/10.25663/brainlife.app.744)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Kamilya Salibayeva (https://github.com/KSalibay)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
