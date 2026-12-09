# Project brief

Read this first. It explains where the project came from, what it is for, and what "done" might look like. It was written on 2026-12-08, when the project restarted from scratch.

## Where this project came from

This project started as a summer research internship (Ladder Internships, "Project 5"). The assignment was broad:

> Analyze mental-health datasets with AI/ML methods to improve how mental health is characterized and to support decisions about clinical depression treatment. Build an MVP (minimum viable product) analysis pipeline.

The brief listed the expected output as "MVP code". It also asked for Python skills, with general data-analysis and AI/ML experience (PyTorch preferred) as a bonus.

The internship has now ended. The student paused the work partway through and did not finish the weekly deliverables. They are restarting with a clean repo so they can finish the project properly and present it to their internship manager.

The original internship documents are stored **locally only** in `context/internship/` (see [Internship files](#internship-files)). They are not committed, because they are internal handouts and this repo is public.

## The research idea

**Question:** Can a cheaper setup with *fewer* brain sensors still tell people with depression apart from healthy people about as well as the full setup?

Some key words:

- **EEG** (electroencephalography) measures tiny electrical signals from the brain through electrodes on the scalp.
- **fNIRS** (functional near-infrared spectroscopy) shines harmless near-infrared light into the head. It measures changes in blood oxygen, which rise and fall with brain activity.
- A **channel** is one recorded signal. An EEG channel comes from one electrode. An fNIRS channel comes from one light-source-and-detector pair.
- **Classification** means training a computer model to sort recordings into groups. Here the groups are "major depressive disorder (MDD)" and "healthy control".

**Why it matters:** Research setups use many sensors. They are expensive, slow to put on, and uncomfortable. If a small setup keeps most of the accuracy, cheaper and easier brain measurement becomes more realistic. That is still a **research** question. This project cannot produce a clinical diagnostic tool.

**What seems new:** Yi et al. (2023) combined EEG and fNIRS to classify depression. They compared EEG-only, fNIRS-only, and combined models, but they did not test physically removing sensors. Testing reduced sensor sets on the same data is the gap this project explores. Check this claim again before writing it in a paper.

## Data situation (as of 2026-12-08)

| Dataset | What it is | Status |
|---|---|---|
| **Yi et al. 2023** (depression vs. healthy, EEG + fNIRS) | The main dataset for the real question. | Available **only by request** from the authors. **No request has been sent yet.** A draft email is in [`yi-data-request.md`](yi-data-request.md). |
| **PhysioNet EEG–fNIRS stress dataset** | Public, free to download. Measures stress-task conditions, **not** depression. | Available now. A possible main dataset if Yi never arrives. |

Verified facts about both datasets, plus the author contacts, are in [`known-facts.md`](known-facts.md).

**The Yi data may never arrive.** The student really wants it, but the project must still produce a result without it. The fallback is not decided yet. Each option changes the question a little:

- **PhysioNet only.** It keeps EEG + fNIRS and the reduced-sensor idea, but the target becomes stress-task condition, **not depression**.
- **A public EEG-only depression dataset.** It keeps depression and the reduced-sensor idea, but drops fNIRS. Candidates mentioned from memory, **not yet verified**:
  - **MODMA** (Lanzhou University). Reported to include a 128-electrode EEG set and a 3-electrode forehead EEG set. Access is by application.
  - **Mumtaz et al. 2016**. Reported as 19-electrode EEG, MDD vs. healthy, publicly downloadable.
- **Run both**, then swap in Yi if it arrives.

Checking which public depression datasets really exist, and how to get them, is an early research task.

## The Mohamed headset (where the idea came from)

Mohamed et al. (2021) built a cheap prototype headset. Its parts cost about USD 130. It used 2 EEG electrodes at Fp1/Fp2 on the forehead and 6 fNIRS light paths. It was never tested on people with depression. It inspired this project's question: is a tiny setup like this good enough?

No available dataset matches its exact layout. Yi has no Fp1/Fp2. PhysioNet has no Fp1/Fp2 either, but its AF3/AF4 electrodes plus forehead fNIRS come close. So the project can test **"a Mohamed-sized setup"** (2 EEG + about 6 fNIRS), or a forehead-only approximation, but **not the Mohamed device itself**. Details are in [`known-facts.md`](known-facts.md), section 3.

## What "done" looks like (student's words, to be sharpened)

The student wants:

1. **A real result**, something interesting and solid enough to submit to a **student research conference** (a paper or poster).
2. **A final presentation for their internship manager**, matching the internship's final deliverable (see below).

Earlier internship deliverables (Weeks 1–6) are **not** needed.

An honest note on "a good result": nobody can promise in advance that fewer sensors will work well. A careful study that finds "accuracy drops a lot below N sensors" is also a real, presentable result. The goal is a trustworthy answer, not a particular answer.

The first planning session should pin down:

- what counts as "finished"
- which conference, and its format and deadline
- what to do if the Yi data never arrives

## The internship's final deliverables

These come from the internship's weekly expectations outline (Weeks 7–8). This is the part the student still wants to deliver:

- **Final slide deck** on project outcomes and possible next steps and directions for the project. The internship asked for this to be submitted before the final meeting.
- **Final presentation** covering the full project: outcomes and lessons learned. **Include a link to the GitHub repo in the slides.**
- **Testing report** (Week 7): how the work was checked. Could be folded into the deck as a short "how we checked the results" section.

The outline also asked for an initial README/LICENSE in a public repo. This repo has both.

General expectations from the outline: take ownership, keep the manager informed, and use the meeting to discuss outcomes and lessons learned.

## Lessons from the first attempt

- The first attempt spent a long time on planning: many research notes, a decision map with about a dozen decision tickets, and a mock-up of the workflow. It never reached any results. **This time, keep planning short and go straight to the main analysis.** The student does **not** want a separate practice or pilot analysis first. Plan only what the main analysis needs, then build it.
- The student found dense screens and long explanations hard to use. A one-step-at-a-time view worked better. **Keep outputs short, and show one action and its outcome at a time.**
- Some facts from the first attempt are worth keeping. They are in [`known-facts.md`](known-facts.md), so they don't need to be researched again.

## Internship files

These are stored in `context/internship/`, which is listed in `.gitignore` and **never committed**:

| File | What it is |
|---|---|
| `internship-deliverables-outline.docx` (+ `.txt` copy) | The 8-week weekly deliverables outline. It is a template from another project, so ignore its EHR/quantum-safe specifics. The deliverable structure applies. |
| `internship-project-options.pdf` (+ `.txt` copy) | The project options list. Project 5 is this project. |
| `past-project-neuroinsight-report.pdf` | A past intern team's mental-health project (fMRI + 3D CNN). Use it for inspiration only, not as requirements. |

If these files are missing (for example, in a fresh clone), they are in the student's earlier local folder, `../medical-ai/docs/source-material/`.

Do not paste the internal documents verbatim into public GitHub issues. Summarize them instead.
