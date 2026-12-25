# Cunningham et al. (2026): "The Economics of Recursive Self-Improvement"

This is a section-by-section write-up of a paper by nine researchers, led by Tom Cunningham of METR [1]. The others are Lukas Althoff, Basil Halperin, Brian Jabarian, Andrew Koh, Arjun Ramani, Phil Trammell, Parker Whitfill and Cheryl Wu. It goes with [The Technological Singularity](README.md). A separate page [compares it with the other texts](comparison.md) and points out a weak spot in each. The claims below are the authors'. Words in *"italics and quotation marks"* are quoted directly.

## Overview

When AI helps to build better AI, does the process feed itself, or does it depend on people adding ever more staff and computers? The authors break the loop into separate links and ask how strong each one is. Multiplied together, the links must be strong enough for each gain to bring about a bigger one. Their rough answer is that the loop isn't there yet. On their assumptions, each additional point on the Epoch Capabilities Index would have to raise AI research productivity by about 15%. A calculation based on staff self-reports suggests roughly 9%. That estimate may be high, but the effect could be growing, and most of the numbers needed for a firm answer have never been published.

## Introduction

1. **The authors avoid the usual term.**
**Recursive self-improvement** *"has been used in several ways, often inconsistently"*. They ask about **self-sustaining acceleration** instead: progress that keeps speeding up *"without any growth in exogenous inputs"*, meaning no added staff or computing power.

2. **Good's "unquestionably" doesn't follow.**
Good wrote that there would "unquestionably" be an explosion once machines could design better machines. But the authors' models *"make it clear that such an explosion may not follow"* if ideas get harder to find, or if some part of the loop gets stuck. Full automation of AI research isn't enough on its own.

## Models of recursive self-improvement

1. **The loop is as strong as its links multiplied together.**
Better algorithms make AI more capable. More capable AI finds better algorithms. The authors draw each model as a diagram, where each arrow has a strength. If the arrows around the loop, together with the effect of ideas getting harder to find, come to more than 1, progress feeds itself. Below 1, it is *"fizzling out"*.

2. **Any of several shortages could weaken it.**
Human judgment, computing power for experiments, computing power for running the AI, and good data could each become the thing in shortest supply.

3. **AI could improve in a narrow way.**
It might race ahead at tasks with answers that are easy to check, such as making code run faster, without getting better at much else. That could still feed the loop, but it *"need not imply such an acceleration in economic growth"*.

4. **A spurt could look like an explosion.**
AI may speed up only some parts of the work. Progress then jumps, and stalls when the other parts hold it back, or when the improved parts reach a natural limit. The authors call this a *"temporary 'growth spurt'"*.

5. **Money adds a second loop.**
Better AI brings in more revenue, which pays for more computing power, data and staff. Loops of this kind *"are self-evidently already occurring"* inside AI companies.

## Data relevant to RSI

1. **Three numbers determine the outcome in the simple model.**
They are the returns to research, how much a gain in AI's ability adds to research effort, and how much better algorithms add to AI's ability. Tracking their product over time, to see when it might pass 1, *"is arguably the most important empirical exercise"* in the whole question.

2. **The second number is almost unknown.**
It is *"the hardest of the three to measure"*. Surveys report how much faster people feel they work, which isn't the same thing.

3. **AI companies could fill the gaps.**
Much of the paper is a list of what they could publish. The most useful items are how fast their algorithms improve, how they divide research spending, and what share of technical advances comes from AI. On how much computing power goes into running AI for research, there is *"[n]o data available"*.

## Discussion

1. **The loop is below the line, on a rough estimate.**
The authors take the returns to research as 1, and measure ability with the **Epoch Capabilities Index**, a score that combines many AI tests. The authors approximate the threshold as a 15% increase in effective research effort per extra index point. More precisely, the required increase in log effort exceeds 1/6.5 ≈ 0.154 per point, equivalent to an increase of about 17% if the slope is constant over that point. For scale, Claude Opus 4.8 scores one point more than Claude Opus 4.7.

2. **Even a generous figure falls short.**
Engineers at Anthropic said that AI made them 4 times as productive. That is *"very likely to be an overestimate, but even if it were true it would imply a 9% increase in productivity per unit"*.

3. **But the gap may be closing.**
These numbers *"are likely increasing"*. The step from GPT-4 to GPT-5 helped research far more than the step from GPT-1 to GPT-2. The model *"does not rule out the possibility of self-sustaining acceleration in the near future"*.

4. **There is evidence on both sides.**
In favor, OpenAI said that the share of its research computing used for AI coding had grown 100-fold in six months. Against, new algorithms may need ever more computing power, and AI *"may quickly hit diminishing returns"* once it has found the easy gains.

5. **Politics could stop it too.**
In the US, at least 20 data center projects were canceled in the first three months of 2026 because of local opposition. *"Even if a self-sustaining acceleration is technically plausible, political and social barriers could stop it in its tracks."*

6. **Rapid progress could make adjustment harder.**
Compared with gradual progress, a rapid burst would leave less time for workers to adjust, for laws to catch up and for safeguards to be put in place. It could also open up large gaps in power between companies and between countries.

## Appendices

1. **Better algorithms may work only at large scale.**
One study finds that recent advances mostly help very large models. If so, a leap in algorithms *"will not deliver arbitrarily large advances in AI capabilities until we have accumulated the training compute"* to use them. The authors add a twist: researchers may have found that kind of algorithm only because computing power was growing.

2. **AI finds the easy gains, then stalls.**
In a METR test, AI agents tried to speed up the training of a small language model. They *"find optimizations cheaply at first, but their returns diminish much faster than the returns to expenditure on human labor"*. Spending more than a few thousand dollars per attempt brought little extra.

## Source

1. Cunningham, T., Althoff, L., Halperin, B., Jabarian, B., Koh, A., Ramani, A., Trammell, P., Whitfill, P. and Wu, C. (September 2026). "The Economics of Recursive Self-Improvement". <https://arxiv.org/abs/2609.15802>
