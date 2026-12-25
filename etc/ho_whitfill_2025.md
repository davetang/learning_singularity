# Ho and Whitfill (2025): "The software intelligence explosion debate needs experiments"

This is a section-by-section write-up of an article by Anson Ho and Parker Whitfill [1]. It appeared in a newsletter from the research group Epoch AI, which says that these posts *"solely represent the views of the authors"*. It goes with [The Technological Singularity](README.md). A separate page [compares it with the other texts](comparison.md) and points out a weak spot in each. The claims below are the authors'. Words in *"italics and quotation marks"* are quoted directly.

## Overview

Could AI that improves AI set off a runaway burst of progress through better software alone? Experts disagree, and Ho and Whitfill argue that this is because the evidence is poor. Their own estimates of the key number, *r*, mostly land above the tipping point of 1, but with wide ranges and shaky data behind them. An appendix shows that one standard way of allowing for limited computing power would push every central estimate below 1. They conclude that the field has got most of what it can from theory and existing data, and now needs experiments.

## Introduction

1. **Experts disagree about what a million AI researchers would achieve.**
Suppose there were a million AIs, each better than the best human AI researcher. Some experts expect a feedback loop, with *"multiple years of AI progress compressed into a single year just through software advances"*. Others think something will block it, such as new algorithms getting harder to find, or a shortage of computing power.

2. **The answer matters.**
An explosion could leave economic and military power *"much more concentrated in a few companies or nations"*. It could also mean that *"AI progress could rapidly accelerate before most of the world knows what's happening"*.

## Flawed data

1. **The debate turns on one number.**
Earlier studies use the **Jones model**, borrowed from economics, which describes how research effort turns into results. Its key number is ***r***, the returns to research. On a steady growth path, *r* is the ratio of the growth rate of software efficiency to that of research inputs. If inputs double while efficiency quadruples, *r* is 2. Above 1 comes *"the positive feedback loop where smarter AIs recursively build smarter AIs"*, and below 1 the loop fizzles out.

2. **At face value, an explosion looks plausible.**
The authors estimate *r* for image recognition, game-playing AI and language models. The results *"straddle the key threshold of r = 1"*. Taken as they are, an explosion *"seems quite plausible"*, or is at least *"hard to rule out"*.

3. **Research effort is hard to measure.**
Counting published papers on language models misses ideas borrowed from other fields, including one important design feature that came from image recognition. Counting the staff and computing power of AI companies misses what those companies take from academic research. *"In general, we don't have good data on the inputs"*. Fixing this might raise *r*, because effort in academia has probably grown more slowly.

4. **Progress is hard to measure too.**
There is no detailed record of how software quality has changed, only an average growth rate. The authors therefore have to assume that progress has been steady, and they call the evidence for that *"quite weak"*. Reasoning models may even have sped it up. All these problems *"might bias our estimates upward or downward"*.

## Flawed models

1. **The model is being used far outside its range.**
It was written for whole economies, where the number of researchers grows by a few percent a year. In an explosion, the research workforce would grow *"by orders of magnitude in a few years"*. It would be no surprise if the model turned out to be *"pretty badly misspecified"*, meaning a poor fit for the job.

2. **It can overlook the need for large experiments.**
Finding better software *"might require running experiments close to the size of frontier training runs"*. In earlier work, allowing for this *"could prevent a software intelligence explosion"*, but some studies leave it out.

3. **It allows impossible speed.**
The model sets no limit on how much research can be done at once. Add AI researchers fast enough, and it predicts infinite progress *"essentially immediately"*. In reality, *"[y]ou still need to run experiments and wait for them to finish"*. Applied naively, it *"might vastly overstate"* how much progress there would be.

4. **It counts AIs, not intelligence.**
Most people picture *"AIs getting smarter and smarter"*, but most models are about *"making AI more and more numerous"*. The open question is: *"Is being twice as smart as good as having twice as many researchers?"* Smarter AI might be worth far more, which would raise *r*. But if progress were measured as intelligence, it has plausibly grown much more slowly than computing power, which would lower *r*.

