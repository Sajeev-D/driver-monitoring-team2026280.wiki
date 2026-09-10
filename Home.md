<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Driver Monitoring Capstone Project - Team 2026280</h1>
<p><strong>One line:</strong> A real-time, fully on-device system that detects drowsiness and distraction in commercial truck drivers from a single camera, and predicts how fatigue is trending over the course of a drive.</p>
<p><strong>Hard constraint:</strong> No data leaves the vehicle. No internet connection. All inference runs on the edge device, which rules out cloud models and shapes every architectural decision below.</p>
<hr>
<h2>Status — updated YYYY-MM-DD</h2>
<ul>
<li><strong>Where we are:</strong> [one sentence — e.g. "Front-end landmark pipeline selected and validated on webcam; moving to threshold calibration."]</li>
<li><strong>In flight this cycle:</strong> [one sentence]</li>
<li><strong>Blocked / needs a decision:</strong> [one sentence, or "Nothing blocked."]</li>
</ul>
<blockquote>
<p>Next meeting: <a href="https://github.com/Sajeev-D/driver-monitoring-team2026280/wiki/Meeting-1--%E2%80%90-2026%E2%80%9009%E2%80%9017">Meeting 1 — 2026-09-17</a></p>
</blockquote>
<hr>
<h2>Start here</h2>

Page | What's on it
-- | --
Meeting Log | Agenda and notes for every meeting, newest first
Decision Log | Every architectural decision, why we made it, what we rejected
Glossary | PERCLOS, EAR, MAR, KSS, blendshapes, LTCCS — plain-language definitions
Results | Plots, benchmark numbers, demo clips, with capture conditions
References | Primary sources, datasets, and papers we're building on
Repository | Source code


<p><strong>Supervisor:</strong> [Name]
<strong>Meeting cadence:</strong> Biweekly, 1 hour, in person. One cancellation per term available.</p>
<hr>
<h2>Open questions</h2>
<p>Things we know are unresolved. Kept current so nothing quietly rots.</p>
<ol>
<li>Verify LTCCS relative-risk figures against the primary FMCSA Analysis Brief — current numbers come from a secondary source.</li>
<li>Select the drowsiness ground-truth dataset. Candidates: NTHU-DDD, UTA-RLDD, DROZY. Distraction: AUC Distracted Driver Dataset.</li>
<li>Define the threshold validation methodology for realistic cab lighting and head pose.</li>
<li>Confirm target edge hardware and measure achievable frame rate on it.</li>
</ol>
<hr>
<h2>Conventions</h2>
<ul>
<li>Meeting pages are named <code>YYYY-MM-DD-Meeting-NN</code> and are created <strong>before</strong> the meeting, not after.</li>
<li>Every meeting page opens with a context refresh and closes with owned action items and due dates.</li>
<li>Any decision that would be annoying to reverse gets a row on the <a href="https://claude.ai/chat/Decision-Log">Decision Log</a> the same day it's made.</li>
<li>Results are posted with the date and capture conditions attached, or they aren't reproducible and don't count.</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Driver Cognitive State Monitoring — Capstone Wiki

**One line:** A real-time, fully on-device system that detects drowsiness and distraction in commercial truck drivers from a single camera, and predicts how fatigue is trending over the course of a drive.

**Hard constraint:** No data leaves the vehicle. No internet connection. All inference runs on the edge device, which rules out cloud models and shapes every architectural decision below.

---

## Status — updated YYYY-MM-DD

- **Where we are:** [one sentence — e.g. "Front-end landmark pipeline selected and validated on webcam; moving to threshold calibration."]
- **In flight this cycle:** [one sentence]
- **Blocked / needs a decision:** [one sentence, or "Nothing blocked."]

