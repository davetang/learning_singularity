# Davidson and Houlden (2025): "How quick and big would a software intelligence explosion be?"

This is a section-by-section write-up of Tom Davidson and Tom Houlden's paper [1], published by the research group Forethought. It is a follow-up to [Eth and Davidson's paper](eth_davidson_2025.md). It goes with [The Technological Singularity](README.md). A separate page [compares it with the other texts](comparison.md) and points out a weak spot in each. The claims below are the authors'. Words in *"italics and quotation marks"* are quoted directly.

## Overview

Suppose AI takes over all AI research, and software progress starts to feed on itself. Davidson and Houlden build a simple model to ask how fast that would go, and how far. Their answer lies between the skeptics and those who expect an instant takeoff: probably more than three years' worth of AI progress in a single year, but probably not more than ten. Progress would speed up at first, then slow as software neared its limits. Many of the inputs are partly guesswork, and the authors treat the results as rough.

## Introduction

1. **The likely result is a burst, not an instant takeoff.**
An explosion would probably (about 60%) *"compress >3 years of AI progress into <1 year"*. It is *"somewhat unlikely"* (about 20%) to do the same for more than ten years. The paper calls this *"an intermediate view"*, between people who doubt that explosions happen and people who expect extremely fast growth that lasts.

2. **The numbers rest on judgment as well as evidence.**
The authors use evidence where they can, *"but the results are significantly influenced by guesswork and subjective judgement"*.

## Summary

1. **The model is a loop, with hardware held fixed.**
The starting point is **ASARA**, or *"AI Systems for AI R&D Automation"*. Here that means AI that can replace each human researcher with *"30 equally capable AI systems each thinking 30X human speed"*. Better AI then does more research, which improves the software, which makes better AI. Computing power for experiments stays the same throughout.

2. **Three things decide the outcome.**
The first is how much faster progress is on the day that ASARA arrives. The second is whether it then speeds up or slows down *"as AI progress feeds back on itself"*. The third is how far software can improve before it reaches its limits.

3. **Three years of progress is a lot.**
The authors use the jumps from GPT-2 to ChatGPT and from GPT-3.5 to o3 as rough illustrations of three years of progress each. Starting from AI that already matches top experts at AI research, a jump of that size would produce AI that is *"significantly superhuman in many broad domains"*. On one estimate, six years' worth would turn 30,000 expert-level AIs into *"30 million superintelligent AI researchers"*, each thinking 120 times faster than a person.

## Relation to previous work

1. **It picks up where Eth and Davidson stopped.**
Their paper argued that an explosion is plausible. This one adds *"more detailed quantitative modelling"* of how it would unfold.

2. **It is less extreme than some well-known forecasts.**
Nick Bostrom thought that AI might go from human level to superintelligence in days or weeks. By contrast, *"this paper's forecasts are more conservative"*. They are also milder than the AI 2027 forecast, which would fall among the fastest 20% of outcomes here. But they go further than Ege Erdil and Matthew Barnett, who doubt that software would improve more than tenfold.

## Scenario

1. **Nobody stops to check.**
The scenario assumes *"no pauses to help humans understand developments, ensure AI is developed safely, or assess legal risk"*. It also assumes that computing power stays constant, and that better software goes on improving AI's abilities as much as it has in recent years.

## Model dynamics

1. **Whether progress speeds up depends on *r*.**
***r***, the returns to software research, is the number of times software doubles when the total research effort doubles. Above 1, each doubling comes faster than the last. On paper, that leads to infinite progress, but *"in reality, there will be some effective limit on how good software can become"*. So in the model, *r* falls as software improves, and reaches zero at the limit.

## Parameter values

1. **Full automation might make software progress about 8 times faster at first.**
Surveys of researchers, a list of specific savings and a simple economic model mostly point to a speed-up of between 5 and 28 times. The authors choose to *"err conservative"*, with a range of 2 to 32, because earlier AI will already have taken some of the easy gains. They see *"significant room for reasonable disagreement"*.

2. **The best guess for *r* is 1.2, after five adjustments.**
The starting point is Epoch AI's study of image recognition, *"[t]he best quality data on this question"*. The authors then adjust it up twice and down three times. The range they use is 0.4 to 3.6, so *r* is somewhat more likely than not to be above 1.

   | Step | *r* |
   |---|---|
   | Epoch AI's estimate for image recognition | 1.4 |
   | Up, because better software also makes AI more capable | 2.8 |
   | Up, to include improvements made after training | 4 |
   | Down, because computing power for experiments stops growing | 3 |
   | Down, because the scale of the hardware is fixed | 1.7 |
   | Down, because returns get worse over time | 1.2 |

3. **Software may have 6 to 16 years of progress left in it.**
The authors compare AI with the human brain, which learns using far less computing, and then ask how much better than a brain a learner could be. That leaves room for software to become between a million and ten million billion times more efficient, or 6 to 16 years of progress at the recent pace. The estimate *"involves a fair amount of guesswork and is a massive remaining uncertainty"*.

4. **Extra researchers help less and less.**
*"[N]ine women can't make a baby in a month!"* In the model, doubling the number of AI researchers overnight would make progress only about 23% faster. Any speeding-up is therefore gradual.

## Results

1. **Three years in one is likely, and ten is not.**
The authors used log-uniform distributions for initial speed-up, returns and the effect of parallel work. They sampled the remaining years of progress uniformly between 6 and 16. They look for any qualifying window after deployment, assuming that software accounts for half of recent AI progress. Ten years of software progress therefore count as five years of overall AI progress. Three or more years of progress fitted into one year in 57% of runs, and into four months in 41%. For ten or more years, the figures were 18% and 12%. The authors warn that *"at most one significant figure should be taken seriously"*.

2. **Thirty times faster would take a new kind of AI.**
The main lesson is that *"averaged over one year, AI progress could easily be >3X faster, could potentially be >10X faster, but won't be 30X faster absent a major paradigm shift"*.

## Limitations and caveats

1. **The inputs are very uncertain.**
The authors use the phrase *"Garbage in, garbage out"*. There are *"massive uncertainties in all of them"*, and those carry through to the results. The guess about the limits of software is the shakiest.

2. **The errors could go either way.**
In reality, computing power would probably keep growing, which would add to progress. On the other hand, the main model may *"overestimate the size of the software intelligence explosion"*, because AI that comes before ASARA will have picked the low-hanging fruit. It also can't capture a radically new approach, or the current one running out of steam.

3. **It is meant as a rough sketch.**
*"[W]e think of this model as a back-of-the-envelope calculation"*. The authors see some meaningful lessons in it, *"but we don't put much faith in the specific numbers"*.

## Appendices

1. **Two variations point the same way.**
If each new generation of AI has to be trained from scratch, the results *"do not change significantly"*. In a variant where AI's help builds over five years, 32% of runs fit ten years of progress into one. This variant also assumes higher returns and more room for software to improve, so the increase cannot be attributed to gradual deployment alone.

2. **The way *r* falls is also a guess.**
The model lowers *r* by the same amount each time software doubles. *"This assumption could easily be very wrong in either direction."*

3. **Counting only efficiency, *r* is about 1 to 2.**
Gains in ability are hard to measure, so the authors also try leaving them out. They conclude that an *r* above 1 *"still seems fairly likely"*.

## Source

1. Davidson, T. and Houlden, T. (4 August 2025). "How quick and big would a software intelligence explosion be?" Forethought. <https://www.forethought.org/research/how-quick-and-big-would-a-software-intelligence-explosion-be> (The page also links to a PDF. The authors' [online tool](https://thoulden.github.io/Accelerated_AI_Progress/) lets you try other inputs.)
