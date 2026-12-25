# Jones et al. (2026): "Recursive Self-Improvement and the Pace of AI Progress"

This is a section-by-section write-up of a paper by Charles I. Jones, Johannes Hermle, Benjamin F. Jones, Anton Korinek, Christopher Tonetti and Peter McCrory [1]. Two of them also wrote [Aghion, Jones and Jones's paper](aghion_et_al_2019.md), and Charles Jones co-wrote [Bloom and colleagues' paper](bloom_et_al_2020.md). All but Tonetti work at Anthropic, which published the paper. It says that the views are the authors' own, and *"do not necessarily represent the views of Anthropic"*. It goes with [The Technological Singularity](README.md). A separate page [compares it with the other texts](comparison.md) and points out a weak spot in each. The claims below are the authors', apart from one note marked as this project's own. Words in *"italics and quotation marks"* are quoted directly. The original draft was produced by Claude, which is made by Anthropic. OpenAI's Codex reviewed and edited this summary.

## Overview

Anthropic's combined test score has risen about twice as fast since October 2025. Is that the start of an explosion, or a move to a new steady pace? The authors fit an economic model to the data and find that it can't yet tell the two apart. But they argue that the difference may matter less than it seems, because progress over the next few years looks very fast either way. In 69% of the cases they try, AI passes a level far beyond today's by the end of 2028. They stress that this is a share of their scenarios, not a probability.

## Introduction

1. **Progress has more than doubled in pace.**
The measure is the **AECI**, Anthropic's version of an index that combines many AI tests into one score. It rose by about 15 points a year before October 2025 and by 32 points a year since then. In December 2026 it stood at about 186.

2. **Four things decide what happens next.**
They are how much extra research effort helps at any one time, how quickly ideas get harder to find, how sensitive research output is to compute as AI takes over tasks, and how far the hardest tasks hold everything back. If the feedback from AI outweighs the rising difficulty, *"there is an intelligence explosion"*. If not, progress settles down, possibly at a much faster pace than today's.

3. **Most scenarios reach a very high level by 2028.**
The authors take a score of 300 as their marker. They estimate that the gap from 186 to 300 is at least as large as the gap from GPT-2 to 186. GPT-2 predates the index, so they infer the comparison from task lengths. They describe GPT-2 as *"a 2019 model that could barely string together a few coherent sentences"*. By the end of 2028, 69% of 216 cases pass it. *"The bands and percentages in Figure 2 reflect our grid of parameter values and are not probabilities."*

4. **AI can speed things up before it takes over.**
When AI helps with some tasks, researchers can spend more time on the parts that hold the work back. *"Progress can accelerate well before all research tasks are performed autonomously."*

5. **Speeding up is a choice.**
*"Acceleration is a choice. It is an outcome of actions taken by frontier labs subject to rules and regulations"*.

## An economic model of RSI

1. **Two forces pull against each other.**
**RSI** is recursive self-improvement. Better AI makes computing power more useful for research, which speeds progress up. Ideas getting harder to find slows it down. When the first force wins, growth *"explodes"*. When the second wins, *"the growth rate stabilizes"*.

2. **Speeding up doesn't prove an explosion.**
Growth can rise for a while and then level off. *"[S]eeing growth speed up does not mean that it will explode."*

3. **Infinity isn't a forecast.**
In the explosive case, the model reaches infinity on a set date. This is *"a mathematical feature of the model, not a literal prediction"*. The authors take it to mean a world where AI is *"vastly more capable than even genius-level humans"*.

## Measurement and empirics

1. **The data alone can't settle it.**
The simplest description, one change of pace in October 2025, *"fits best"*. It could be *"a one-time step up in the pace of progress"*, not a continuing acceleration. When the model is left free to fit the data, the feedback comes out slightly negative. But many other values fit almost as well.

