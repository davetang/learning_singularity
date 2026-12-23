# The Technological Singularity

*Last updated: 24 December 2026. The "Where things stand" section will age fastest.*

## Executive Summary

The technological singularity is a hypothesized point at which technological progress, usually driven by AI, becomes so fast and self-reinforcing that we can't predict what follows. The central argument dates from 1965: if a machine can design better machines, each generation can build a smarter one, producing an "intelligence explosion".

Whether that would happen depends mostly on one question: does each improvement make the next one easier or harder to find? Skeptics point to diminishing returns and physical bottlenecks. Proponents point to AI already taking over parts of AI research. Current estimates fall on both sides of the line, so the question is open.

As of late 2026, AI does a large and growing share of the hands-on work at leading AI labs. Humans still set direction and approve most results, and the sources reviewed here show no self-sustaining loop.

## What the word means

The term is borrowed from mathematics and physics, where a singularity is a point at which a model stops giving usable answers, such as the center of a black hole. The analogy is about prediction failing. It doesn't require anything to literally become infinite.

People use the word for at least three different ideas, a split described by Eliezer Yudkowsky [1]:

| School | Core claim | Associated with |
|---|---|---|
| Accelerating change | Technology improves exponentially, so the future arrives sooner than intuition suggests | Ray Kurzweil |
| Event horizon | Once something is smarter than us, we can't foresee what it will do | Vernor Vinge |
| Intelligence explosion | AI that improves AI creates a runaway feedback loop | I. J. Good |

You can accept one and reject the others. When someone says "the singularity is near", first ask which one they mean.

## Where the idea came from

**John von Neumann (1950s).** After von Neumann's death, Stanislaw Ulam recalled a conversation about accelerating technology "approaching some essential singularity in the history of the race beyond which human affairs, as we know them, could not continue" [2]. This was about progress in general, not smart machines.

**I. J. Good (1965).** Good, a statistician, supplied the core argument [3]:

> Let an ultraintelligent machine be defined as a machine that can far surpass all the intellectual activities of any man however clever. Since the design of machines is one of these intellectual activities, an ultraintelligent machine could design even better machines; there would then unquestionably be an "intelligence explosion," and the intelligence of man would be left far behind [...]. Thus the first ultraintelligent machine is the last invention that man need ever make, provided that the machine is docile enough to tell us how to keep it under control.

The final condition is often dropped when this is quoted. It is an early statement of what is now called the **alignment problem**: making sure a very capable AI does what we want.

**Vernor Vinge (1993).** Vinge, a mathematician and science fiction writer, popularized the term. He wrote that he would "be surprised if this event occurs before 2005 or after 2030" [2].

**Ray Kurzweil (2005).** Kurzweil's *The Singularity Is Near* predicted that a machine would pass the Turing test (being mistaken for a human in conversation) by 2029, with the singularity around 2045 [4]. He reaffirmed both dates in 2024. His version is a merger, in which human brains connect to computing in the cloud [5].

## How the feedback loop works

The loop is simple: better AI does more AI research, which produces better AI. Whether it runs away depends on what philosopher David Chalmers called the "most crucial assumption", the **proportionality thesis**: that gains in intelligence always lead to proportionate gains in the ability to design intelligent systems [6].

Researchers often express this as a single number, *r*, the **returns to research**: if you double the total research effort, how many times does the quality of your software double? [7]

- ***r* > 1:** each doubling comes faster than the last, so progress accelerates.
- ***r* = 1:** progress is steadily exponential.
- ***r* < 1:** each doubling takes longer, so the loop fizzles out.

Here is a toy version. Suppose AI does all the research, better AI means proportionally more research effort, and the first doubling takes 12 months:

| *r* | Months taken by doublings 1 to 6 | Result |
|---|---|---|
| 0.7 | 12, 16.2, 21.7, 29.3, 39.4, 53.0 | Slows down |
| 1.0 | 12, 12, 12, 12, 12, 12 | Steady |
| 1.2 | 12, 10.7, 9.5, 8.5, 7.6, 6.7 | Speeds up gradually |
| 2.0 | 12, 8.5, 6.0, 4.2, 3.0, 2.1 | Speeds up sharply |

*(Calculated for this document. Each doubling takes 2^(1/r − 1) times as long as the one before.)*

