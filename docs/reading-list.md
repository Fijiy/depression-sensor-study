# Reading list

These are starting points, not requirements. Check each one yourself before relying on it. Details below were taken from quick searches on 2026-12-08.

## The idea's two inspirations

- **Yi et al. (2023).** "Automatic depression diagnosis through hybrid EEG and near-infrared spectroscopy features using support vector machine." *Frontiers in Neuroscience* 17:1205931. [doi:10.3389/fnins.2023.1205931](https://doi.org/10.3389/fnins.2023.1205931) · [PMC full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC10483285/)
  - Combined EEG + fNIRS to classify depression vs. healthy controls.
  - Its data are available only by request to the corresponding authors.
- **Mohamed et al. (2021).** A low-cost prototype EEG + fNIRS headset with very few sensors. *Sensors* 21(22):7703. [doi:10.3390/s21227703](https://doi.org/10.3390/s21227703) · [PMC full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC8625300/)
  - This is where the "can a tiny setup work?" question comes from.

## Datasets worth a look

- **PhysioNet: Neurophysiological Dataset of Stress Resilience During Human-Computer Interaction** (Roy & Nuamah, 2026).
  - Public EEG + fNIRS recorded during a stress task.
  - It has **no depression labels**.
  - [Dataset page](https://physionet.org/content/neuro-stress-resilience-hci/1.0.0/) · [doi:10.13026/x3vc-p627](https://doi.org/10.13026/x3vc-p627)
- **MODMA** (Cai et al., 2022). "A multi-modal open dataset for mental-disorder analysis." *Scientific Data*. [doi:10.1038/s41597-022-01211-x](https://doi.org/10.1038/s41597-022-01211-x) · [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC9018722/) · [UK Data Service copy](https://reshare.ukdataservice.ac.uk/854301)
  - Depression vs. healthy controls. It includes 128-electrode EEG and a **3-electrode wearable EEG**. The readme lists 26 MDD and 29 healthy participants in the 3-channel resting file.
  - EEG only (no fNIRS).
  - Check the access terms.
- **Mumtaz MDD vs. healthy EEG** (figshare). [doi:10.6084/m9.figshare.4244171.v2](https://doi.org/10.6084/m9.figshare.4244171.v2)
  - 19-electrode EEG (10-20 system), eyes-open, eyes-closed, and an auditory task.
  - Sources disagree on participant counts, so check the figshare page.

## Methods to get right

- **Cawley & Talbot (2010).** "On over-fitting in model selection and subsequent selection bias in performance evaluation." *JMLR* 11. [Paper](https://jmlr.org/papers/v11/cawley10a.html)
  - Why trying many options (such as many sensor sets) on a small dataset can make results look better than they are.
  - Relevant to any "which sensors are best?" search.

## Still to search

- Has anyone already studied **reducing the number of EEG or fNIRS sensors** for depression classification? That decides what's new about this project.
- Are there **other public EEG + fNIRS depression datasets**?