2. **So the authors add what they know about inputs.**
Computing power is growing about 5-fold a year, and the number of researchers about 2-fold. If extra effort brings large returns, that growth is more than enough to explain the speed-up, and there is no explosion. If extra effort brings small returns, the rest must come from AI's feedback. In the paper's main examples of that case, the index goes to infinity in 2028 or 2029.

3. **The marker is passed soon either way.**
If the sensitivity of research output to computing power stays constant, a score of 300 comes between November 2027 and February 2030. *"In some ways, the distinction between a takeoff and a transition is misleading."*

## A rising compute elasticity

1. **If AI keeps taking over tasks, an explosion becomes typical.**
As AI does more of the work, computing power should matter more and people less. When the model allows for that, *"an intelligence explosion within a few years is the typical outcome"*. Growth explodes in 82% of these cases, and 94% pass 300 by the end of 2028.

## Uneven progress across research tasks

1. **The hardest tasks could hold everything back.**
AI may improve quickly at coding and mathematics but slowly at judging which ideas are worth trying. In the long run, progress is *"limited by the weakest link"*. The authors say of how strong this effect is that *"any value is speculative"*.

2. **There could still be a surge first.**
In three examples with a few slow tasks, the long-run pace ends up about the same as in 2026. But the score still reaches between 260 and 335 by the end of 2028, because it takes time for the slow tasks to matter.

## Pacing the frontier

1. **Freezing staff and computers may not be enough.**
A freeze from January 2027 *"can postpone an explosion but cannot prevent one"*. In the explosive cases, it delays a score of 300 by only about three months. The authors also model a cut of half followed by annual reductions. A sufficiently steep decline can prevent an explosion in their example.

2. **Waiting to use new models works better in the explosive cases.**
Suppose that each new model had to wait before it could be used for AI research. Across the explosive cases, a one-month wait gives the same median delay to 300 as a permanent freeze, because it *"works precisely by tempering the feedback"*. If there is no explosion, the freeze works much better. *"Because we do not know which case we are in, the two policies may be useful together."*

   | Policy, from January 2027 | Cases reaching 300 by the end of 2028 | Median delay to 300 |
   |---|---|---|
   | No change | 69% | – |
   | Wait 3 months to use new models | 39% | 9 months |
   | Freeze computing power and staff | 42% | 13 months |
   | Both | 20% | 31 months |

## Robustness to AECI measurement

1. **The result is sensitive to the data.**
The change of pace is estimated at 2.1 times, with a 95% confidence interval of 1.7 to 2.6. At the low end, only 39% of cases reach 300 by the end of 2028. At the high end, 96% do.

## Conclusion

1. **The authors list three ways they could be wrong.**
The index might mislead, since progress *"may be much easier in verifiable domains like coding, math, and puzzles than elsewhere"*. The past pattern might not hold, if progress suddenly becomes much harder. And *"intelligence is not GDP"*: even brilliant AI would have to run experiments, prove that its cures work and get them approved.

2. **Their own guess is better than even.**
If nobody slows progress further, they see *"a better than even chance that by the end of 2028, AI will be vastly more capable than the best humans at most cognitive tasks"*. They call this a *"subjective guess"*.

3. **Anthropic has begun to slow down a little.**
It says that it has delayed pretraining its next frontier model by at least six weeks. It will also try a 14-day wait before using new models for research on making AI more capable.

## Appendices

1. **Some cases need ideas to get easier to find.**
In 6 of 36 cases listed in the appendix, the explosion goes with ideas that *"get easier to find"*. (A note from this project: that is the opposite of what Bloom and colleagues found in nearly every field they studied. These are cases in which extra research effort is assumed to bring very small returns.)

## Source

1. Jones, C. I., Hermle, J., Jones, B. F., Korinek, A., Tonetti, C. and McCrory, P. (10 December 2026). "Recursive Self-Improvement and the Pace of AI Progress". The Anthropic Institute, Working Paper 2026-04. <https://www.anthropic.com/research/working-papers/2026-04/recursive-self-improvement-and-the-pace-of-ai-progress.pdf>