Small differences in *r* lead to very different futures. For *r* above 1, the formula reaches infinity in finite time, which is a sign that the model has broken down. In reality, something else would run out first.

A useful comparison is PCR, the lab technique for copying DNA. Copies double every cycle, and the early curve looks unstoppable, but then the reagents run out and it flattens. Few people doubt that an AI feedback loop would plateau eventually. The disagreement is over how far it would go first.

## The case for taking it seriously

- **Research is work, and AI can do some of it.** Good's argument needs no exotic physics, only machines that are good at designing machines.
- **Human intelligence is probably not the ceiling.** Chalmers argues it is unlikely that human processing is close to the limits of what is physically possible [6].
- **AI workers can be copied and sped up.** A human expert takes decades to train. Software can be duplicated as fast as hardware allows.
- **Some models predict a substantial burst.** A 2025 analysis from the research group Forethought estimated a median *r* of 1.2, with a range of 0.4 to 3.6. It gave about a 60% chance that fully automated AI research would compress more than three years of progress into one, and about 20% for more than ten years. The authors say the results are "significantly influenced by guesswork" [8].

## The case for skepticism

- **Ideas get harder to find.** Keeping Moore's Law going (the doubling of chip density about every two years) took more than 18 times as many researchers by the 2010s as in the early 1970s [9]. Philosopher David Thorstad argues that this pattern and others leave the singularity's growth assumptions "undersupported" [10].
- **The slowest step sets the pace.** If AI makes 90% of a project instant, the whole project is still at most 10 times faster, because the other 10% remains. Economists make a similar point about growth: it may be limited "not by what we do well but rather by what is essential and yet hard to improve" [11].
- **Physical limits don't care how smart you are.** Chips, energy and experiments take time. Testing an AI idea can require computing power close to that of a full-scale training run [7].
- **"Intelligence" may not be one dial.** Chalmers notes that his argument assumes intelligence can be measured and compared between systems, which can be questioned [6].
- **The evidence is thin.** The research group Epoch AI found that estimates of *r* straddle 1 with very large uncertainty, and that the data and models behind them are flawed [7].

## Where things stand (December 2026)

**AI does much of the hands-on work at leading labs.** Anthropic rates how automated its AI research is. The share where AI completes most of a task under human supervision rose from under 1% in February to about half by late November [12]. OpenAI reports that its researchers are contributing code faster and running more experiments [13].

**Humans still steer.** Anthropic says no area of its research is fully autonomous. In October, about 75% of analysis and building tasks reached that supervised level, but only 14% of deciding tasks, such as choosing what to work on next [12]. OpenAI expects the least automatable tasks to become the important bottlenecks [13].

**Independent measurements are mixed.** METR, a nonprofit that evaluates AI, tracks the length of task (measured in human working time) that AI can complete half the time. That length is doubling roughly every 3.6 months. However, METR's broader capability index shows no strong acceleration, and AI still shows worse judgment than human experts when feedback is slow or unclear. METR concludes that public evidence is "insufficient to rule out drastic AI R&D acceleration in the next couple of years" [14].

> **Read these figures with care.** The lab numbers are self-reported by companies with a stake in the outcome, and Anthropic describes some of its own as approximate. More activity, such as more code, is also not the same as faster progress. This document was written by Claude, an AI made by Anthropic.

## What experts think

A survey of 2,778 AI researchers, run in October 2023, found [15]:

- A 50% chance by **2047** that unaided machines outperform humans at every task.
- A 50% chance by **2116** that every occupation is fully automatable.
- 68% thought good outcomes were more likely than bad ones.
- Between 38% and 51%, depending on the wording, gave at least a 10% chance of outcomes as bad as human extinction.

The first two questions sound similar, yet the answers are almost 70 years apart. That suggests these forecasts are soft and sensitive to phrasing.

Opinion also varies by workplace. In interviews with 25 leading researchers in 2025, 20 named the automation of AI research as one of the most severe and urgent AI risks. Academics were more skeptical of explosive growth than researchers at the leading labs [16].

Past predictions deserve some humility too. In 1965, Good thought it "more probable than not" that an ultraintelligent machine would be built within the twentieth century [3].

## Why it matters even if you're skeptical

