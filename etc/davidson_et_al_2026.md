# Davidson et al. (2026): "When Does Automating AI Research Produce Explosive Growth?"

This is a section-by-section write-up of a paper by Tom Davidson, Basil Halperin, Thomas Houlden and Anton Korinek [1]. Davidson and Houlden also wrote [an earlier paper](davidson_houlden_2025.md) about software alone, and this one widens the question to the whole economy. It goes with [The Technological Singularity](README.md). A separate page [compares it with the other texts](comparison.md) and points out a weak spot in each. The claims below are the authors', apart from one note marked as this project's own. Words in *"italics and quotation marks"* are quoted directly.

## Overview

Better software helps to design better chips, better chips run more AI, and a richer economy can pay for more of both. Taken one at a time, none of these loops may be strong enough to set off an explosion. The authors argue that they add up, and that together they could cross the line at surprisingly low levels of automation. In the baseline model, the threshold is about 13.3% of tasks automated in each of four sectors. Chip design matters most, because it has suffered least from ideas getting harder to find. The main threat to this result is bottlenecks, which automation would have to keep outrunning.

## Introduction

1. **Good's argument is incomplete.**
A machine that improves itself *"need not"* set off an explosion. It may *"pick all the low-hanging fruit first"* and then slow down.

2. **One fast sector can't pull up the rest on its own.**
Even if AI could make *"infinite left shoes"*, the number of pairs would still depend on the right shoes.

3. **Two kinds of loop work together.**
**Technological** loops run between fields, as when better chips help to make better software. **Economic** loops run through money, as when growth pays for more investment. Investment in AI computing is already more than 2% of US output a year, and has been growing by 70% a year.

## A sequence of simple models

1. **Links between fields make up for diminishing returns.**
A field that would slow down alone can keep going if it is helped by progress elsewhere. Leaving out these links can make a system look safe from an explosion when it isn't.

2. **AI is different from earlier kinds of automation.**
Replacing workers with ordinary machines doesn't create a new loop. AI does, because *"software – as embedded in AI – is used to produce software improvements"*. The more tasks AI takes over, the stronger the loop.

## The general theory

1. **It comes down to one number.**
For any network of fields, the strength of all the loops together can be boiled down to a single number. Above 1, growth explodes, and below 1, it settles. In their baseline calibration, the condition for explosive growth is `f_Y + f_S + 5 f_H + 0.53 f_A > 1` (equation 60). The four fractions measure automation in goods production, software research, hardware research and general research, respectively. The table below rounds the boundaries. The sum has to exceed 1. (These two sections of the paper are mostly mathematical proofs.)

## Application: a simple integrated AI-economy model

1. **Chips count for five times as much as software.**
The authors use past estimates of ***r***, the returns to research: 5 for chips, 1 for software and about 0.3 for the economy in general. In equation (60), a percentage point of automation in chip research counts as much as five in software or roughly ten in general research.

2. **The threshold is low.**

   | What is automated | Approximate threshold for explosive growth |
   |---|---|
   | Software research only | 100% reaches the boundary but cannot cross it |
   | Chip research only | More than 20% |
   | Software and chip research | More than 1/6 in each (about 16.7%) |
   | Every sector | More than 1/7.53 in each (about 13.3%) |

3. **Software alone is right on the edge.**
Automating all software research, and nothing else, *"just reaches the explosive growth threshold"*. A small push elsewhere would tip it over.

4. **In a simulation, the explosion comes within six years.**
This assumes that all software research and 5% of everything else are automated overnight. The authors call it *"a stylized exercise rather than a forecast"*. (A note from this project: the authors base their *r* of 1 for software on an estimate from computer chess, and call it conservative. [Erdil and colleagues](erdil_et_al_2024.md) estimate 0.825 for Stockfish, with a standard error of 0.15. Holding initial software growth at 110% a year and varying the difficulty of finding new ideas (β = 1/*r*, with λ = 1) in the paper's Figure 6 simulation gives about 5.9 years at 1, 16.4 at 0.83 and 16.9 at 0.825. The chip-only threshold stays at 20%, while the uniform threshold rises from 13.3% to 13.6%. These are sensitivity checks. Returns in chess could differ from returns in AI research.)

5. **The authors list the limits of these numbers.**
The software figure doesn't come from leading AI companies. The model assumes that ideas get harder to find for AI at the same rate as for people. It also ignores delays, such as the time it takes to build a chip factory, which *"can rule out a literal mathematical singularity"*.

## The role of bottlenecks

1. **If human work is essential, no fixed level of automation is enough.**
When people and AI can't fully stand in for each other, progress ends up limited by the number of people. An economy with bottlenecks *"will never allow for an economic singularity except under full automation"*.

2. **Automation could outrun the bottlenecks.**
If AI keeps taking over more tasks quickly enough, the slowdown never arrives. The harder it is to replace people, the faster this has to go. If some tasks can never be automated, the condition for an explosion *"will eventually fail"*.

3. **There is a way to track this.**
The share of a research budget that goes on running AI shows how much AI matters to the work. At OpenAI, the median researcher used over $600 of AI a day in August 2026. With pay of about $800,000 a year, that makes AI's share about 20%, or as little as 5% if OpenAI's prices include a large profit. Spending on AI had been doubling about every six weeks.

## Conclusion

1. **Chip research deserves the most attention.**
It *"could play a central role in determining the pace of overall technological progress"*. That raises questions about how few companies and countries control it.

2. **The degree of automation should be watched.**
It *"could serve as an early signal of a potential growth acceleration"*, and AI companies could publish it. The most important number, how fast ideas get harder to find, still rests on *"fairly limited evidence"*.

## Source

1. Davidson, T., Halperin, B., Houlden, T. and Korinek, A. (October 2026). "When Does Automating AI Research Produce Explosive Growth? Feedback Loops in Innovation Networks". <https://www.basilhalperin.com/papers/singularities.pdf> (This write-up uses the revised version on Halperin's website. The first version was NBER Working Paper 35155, April 2026.)