## To make progress, we need experiments

1. **The usual methods have given most of what they can.**
So far, the debate has relied on theory, argument, and *"doing statistics on messy real-world data"*. *"[W]e think we've squeezed out much of the value from these approaches given existing data"*. Experiments could test the ideas more directly and rule out other explanations.

2. **Two questions come first.**
One is how much software progress comes from better data. If it is most of it, an explosion looks less likely, although AI might improve data too. The other is how much computing power holds research back. That could be tested by *"randomly allocating compute budgets to different researchers"* and comparing what they achieve, or by checking whether methods that work in small training runs also work in large ones.

3. **Experiments won't settle everything.**
They aren't *"a silver bullet"*. Testing ideas at the largest scale takes *"enough compute to do a frontier training run"*, which few organizations have. Other approaches still have a place, such as checking whether most progress comes from labs with a lot of computing power. But if an explosion really is possible, the evidence is needed *"as soon as possible"*.

## Appendix A: Estimating the returns to R&D using the Jones model

1. **An explosion needs *r* above 1, even with ideas getting harder to find.**
The model already allows for *"ideas possibly getting harder to find over time"*. Suppose AI does the research, and the number of AI researchers grows as software improves. Progress then speeds up without limit *"if the returns to AI software research are sufficiently high"*, which means *r* above 1.

## Appendix B: Approach 1. The number of papers

1. **Counting papers puts *r* above 1 in all three fields.**
The central estimates, with 90% ranges, are 1.26 for image recognition (0.73 to 2.09), 1.20 for AI that plays Atari games (0.38 to 2.71), and 1.89 for language models (1.07 to 3.21). The range for language models lies entirely above 1, *"pointing towards a software intelligence explosion"*. Even so, all the estimates *"have very large uncertainties"*.

## Appendix C: Proxy 2. Some function of cognitive labor and experimental compute

1. **Measuring effort inside a lab gives a lower answer.**
Paper counts may be *"a poor proxy"*, because they miss the many people who train models. The second approach uses OpenAI's spending on computing and its staff numbers from 2022 to 2025. For language models, that puts *r* just under 1, about half the first estimate. Using the rates and compute share in Appendix C gives 1.1 / (0.67 × 1.3 + 0.33 × 0.85) ≈ 0.96. This method needs its own assumption, *"that software efficiency has grown at a constant rate"*.

## Appendix D: Compute bottlenecks

1. **Allowing for limited computing power could rule out an explosion.**
If research can't keep growing without more computing power, that *"breaks the argument for an intelligence explosion no matter what value"* *r* takes. A milder and more standard assumption is that extra researchers can partly make up for the shortage. The authors put computing at about two thirds of research spending. On that basis, all their estimates of *r* *"should be cut by a factor of three, which puts them all below 1"*.

2. **The size of the cut is a rough guess.**
Dividing by three takes the language-model point estimate to 0.63, but its 90% range still extends to about 1.07. The adjustment assumes competitive markets and rests mainly on OpenAI's budget for 2024. *"We guess the compute share is about 0.59 to 0.75"*, and that share *"is not necessarily constant over time"*.

## Appendix E: Parallelizability in the Jones model

1. **A more realistic model would be harder to test.**
An alternative from Phil Trammell stops progress from jumping the moment more researchers are added. *"But while this deals with the parallelizability issue, it unfortunately also makes things harder to estimate!"*

## Source

1. Ho, A. and Whitfill, P. (14 November 2025). "The software intelligence explosion debate needs experiments". Epoch AI, *Gradient Updates* newsletter. <https://epoch.ai/gradient-updates/the-software-intelligence-explosion-debate-needs-experiments> (This is the version to use. In the copy on Substack, the table has the labels of two model parameters swapped, though its *r* values are the same.)
