# Eth and Davidson (2025): "Will AI R&D Automation Cause a Software Intelligence Explosion?"

This is a section-by-section write-up of Daniel Eth and Tom Davidson's paper [1], published by the research group Forethought. It has a [follow-up](davidson_houlden_2025.md), on how large an explosion would be. It goes with [The Technological Singularity](README.md). A separate page [compares it with the other texts](comparison.md) and points out a weak spot in each. The claims below are the authors'. Words in *"italics and quotation marks"* are quoted directly.

## Overview

Suppose AI could do all the work of AI research while the amount of computer hardware stayed fixed. Better software would then mean more and better AI researchers, who would improve the software again, but improvements would also get harder to find. Eth and Davidson ask which effect is stronger. Past software progress suggests the feedback could win, and they put the chance of a **software intelligence explosion** at 30% to 60%, if hardware is frozen and nobody intervenes. They stress that the evidence is rough, and argue that safeguards should be ready in advance because clear warning signs may come too late.

## Introduction

1. **Software alone might be enough.**
Skeptics of an intelligence explosion often point to how long it takes to design and build hardware. This paper sets that aside and asks whether an explosion could happen *"with a constant amount of computer hardware"*, driven by better software alone. That would be a **software intelligence explosion** (SIE). The starting point is **AI Systems for AI R&D Automation** (ASARA), meaning AI that could replace any remote research worker at a leading AI company.

2. **It would be sudden and hard to track.**
*"Extremely dangerous AI capabilities may emerge very suddenly, before the world is ready to handle them."* Most proposals for governing AI rely on tracking hardware, and rapid software progress would make those measures *"outdated for the leading AI developers"*.

3. **The forecast has clear limits.**
Hardware probably wouldn't stay fixed, so an explosion may be more likely than the analysis suggests. The paper describes what happens *"by default"*, in the hope that people can *"change course if needed"*. The authors also expect to be *"wrong in all sorts of small and subtle ways"*.

## Where AI progress comes from

1. **Progress comes from more computing power or better software.**
**Software** here means *"basically everything other than raw computer hardware"*: training methods, data, prompting, and the tools built around a model. Today, people do the research on both. In the scenario studied, hardware is held constant, AI does the software research, and *"the graph becomes a loop"*.

## Improvements in AI software are already driving fast AI progress

1. **Software efficiency doubles about every six months.**
A doubling means getting the same result from half the computing power. Estimates vary: 9 to 16 months for image recognition, about 8 months for training language models, and about 3.6 months for a doubling in tokens per dollar at comparable performance. That last figure also reflects falling hardware costs and profit margins. The authors settle on *"every ~6 months, with substantial uncertainty"*. That is faster than Moore's Law, under which the number of transistors on a chip doubles about every two years.

2. **New abilities matter more, but are harder to measure.**
Software also brings *"qualitatively new capabilities, which are much more important than pure efficiency gains"*. There is no obvious way to put a number on a change like turning GPT-3.5 into ChatGPT.

## AI progress will likely speed up as we approach ASARA

1. **Partial automation already helps.**
When the paper was written, AI was already summarizing research, completing code and producing training data. Several researchers told the authors that a coding assistant had made them about twice as productive at programming. As more tasks are automated, people can spend *"much more time focusing on these particular bottlenecked tasks"* that are left, so progress should speed up well before AI can do everything.

## What happens when we reach ASARA?

1. **The research workforce would jump.**
Training an AI takes far more computing power than running a copy of it. The hardware used for training could therefore run enough copies to match *"millions of top-notch human researchers"*, if each copy were as good as a top researcher. At the time, the world had perhaps hundreds of thousands of AI researchers, most of them not working on the most advanced systems.

2. **The first versions might be slow.**
They could need *"thousands of seconds just to produce as much useful work as 1 second of thought from a human expert"*. Better efficiency would soon make up for that. As a ballpark figure, the doubling time for efficiency might fall from six months to *"a month or two"*.

## A toy model to demonstrate the dynamics of a software intelligence explosion

1. **Two forces pull in opposite directions.**
*"[S]oftware improvements get harder and harder to find"*, but each one lets the same hardware run more AI researchers. In the toy model, progress is counted in research "papers", and writing enough of them doubles the number of AI researchers.

2. **Harder can still mean faster.**
Say the first doubling takes two months. If each doubling needs three times as many papers as the last, the next two take 3 months and 4.5 months. That is a **fizzle**. If each needs only 1.5 times as many, every doubling takes 75% as long as the one before: *"Doublings are getting faster and faster."* Taken literally, the model then reaches infinity after eight months.

3. **The tipping point is a factor of two.**
Improvements get harder in both cases, and the workforce grows in both. What differs is which happens faster. In a fizzle, each doubling *"requires more than twice as many papers as the last"*. In an explosion, it *"requires less than twice as many papers as the last"*.

## Being more mathematically concrete: returns to software R&D

1. **One number sums up the balance.**
It is called ***r***, the returns to software research, and it is *"the number of times software doubles for each time the cumulative work on software R&D doubles"*. Above 1 there is an explosion, and below 1 a fizzle.

2. **Even a fizzle could be fast for a while.**
Suppose the first doubling after full automation takes one month. With *r* at 0.7, the next ones take 41, 55, 74 and 100 days. That adds up to *"a ~30x improvement in AI software capacity in a bit under a year"*, which is roughly the overall pace of AI progress in 2025, but starting from AI that is already extremely capable. With *r* at 3, the next doublings take 19, 12, 7.6 and 4.8 days.