> Next meeting: [[Meeting NN — YYYY-MM-DD](https://claude.ai/chat/YYYY-MM-DD-Meeting-NN)](YYYY-MM-DD-Meeting-NN)

---

## Start here

| Page | What's on it |
|---|---|
| [[Meeting Log](https://claude.ai/chat/Meeting-Log)](Meeting-Log) | Agenda and notes for every meeting, newest first |
| [[Decision Log](https://claude.ai/chat/Decision-Log)](Decision-Log) | Every architectural decision, why we made it, what we rejected |
| [[Glossary](https://claude.ai/chat/Glossary)](Glossary) | PERCLOS, EAR, MAR, KSS, blendshapes, LTCCS — plain-language definitions |
| [[Results](https://claude.ai/chat/Results)](Results) | Plots, benchmark numbers, demo clips, with capture conditions |
| [[References](https://claude.ai/chat/References)](References) | Primary sources, datasets, and papers we're building on |
| [[Repository](https://claude.ai/)](../) | Source code |

---

## The problem

Commercial truck drivers operate long shifts on monotonous routes, a combination that produces both fatigue-related and attention-related crashes. We scope to two failure modes:

- **Drowsiness** — the driver's alertness is degrading toward microsleep.
- **Distraction** — the driver is awake but not attending to the road.

Both are justified against crash statistics from the Transport Canada National Collision Database (NCDB) and the US Large Truck Crash Causation Study (LTCCS) via FMCSA. Figures and citations live on [[References](https://claude.ai/chat/References)](References).

Existing commercial systems generally stream video off-vehicle for processing, which creates privacy exposure and a connectivity dependency that doesn't hold on rural routes. Our constraint is the differentiator.

---

## How it works

A single shared vision front-end feeds two lightweight downstream detectors, rather than running two separate deep models.

**Front-end:** MediaPipe Face Landmarker (Tasks API) produces facial landmarks, head pose, and blendshape scores per frame.

**Drowsiness path:** Eye Aspect Ratio (EAR) and Mouth Aspect Ratio (MAR) derived from landmarks, aggregated into a PERCLOS-style proxy over a rolling window, with blendshape scores as a cross-check against landmark noise.

**Distraction path:** Head pose estimation against a calibrated forward-gaze baseline, plus gaze-direction cues from the same landmark set.

**Fatigue trajectory:** Within-session prediction from the detection-score history of the current drive — i.e. is this driver's alertness declining, and how fast. This is deliberately scoped to the current session; we are not attempting across-session biomathematical modelling.

Rationale for the shared front-end and the trajectory scoping is written up on the [[Decision Log](https://claude.ai/chat/Decision-Log)](Decision-Log).

---

## Scope boundaries

**In scope:** on-device drowsiness detection, on-device distraction detection, within-session fatigue trajectory prediction, validation under realistic cab lighting and pose conditions.

**Out of scope:** cloud or hybrid inference, driver identification, across-session sleep-debt modelling as a competing implementation, intervention hardware beyond a basic alert.

**Reference, not a deliverable:** The FIPS R package implementation of biomathematical fatigue modelling is used as a benchmark curve to sanity-check our trajectory output. Producing reference curves needs only sleep-history questionnaires, no lab equipment.

---

## Team

| Member | Focus area | Currently owns |
|---|---|---|
| [Name] | [e.g. vision front-end] | [current task] |
| [Name] | [e.g. detection logic + thresholds] | [current task] |
| [Name] | [e.g. embedded deployment] | [current task] |
| [Name] | [e.g. validation + datasets] | [current task] |

**Supervisor:** [Name]
**Meeting cadence:** Biweekly, 1 hour, in person. One cancellation per term available.

---

## Open questions

Things we know are unresolved. Kept current so nothing quietly rots.

1. Verify LTCCS relative-risk figures against the primary FMCSA Analysis Brief — current numbers come from a secondary source.
2. Select the drowsiness ground-truth dataset. Candidates: NTHU-DDD, UTA-RLDD, DROZY. Distraction: AUC Distracted Driver Dataset.
3. Define the threshold validation methodology for realistic cab lighting and head pose.
4. Confirm target edge hardware and measure achievable frame rate on it.

---

## Conventions

- Meeting pages are named `YYYY-MM-DD-Meeting-NN` and are created **before** the meeting, not after.
- Every meeting page opens with a context refresh and closes with owned action items and due dates.
- Any decision that would be annoying to reverse gets a row on the [[Decision Log](https://claude.ai/chat/Decision-Log)](Decision-Log) the same day it's made.
- Results are posted with the date and capture conditions attached, or they aren't reproducible and don't count.