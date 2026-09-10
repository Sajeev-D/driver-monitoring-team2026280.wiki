<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Driver Monitoring Capstone Project - Team 2026280</h1>
<p><strong>One line:</strong> A real-time, fully on-device system that detects drowsiness and distraction in commercial truck drivers from a single camera, and predicts how fatigue is trending over the course of a drive.</p>
<p><strong>Hard constraint:</strong> No data leaves the vehicle. No internet connection. All inference runs on the edge device, which rules out cloud models and shapes every architectural decision below.</p>
<hr>

## Status — updated YYYY-MM-DD

- **Where we are:** [one sentence — e.g. "Front-end landmark pipeline selected and validated on webcam; moving to threshold calibration."]
- **In flight this cycle:** [one sentence]
- **Blocked / needs a decision:** [one sentence, or "Nothing blocked."]

> Next meeting: [[Meeting 1 — 2026-09-17](https://github.com/Sajeev-D/driver-monitoring-team2026280/wiki/2026%E2%80%9009%E2%80%9017%E2%80%90Meeting%E2%80%901)](2026-09-17-Meeting-1)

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

## Team

| Member | Focus area | Currently owns |
|---|---|---|
| [Name] | [e.g. vision front-end] | [current task] |
| [Name] | [e.g. detection logic + thresholds] | [current task] |
| [Name] | [e.g. embedded deployment] | [current task] |
| [Name] | [e.g. validation + datasets] | [current task] |

**Supervisor:** [Name]

---

## Conventions

- Meeting pages are named `YYYY-MM-DD-Meeting-NN` and are created **before** the meeting, not after.
- Every meeting page opens with a context refresh and closes with owned action items and due dates.
- Any decision that would be annoying to reverse gets a row on the [[Decision Log](https://claude.ai/chat/Decision-Log)](Decision-Log) the same day it's made.
- Results are posted with the date and capture conditions attached, or they aren't reproducible and don't count.