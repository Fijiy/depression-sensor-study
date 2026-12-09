# Known facts carried over from an earlier attempt

This file lists facts that were already checked against original sources, so this project does not have to research them again. They were checked between August and September 2026 in an earlier attempt at this project. Contact details were checked on 25–26 August 2026, and the Yi corresponding-author list was checked again on 8 December 2026. The earlier attempt's plans and decisions are **not** included here. Sources can change and old notes can be wrong. Before you rely on a fact for a result, a slide, or an email, check its source link again.

**Key terms.** *EEG* (electroencephalography) measures the brain's electrical activity with small electrodes on the scalp. *fNIRS* (functional near-infrared spectroscopy) shines near-infrared light into the head and measures changes in blood oxygen. A *channel* is one recorded signal stream. It is not always one physical sensor. For example, one fNIRS channel needs a light source and a detector. *Classification* means a computer model sorts each person into a group, such as "depression" or "healthy." *MDD* means major depressive disorder. *HC* means healthy control.

## 1. Yi et al. 2023: the main target dataset

**Paper:** Yi et al., "Automatic depression diagnosis through hybrid EEG and near-infrared spectroscopy features using support vector machine," *Frontiers in Neuroscience* 17:1205931 (2023). [DOI](https://doi.org/10.3389/fnins.2023.1205931) · [PMC full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC10483285/)

| Item | Fact from the paper |
|---|---|
| Participants | 55 total: 25 MDD and 30 HC. No dropouts were reported. |
| Diagnosis | Two psychiatrists interviewed participants using DSM-V criteria. HAMD-24 (a depression rating scale) measured severity. Participants had no psychiatric medication in the previous two weeks. |
| Task | Six minutes of rest, eyes closed, awake. EEG and fNIRS were recorded at the same time. |
| EEG | NeuSen W device (32-channel). 28 locations recorded at 500 Hz (500 samples per second): Fz, F3, F4, F7, F8, FC1, FC2, FC5, FC6, Cz, C3, C4, T7, T8, CP1, CP2, CP5, CP6, Pz, P3, P4, P7, P8, PO3, PO4, Oz, O1, O2. T7 and T8 were removed because of muscle noise, so **26 were analyzed**. Average reference. **Fp1 and Fp2 were not recorded.** |
| fNIRS | OctaMon device. 8 forehead channels (8 light sources, 2 detectors), 35 mm source–detector distance, 760 and 850 nm light, 10 Hz. Channels 1–4 are on the right and 5–8 on the left ([Figure 1](https://www.frontiersin.org/files/Articles/1205931/fnins-17-1205931-HTML/image_m/fnins-17-1205931-g001.jpg)). Only oxygenated hemoglobin (HbO2) was analyzed. |
| Data analyzed | EEG: four clean 40-second pieces per person, averaged into one brain-network summary per person. fNIRS: three minutes of HbO2. |
| Model | EEG and fNIRS features were joined into one table (55 people × 67 features). LASSO picked features, then a linear support vector machine (SVM) classified. Testing used leave-one-participant-out cross-validation. |

**Reported results** ([paper](https://www.frontiersin.org/journals/neuroscience/articles/10.3389/fnins.2023.1205931/full); fNIRS-only from the [supplement](https://www.frontiersin.org/api/v4/articles/1205931/file/Data_Sheet_1.docx/1205931_supplementary-materials_datasheets_1_docx/1)):

| Setup | Accuracy | ROC AUC | Correct (HC / MDD) |
|---|---|---|---|
| EEG only | 81.8% | 0.87 | 26/30 / 19/25 |
| fNIRS only (supplement only) | 69% | 0.64 | 23/30 / 15/25 |
| EEG + fNIRS | 92.7% (SD 0.036) | 0.94 | 27/30 / 24/25 |

**Data availability statement (exact words):** "The datasets generated for this study are available on request to the corresponding author." There is no public download link. The paper does not describe the file format or reuse conditions ([PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10483285/)).

**What Yi et al. did NOT do:**

- They did not physically reduce sensors. They reported no 2-electrode, 6-fNIRS-channel, or other small-layout model, and no search over sensor locations.
- LASSO picked *features* (math summaries), not sensors. Several chosen EEG features are whole-network measures that still need all 26 electrodes. Of the 19 final hybrid features, 4 are single-channel fNIRS features (sampEn_ch1, ch2, ch6, ch7) ([Figure 7](https://www.frontiersin.org/files/Articles/1205931/fnins-17-1205931-HTML/image_m/fnins-17-1205931-g007.jpg)).
- Removing T7 and T8 was noise cleanup, not sensor optimization.
- They had no external test group (all results come from the same 55 people).

**Caveats about their validation.** These are reporting gaps, not proof of mistakes:

- The paper does not clearly say that feature selection and scaling were redone inside every test fold. Backward feature elimination chose the subset with the "highest recognition accuracy" during LOOCV. If the same test results were used to choose and to score, the 92.7% would be too optimistic. This is the risk of *data leakage*: information from the test people leaking into training.
- An SD of 0.036 is reported, but plain leave-one-out testing does not produce one. The paper does not explain where it came from.
- The paper does not say how precision and recall were averaged. They match a macro-average (each group counts equally), but that is an inference.

**Conflict in the old notes about the supplement.** One check (24 Aug 2026) read the supplement and took the fNIRS-only numbers from it. A later check (4 Sep 2026) could not download it (the PMC link returned a web challenge page). Re-read the supplement yourself before citing the fNIRS-only result.

## 2. How to request the Yi data

The paper lists **three corresponding authors**. Requests formally go to them ([PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10483285/), confirmed 8 Dec 2026). All addresses below were published in scholarly papers. A published address shows that someone used it once. It does not prove the mailbox is still read.

| Person | Role in paper | Best address | Evidence it is current |
|---|---|---|---|
| Jinyan Sun | Corresponding author; School of Medicine, Foshan University | `jinyansun@fosu.edu.cn` | Same address in 2024 and 2025 papers ([PubMed 38855665](https://pubmed.ncbi.nlm.nih.gov/38855665/), [PubMed 39271069](https://pubmed.ncbi.nlm.nih.gov/39271069/)) |
| Jiaquan Liang | Corresponding author; Third People's Hospital of Foshan | `liangjiaquan@muc.edu.cn` | Same address in 2026 papers ([PubMed 41389395](https://pubmed.ncbi.nlm.nih.gov/41389395/)). Also published: `417891714@qq.com` (2025, [PubMed 40774519](https://pubmed.ncbi.nlm.nih.gov/40774519/)) |
| Zhifeng Hao | Corresponding author (supervision); now Shantou University | Paper lists `2297278685@qq.com`; newer institutional `haozhifeng@stu.edu.cn` | Newer address in 2025 papers ([AAMAS 2025](https://www.ifaamas.org/Proceedings/aamas2025/pdfs/p2392.pdf), [Sensors 2025](https://www.mdpi.com/1424-8220/25/11/3303)) |
| Li Yi | First author and data curator; not a corresponding author | `yili_elaine@163.com` | Printed in an April 2023 paper by the same team ([PMC10072005](https://pmc.ncbi.nlm.nih.gov/articles/PMC10072005/)). Not reconfirmed later. |

Name note: in "Li Yi", **Yi is the family name**, so cite as "Yi L". An ORCID that OpenAlex links to "Li Yi" (0000-0003-4117-8828) belongs to a **different person**. Do not use it.

**Formal route:** email a corresponding author. Jinyan Sun or Jiaquan Liang are the closest to the data. They are at the Foshan sites where the data were collected, while Hao's listed role was supervision. Li Yi is a reasonable extra contact but not the formal route. Do not guess other email addresses or look for personal phone numbers.

**Status:** as of **2026-12-08, the student has NOT sent a data request yet.** No author has been contacted.

## 3. Mohamed et al. 2021: the cheap prototype headset

**Paper:** Mohamed et al., *Sensors* 21(22):7703 (2021). [DOI](https://doi.org/10.3390/s21227703) · [PMC full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC8625300/)

- **Cost:** about KRW 151,180 / USD 130. This leaves out LEDs, light detectors, and soldering, so it is **not** a full build price. A current price is unknown.
- **EEG:** 2 channels at **Fp1 and Fp2** (forehead), 250 Hz. Two more electrodes behind the ears (A1, A2) act as reference and ground. The paper does not say which side does which.
- **fNIRS:** 2 LEDs (735 and 850 nm) and 5 detectors make **6 paths**, 8 Hz. Four paths are 30 mm long. Two are 5 mm "short" paths, which mostly see scalp and skull, so they help remove non-brain signal. So "6 channels" means 4 brain-sensitive paths + 2 helper paths.
- **Testing:** electronics tests, phantom tests, and simple recordings (resting, blinking, eyes open/closed, arm-cuff test) on healthy people. **No depression testing.** The participant count is not clearly stated.

**Why Yi's data cannot reproduce this layout** ([Mohamed](https://pmc.ncbi.nlm.nih.gov/articles/PMC8625300/) vs [Yi](https://www.frontiersin.org/journals/neuroscience/articles/10.3389/fnins.2023.1205931/full)):

| Part | Mohamed | Yi |
|---|---|---|
| EEG sites | Fp1, Fp2 | Fp1 and Fp2 not recorded |
| Reference | Behind the ears | REF/GND named, location not given |
| fNIRS layout | 2 sources, 5 detectors; 4 × 30 mm + 2 × 5 mm | 8 sources, 2 detectors; all 8 at 35 mm; no short paths |
| Wavelengths | 735 / 850 nm | 760 / 850 nm |

You can test the same *number* of sensors (2 EEG + 6 fNIRS) in Yi's data. That is a sensor-count test, not a copy of the Mohamed headset. Deleting channels from a big device also keeps that device's noise and contact quality. It does not show how a cheap device would perform.

**PhysioNet comes closer to the Mohamed layout, but it is still not a match.** PhysioNet's 32 EEG sites, from its [coordinate file](https://physionet.org/files/neuro-stress-resilience-hci/1.0.0/EEG_32_Channel_mapping.xyz), are AF3, AF4, F7, F8, F3, Fz, F4, FT7, FT8, FC5, FC3, FC4, FC6, C5, C1, Cz, C2, C6, CP3, CP4, CP1, CP2, P7, P3, Pz, P4, P8, PO7, PO3, PO4, PO8, and Oz. That list has **no Fp1 or Fp2**. AF3 and AF4 sit just behind them, and the fNIRS optodes cover the forehead. So "AF3 + AF4 EEG + forehead fNIRS" is a *forehead-only approximation* of the Mohamed idea. But PhysioNet measures stress, not depression (see section 4).

## 4. PhysioNet EEG–fNIRS stress dataset: public, no depression labels

**Dataset:** Roy and Nuamah, "Neurophysiological Dataset of Stress Resilience During Human-Computer Interaction," version 1.0.0, PhysioNet (27 Feb 2026). [Dataset page](https://physionet.org/content/neuro-stress-resilience-hci/1.0.0/) · DOI [10.13026/x3vc-p627](https://doi.org/10.13026/x3vc-p627) · License: ODbL 1.0. Downloads work without a login.

**Important: this dataset measures stress during a computer task. It has no depression labels.** Results from it are about stress-task conditions only. They are not evidence about depression.

| Item | Fact |
|---|---|
| Participants | 35 (IDs p01–p37, without p14 and p23; 22 M, 13 F). Ages are given as bands, not exact ages. |
| Device | g.Nautilus fNIRS-32 hybrid (g.tec): 32 EEG channels plus 8 frontal fNIRS channels (760/850 nm). AFz is ground; the EEG reference is not stated. |
| fNIRS layout | Sources at Fp2, AFF6, AF8, AF4, Fp1, AFF5, AF3, AF7; detectors at AF6, AF5. |
| Sampling | Time row steps by 0.004 s = **250 Hz** for all signals in the file. The maker's specs say fNIRS natively runs at 10 Hz ([g.tec specs](https://www.gtec.at/product/gnautilus-wireless-eeg-fnirs/)), so optical data were likely resampled. The native rate was not verified. |
| Task | MATB-II computer task: 1 min rest, then 6-min blocks: Working Baseline → Stress 1 → Recovery 1 → Stress 2 → Recovery 2 ([README](https://physionet.org/files/neuro-stress-resilience-hci/1.0.0/README.txt)). |
| Labels | One CD-RISC-10 resilience total per person (observed range 19–40). **No** high/low group column and **no** depression column ([demographics CSV](https://physionet.org/files/neuro-stress-resilience-hci/1.0.0/demographicCDrisk.csv)). Task blocks must be rebuilt from event pulses. |
| Size | The 35 paired CSV files total 20,308,899,390 bytes (about 20.3 GB). |

**File format.** One CSV per person. Each *row* is a signal and each *column* is a time point. There is no header. The documented rows are: 1 = time, 2–17 = optical density, 18–33 = hemoglobin concentration, 34–65 = EEG, 66–73 = eye tracking, 74 = events.

**Quirks found by actually opening the files** (all 35 files were downloaded and matched their published checksums):

- **p25–p37 have 66 rows, not 74.** They have no eye-tracking rows, and events are in row 66.
- Events are single "1" pulses that mark block starts. They are not condition codes. Most people have 5 pulses, and the first pulse comes well after 60 s.
- **p15, p25, p26** have extra pulses. Their notes say which pulses to use. **p11** has 6 pulses with no note explaining the extra one.
- **p16 is incomplete.** It ends at 1,260.652 s, only 41 s into Stress 2. Its note says "24 minutes" and its task log runs to 29:50, so the sources disagree.
- **EEG channel order is uncertain.** The coordinate file ([.xyz](https://physionet.org/files/neuro-stress-resilience-hci/1.0.0/EEG_32_Channel_mapping.xyz)) and the Methods text disagree at positions 4–7 and 20–22. Signal similarity fits the coordinate-file order better in 33 of 35 people, but this is an inference.
- **fNIRS rows:** optical rows pair up as (2,3)…(16,17) and map to concentration rows (18,19)…(32,33). This was shown numerically in all 35 files. The conversion math fits even rows = 850 nm, odd = 760 nm, and even concentration rows = HbO, odd = HbR. That is a strong numerical fit, **not** author confirmation. Which physical source each pair belongs to is unknown.
- **Units are not documented.** Earlier work *assumed* EEG is in microvolts (µV) and concentrations are in millimolar (mM). These are assumptions. µM is also possible for concentrations.
- **Signal quality:** some EEG channels show a big spike at startup and then an almost flat signal. A strict "every channel must be clean" rule shrank full coverage from 33 to 22 people even before any spike limit was applied.

## 5. Related work

- **Yi et al. 2023** (above) already published hybrid EEG–fNIRS depression-vs-healthy classification. That alone is not new.
- **Choosing among many sensor sets can fool you.** When many options are tried on a small dataset, the winner may be partly lucky. Keep the people used for choosing separate from the people used for the final test (Cawley and Talbot 2010, [JMLR](https://jmlr.org/papers/v11/cawley10a.html)).
- **Other combined headsets exist.** An example is a dry-electrode system with 16 EEG and 8 fNIRS channels ([DOI](https://doi.org/10.1109/TBME.2018.2866550); only its abstract was read in the earlier attempt).

The earlier attempt did **not** run a focused search for papers that reduce EEG + fNIRS sensors for depression. Whether this exact question is new is **still unknown**. Do that search early.

## 6. Open unknowns

- **Yi data package:** file format, raw versus processed signals, channel names and order, units, whether EEG and fNIRS are time-matched per person, the real usable participant count, individual HAMD scores, and reuse permissions. None of this can be known until the files arrive.
- **Whether the authors will reply or share** the data, and on what terms.
- **Yi supplement contents.** Re-read it to confirm the fNIRS-only result (see the conflict note in section 1).
- **PhysioNet:** EEG reference, true units, the physical fNIRS wiring, the native fNIRS rate, the meaning of p11's extra pulse, and why p16's sources disagree.
- **Mohamed device:** full current cost, and how it would perform on real depression data (never tested).
