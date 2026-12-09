# Public Dataset Survey: Hybrid EEG + fNIRS and Depression EEG

*Research report for [Issue #2](https://github.com/Fijiy/depression-sensor-study/issues/2) · Verified directly against primary sources (official repositories, data descriptors, peer-reviewed papers, raw metadata files, and checksums) on 2026-12-08.*

---

## The Short Answer

1. **No publicly downloadable dataset combines EEG + fNIRS with clinical depression (MDD) labels.** Every clinical MDD EEG+fNIRS study we verified—including our benchmark **Yi et al. (2023)** and newer 2026 hospital studies—keeps its data behind author-request gates.
2. **For testing hybrid EEG + fNIRS versus single-modality setups (and reducing sensor counts), the strongest immediate open dataset is PhysioNet's *Stress Resilience During Human-Computer Interaction* (Roy & Nuamah, 2026).** It is free to download with no login or approval, records 32-channel EEG and 8-channel forehead fNIRS simultaneously from 35 people under acute task stress, and carries an open license—**but it has zero depression labels** (any result on it must be stated honestly as *stress detection*, not depression). Two clean open alternatives exist for cognitive workload: **OpenNeuro `ds007554`** (30 people, 32 EEG + 16 fNIRS) and **TU Berlin** (Shin et al., 2018; 26 people, 30 EEG + 36 whole-head fNIRS). The best emotion-specific EEG+fNIRS dataset (**FEEL**, 34 people) requires emailing a signed license agreement for manual approval.
3. **For clinical depression (MDD) EEG-only sensor reduction, MODMA (Cai et al., 2022) is the strongest immediate open dataset—and it is now open access without registration on UK Data Service ReShare.** Even though the 2022 paper described it as "safeguarded," we verified with live HTTP requests that UK Data Service ReShare currently serves *all* MODMA EEG archives—both the 128-electrode research cap (24 MDD, 29 healthy) and the real 3-electrode forehead wearable (26 MDD, 29 healthy)—directly under **CC BY 4.0** with no login required.
4. **Mumtaz (figshare) is usable as a second clinical MDD EEG dataset only if you deduplicate it by file hash first.** Our primary-source MD5 audit of all 193 `.edf` files on figshare uncovered byte-for-byte duplicate subjects (`H S27` = `H S30`; `MDD S33` = `MDD S34`), a duplicate file (`H S15 EO.edf`), and **11 identical Healthy `TASK` files**. Deduplicating gives **33 unique MDD and 29 unique healthy controls** for resting-state eyes-closed/eyes-open recordings—and shows why the `TASK` subset should not be used as-is.

---

## Quick Glossary (Plain-English Terms)

- **EEG (electroencephalography):** Sensors placed on the scalp that measure tiny electrical signals from active brain cells, updated hundreds of times per second (high time resolution).
- **fNIRS (functional near-infrared spectroscopy):** Small lights and light detectors placed on the head (often the forehead) that shine harmless near-infrared light into the outer brain layer. By measuring how much light bounces back at two wavelengths (usually 760 nm and 850 nm), it estimates changes in oxygen-rich blood (**HbO**) and oxygen-poor blood (**HbR**). It updates much slower than EEG (typically a few times per second), but tracks blood flow rather than electricity.
- **MDD (Major Depressive Disorder):** Clinical depression diagnosed by a trained clinician using structured medical criteria (such as **DSM-IV** or **DSM-5**) and interviews (such as **MINI** or **SCID**). This is different from a **self-report symptom score** (like **BDI**, **PHQ-9**, or **Zung SDS**), where someone fills out a questionnaire without a formal medical diagnosis.
- **Resting state:** Sitting quietly with eyes closed (EC) or eyes open (EO) while doing no special task.
- **10-20 / 10-10 / 10-5 systems:** Standard maps for naming where EEG electrodes sit on the head (for example, `Fp1` and `Fp2` are on the left and right forehead; `Cz` is the top center). Higher-density systems pack more named spots onto the same map.
- **BIDS (Brain Imaging Data Structure):** A standardized folder and filename layout used by OpenNeuro and modern neuroscience tools so code can load datasets cleanly.
- **MD5 hash:** A short digital "fingerprint" computed from a file's exact bytes. Two files with the same MD5 hash are 100% identical copies, even if they have different filenames.
- **Data leakage:** An error where information from the same person (or a duplicate copy of their file) ends up in both the training data and the test data, making a machine-learning model look artificially accurate.
- **DUA (Data Use Agreement):** A legal form you must sign and have approved before downloading restricted human data.
- **Open licenses (`CC0`, `CC BY 4.0`, `ODbL v1.0`):** Permissions that allow free reuse for research and student projects; `CC BY 4.0` and `ODbL` simply require citing the authors (and `ODbL` requires keeping any redistributed derivative database open).

---

## Side-by-Side Comparison of Strong Candidates

| Group | Dataset (Primary Source) | Exact Participants | EEG Channels & Layout | fNIRS Channels & Layout | Task & Labels | Tests EEG vs. fNIRS vs. Hybrid? | Tests Full vs. Low-Cost Reduced Layouts? | Format & Size | Download Friction | License | Key Honest Caveats |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **A (Benchmark only)** | **Yi et al. (2023)** ([PMC10483285](https://pmc.ncbi.nlm.nih.gov/articles/PMC10483285/)) | 55 total: **25 clinical MDD**, **30 HC** | 28 recorded (10-20, 500 Hz); 26 analyzed (`T7`/`T8` dropped) | 8 forehead channels (Artinis OctaMon, 760/850 nm, 10 Hz) | 6-min eyes-closed rest; DSM-V MDD vs. HC + HAMD-24 | Yes (benchmark) | Yes (26 EEG + 8 fNIRS) | Private (not released) | **Request only** (~20% chance; do not wait) | N/A | Small $N=55$; feature selection & backward elimination inside LOOCV can inflate reported 92.7% accuracy |
| **B (Hybrid: Stress)** | **PhysioNet Stress Resilience HCI** (Roy & Nuamah, 2026; [doi:10.13026/x3vc-p627](https://doi.org/10.13026/x3vc-p627)) | **35 healthy adults** (`p01`–`p37` minus `p14`, `p23`; 13 F, 22 M) | 32 ch (g.Nautilus, 10-20, 250 Hz) | 8 prefrontal ch (8 emitters + 2 detectors, 760/850 nm, logged at 250 Hz) | 6 sequential MATB-II phases (~31 min): Rest, Working Baseline, Stress 1, Recovery 1, Stress 2, Recovery 2; **CD-RISC-10** (19–40) | **Yes** (EEG, fNIRS, hybrid; plus EDA/HR/eye) | **Yes** (32→2 EEG; 8→2 prefrontal fNIRS) | Wide 74-row `.csv` per subject (~606 MB each; 4.6 GB ZIP / 19.1 GB raw) | **Immediate** (no login, no DUA) | **ODbL v1.0** | **No depression labels** (acute task stress only); fNIRS is forehead-only; `p16` ends at 24 min; `p15`/`p25`/`p26` extra markers; `p25`–`p37` eye tracking separate 50 Hz `.xlsx` |
| **B (Hybrid: Cognitive)** | **OpenNeuro `ds007554`** (Ajra et al., 2026; [PMC13820785](https://pmc.ncbi.nlm.nih.gov/articles/PMC13820785/)) | **30 healthy adults** (12 M, 18 F) × 3 sessions (~90 min/person) | 32 ch (g.Nautilus PRO, 10-20, 250 Hz) | 16 ch: 8 prefrontal (OctaMon) + 8 sensorimotor (OctaMon+), 10 Hz | 7 hierarchical cognitive/motor tasks (N-back, mental arithmetic, motor, multitask) + 9-pt cognitive load ratings | **Yes** (EEG, fNIRS, hybrid; plus ECG) | **Yes** (32 EEG + 16 fNIRS across 2 regions) | Clean BIDS `.edf` (EEG) + `.snirf` (fNIRS) | **Immediate** (OpenNeuro / AWS) | **CC0** | **No depression, stress, or emotion labels** (cognitive/motor workload only); `sub-008` incomplete; `sub-017`/`sub-019` flagged in EEG QC |
| **B (Hybrid: Cognitive)** | **TU Berlin Cognitive EEG+NIRS** (Shin et al., 2018; [PMC5810421](https://pmc.ncbi.nlm.nih.gov/articles/PMC5810421/)) | **26 healthy adults** (9 M, 17 F; ages 17–33) | 30 ch (BrainAmp, 10-5, 1000 Hz) + 4 EOG | **36 whole-head ch** (NIRScout, 10.4 Hz: 16 frontal, 8 motor, 8 parietal, 4 occipital) | 3 cognitive tasks: n-back (0/2/3), DSR (Go/No-Go), Word Generation (verbal fluency) | **Yes** (EEG, fNIRS, hybrid) | **Yes** (best for whole-head vs. forehead fNIRS reduction) | MATLAB `.mat` (BBCI, ~6.41 GB) + raw vendor files | **Immediate** (DepositOnce) | **CC BY 4.0** (v2) / **CC0** (v1) | **No depression, stress, or emotion labels**; 1.5 s ISI in n-back/DSR is too short for event-related fNIRS (Word Generation is fine); ~3.5 h session fatigue |
| **B (Hybrid: Emotion)** | **FEEL** (Li et al., 2026; [doi:10.57760/sciencedb.30661](https://doi.org/10.57760/sciencedb.30661)) | **34 healthy adults** (17 F, 17 M; ages 19–26) | 32 ch (10-20, 1000 Hz) | 18 ch (prefrontal + temporal, 760/850 nm, 11 Hz) | 38 music clips (~17 s): 5 emotions (Happy, Anger, Fear, Sad, Tender) + Valence/Arousal/Dominance | **Yes** (EEG, fNIRS, hybrid) | **Yes** (32 EEG + 18 fNIRS) | ScienceDB archive | **Gated** (email signed MINILAB agreement & wait) | MINILAB License Agreement | **Manual approval delay**; **no depression labels** (music-evoked emotion in healthy young adults) |
| **C (EEG: Clinical MDD)** | **MODMA** (Cai et al., 2022; [UKDS ReShare 854301](https://reshare.ukdataservice.ac.uk/854301/)) | **128-ch:** 24 MDD + 29 HC (**53**)<br>**3-ch:** 26 MDD + 29 HC (**55**) | 128-ch EGI cap (250 Hz) **AND** 3-ch forehead wearable (`Fp1, Fpz, Fp2`, 250 Hz) | **None** | 128-ch: 5-min EC rest + 25-min emotional dot-probe ERP; 3-ch: 90-s EC rest. Hospital DSM-IV MDD (MINI, PHQ-9 ≥ 5, ≥2 wk drug-free) | **No** (EEG only) | **Yes** (128→reduced cap **AND** real 3-ch wearable hardware) | `.mat`/`.raw`/BIDS `.edf` (128-ch: 2.28 GB rest); `.txt` (3-ch: 147 MB) | **Immediate** on UKDS ReShare (all EEG files open; no login) | **CC BY 4.0** (EEG zips) | **No fNIRS**; 128-ch and 3-ch were recorded in **separate sessions** (not simultaneously); small $N$ (53/55); single hospital; 3-ch rest is only 90 s |
| **C (EEG: Clinical MDD)** | **Mumtaz MDD EEG** (Mumtaz et al., 2017; [doi:10.6084/m9.figshare.4244171.v2](https://doi.org/10.6084/m9.figshare.4244171.v2)) | Listed 34 MDD + 30 HC; **actual unique after MD5 audit: 33 MDD + 29 HC (62)** | 19 ch (Brain Master Discovery 24e, 10-20, 256 Hz) | **None** | ~5-min EC, ~5-min EO, ~10-min P300 oddball (`TASK`); Hospital DSM-IV MDD (2-wk washout) vs. HC | **No** (EEG only) | **Yes** (19→reduced subsets; standard clinical montage) | `.edf` (193 files, ~1 GB total) | **Immediate** (figshare) | **CC BY 4.0** (verified via DataCite) | **No fNIRS**; **critical file duplicates** (`H S27`=`H S30`, `MDD S33`=`MDD S34`, duplicate `H S15 EO`, **11 identical `H TASK` files**); no demographics file bundled on figshare |
| **C (EEG: Self-report BDI)** | **OpenNeuro `ds003478`** (Cavanagh / Allen Lab; [doi:10.18112/openneuro.ds003478.v1.1.0](https://doi.org/10.18112/openneuro.ds003478.v1.1.0)) | **122 college students** (121 usable: 46 High-BDI, 75 Low-BDI; **only 11 SCID Current MDD**) | 64 ch (Neuroscan Synamps2, 500 Hz) + HEOG/VEOG | **None** | Two 6-min EO/EC rest runs; BDI + STAI + partial SCID/HamD | **No** (EEG only) | **Yes** (64→reduced layouts) | BIDS `.set`/`.fdt` | **Immediate** (OpenNeuro) | **CC0** | **No fNIRS**; **mostly self-report BDI, not clinical MDD** (90 of 122 had no SCID interview); some channels pre-interpolated with no raw copy; HEOG/VEOG may be swapped |
| **C (EEG: Clinical lifespan)** | **TDBRAIN** (van Dijk et al., 2022; [PMC9198070](https://pmc.ncbi.nlm.nih.gov/articles/PMC9198070/)) | 1,274 patients (1,346 sessions): **426 MDD** (198 formal DSM-5), **only 47 HC** | 26 ch (10-10, 500 Hz) + EOG/ECG/EMG | **None** | 2-min EO + 2-min EC resting state; clinical psychiatric archive (MDD, ADHD, OCD, SMC, etc.) | **No** (EEG only) | **Yes** (26→reduced layouts) | Split zips (~55 GB compressed / ~120 GB raw) | **Gated** (ORCID/Synapse login + GDPR DUA) | **CC BY 4.0** (no redistribution) | **No fNIRS**; severe **~9:1 MDD-to-healthy imbalance** (only 47 HC; 255 `UNKNOWN` are *not* healthy); medication untracked; 30% outcomes blinded; huge download |
| **C (EEG: Self-report SDS/PHQ-9)** | **Morita & Konishi (2026)** ([doi:10.6084/m9.figshare.31867723.v1](https://doi.org/10.6084/m9.figshare.31867723.v1)) | **276 unmedicated adults** (139 M, 137 F; ages 18–59, Japan) | 14 ch (**Emotiv EPOC X** consumer headset, 128 Hz) | **None** | Four 2.5-min EC rest sessions (1,092 valid CSVs); Zung SDS (114 low, 46 mild, 116 mod-severe) + PHQ-9 | **No** (EEG only) | **Partial** (14→fewer; already consumer-grade, no full cap baseline) | `.csv` inside `data.zip` (~898 MB) | **Immediate** (figshare) | **CC BY 4.0** (verified via DataCite) | **No fNIRS**; **explicitly self-reported symptom severity, NOT clinical MDD diagnoses**; cannot compare full clinical cap vs. low-cost headset |

---

## Group A: Public EEG + fNIRS Clinical Depression Datasets

### Verdict: None Are Publicly Downloadable Today

We systematically searched primary neuroimaging and biomedical repositories—**OpenNeuro** (including the full `OpenNeuroDatasets` GitHub mirror), **PhysioNet**, **figshare**, **Zenodo**, **UK Data Service ReShare**, **TU Berlin DepositOnce**, **ScienceDB**, and **PubMed Central (PMC)** through late 2026. **Zero publicly downloadable datasets combine simultaneous EEG and fNIRS with clinical MDD labels.**

Why? Clinical psychiatric recordings from hospital patients contain sensitive medical information, and simultaneous EEG+fNIRS hospital cohorts are still small and costly to collect. Every clinical MDD EEG+fNIRS paper we checked locks its raw data behind direct author requests and institutional ethics agreements:

- **Recent 2026 hospital study (Stroop task, clinical MDD):** *Parallel electrophysiological and prefrontal hemodynamic alterations during stroop task performance in major depressive disorder: a simultaneous EEG-fNIRS study* (*Frontiers in Psychiatry*, 2026; [doi:10.3389/fpsyt.2026.1884169](https://doi.org/10.3389/fpsyt.2026.1884169) · [PMC13504079](https://pmc.ncbi.nlm.nih.gov/articles/PMC13504079/)). Enrolled 22 DSM-5 MDD patients and 21 healthy controls with 64-channel EEG (1,000 Hz) + 20-channel prefrontal fNIRS (7.81 Hz). Its Data Availability Statement confirms the data are *"not readily available"* and require a formal request, institutional ethics approval, and a data-use agreement.
- **Recent 2026 low-cost hardware paper:** *A Low-Cost Wearable Multimodal Brain Signal Acquisition System Integrating EEG and fNIRS for Depression Detection* (*Biosensors*, Aug 2026; [doi:10.3390/bios16090478](https://doi.org/10.3390/bios16090478) · [PMC13604232](https://pmc.ncbi.nlm.nih.gov/articles/PMC13604232/)). Built a 3-channel forehead EEG (`Fp1`, `Fpz`, `Fp2`, 250 Hz) + 3-channel forehead fNIRS prototype, but only ran basic signal checks on healthy volunteers (alpha waves, visual flicker, breath-holding)—no MDD patient cohort was recorded, and its data are also request-only.

### Reference Benchmark: Yi et al. (2023)

*Primary source:* Yi et al. (2023), "Automatic depression diagnosis through hybrid EEG and near-infrared spectroscopy features using support vector machine," *Frontiers in Neuroscience* 17:1205931 ([doi:10.3389/fnins.2023.1205931](https://doi.org/10.3389/fnins.2023.1205931) · [PMC10483285](https://pmc.ncbi.nlm.nih.gov/articles/PMC10483285/)).

- **Participants:** 55 total—**25 clinical MDD patients** (9 male, 16 female; mean age 28.8 ± 10.7 years; mean HAMD-24 severity score 19.8 ± 10.4) recruited at the Third People's Hospital of Foshan, China, and **30 matched healthy controls** (12 male, 18 female; mean age 27.4 ± 9.5 years; HAMD-24 0.4 ± 0.7). MDD patients met DSM-V criteria diagnosed by two attending psychiatrists and were off psychiatric medication for at least 2 weeks.
- **EEG setup:** Wireless 32-channel cap (Neuracle NeuSen W) recording **28 scalp electrodes** (10-20 system: `Fz, F3, F4, F7, F8, FC1, FC2, FC5, FC6, Cz, C3, C4, T7, T8, CP1, CP2, CP5, CP6, Pz, P3, P4, P7, P8, PO3, PO4, Oz, O1, O2`) at **500 Hz**. During preprocessing, `T7` and `T8` were removed because of jaw/muscle noise, leaving **26 EEG channels** for analysis.
- **fNIRS setup:** **Artinis OctaMon** forehead headband with 8 light emitters and 2 detectors forming **8 forehead channels** (760 nm and 850 nm, 35 mm spacing, **10 Hz**). Only oxygenated hemoglobin (`HbO2`) was analyzed (3-minute stable segment).
- **Recording task:** 6 minutes of simultaneous eyes-closed resting state.
- **Reported benchmark result:** Using brain-network graph features, left-right hemispheric asymmetry, and fNIRS sample entropy (67 candidate features total) with LASSO selection and a linear Support Vector Machine (SVM), accuracy rose from **81.8% (AUC = 0.87)** with EEG alone to **92.7% ± 3.6% (AUC = 0.94)** when adding forehead fNIRS.
- **Access status:** Verbatim Data Availability Statement: *"The datasets generated for this study are available on request to the corresponding author."* Not publicly hosted anywhere.
- **Honest scientific caveat to keep in mind:** Yi et al. had a small sample ($N = 55$) and ran **backward feature elimination during Leave-One-Out Cross-Validation (LOOCV)** to pick the highest-scoring feature subset (Section 2.5.6). As Cawley & Talbot (2010) warn, picking the best feature subset using the validation score itself introduces selection bias and can make accuracy look better than it would on brand-new patients. That makes strict, leakage-free validation even more valuable in our own project.

---

## Group B: Public EEG + fNIRS Datasets on Related Brain States

Because no public depression dataset has both EEG and fNIRS, these datasets are the real public options for testing whether adding fNIRS to EEG—or shrinking sensor counts—pays off on closely related brain states (acute stress, emotion, or mental workload).

### 1. PhysioNet: *Neurophysiological Dataset of Stress Resilience During Human-Computer Interaction* (Roy & Nuamah, 2026) — **Strongest Immediate Hybrid Stress Dataset**

*Primary source:* PhysioNet v1.0.0, published Feb. 27, 2026 ([Dataset page](https://physionet.org/content/neuro-stress-resilience-hci/1.0.0/) · [doi:10.13026/x3vc-p627](https://doi.org/10.13026/x3vc-p627) · verified directly against `README.txt`, `demographicCDrisk.csv`, `EEG_32_Channel_mapping.xyz`, `fNIRS_frontal.xyz`, `SHA256SUMS.txt`, and all 15 participant `Notes.txt`/`Note.txt` files).

- **Participants:** **35 healthy adults** (`p01`–`p37`, with `p14` and `p23` excluded for missing values; **13 female, 22 male**; mean age 26.1 ± 4.9 years, Oklahoma State University IRB-23-326).
- **EEG setup:** **32 channels** (10-20 system, g.tec g.Nautilus fNIRS-32, **250 Hz**, ground at `AFz`): `AF3, AF4, F7, F3, Fz, F4, F8, FT7, FT8, FC5, FC3, FC4, FC6, C5, C1, Cz, C2, C6, CP3, CP1, CP2, CP4, P7, P3, Pz, P4, P8, PO7, PO3, PO4, PO8, Oz`. Exact 3D coordinates are provided in `EEG_32_Channel_mapping.xyz`.
- **fNIRS setup:** **8 prefrontal (forehead) channels** recorded simultaneously on the same g.Nautilus hybrid headset using 8 emitters (`Fp2, AFF6, AF8, AF4, Fp1, AFF5, AF3, AF7`) and 2 detectors (`AF6, AF5`) at 760 nm and 850 nm. Both raw optical density (16 rows) and HbO/HbR concentration values (16 rows) are logged synchronously at **250 Hz** in the same CSV file, with 3D coordinates in `fNIRS_frontal.xyz`.
- **Extra signals included:** Empatica E4 wristband (skin conductance/EDA, blood volume pulse, heart rate, inter-beat intervals, temperature, accelerometer) and Tobii eye tracking (pupil size & gaze).
- **Task & labels:** Participants ran NASA's **MATB-II** computer flight-monitoring simulator through **6 sequential phases (~31 minutes total)**:
  1. Resting Baseline (1 min, eyes open)
  2. Working Baseline (6 min, fuel-tank Resource Management `RESMAN` alone)
  3. **Stress 1** (6 min, `RESMAN` + frequent pump failures + air-traffic `COMMS` requests)
  4. Recovery 1 (6 min, `RESMAN` alone)
  5. **Stress 2** (6 min, `RESMAN` + `COMMS` stressor again)
  6. Recovery 2 (6 min, `RESMAN` alone)
  - *Available targets:* (a) **Within-subject acute stress state** (Stress 1 & 2 vs. Working Baseline / Recovery 1 & 2 / Rest), (b) continuous behavioral task errors (`MATB-II` fuel deviations every 10 s), and (c) **subject-level psychological resilience** via the 10-item Connor-Davidson Resilience Scale (**CD-RISC-10**, verified directly in `demographicCDrisk.csv`: range **19–40**, mean **29.29**, median **29**, SD **4.88**).
- **File format & size:** Plain `.csv` files organized in 7 participant folders (`EEGfNIRSeye_p1-p5`, etc.). Each subject's file (`p01.csv`–`p37.csv`) is **transposed**—74 rows × ~465,000+ time-sample columns (~606 MB per subject; **4.6 GB compressed ZIP / 19.1 GB uncompressed**). Row 1 = timestamp (0.004 s step = 250 Hz), Rows 2–17 = fNIRS optical density, Rows 18–33 = fNIRS HbO/HbR, Rows 34–65 = 32 EEG channels, Rows 66–73 = eye tracking, Row 74 = event markers. *(Engineering tip: stream row-by-row in Python and convert to compressed NumPy/Parquet once rather than calling `pandas.read_csv()` directly on 465k columns.)*
- **Download friction & license:** **Zero friction**—PhysioNet Open Access (direct ZIP, `wget`, or `physionet` CLI; no login or credentialing needed) under **Open Data Commons Open Database License (ODbL) v1.0**.
- **Verified quirks & honest caveats (from inspecting all 15 participant `Note(s).txt` files):**
  - **No clinical depression labels.** Acute task stress and trait resilience are related to mental health, *not* depression diagnosis.
  - **`p16` stopped early (24 min):** Missing Recovery 2.
  - **Event marker quirks:** `p15` has 6 markers instead of 5 (*"consider the 3rd marker instead of 2nd because Stress 1 level started from the 3rd marker"*); `p25` and `p26` also have extra early markers (*"Last 5 are the main markers"*).
  - **Eye tracking split:** For `p25`–`p37`, eye tracking was recorded separately at 50 Hz in `.xlsx` files (note: `README.txt` says `.csv`, while actual files in `SHA256SUMS.txt` are `.xlsx`). This does **not** affect EEG + fNIRS synchronization.
  - **Forehead-only fNIRS & modest $N = 35$:** Like Yi et al. (2023), fNIRS covers only 8 forehead channels, so you can test 8 → 4 → 2 forehead fNIRS channels and 32 → 16 → 8 → 4 → 2 EEG channels, plus EEG-only vs. fNIRS-only vs. hybrid.

### 2. OpenNeuro `ds007554`: *Multi-modal Dataset for Cognitive, Motor and Cognitive-Motor Tasks* (Ajra et al., 2026)

*Primary source:* *Scientific Data* (Aug. 20, 2026; [doi:10.1038/s41597-026-08125-y](https://doi.org/10.1038/s41597-026-08125-y) · [PMC13820785](https://pmc.ncbi.nlm.nih.gov/articles/PMC13820785/)) and OpenNeuro [ds007554 v1.0.0](https://openneuro.org/datasets/ds007554) ([doi:10.18112/openneuro.ds007554.v1.0.0](https://doi.org/10.18112/openneuro.ds007554.v1.0.0)).

- **Participants:** **30 right-handed healthy adults** (12 male, 18 female; `sub-001`–`sub-030`; `sub-008` has incomplete sessions), each completing **3 separate sessions** (~30 min per session, ~90 min total per person).
- **EEG & fNIRS:** Simultaneous **32-channel EEG** (g.Nautilus PRO, 10-20, **250 Hz**, `.edf`) + **16-channel fNIRS** (8 prefrontal via Artinis OctaMon at 35 mm + 8 sensorimotor via Artinis OctaMon+ at 30 mm; 760/850 nm, **10 Hz**, `.snirf`, no short-separation channels) + ECG (1,986 Hz).
- **Tasks & labels:** 7 hierarchical conditions—mental arithmetic, auditory 2-back, passive arm movement, motor imagery, active motor, N-back + arithmetic, and full cognitive-motor multitasking—plus validated 9-point subjective mental effort ratings and Karolinska Sleepiness Scale (KSS) scores.
- **Access & license:** **Immediate open BIDS download** under **CC0**.
- **Caveats:** Pure cognitive/motor workload rather than emotional stress or depression; `sub-017` and `sub-019` were excluded during the authors' own EEG quality screening (they remain in the raw repo); 10 participants have `n/a` age in `participants.tsv`. Still, it is unusually clean, BIDS-validated, and has **16 fNIRS channels across two brain regions** plus multi-session recordings.

### 3. TU Berlin Simultaneous EEG + NIRS Cognitive Datasets (Shin et al., 2018 & 2017)

*Primary sources:* Shin et al. (2018), *Scientific Data* 5:180003 ([doi:10.1038/sdata.2018.3](https://doi.org/10.1038/sdata.2018.3) · [PMC5810421](https://pmc.ncbi.nlm.nih.gov/articles/PMC5810421/)) hosted on TU Berlin DepositOnce ([doi:10.14279/depositonce-5830.2](https://doi.org/10.14279/depositonce-5830.2)); sibling dataset Shin et al. (2017), *IEEE TNSRE* ([doc.ml.tu-berlin.de/hBCI/](http://doc.ml.tu-berlin.de/hBCI/)).

- **Shin et al. (2018) specs:** **26 healthy adults** (9 male, 17 female; age 26.1 ± 3.5 years). **30 active EEG channels** (BrainAmp, 10-5 system, 1,000 Hz, + 4 EOG) + **36 whole-head fNIRS channels** (NIRScout, 10.4 Hz: 16 frontal, 8 motor around C3/C4, 8 parietal around P3/P4, 4 occipital around POz). Three cognitive tasks: n-back (0/2/3-back), DSR (Go/No-Go), and **Word Generation (verbal fluency)**—notably, verbal fluency is a classic clinical fNIRS paradigm, though here recorded only in healthy volunteers. MATLAB `.mat` format (~6.41 GB) + raw files; **immediate open download** under **CC BY 4.0** (v2; v1 was CC0).
  - *Caveat:* The authors explicitly note in Usage Notes that the 1.5 s rest gap in n-back and DSR is too short for event-related fNIRS hemodynamic peaks (~6 s), leaving **Word Generation** as the cleanest hybrid EEG+fNIRS task; long ~3.5 h sessions may introduce fatigue; no stress, emotion, or depression labels.
- **Shin et al. (2017) sibling specs:** **29 healthy adults**, 30 EEG channels + 36 NIRS channels (12.5 Hz), left/right motor imagery and mental arithmetic vs. rest, GNU license, immediate download. Further from affective/mental-health tasks.

### 4. FEEL: *A fNIRS–EEG Emotion Dataset and Benchmark Library* (Li et al., 2026) — **Best Emotion Match, But Approval-Gated**

*Primary source:* Science Data Bank (ScienceDB; [doi:10.57760/sciencedb.30661](https://doi.org/10.57760/sciencedb.30661)).

- **Specs:** **34 healthy right-handed adults** (17 female, 17 male; ages 19–26). Simultaneous **32-channel EEG** (10-20, 1,000 Hz) + **18-channel prefrontal/temporal fNIRS** (760/850 nm, ~30 mm, 11 Hz), hardware-trigger aligned. 38 music clips (~17 s average) evoking 5 discrete emotions (*Happy, Anger, Fear, Sad, Tender*) with self-reported Valence, Arousal, Dominance, and Liking scores.
- **Access caveat:** **Not immediately downloadable.** Accessing the raw files requires signing the *MINILAB Series Datasets License Agreement*, emailing a scanned copy to the maintainers (`kaiwu@scut.edu.cn`), and waiting for manual authorization. Like Yi et al., it should not be a blocker for the project timeline.

### Hybrid Datasets Checked and Ruled Out (Primary-Source Audit)

Verifying primary repository files saved us from several misleading secondary summaries:
- **Al-Shargie mental stress EEG+fNIRS** (2016–2018): Not publicly hosted on IEEE DataPort, OSF, or figshare; available only by emailing the corresponding author.
- **OpenNeuro `ds008892` (CuBiAAD, 2026):** Although titled "EEG and fNIRS," its `README.md` reveals EEG was recorded from `sub-01`–`sub-30` and fNIRS from **different people** (`sub-31`–`sub-40`)—not simultaneous recordings.
- **OpenNeuro `ds008851` (Alcohol Cue-Reactivity, 2026):** Some web summaries mention fNIRS, but the actual BIDS repository contains **8-channel dry EEG only** (Neuphony FlexCap, Alcohol Use Disorder vs. HC), with **no fNIRS files**.
- **OpenNeuro `ds004514` (Rybář et al.):** True simultaneous 64-ch EEG + fNIRS, but tiny ($N = 12$) and tests imagining animals vs. tools (non-affective).
- **PhysioNet `multimodal-nback-music` v1.0.0:** Has fNIRS + peripheral physiology during n-back with music, but small ($N \le 11$) and **no EEG**.

---

## Group C: Public Depression (MDD) EEG-Only Datasets

If we keep **clinical depression (MDD)** as the primary label, these datasets let us test how well reduced, low-cost EEG sensor setups hold up against full clinical or research caps (though none include fNIRS).

### 1. MODMA: *Multi-modal Open Dataset for Mental-disorder Analysis* (Cai et al., 2022) — **Strongest Open Clinical MDD EEG Dataset**

*Primary sources:* *Scientific Data* 9:178 ([doi:10.1038/s41597-022-01211-x](https://doi.org/10.1038/s41597-022-01211-x) · [PMC9018722](https://pmc.ncbi.nlm.nih.gov/articles/PMC9018722/)) and the live **UK Data Service ReShare** archive ([10.5255/UKDA-SN-854301](https://reshare.ukdataservice.ac.uk/854301/)), verified directly against `ReadMe.pdf`, `854301_Methodology.docx`, and live HTTP HEAD requests.

- **Two EEG cohorts (unique advantage for low-cost sensor research!):**
  1. **128-electrode full-brain cap:** **53 participants**—**24 clinical MDD outpatients** (13 male, 11 female) and **29 healthy controls** (20 male, 9 female; age 16–52 in `ReadMe.pdf` / 16–56 in paper). Recorded at **250 Hz** using an EGI HydroCel Geodesic Sensor Net (128 electrodes + `Cz` reference). Includes **5-minute eyes-closed resting state** (2.28 GB `.zip`, `.mat` format) and a **~25-minute emotional-face dot-probe ERP task** (5 GB `.zip`, `.raw` format), plus a full **BIDS `.edf` version** (`MODMA_EEG_BIDS_format.zip` + `.z01`–`.z10`).
  2. **3-electrode wearable forehead sensor:** **55 participants**—**26 clinical MDD outpatients** (15 male, 11 female) and **29 healthy controls** (19 male, 10 female; age 16–56). Recorded at **250 Hz** during **90 seconds of eyes-closed rest** from three hairless forehead sites (**`Fp1`, `Fpz`, `Fp2`**) using a custom pervasive wearable collector (`854301_EEG_3Channels_Resting_Lanzhou_2015.zip`, 147 MB; stored as 8-column `.txt` arrays where the first 3 columns are `Fp1/Fpz/Fp2` and columns 4–8 are unused defaults).
- **Clinical label quality:** High. MDD patients were clinically diagnosed by psychiatrists at Lanzhou University Second Hospital (China), confirmed via the structured **MINI** interview for DSM-IV MDD, scored **PHQ-9 ≥ 5**, and had **no psychotropic medication for at least 2 weeks** prior to recording. Healthy controls had no personal or family psychiatric history.
- **CRITICAL ACCESS UPDATE (verified live on 2026-12-08):**
  - The 2022 *Scientific Data* paper states that UKDS ReShare is "safeguarded" (requiring registration) and that the Lanzhou portal (`http://modma.lzu.edu.cn/data/index/`) requires signing an EULA. (When probed, `modma.lzu.edu.cn` returned HTTP 412.)
  - **However, on UK Data Service ReShare (`https://reshare.ukdataservice.ac.uk/854301/`) today, ALL EEG archives are Open Access under `CC BY 4.0` with NO registration or DUA required.** The page explicitly states: *"The Data Collection is available to any user without the requirement for registration for download/access."* We confirmed direct unauthenticated **HTTP 200 OK** responses for `854301_EEG_3Channels_Resting_Lanzhou_2015.zip` (147,490,150 bytes) and `854301_EEG_128Channels_Resting_Lanzhou_2015.zip` (2,276,623,008 bytes), and `ReadMe.pdf` confirms that demographic data and psychological assessment spreadsheets are bundled inside each EEG zip.
  - Only the speech audio (`854301_Audio_Lanzhou_2015.zip`, 2 GB) and dot-probe reaction-time archive (`Behavioral_Data.zip`, 1 MB) remain safeguarded (requiring UKDS registration + End User Licence). Neither is needed for resting-state EEG analysis.
- **Honest caveats:** **No fNIRS**; the 128-channel and 3-channel experiments were run **separately** (not simultaneously on the exact same recording), so comparing simulated 3-channel subsets of the 128-cap against the real 3-channel wearable is a powerful cross-device check rather than a paired same-minute test; modest $N$ (53 / 55); single hospital; 3-channel recordings are short (90 s) and need careful raw hex/text parsing as noted in the paper.

### 2. Mumtaz MDD vs. Healthy Controls EEG (Figshare) — **Open Clinical Replication Dataset (With Mandatory Hash Deduplication)**

*Primary sources:* Figshare v2 ([doi:10.6084/m9.figshare.4244171.v2](https://doi.org/10.6084/m9.figshare.4244171.v2), license verified via DataCite API) and Mumtaz et al. (2017), *PLOS ONE* 12(2):e0171409 ([PMC5289714](https://pmc.ncbi.nlm.nih.gov/articles/PMC5289714/)) & *Biomedical Signal Processing and Control* 31:108–115.

- **Recording specs:** **19-channel EEG** (standard clinical 10-20 system: `Fp1, Fp2, F3, F4, F7, F8, Fz, C3, C4, Cz, P3, P4, Pz, T3, T4, T5, T6, O1, O2`) recorded with a Brain Master Discovery 24e amplifier at **256 Hz** (linked-ear reference, 0.1–70 Hz bandpass, 50 Hz notch). Three conditions per participant: **Eyes Closed (`EC`, ~5 min)**, **Eyes Open (`EO`, ~5 min)**, and **P300 auditory oddball (`TASK`, ~10 min)**.
- **Clinical labels:** DSM-IV clinical MDD outpatients recruited at Hospital Universiti Sains Malaysia (HUSM) after a **2-week antidepressant washout** vs. matched healthy controls.
- **Access & license:** **Immediate direct download** on figshare, `.edf` format, **CC BY 4.0** (verified via DataCite registry).
- **CRITICAL PRIMARY-SOURCE AUDIT (Why published papers disagree on Mumtaz sample sizes!):**
  We pulled the exact file list and computed MD5 checksums for all **193 files** directly from the figshare v2 API (`api.figshare.com/v2/articles/4244171/versions/2`). Although filenames span `MDD S1`–`S34` (34 IDs) and `H S1`–`S30` (30 IDs), our hash check caught **four serious data-integrity bugs**:
  1. **Duplicate filename:** `H S15 EO.edf` is uploaded **twice** (identical MD5 `0740579755f752a9e1abf4ca286ec35d`), producing 193 files instead of 192.
  2. **Duplicate healthy subject (`H S27` = `H S30`):** All three files (`EC`, `EO`, `TASK`) for `H S27` and `H S30` have **byte-for-byte identical MD5 hashes**. Removing the duplicate leaves **29 unique healthy controls**, not 30.
  3. **Duplicate MDD subject (`MDD S33` = `MDD S34`):** All three files (`EC`, `EO`, `TASK`) for `MDD S33` and `MDD S34` have **byte-for-byte identical MD5 hashes**. Removing the duplicate leaves **33 unique MDD patients**, not 34.
  4. **Severely corrupted `TASK` condition:** **Eleven** healthy `TASK` files (`H S1, S2, S3, S4, S7, S10, S11, S12, S17, S20, S29`) all share the **exact same MD5 hash** (`26b262c8798ba49e862ad876c440b3a8`).
  - *Why this matters for our project:* Any study that runs cross-validation on Mumtaz without MD5 deduplication leaks identical subjects across train and test folds, inflating accuracy! After removing duplicate files (`H S15 EO` copy, `H S30`, `MDD S34`) and sticking to **EC and EO resting state**, Mumtaz gives a clean, deduplicated **33 MDD vs. 29 HC** hospital dataset—ideal as a secondary external test of EEG sensor reduction alongside MODMA. Note also that no age/sex/severity spreadsheet is included on figshare (only filenames encode `MDD` vs. `H`).

### 3. OpenNeuro `ds003478` (Cavanagh / John Allen Lab — "EEG: Depression rest")

*Primary source:* OpenNeuro [ds003478 v1.1.0](https://openneuro.org/datasets/ds003478) ([doi:10.18112/openneuro.ds003478.v1.1.0](https://doi.org/10.18112/openneuro.ds003478.v1.1.0); verified directly from `README`, `participants.tsv`, `participants.json`, and `sub-001` EEG metadata).

- **Specs:** **122 college-age participants** (121 usable—original ID `544` is flagged `INVALID PARTICIPANT` due to unstable BDI scores). **64-channel EEG** (Neuroscan Synamps2, **500 Hz**, 10-20/10-10 + mastoids + HEOG/VEOG), two 6-minute EO/EC resting runs in BIDS `.set`/`.fdt` format. **Immediate CC0 download.** (Companion task dataset on the same 122 students: `ds003474`, probabilistic selection task.)
- **CRITICAL LABEL CAVEAT (verified directly in `participants.tsv`):** Despite its title ("Depression rest"), this is **not** a 122-person clinical MDD dataset. Students were recruited on self-reported Beck Depression Inventory (**BDI**) scores (**46 High-BDI ≥ 13** vs. **75 Low-BDI ≤ 7**). Only High-BDI students were invited for a clinical SCID interview, and most declined: across all 122 rows, **only 11 participants have confirmed `Current MDD`** (12 have `Past MDD`, 9 did not meet MDD criteria, and **90 had `No Interview`**). In addition, the author's `README` warns that some channels were already interpolated with no raw backup, `HEOG`/`VEOG` may be swapped, and run 2 was never quality-checked. Useful only if clearly framed as *subclinical high-vs-low BDI symptom screening in college students*.

### 4. TDBRAIN (van Dijk et al., 2022) — **Large Archive, But Only 47 Healthy Controls & DUA-Gated**

*Primary source:* *Scientific Data* 9:333 ([doi:10.1038/s41597-022-01409-z](https://doi.org/10.1038/s41597-022-01409-z) · [PMC9198070](https://pmc.ncbi.nlm.nih.gov/articles/PMC9198070/) · Synapse [10.70303/syn25671079](https://doi.org/10.70303/syn25671079)).

- **Specs:** 1,274 lifespan clinical subjects (1,346 sessions, ages 5–89, Netherlands), **26-channel EEG** (10-10 system, 500 Hz, + EOG/ECG/EMG), 2-min EO + 2-min EC resting state.
- **Why it is awkward for our project:**
  1. **Severe healthy-control shortage (verified in Table 1):** Out of 1,346 sessions, 426 have an MDD indication (198 formal DSM-5 diagnosis), **but only 47 sessions are Healthy Controls** (~9:1 imbalance!). The 255 `UNKNOWN` sessions are clinical referrals with missing diagnoses—the paper explicitly warns they are *not* healthy controls.
  2. **Medication & blinding:** Psychoactive medication was allowed and not systematically tracked; 30% of clinical/treatment outcome data remain blinded.
  3. **High friction & size:** Requires ORCID login (Brainclinics) or Synapse account + signed **GDPR Data Use Agreement**, and weighs **~55 GB compressed (~120 GB uncompressed)**.

### 5. Morita & Konishi (Sept. 2026, Figshare) — **Large Unmedicated Self-Report Consumer-EEG Cohort**

*Primary source:* Figshare v1 ([doi:10.6084/m9.figshare.31867723.v1](https://doi.org/10.6084/m9.figshare.31867723.v1); license verified via DataCite API).

- **Specs:** **276 unmedicated adults** (139 male, 137 female; ages 18–59, single site in Japan, ≥1 year free of psychiatric medication/treatment), recorded with a consumer **14-channel Emotiv EPOC X** headset (**128 Hz**) across four 2.5-minute eyes-closed sessions (1,092 valid CSV sessions, ~898 MB `data.zip`). **Immediate CC BY 4.0 download.**
- **Caveats:** Labels are **self-reported depressive symptom severity** (Zung SDS: 114 low ≤39, 46 mild 40–47, 116 moderate-to-severe ≥48; plus PHQ-9)—the authors explicitly note these are *"not confirmed clinical diagnoses."* Because it only has 14 fixed consumer channels, it cannot measure how much accuracy is lost compared to a 32-, 64-, or 128-channel clinical/research cap (only 14 → fewer).

### Other EEG Depression Dataset Checked and Ruled Out

- **SMG-SNU Boramae Medical Center (Zenodo, Sept. 2024; [doi:10.5281/zenodo.13690792](https://doi.org/10.5281/zenodo.13690792)):** Contains only a single pre-extracted feature spreadsheet (`machinelearning_data_EEG.csv`, ~3.3 MB), not raw channel-level EEG recordings, so it cannot be used to test custom reduced sensor layouts.

---

## What This Means for Choosing Our Dataset (Input for Issue #5)

Because **no public dataset combines clinical MDD labels with both EEG and fNIRS**, there is an unavoidable—and completely normal—scientific choice to lock in [Issue #5](https://github.com/Fijiy/depression-sensor-study/issues/5). Every option below uses **immediately downloadable, open-licensed primary datasets** (zero waiting on Yi et al. or manual DUAs):

1. **Path 1 — Hybrid EEG + fNIRS on Acute Stress (PhysioNet Roy & Nuamah, 2026):**
   - *Answers directly:* Does combining EEG + fNIRS beat EEG-only or fNIRS-only, and how many sensors are enough for cost-conscious setups?
   - *Trade-off:* Uses **acute cognitive stress** (not depression). Our research claim, title, and slides must state *stress detection* honestly—and can discuss relevance to mental-health monitoring only as future work.
   - *(Optional alternative in Group B: OpenNeuro `ds007554` for cognitive workload across 2 fNIRS regions, or TU Berlin Shin 2018 for 36-channel whole-head fNIRS reduction on verbal fluency.)*
2. **Path 2 — Clinical MDD EEG Sensor Reduction (MODMA Primary + Deduplicated Mumtaz External Replication):**
   - *Answers directly:* On real hospital-diagnosed **clinical MDD** patients, how much accuracy do we lose when shrinking from a 128-channel research cap down to low-cost layouts (e.g., 19, 8, 4, and 3 forehead electrodes), and how does that compare to MODMA's **actual 3-electrode wearable** and a second hospital's 19-channel clinical cap (Mumtaz, deduplicated to 33 MDD vs. 29 HC)?
   - *Trade-off:* **EEG only**—cannot directly measure whether adding fNIRS helps.
3. **Path 3 — Two-Dataset Complementary Design (MODMA Clinical MDD EEG + PhysioNet Hybrid EEG+fNIRS Stress):**
   - *Answers BOTH halves of the project's motivation honestly on open data:*
     - **Study Part A (MODMA, plus optional Mumtaz EC/EO check):** Tests realistic low-cost EEG sensor reduction (and a real 3-electrode wearable) on **clinical MDD**.
     - **Study Part B (PhysioNet Roy & Nuamah, 2026):** Tests the incremental value of **adding low-cost forehead fNIRS to reduced EEG** on **acute task stress**.
   - *Trade-off:* Slightly more data engineering (two distinct pipelines/formats), and we must keep the two claims strictly separated so stress results are never conflated with clinical depression diagnosis.

---

## Primary Sources Verified

- **Yi et al. (2023):** *Frontiers in Neuroscience* 17:1205931 · [doi:10.3389/fnins.2023.1205931](https://doi.org/10.3389/fnins.2023.1205931) · [PMC10483285](https://pmc.ncbi.nlm.nih.gov/articles/PMC10483285/)
- **2026 Stroop MDD EEG-fNIRS study:** *Frontiers in Psychiatry* (2026) · [doi:10.3389/fpsyt.2026.1884169](https://doi.org/10.3389/fpsyt.2026.1884169) · [PMC13504079](https://pmc.ncbi.nlm.nih.gov/articles/PMC13504079/)
- **2026 Wearable 3-ch EEG+fNIRS prototype:** *Biosensors* 16(9):478 (2026) · [doi:10.3390/bios16090478](https://doi.org/10.3390/bios16090478) · [PMC13604232](https://pmc.ncbi.nlm.nih.gov/articles/PMC13604232/)
- **PhysioNet Stress Resilience HCI (Roy & Nuamah, 2026):** [physionet.org/content/neuro-stress-resilience-hci/1.0.0/](https://physionet.org/content/neuro-stress-resilience-hci/1.0.0/) · [doi:10.13026/x3vc-p627](https://doi.org/10.13026/x3vc-p627)
- **OpenNeuro `ds007554` (Ajra et al., 2026):** *Scientific Data* ([doi:10.1038/s41597-026-08125-y](https://doi.org/10.1038/s41597-026-08125-y) · [PMC13820785](https://pmc.ncbi.nlm.nih.gov/articles/PMC13820785/)) · [doi:10.18112/openneuro.ds007554.v1.0.0](https://doi.org/10.18112/openneuro.ds007554.v1.0.0)
- **TU Berlin Cognitive EEG+NIRS (Shin et al., 2018):** *Scientific Data* 5:180003 ([doi:10.1038/sdata.2018.3](https://doi.org/10.1038/sdata.2018.3) · [PMC5810421](https://pmc.ncbi.nlm.nih.gov/articles/PMC5810421/)) · DepositOnce v2 ([doi:10.14279/depositonce-5830.2](https://doi.org/10.14279/depositonce-5830.2)); sibling Shin et al. (2017) ([doc.ml.tu-berlin.de/hBCI/](http://doc.ml.tu-berlin.de/hBCI/))
- **FEEL Emotion EEG-fNIRS (Li et al., 2026):** ScienceDB ([doi:10.57760/sciencedb.30661](https://doi.org/10.57760/sciencedb.30661))
- **MODMA (Cai et al., 2022):** *Scientific Data* 9:178 ([doi:10.1038/s41597-022-01211-x](https://doi.org/10.1038/s41597-022-01211-x) · [PMC9018722](https://pmc.ncbi.nlm.nih.gov/articles/PMC9018722/)) · UK Data Service ReShare ([reshare.ukdataservice.ac.uk/854301/](https://reshare.ukdataservice.ac.uk/854301/) · `10.5255/UKDA-SN-854301`)
- **Mumtaz MDD EEG (Mumtaz et al., 2017):** Figshare v2 ([doi:10.6084/m9.figshare.4244171.v2](https://doi.org/10.6084/m9.figshare.4244171.v2)) · *PLOS ONE* 12(2):e0171409 ([PMC5289714](https://pmc.ncbi.nlm.nih.gov/articles/PMC5289714/))
- **OpenNeuro `ds003478` (Cavanagh / Allen Lab):** [openneuro.org/datasets/ds003478](https://openneuro.org/datasets/ds003478) · [doi:10.18112/openneuro.ds003478.v1.1.0](https://doi.org/10.18112/openneuro.ds003478.v1.1.0)
- **TDBRAIN (van Dijk et al., 2022):** *Scientific Data* 9:333 ([doi:10.1038/s41597-022-01409-z](https://doi.org/10.1038/s41597-022-01409-z) · [PMC9198070](https://pmc.ncbi.nlm.nih.gov/articles/PMC9198070/)) · Synapse ([10.70303/syn25671079](https://doi.org/10.70303/syn25671079))
- **Morita & Konishi (2026):** Figshare v1 ([doi:10.6084/m9.figshare.31867723.v1](https://doi.org/10.6084/m9.figshare.31867723.v1))
- **Ruled-out repositories checked directly:** OpenNeuro `ds008892` ([doi:10.18112/openneuro.ds008892.v1.0.0](https://doi.org/10.18112/openneuro.ds008892.v1.0.0)), OpenNeuro `ds008851` ([doi:10.18112/openneuro.ds008851.v1.0.0](https://doi.org/10.18112/openneuro.ds008851.v1.0.0)), OpenNeuro `ds004514` ([doi:10.18112/openneuro.ds004514.v1.1.2](https://doi.org/10.18112/openneuro.ds004514.v1.1.2)), PhysioNet `multimodal-nback-music` ([physionet.org/content/multimodal-nback-music/1.0.0/](https://physionet.org/content/multimodal-nback-music/1.0.0/)), Zenodo SMG-SNU Boramae ([doi:10.5281/zenodo.13690792](https://doi.org/10.5281/zenodo.13690792)).
