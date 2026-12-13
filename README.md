# EVS Final Exam Trainer

An adaptive practice quiz for **IACHY101 / BACHY101 Environmental Sciences (Fall 2026–27)**: 1,106 multiple-choice questions covering all six modules.

**Live site:** https://thanmayroobanathans.github.io/evs/

## Getting started

Use the live site, or open `index.html` in any modern browser. There is no build step and no dependency to install. Progress is saved in the browser's `localStorage`. Pushes to `main` are published to GitHub Pages by `.github/workflows/jekyll-gh-pages.yml`.

## Study modes

| Mode | Purpose |
|---|---|
| Adaptive practice | Chooses the next question from what you know and what you are about to forget |
| Mock exam | 40 questions spread across modules by syllabus share, with no feedback until the end |
| Fix my mistakes | Only questions you have answered wrongly |
| Trap drill | Conflicting numbers in the notes, 20- vs 100-year values and look-alike facts; each needs two correct answers in a row |
| Unseen only | Questions you have not yet answered |
| Topic drill | Tap any topic bar |

## How it adapts

- **Kalman filter per topic.** The measurement model is `P(correct) = 0.25 + 0.73·σ(m)`, which includes the four-option guessing floor and a 2% slip rate. Uncertainty grows on topics you have not practised recently, to model forgetting.
- **Thompson sampling** chooses the topic with the most sampled marks at risk.
- **Half-life regression** brings each question back when its predicted recall falls to 90%.
- **Trap queue.** Each miss is tagged with a reason (didn't know it, misread, mixed up facts, number slip); misreads, mix-ups and slips go into the trap queue.
- **Monte Carlo score prediction** simulates 3,000 papers to estimate the chance of 40/40 and of 38 or more.

This engine is reused by the India Studies and Applied Chemistry trainers.
