---
title: How to Tell Whether Content Was Written by AI or a Human
description: "There are three ways to detect whether content is AI- or human-written: statistical detectors, watermark detection (like SynthID, reliably readable only by the embedder), and manual signal-reading. This post compares their accuracy and limits, and explains what you should actually be checking in SEO practice."
target_keyword: ai content detection
intent: commercial
cluster: AI Content
author: GeoSeoToday
date_published: 2026-07-12
date_updated: 2026-12-10
enhanced: true
translations:
  zh-hant: detect-ai-content
  zh-hans: detect-ai-content
---
# How to Tell Whether Content Was Written by AI or a Human

**There are three routes to detecting whether a piece of content is AI- or human-written: statistical AI detectors (fast but high false-positive rates), watermark detection (like SynthID, reliable in principle but needing a detector matched to the watermark configuration, which ordinary users can't easily get), and manual signal-reading (gauging filler density and information gain).** The bottom line first: no publicly available tool gives you a 100% answer — and for SEO practice, "was this written by AI?" is not even the question that matters most. "Is it valuable?" is.

## Method one: statistical AI detectors

The AI detectors on the market (GPTZero, Originality.ai, Copyleaks, and the like) all work on roughly the same principle: they analyze a text's **perplexity** (how predictable the word choices are) and **burstiness** (variation in sentence length). AI text tends toward even word choice and steady sentence structure; human writing runs long then short, with the odd strange word choice thrown in.

The limits are just as clear:

- **The false-positive rate is not negligible.** Vendors claim 85–99% accuracy, but independent tests consistently show real-world performance below the claims — especially the false positive of "flagging human writing as AI." OpenAI pulled its own detector in July 2023 precisely because accuracy was too low; the numbers it had published were that it [correctly flagged only 26% of AI-written text and mislabeled 9% of human-written text as AI](https://openai.com/index/new-ai-classifier-for-indicating-ai-written-text/).
- **Non-native writers get hurt the most.** Conservative word choice and tidy sentence structure make human text statistically look a lot like AI. One arXiv study found that popular GPT detectors [consistently misclassified writing by non-native English speakers as AI-generated](https://arxiv.org/abs/2304.02819).
- **Mixed content is nearly impossible to score.** An AI first draft plus a human rewrite, or human writing with an AI polish, lands the score in a gray zone.

Where it fits in practice: **fine as a signal, useless as evidence.** Any decision that leans on a detector score as its sole basis — flagging a student for cheating, rejecting a submission — does not hold up.

## Method two: watermark detection (SynthID)

Google DeepMind's SynthID takes a different tack: instead of guessing after the fact, it **embeds extra information into the token-probability distribution at the moment of generation** ([Google DeepMind's description](https://deepmind.google/discover/blog/watermarking-ai-generated-text-and-video-with-synthid/)), and later compares the statistical pattern to estimate whether the model produced the text. In theory this is the most reliable method — but the crucial limitation is that a detector has to match a specific watermark configuration, and [that configuration is meant to be kept private](https://huggingface.co/blog/synthid-text); what's been released is tooling and examples, not a universal detector. **For ordinary users there is effectively no ready-made tool**; whether and how Google uses it in Search has not been disclosed.

This has real consequences for SEO. Field tests showed 20-plus new sites publishing content produced entirely with Gemini 3.0 getting almost no indexing from Google — the inference (not an official Google statement) being that SynthID lets Google "read" pure Gemini output; switching to a different model for the final draft restored indexing. In other words: **what you can't detect, Google may well be able to.** For the details, see [What Is the SynthID Watermark?](/en/blog/what-is-synthid/).

Note that Google's published policy focus is content value, not production method — its [spam policies](https://developers.google.com/search/docs/essentials/spam-policies) say scaled content abuse applies "no matter how it's created." Google has not publicly said whether or how SynthID is used in Search; you weigh the gap between the official line and what the field is seeing for yourself. DeepMind also notes that when text is [thoroughly rewritten or translated, detection confidence can be greatly reduced](https://deepmind.google/discover/blog/watermarking-ai-generated-text-and-video-with-synthid/).

## Method three: manual signal-reading

No tool — just the characteristics of the content itself. The tells of straight-from-AI text:

1. **Zero concrete facts.** No numbers, prices, or dates, just "significantly improves" and "worth taking seriously."
2. **Symmetrical paragraph structure.** Every H2 section is almost exactly the same length, each one "definition + three bullet points + a wrap-up."
3. **No first-hand fingerprints.** No case details, no accounts of failure, no "when we actually tested it we found."
4. **So neutral it takes no stance.** Every option "has its pros and cons, depending on your needs."
5. **Filler openings and closings.** "In today's rapidly changing era…"

Manual reading can't tell you "whether AI was used," but it can tell you "whether anyone was minding the store" — and the latter is where the quality problem actually lives.

## The three methods compared

| Method | Accuracy | Accessibility | Where it fits |
|---|---|---|---|
| Statistical detector | Medium, high false-positive risk | Available to everyone | Bulk first-pass screening, a signal |
| Watermark (SynthID) | High (lower after a thorough rewrite) | Needs a detector matched to the configuration; hard for ordinary users | Platform-side detection; in SEO, a source of risk rather than a tool |
| Manual signal-reading | Measures quality, not source | Requires experience | Final review before publishing, vetting outsourced drafts |

## SEO practice: what you should actually be checking

Back to the motive. Most people who want to detect AI content are really trying to answer two questions:

- **"Will publishing this carry an indexing risk?"** → What you should be checking is the pipeline: is the published text the native output of a single model (especially Gemini)? Did it go through a split workflow? See [Split Workflow: Why Analysis and Writing Should Use Different Models](/en/blog/split-model-workflow/).
- **"Is this good enough to publish?"** → What you should be checking is structure and information gain: an answer-first opening, concrete data, an FAQ, one job per page — these can be scored objectively with a tool.

"AI or human" is a question of source; what search engines and readers ultimately penalize is a question of quality. Spend your detection effort on quality, and the return on investment is far higher.

## Sources

- [New AI classifier for indicating AI-written text](https://openai.com/index/new-ai-classifier-for-indicating-ai-written-text/) (OpenAI, 2023; page states it was withdrawn 2023-07-20)
- [GPT detectors are biased against non-native English writers](https://arxiv.org/abs/2304.02819) (arXiv, 2023)
- [Watermarking AI-generated text and video with SynthID](https://deepmind.google/discover/blog/watermarking-ai-generated-text-and-video-with-synthid/) (Google DeepMind, 2024)
- [SynthID Text](https://huggingface.co/blog/synthid-text) (Hugging Face, 2024)
- [Google Search's guidance on using generative AI content](https://developers.google.com/search/docs/fundamentals/using-gen-ai-content) (Google Search Central)
- [Spam policies for Google web search](https://developers.google.com/search/docs/essentials/spam-policies) (Google Search Central)

## Frequently asked questions (FAQ)

**Q1: Is there a tool that detects AI content with 100% accuracy?**
No. Statistical detectors carry a non-negligible false-positive rate; SynthID-style watermarks are the most reliable in principle, but need a matched detector and lose confidence after a thorough rewrite. Any tool claiming 100% accuracy is itself worth doubting.

**Q2: If I rewrite AI text, will detectors stop catching it?**
Statistical detectors: heavy human rewriting does bring the score down. Watermarks: light edits and a few changed words usually still leave it detectable, but DeepMind says a thorough rewrite or translation greatly reduces confidence — so "rewriting to dodge detection" is not a reliable strategy; what matters more is whether the rewritten piece has real value.

**Q3: I commission outsourced drafts — how should I vet them?**
Don't just run an AI detector (false positives will wrong innocent people). Far more effective is a quality check: require verifiable, concrete data and first-hand detail, run a structure-scoring tool with a threshold, then spot-check the facts. For a draft that clears the quality bar, whether AI helped write it really doesn't matter.

**Q4: Will Google use SynthID to penalize AI content?**
Google has not publicly said SynthID is used to penalize or rank content; its published guidance is that [AI is useful for research and adding structure to original content, but generating many pages with it without adding value may violate the scaled content abuse policy](https://developers.google.com/search/docs/fundamentals/using-gen-ai-content). But the field has observed very poor indexing for new sites running pure Gemini output. Both sides of the information are here; manage the risk yourself: for a Google-first site, a split workflow is advisable.

---

Rather than agonizing over "was this written by AI," check "is it good enough to publish" directly — GeoSeoToday has turned quantifiable quality standards into a free [GEO readiness checker](/en/geo/): paste in your article and get a 0–100 score with line-by-line suggestions in 30 seconds. For the full method of heading off detection anxiety at the pipeline source, see the guide to building an AI content pipeline.
