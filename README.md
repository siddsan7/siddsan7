# Siddharth Sanjay

**AI engineer building systems that can show their work.**

I build retrieval pipelines, recommendation systems, and tools that make model decisions easier to test and inspect. I studied computer science at Arizona State University.

[Portfolio](https://siddharthsanjay.com/) · [Résumé](https://siddharthsanjay.com/resume/) · [LinkedIn](https://www.linkedin.com/in/siddharth-sanjay/) · [Email](mailto:siddsan7@gmail.com)

## Selected work

### Harmonic Color Graph · chord recommendations with evidence

I built a Python and FastAPI workbench that ranks possible next chords. Its LangGraph assistant explains the ranking using facts from the same tools musicians can inspect in the interface.

In the October production benchmark, the assistant selected the right tools in **40/40 cases** and matched intent in **9/12 intent-scored cases**. The median recommendation took **10.73 seconds**, above the **8-second** target. [Benchmark report](https://github.com/siddsan7/HarmonicColorGraph/blob/main/harmonic-color-graph/docs/eval/ai-production-2026-10-02.md) · [Walkthrough](https://siddharthsanjay.com/projects/harmonic-color-graph/#walkthrough) · [Code](https://github.com/siddsan7/HarmonicColorGraph)

### Platonic Goal Transfer · can a made-up word specify a robot’s destination?

I framed the research question and recorded my prediction before the run. AI agents designed, implemented, and ran the experiments in a simulated warehouse.

**98.05% goal success with aligned training pairs vs. 51.40% with independently paired text.** This test used made-up goal words and **6,144 episodes per condition** across 12 previously evaluated layouts. An earlier test had reached 100% even with a keyword baseline, so it could not distinguish the methods. [Alias-transfer results](https://github.com/siddsan7/platonic-goal-transfer/blob/main/docs/alias-results.md) · [Earlier test](https://github.com/siddsan7/platonic-goal-transfer/blob/main/docs/followup-results.md) · [Code](https://github.com/siddsan7/platonic-goal-transfer)

### Companion · a local capture app for Obsidian

Companion saves quick notes and source excerpts as readable Markdown in an Obsidian vault. Its decision ledger lets me set conditions for revisiting a decision when new evidence arrives.

**366 Windows checks passed, with one skipped.** The documented desktop suite covered interrupted saves, import recovery, and archive restore. A separate check opened a generated note in Obsidian. [Verification report](https://github.com/siddsan7/Companion/blob/main/docs/verification-ticket16.md) · [Code](https://github.com/siddsan7/Companion)

### TruckerPath Dispatcher OS · explainable freight ranking

I extended an existing route planner with a logistics prototype that exposes the **eight factors** behind a freight recommendation. A dispatcher can change preferences, inspect the ranking, and walk through a simulated booking with seeded data. [Walkthrough](https://siddharthsanjay.com/projects/truckerpath-dispatcher-os/#walkthrough) · [Fork and code](https://github.com/siddsan7/truckerpathpm)

I also built **ToneScope**, a native audio workbench for comparing dry and processed audio. Its independent tests check effects against numerical references and deliberately introduce faults to see whether the tests catch them. [ToneScope walkthrough](https://siddharthsanjay.com/projects/tonescope/#walkthrough) · [Evaluation design](https://github.com/siddsan7/ToneScope/tree/main/evals)

## Engineering experience

- **SkipCourse.** I refactored an academic assessment pipeline to retrieve supporting passages before a language model evaluates them. I connected Pub/Sub, Cloud Functions, Firestore, and Vertex AI so assessments could run asynchronously.
- **ASU University College.** I led development of web pages serving **5,000+ users** and mentored interns. [Experience and résumé](https://siddharthsanjay.com/resume/#experience)

## GitHub stats

**3,148 contributions in the preceding year** · **15 public repositories** · Snapshot on Nov 28, 2026. [Contribution activity](https://github.com/siddsan7#js-contribution-activity-description) · [Repositories](https://github.com/siddsan7?tab=repositories)

<a href="https://github.com/siddsan7#js-contribution-activity-description">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=siddsan7&amp;show_icons=true&amp;hide_rank=true&amp;theme=github_dark&amp;hide_border=true">
    <img alt="Live GitHub stats for Siddharth Sanjay, including commits, pull requests, and issues" src="https://github-readme-stats.vercel.app/api?username=siddsan7&amp;show_icons=true&amp;hide_rank=true&amp;hide_border=true" width="445">
  </picture>
</a>

**Tools I work with** · Python, FastAPI, LangGraph, React, TypeScript, and Google Cloud.

Outside code, I play guitar and piano, beatbox, and will usually say yes to trivia or chess.