3. **People might hold it in balance.**
An *r* of exactly 1 sounds unlikely, but *"it's possible that a human response could keep us on this knife's edge"*. Something similar happened with COVID. Restrictions were tightened when cases rose and dropped when they fell, which kept the rate of spread close to steady for long periods.

4. **An explosion would end eventually.**
Physical limits would slow it down. Nobody knows how far off they are, though, and *"we may see extraordinary progress before these limits are approached"*.

## In the real world, are returns to software R&D greater or less than one?

1. **The most relevant estimate is 1.4.**
It comes from Epoch AI's work on image recognition from 2012 to 2022, which used the number of researchers as a stand-in for research effort. The range is wide, from 0.8 to 2.4 (5th to 95th percentile). It suggests that each time efficiency doubled, *"the work needed to double it again likely less than doubled"*. Early analysis put language models as high or higher.

2. **Other fields range from 0.8 to about 4.**
From [another Epoch AI paper](erdil_et_al_2024.md), the central estimates are 0.8 for computer chess, 1.1 for linear programming, 1.6 for reinforcement learning (AI that learns by trial and error) and 3.5 for programs that solve logic problems. The figure of about 4, for algorithms in general, should be *"taken with an especially large grain of salt"*. For comparison, computer hardware has managed about 5 to 7.

3. **The true value could be higher.**
These figures mostly leave out two things: gains made after training, such as fine-tuning, and gains in ability. Each might raise *r* by up to two times. That takes the best guess to *"~1-4, though with high uncertainty"*.

4. **It has to fall in the end.**
At the physical limit, *r* would be zero. But there isn't *"a good reason to expect this limit to be only slightly above the first ASARA systems"*, since *"[h]umans are presumably not the most intelligent lifeform possible"*. The sooner full automation comes, the more likely it is that *r* will still be above 1.

## You might need fast growing computing power to discover better algorithms

1. **Past progress may have depended on growing hardware.**
This is perhaps the most important way the argument could be wrong. The evidence all comes from years when computing power was growing fast, and that power is what runs the experiments. Take the growth away, *"and maybe most of the software gains also dry up"*.

2. **There may be ways around it.**
Better software makes each experiment cheaper. Small experiments can also stand in for large ones: OpenAI predicted some of GPT-4's properties from models trained with less than a thousandth of the computing power. And plentiful AI labor could plan experiments better, stop them sooner, or move to methods that need less computing. *"[W]e might suspect smart ASARA systems would find effective ways around hardware bottlenecks."*

3. **With fixed hardware, the estimate drops to about 0.5 to 2.**
The workarounds could themselves slow things down, and the easy gains might run out faster once hardware stops growing. That lowers the best guess for *r* to *"~0.5-2"*, on both sides of the tipping point. The objection is *"still an open question"*.

## Progress might become bottlenecked by the time required to train new AI systems

1. **Training a top model takes months.**
If every new generation needs a long training run, that *"could drastically dampen progress"*, however good the research is.

2. **This would probably cause a delay, not a halt.**
Some improvements need no retraining. Efficiency gains could also go partly into shorter training runs: *"As long as each training run can be made somewhat faster than the last, training runs could eventually approach zero duration"*. Davidson's rough estimate is that training would multiply the time from full automation to superhuman AI by somewhere between 1 and 3. This, too, is *"an open question"*.

## Bringing it all together

1. **The authors put the odds at 30% to 60%.**
If hardware were frozen and people didn't step in, an explosion would be *"at least decently likely"*, *"though we can't be confident either way"*. The percentages appear in footnote 44, with a warning that the authors *"don't want readers to anchor too strongly on the exact probability"*. Since hardware probably won't be frozen, the chance of some kind of intelligence explosion should be higher still.

2. **Both outcomes could be fast.**
In an explosion, AI software might soon double *"every few days or faster"*. In a fizzle, there could still be *"a year or so"* of progress at something like the overall pace of 2025, starting from AI that can already do AI research. Any plan to pause AI around that point should allow for this.

## What can we do if an SIE is possible?

1. **An explosion would be a human choice.**
*"The actions leading up to an SIE would all be human choices"*, so people could prevent one or steer it.

2. **Measure progress, and test for automation.**
AI companies should provide *"[o]ngoing measurement of software progress, disclosed to trusted 3rd parties"*. They should also check how well new systems can automate AI research, both before training them and before releasing them.

3. **Agree on a speed limit in advance.**
Companies could commit not to let AI push software progress past a set pace, *"e.g. 5x the recent pace of software progress"*, without protections in place. Those would include strong security, safeguards against misaligned AI corrupting the systems that follow it, and outside sign-off on major decisions.

4. **Don't wait for clear signs.**
*"By the time we see clear signs that an SIE may be approaching, it might be too late to implement necessary changes."* General good practice matters too, such as protecting whistleblowers at AI companies.

## Appendix: Justification for our formulation of r

1. **The formula itself could be wrong.**
It assumes that each doubling of total research produces a fixed number of software doublings. Economists' models of growth support that, and so do the steadily falling costs of products such as solar panels and transistors. Even so, it is *"one of the more plausible areas where mistaken assumptions could turn the analysis in this piece on its head"*.

## Source

1. Eth, D. and Davidson, T. (26 March 2025). "Will AI R&D Automation Cause a Software Intelligence Explosion?" Forethought. <https://www.forethought.org/research/will-ai-r-and-d-automation-cause-a-software-intelligence-explosion> (See [footnote 44 in the PDF](https://assets.ctfassets.net/4owxfjx3z3if/fhpiLyj9NhRytma5CZZV9/bca339985b94234bc10f3f4470df5b0d/SIE_Paper_V8.1-FT.pdf) for the probability estimate.)
