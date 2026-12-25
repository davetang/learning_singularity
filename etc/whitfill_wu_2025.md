# Whitfill and Wu (2025): "Will Compute Bottlenecks Prevent an Intelligence Explosion?"

This is a section-by-section write-up of a paper by Parker Whitfill of MIT and Cheryl Wu of Yale [1]. Whitfill also co-wrote [Ho and Whitfill's article](ho_whitfill_2025.md), which came out later the same year. It goes with [The Technological Singularity](README.md). A separate page [compares it with the other texts](comparison.md) and points out a weak spot in each. The claims below are the authors', apart from one note marked as this project's own. Words in *"italics and quotation marks"* are quoted directly.

## Overview

AI research needs two things: thinking, and computing power to run experiments. If AI supplied unlimited thinking but computing power stayed fixed, would progress take off or stall? That depends on how well one can stand in for the other. Whitfill and Wu make the first attempt to measure this at leading AI companies, and get two opposite answers. In one model, researchers can easily make up for a shortage of computing power. In the other, the estimate is consistent with no substitution. The authors can't say which model is right.

## Introduction

1. **The worry is that the loop runs out of computing power.**
AI might supply ever more research ability, but if experiments can't keep up, *"this process will fizzle as you get bottlenecked by the amount of research compute"*. This is one of the main objections to an explosion driven by software alone.

2. **It isn't obvious that this would happen.**
More researchers could get by with fewer experiments, *"via more careful experimental design or selection of experiments"*. Skeptics reply that *"eventually, ideas need to be tested out in compute-intensive, experimental verification"*.

## Model

1. **One number measures how far researchers can substitute for computing power.**
***σ*** (sigma), the **elasticity of substitution**, says how easily researchers and computing power can stand in for each other. Above 1, more of one can make up for less of the other. Below 1, both are needed, and the scarcer one sets the limit. At exactly 1, the outcome depends on how much research relies on computing power and how quickly ideas get harder to find. If *σ* is above 1, an explosion *"is plausible, but if σ < 1 it is not"*.

2. **Being above 1 isn't enough.**
Improvements must also not get harder to find too quickly. On that point the authors rely on [Erdil and colleagues](erdil_et_al_2024.md), whose evidence they call *"imperfect and mixed across various contexts"*.

3. **There are two ways to count computing power.**
The first model counts the raw amount. The second counts how many experiments a company could run at close to the size of its biggest models. As models grow, each such experiment costs more, so the same computing power buys fewer of them. The second model reflects the idea that *"the compute demands of AI research should get larger as the firm needs to run near-frontier experiments"*.

## Data

1. **The figures cover four companies.**
They are OpenAI, DeepMind, Anthropic and DeepSeek, over parts of 2014 to 2024. That makes 27 company-year observations in the regressions.

2. **The key figure is a guess.**
Companies don't publish how much computing power goes to research. The authors take one report, that OpenAI spent a third as much on research as on training in 2024, and apply it to every company in every year. *"This is the coarsest of all our variables."* If the ratio has really changed over time, the second model *"could be badly wrong"*.

3. **Other figures are patched together too.**
Some wages come from company accounts, and the rest from job advertisements and similar sources. The mix of chips that each company used also involves *"guesswork"*.

## Estimation results

1. **The two models give opposite answers.**

   | Model | Estimate of *σ* | What it means |
   |---|---|---|
   | Counting raw computing power | 2.58 | Researchers can easily stand in for computing power, so an explosion is possible |
   | Counting experiments near full size | −0.10, outside the model's allowed range but statistically indistinguishable from 0 | At 0, extra researchers alone cannot increase effective research effort when experiments are the bottleneck |

2. **The reason is the price of an experiment.**
Computing has become much cheaper compared with wages, and companies have bought far more of it. Counted that way, computing looks like a substitute for staff. But experiments near full size have become more expensive than staff, because models have grown so quickly. Counted that way, the two look inseparable.

3. **Neither model clearly wins.**
The first has better data. But if it were right, taking the size of the biggest models into account *"should not change the coefficient"*, and it does. *"It is not obvious which specification is correct"*.

## Conclusion

1. **It comes down to whether small experiments are enough.**
*"If progress hinges on frontier-scale experiments, then compute constraints may remain a binding bottleneck, even as AI systems take over cognitive labor."* If small experiments can show what will work at full size, self-improvement *"may proceed with less dependence on compute"*.

2. **This is only a first estimate.**
The results *"should be interpreted with care"*, because of the small sample, the poor data and the simple model. The authors plan controlled trials to measure *σ* properly.

## Appendices

1. **Most checks agree, but one is weaker than it sounds.**
The authors try leaving out some years, using only DeepMind, and changing how wages and computing are priced. They report *"qualitatively similar results in all cases that we tried"*. (A note from this project: with a different way of pricing computing, the first model's estimate falls from 2.58 to 0.89. That is just below 1, so on that version even the more hopeful model doesn't clearly allow an explosion.)

## Source

1. Whitfill, P. and Wu, C. (16 August 2025). "Will Compute Bottlenecks Prevent an Intelligence Explosion?" <https://arxiv.org/abs/2507.23181> (This write-up uses version 2.)