A full singularity isn't needed for the underlying issues to matter:

- **Control:** can we check the work of systems that do more than we can review?
- **Concentration of power:** if progress speeds up inside a few organizations, who oversees them?
- **Pace:** laws and institutions adapt over years. What if the technology changes over months?

## Key Takeaways

- "The singularity" covers several separate claims, so ask which one is meant.
- The strongest version is the intelligence explosion: AI improving AI in a runaway loop.
- It hinges on whether improvements get easier or harder to find as you go. Current estimates can't settle that.
- AI is now doing much of the hands-on work of AI research, but judgment and direction remain mostly human.
- Between "nothing happens" and "infinite progress" lies a wide middle: a fast but limited burst.
- Treat confident dates with suspicion, in either direction.

## Sources

1. LessWrong. "Singularity" (summarizes Yudkowsky's "Three Major Singularity Schools", 2007). <https://www.lesswrong.com/w/singularity>
2. Vinge, V. (1993). "The Coming Technological Singularity". <https://edoras.sdsu.edu/~vinge/misc/singularity.html> (Also the source here for the Ulam quote, originally in *Bulletin of the American Mathematical Society* 64, 1958.)
3. Good, I. J. (1965). "Speculations Concerning the First Ultraintelligent Machine". *Advances in Computers* 6. <https://gwern.net/doc/ai/1966-good.pdf>
4. AI Impacts. "Kurzweil, The Singularity is Near". <https://aiimpacts.org/kurzweil-the-singularity-is-near/>
5. Science Friday (2024). Interview with Ray Kurzweil. <https://www.sciencefriday.com/segments/ray-kurzweil-the-singularity-is-nearer-book/>
6. Chalmers, D. J. (2010). "The Singularity: A Philosophical Analysis". *Journal of Consciousness Studies* 17. <https://consc.net/papers/singularity.pdf>
7. Ho, A. and Whitfill, P. (2025). "The software intelligence explosion debate needs experiments". Epoch AI. <https://epochai.substack.com/p/the-software-intelligence-explosion>
8. Davidson, T. and Houlden, T. (2025). "How quick and big would a software intelligence explosion be?" Forethought. <https://www.forethought.org/research/how-quick-and-big-would-a-software-intelligence-explosion-be>
9. Bloom, N., Jones, C. I., Van Reenen, J. and Webb, M. (2017; published 2020). "Are Ideas Getting Harder to Find?" <https://www.nber.org/papers/w23782>
10. Thorstad, D. (2024). "Against the singularity hypothesis". *Philosophical Studies* 182. <https://doi.org/10.1007/s11098-024-02143-5>
11. Aghion, P., Jones, B. F. and Jones, C. I. (2019). "Artificial Intelligence and Economic Growth". <https://web.stanford.edu/~chadj/AJJ-AIandGrowth.pdf>
12. Anthropic (21 December 2026). "How AI is changing AI research". <https://www.anthropic.com/research/ai-changing-ai-research>
13. OpenAI (September 2026). "Research acceleration: The view inside OpenAI". <https://openai.com/index/research-acceleration-view-inside-openai/>
14. METR (20 November 2026). "AI R&D-relevant model capabilities are improving rapidly and are getting harder to measure". <https://metr.org/blog/2026-11-20-q4-2026-capability-update/>
15. Grace, K. et al. (2025; preprint 2024). "Thousands of AI Authors on the Future of AI". *Journal of Artificial Intelligence Research*. <https://jair.org/index.php/jair/article/view/19087>
16. Field, S., Douglas, R. and Krueger, D. (2026). "AI Researchers' Perspectives on Automating AI R&D and Intelligence Explosions". <https://arxiv.org/abs/2603.03338>

## Further Reading

Roughly in the order I'd suggest:

1. **Vinge's essay [2]:** short, readable, and the source of the modern idea.
2. **Thorstad's paper [10]:** the clearest skeptical case. Read it straight after Vinge for contrast.
3. **Epoch AI's article [7]:** an accessible guide to what the evidence can and can't show.
4. **Chalmers's paper [6]:** a careful step-by-step version of the argument. Sections 1 to 4 cover the core.
5. **Nick Bostrom, *Superintelligence* (2014):** a book-length treatment of the risks and the control problem.
