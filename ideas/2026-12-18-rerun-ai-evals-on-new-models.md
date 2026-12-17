---
title: Re-evaluating new AI models with established evaluation frameworks
created: 2026-12-18
status: new
summary: Re-run published gen-AI evaluation frameworks (e.g. IP guardrails in image models) on the latest models and publish independent reports on arXiv
easy_win: false
---

## The idea

There are well-established evaluation frameworks and technical reports for assessing the capabilities and risks of generative AI models, but the models they evaluate go out of date as newer ones are released.

Revisit these frameworks and apply them to the latest generation of models. Example: take the recent technical report on evaluating IP guardrails in image generation models, use the original authors' framework (with credit), and evaluate the latest image generation models against the same benchmarks.

Could extend beyond IP detection to safety, quality, alignment and robustness, across image, video and other generative models.

## Why it excites me

Build on existing research and keep its evaluations relevant as the generative AI landscape evolves. The value added:

- Bringing existing evaluations up to date with the latest models.
- A consistent, framework-based comparison across models.
- Independent technical reports with findings, observations and comparisons.
- Results public on platforms like arXiv for the community to reference and cite.

## Brainstorm notes

Shortcomings to watch for:

- **Novelty:** "same benchmark, newer models" may read as incremental. Add trends across model generations, where the original framework breaks, or a small extension.
- **Judge drift:** many frameworks grade with a specific (possibly retired) model, so scores may not compare to the original paper. Re-run a few old models as a baseline if possible.
- **Contamination and saturation:** new models may have trained on the benchmark, or all score near 100%.
- **Moving targets:** closed models update silently. Record exact versions, dates, settings and seeds.
- **Terms of service:** probing IP or safety guardrails can break provider rules and get accounts banned. Check policies; use researcher / red-team programs.
- **Legal risk in IP evals:** publishing generated images of copyrighted characters can itself be infringement. Report scores, withhold or blur images.
- **Responsible disclosure:** tell vendors about serious safety gaps before publishing.
- **Licenses and credit:** check benchmark data licenses; contact original authors (they may share code or co-author).
- **Cost:** image and especially video APIs get expensive at benchmark scale.
- **arXiv logistics:** first-time submitters need an endorsement.

Possible upgrade: a living leaderboard site, with an arXiv report every few months, so it doesn't go stale like the originals.

Open question: which framework to try first.

## Log
- 2026-12-18: captured
