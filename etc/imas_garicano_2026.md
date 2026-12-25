# Imas and Garicano (2026): "Are we approaching an intelligence explosion?"

This is a section-by-section write-up of an article by the economists Alex Imas and Luis Garicano, published in their newsletter *Ghosts of Electricity* [1]. It first appeared on 13 November 2026, and was heavily revised on 2 December. The authors plan to keep updating it, so the figures here may change. This write-up uses the December version and its online appendix. It goes with [The Technological Singularity](README.md). A separate page [compares it with the other texts](comparison.md) and points out a weak spot in each. The claims below are the authors'. Words in *"italics and quotation marks"* are quoted directly. The original draft was produced by Claude, which is made by Anthropic, the company whose progress is being measured. In the appendix, Imas and Garicano credit Gemini Carbon, Fable 5.2 and Astra with help on the calculations, derivations and writing. OpenAI's Codex reviewed and edited this summary.

## Overview

[METR](metr_2026.md) estimated that Anthropic's models have been improving about twice as fast on well-specified tasks since October 2025. Imas and Garicano ask what that cost. Spending on research grew about sixfold over the same period, so each dollar now buys less progress. In their simplest model, this weighs against an explosion. Their more general model also allows AI to increase research effort directly. They conclude that ideas are still getting harder to find, and that we aren't in the middle of an explosion, though one may be coming. In December they softened one important point. Whether spending explains nearly all of the speed-up, or less than a third of it, depends on a starting figure that nobody knows for sure. They expect data from 2027 to settle it.

## Summary of our updated views

1. **The main finding holds, but others depend on a guess.**
The model needs a figure for how much research lay behind Anthropic's early work. Tom Davidson suggested using what the company itself had spent by 2024, about $0.6 billion. The authors think that this is too low, because it treats earlier breakthroughs by others as free. With any starting figure, ideas are getting harder to find. But *"the conclusion that there is no post October 2025 speedup beyond what spending explains is indeed sensitive to that starting value"*.

2. **Faster growth in inputs came mainly from capital.**
Anthropic hired at the same rate before and after October 2025. *"Virtually all of the acceleration came from capital."*

3. **"Not yet" doesn't mean "no".**
The analysis *"does not rule out that we are approaching an intelligence explosion; it suggests that we are not in the middle of one"*.

## 1. Economic benchmark

1. **Progress per dollar has fallen by about two thirds.**
The authors use spending figures that Anthropic published when it filed to sell shares to the public. They follow the method of [Bloom and colleagues](bloom_et_al_2020.md), who found the same pattern in chips, farming and medicine.

   | | Change after October 2025 |
   |---|---|
   | Pace of progress | 1.91 times |
   | Research spending per year | 6.19 times |
   | Technical staff | 3.10 times |
   | Progress per dollar | down about 69% |
   | Progress per employee | down 38% |

2. **These figures don't show causes.**
They are accounting, and *"nothing causal can be inferred"*. The size of the fall also depends on how long research takes to pay off. If it takes a full year, one version of the sum gives a fall of only about 10%.

## 2. Are ideas becoming harder to find?

1. **A falling return per dollar could mean two things.**
Each advance may be harder than the last. Or a company that grows its budget so quickly may simply spend it less well. The second is called **congestion**, and *"[t]he data cannot separate the two stories"*.

2. **In nearly every version, ideas are getting harder to find.**
The key number is written as the Greek letter **ϕ** (phi). Below 1, each advance makes the next one harder. The authors find about 0.66 to 0.94, using all the data and assuming that nothing changed in October 2025. It reaches 1 only if congestion is very severe.

3. **Something may have changed in October 2025.**
When the model is fitted only to the six earlier scores, extra spending accounts for *"at best half of the acceleration"*. A version of the model that allows for a single jump finds that research became 1.4 to 2.3 times as effective. The arrival of AI coding agents could have done that.

4. **The answer turns on the starting figure.**
This is the main addition from December.

   | Assumed research before 2024 | ϕ before, then after | Share of the speed-up explained by spending |
   |---|---|---|
   | $0.6 billion | 0.46, then 0.64 | 30% |
   | $1.0 billion | 0.54, then 0.65 | 51% |
   | $1.4 billion | 0.59, then 0.66 | 69% |
   | $2.1 billion | 0.66, then 0.67 | 93% |

   In the top row, returns rose enough in a year *"to close roughly a third of the remaining gap to the critical ϕ=1 threshold"*.

## 3. A more general model of what AI can do

1. **An explosion doesn't need ideas to get easier.**
If AI does research, better AI also means more research effort. When that boost is large enough, *"progress explodes even when ideas are getting harder to find"*.

2. **Each doubling of effort has bought two to three doublings of ability.**
Ability here means the length of task that AI can complete. Depending on the fit, the loop takes off if the increase in research effort per doubling of ability exceeds a threshold of 26% to 38%. That range assumes about five index points per doubling of task length. If AI provides only labor and compute stays fixed, the required increase in labor is about 74% to 100% per doubling.

3. **There is little sign of that so far.**
Using the authors' own starting figure of $2.1 billion, the boost comes out at 1% to 3%. Using Anthropic's own pre-2024 spending instead, they find *"some sign that AI is contributing to its own research input"*. In a separate check that resamples test scores within METR's uncertainty intervals, 9% of the estimates meet the feedback threshold (appendix F8).

## 4. Lessons from organizational economics

1. **Each new technology brings problems that get rarer and harder.**
Garicano's earlier work suggests why returns fall. Organizations solve the common problems first, and then hire specialists for the unusual ones. The gains shrink *"because fewer and fewer problems require additional expertise"*.

## 5. Looking forward towards 2027

1. **There is a clear test.**
By late 2026, Anthropic had spent so much that the disputed starting figure hardly matters. They compare the change in Anthropic's version of the Epoch Capabilities Index (AECI) with each doubling of cumulative research spending.

   | Points per doubling in 2027 | What it would mean |
   |---|---|
   | Clearly more than 15 | Returns are rising, which points toward an explosion |
   | 14 to 15 | No change. Research spending must quadruple every year to keep up the pace |
   | 9 to 10 | October 2025 was a one-time jump |

## 6. Conclusions

1. **Without an explosion, the bill soon becomes impossible.**
Keeping up the pace would take about $150 billion a year by late 2027, and $2.4 trillion two years after that. That will *"likely collide with hard constraints on capital, chips, and electricity far sooner than most people expect"*. So it matters whether an explosion is coming, even if progress already seems fast.

2. **Two warnings apply.**
Less progress per dollar doesn't mean less profit, since a small gain can make AI useful for a new kind of work. And trends can break. The authors note that graphs like theirs would have missed AI's sudden burst of progress in mathematics in the autumn of 2026.

## Source

1. Imas, A. and Garicano, L. (13 November 2026, updated 2 December). "Are we approaching an intelligence explosion?" *Ghosts of Electricity*. <https://aleximas.substack.com/p/are-we-approaching-an-intelligence> (The online appendix is linked at the end of the article.)
