<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/mark-dark.svg">
  <img align="right" src="assets/mark-light.svg" width="46" height="46" alt="gjmhandsome">
</picture>

# Galen · AI Engineer

I build TypeScript tools to trace agent runs, check when a human can still intervene and catch regressions.

I worked on frontend infrastructure and developer platforms at a leading internet company. I then spent four years working on infrastructure and platform architecture in financial services.

**What does “Reject” actually stop?** In [AgentLab](https://github.com/gjmhandsome/agentlab), two agents finish reading source files before the approval prompt appears. You can still stop the editor from writing a guide.

[**Find the early approval →**](https://gjmhandsome.github.io/trace-review/) · [Compare approved and rejected runs](https://gjmhandsome.github.io/projects/#handoff) · [Run locally](https://github.com/gjmhandsome/agentlab/blob/main/docs/trace-review.md)

I moved the approval request one event earlier in a copy of the recording. The checker flags event 12. Switch to **Reordered** and the two reads finish in the opposite order. That run is valid. The demo uses three scripted agents and needs no API key.

[Why two valid traces can disagree](https://gjmhandsome.github.io/writing/two-valid-traces/) · [About me](https://gjmhandsome.github.io/about/) · [Portfolio](https://gjmhandsome.github.io/) · [Engineering notes](https://gjmhandsome.github.io/writing/) · [Contribution snake](#user-content-contribution-snake)

## What happens around an approval?

- [**Spanfold**](https://gjmhandsome.github.io/spanfold/#agentlab-parallel) · The two reads in AgentLab’s approved run overlapped by about 400 µs. Why did this run still take longer than the serial one? Compare the two recordings or open your own OpenTelemetry trace. [Source](https://github.com/gjmhandsome/spanfold)
- [**AI Automation**](https://github.com/gjmhandsome/ai-automation/blob/main/docs/recovery.md) · A worker saves a release draft, then stops before reporting success. Restart it or race four workers. Only one draft is committed to the local SQLite database.
- [**Context Budget**](https://gjmhandsome.github.io/context-budget/) · What did the reviewer get to read? Set the limit to 350 bytes. Pinning the policy drops the code. Adding 11 bytes instead drops the test. [Source](https://github.com/gjmhandsome/context-budget)

## What would you ship?

I tested two retrieval rules on the manuals for a fictional notebook app. [Six answers changed while the score stayed at 6/12](https://gjmhandsome.github.io/writing/six-out-of-twelve/).

- [RAG Engineering](https://github.com/gjmhandsome/rag-engineering/tree/main/experiments/holdout) · A stricter rule rejected three more unsupported answers. Which useful passages disappeared with them?
- [LLM Evaluation](https://github.com/gjmhandsome/llm-evaluation) · Compare those two runs by case ID or bring your own saved outputs. A new pass cannot cancel a regression.

## Get in touch

Where did an agent do something you didn’t expect? [Email me](mailto:gjmhandsome@gmail.com) with a short, anonymized example.

## Contribution snake

This snapshot includes my [retrospective AI study notes](https://github.com/gjmhandsome/ai-learning-notes), compiled starting in December 2026. Their dates organize topics and don’t indicate when I did the work.

<picture>
  <source media="(max-width: 820px) and (prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/snake-mobile-still-dark.svg">
  <source media="(max-width: 820px) and (prefers-reduced-motion: reduce)" srcset="assets/snake-mobile-still-light.svg">
  <source media="(max-width: 820px) and (prefers-color-scheme: dark)" srcset="assets/snake-mobile-dark.svg">
  <source media="(max-width: 820px)" srcset="assets/snake-mobile-light.svg">
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/snake-still-dark.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/snake-still-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/snake-dark.svg">
  <img src="assets/snake-light.svg" width="100%" alt="A snake spells GALEN across a 2018 to 2026 calendar that includes retrospective study entries.">
</picture>

<sub>Snapshot taken on December 30, 2026. Green squares combine contributions across years by week and weekday. Each mobile column spans two weeks.</sub>
