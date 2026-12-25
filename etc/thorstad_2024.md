# Thorstad (2024): "Against the singularity hypothesis"

This is a section-by-section write-up of David Thorstad's paper [1]. It goes with [The Technological Singularity](README.md). A separate page [compares it with the other texts](comparison.md) and points out a weak spot in each. The claims below are Thorstad's, apart from one detail marked [2] and one note marked as this project's own. Words in *"italics and quotation marks"* are quoted directly.

## Overview

David Thorstad, a philosopher at Vanderbilt University, argues that the case for an **intelligence explosion**, in which AI improves itself faster and faster, rests on growth claims that haven't been properly supported. The paper doesn't call an explosion impossible, and it is willing to assume that AI will approach human intelligence. What it doubts is that self-improvement would then keep accelerating for long enough to leave people far behind. It gives five reasons for that doubt and finds that the best-known philosophical defenses, by David Chalmers and Nick Bostrom, don't overcome them. Plans built on a coming singularity, hopeful or fearful, therefore deserve less urgency.

## Introduction

1. **The target is runaway self-improvement.**
The **singularity hypothesis** says that AI will gain the ability to improve itself, and that its intelligence will then grow *"at a rapidly accelerating rate"* until artificial agents are *"orders of magnitude more intelligent than their human creators"*.

2. **The idea already shapes real decisions.**
It is endorsed by *"a nontrivial minority of contemporary artificial intelligence researchers"*, according to surveys that include earlier editions of [Grace and colleagues'](grace_et_al_2025.md). Through the effective altruism movement, it has contributed to *"a shift of philanthropic giving away from causes such as global health and development aid"* and toward preventing an AI catastrophe.

## Formulating the singularity hypothesis

1. **Any version makes three claims.**
It names a quantity, says that quantity *"will experience accelerated growth"*, and says the growth *"will lead to a discontinuity in human history"*. Here the quantity is general intelligence, growing *"through processes of recursive self-improvement"*.

2. **Human-level AI is assumed, not disputed.**
For the sake of argument, the paper grants that general intelligence is a sound concept and that AI *"may meaningfully approach human intelligence"*. Its doubts are about *"ambitious growth assumptions"*.

3. **Ordinary exponential growth is often too slow.**
At 2% a year, a thousandfold gain in intelligence would take *"almost 350 years"*. Most versions therefore assume something faster, usually **hyperbolic growth**, which heads to infinity by a fixed date. In the particular example Thorstad gives of Bostrom's model, intelligence *"doubles in 7.5 months, grows a thousandfold within 17.9 months, and approaches infinity at 18 months"*.

4. **The growth also has to last.**
Fast growth often levels off. World population rose from 1.6 billion in 1900 to 4 billion in 1975, and one famous model implied *"an infinite population by 2026"*. (That 1960 paper was titled "Doomsday: Friday, 13 November, A.D. 2026" [2]. The day has passed.) A 2019 United Nations projection instead has population flattening out at around 11 billion by 2100. Showing that AI is improving quickly today isn't enough, because *"rapid growth rates often calm over time"*.

5. **There is a very long way to go.**
Most advocates have in mind a machine *"several orders of magnitude more intelligent than the average human"*. Chalmers describes one *"at least as far beyond the most intelligent human as the most intelligent human is beyond a mouse"*.

## The case for skepticism

1. **Extraordinary claims need extraordinary evidence.**
The aim is not to show that an explosion is *"physically impossible"* but to *"place a burden on advocates"*. It isn't enough for them to show that such growth is possible, that nothing rules it out, or that *"a few suggestive considerations"* support it.

2. **Good ideas become harder to find.**
Research is like fishing in a pond, where the easy fish are caught first. US drug approvals per billion dollars of research, adjusted for inflation, fell from over forty in the 1950s to less than one in the 2000s. Farm research spending in developed countries rose by over 60% from 1971 to 1991, while growth in crop yields fell by 15%. Keeping up Moore's Law (a doubling of transistor count per chip roughly every two years) from 1971 to 2014 meant overcoming *"an eighteen-fold drop in semiconductor research productivity"*, a figure from [Bloom and colleagues](bloom_et_al_2020.md). Handing the work to AI doesn't escape this, because running out of easy discoveries is *"a feature of problems, not agents"*. It may not matter for *"a hop, skip or a jump beyond current knowledge"*, but over many rounds of self-improvement even a small drag *"would become very large"*.

3. **One bottleneck is enough.**
If nine-tenths of a process can be sped up and the rest can't, the whole can only become ten times faster. Thorstad credits this line of argument to [Aghion and colleagues](aghion_et_al_2019.md). Better hardware requires *"mining key materials, constructing manufacturing plants, building capital equipment, and generating and distributing large amounts of energy"*. If even one of these resists, *"the whole system of recursive self-improvement may be delayed"*.

4. **Resources and physics push back.**
Moore's Law is running up against energy use, cost and the size of atoms. *"Any viable path to improving artificial intelligence will eventually run up against resource constraints and laws of physics in ways that are not easily surmountable."* There may be ways around them, but growth is likely to slow while they are found.

5. **Thorstad argues that measured performance can grow slowly as compute rises.**
In chess, Go, protein folding, weather prediction and oil-reservoir modeling, exponential growth in computing power brought *"merely linear gains"*. **Scaling laws**, which predict how AI models improve with more data and computing, also fall *"short not only of hyperbolic growth"* but, in their leading versions, of the proportional growth that Chalmers's argument needs. If intelligence did keep pace with hardware, computers would have become *"33 million times more intelligent"* between 1972 and 2022. If intelligence instead grows more slowly than computing power, Thorstad says, then exponential growth in intelligence would need faster-than-exponential growth in computing power. *"And hyperbolic growth? Don't ask."* (A note from this project: that holds if performance grows only with the logarithm of computing power, as in the five examples above. If it follows a power law, as scaling laws suggest for a model's errors, exponential growth in computing power still brings exponential gains, at a lower rate.)

## The observational argument

1. **Chalmers rests a general rule on one example.**
The rule is the **proportionality thesis**: that *"increases in intelligence always lead to proportionate increases in the ability to design intelligent systems"*. (The README explains [why it matters](README.md#how-the-feedback-loop-works).) The evidence is a comparison between Alan Turing and an average person: a fairly small difference in ability, but the difference between designing a computer and designing nothing important. That is *"a single observational data point"* used *"to defend the proportionality thesis across the board"*.

2. **One moment can't prove lasting growth.**
The argument is *"local rather than global"*. The thesis may have held at some point. What skeptics deny is that it *"will continue to hold through long processes of recursive self-improvement"*. The example concerns Turing and early computers. It tells us little about what happens once the easy gains are gone.

3. **Intelligence and design skill aren't the same thing.**
The argument *"equivocates between intelligence and design capacities"*. It would be hard to deny that many of Turing's contemporaries were *"more intelligent than Turing, but much less capable of designing intelligent systems"*.

## Recalcitrance and optimization power

1. **Bostrom's model divides effort by difficulty.**
Intelligence grows at a rate equal to **optimization power** (design effort, weighted by quality) divided by **recalcitrance** (the effort each further gain takes). *"If a high amount of optimization power is applied throughout a sustained period of low recalcitrance, the result will be an intelligence explosion."* The dispute is over whether that combination is likely.

2. **Some of the support is plausible but stretched.**
Computer copies of human brains could be improved once they existed, but nothing shows the gains would be *"rapid, powerful and sustained enough to bring about a powerful superintelligence"*. Training AI on the whole Library of Congress might help, but humanity already has that knowledge, and it *"has only taken us so far"*. Decades of faster hardware *"did not produce astronomical gains"*.

3. **Some of it only restates the hope.**
Superintelligence might come from one clever software insight, or from AI turning its general reasoning on its own design. Without further evidence, such ideas *"go little beyond the core claim of the singularity hypothesis"*.

4. **And some of it misreads history.**
To get hyperbolic growth, Bostrom assumes that AI gets easier to improve as it gets smarter. The support is Moore's Law, read as steady doubling from *"roughly constant optimization power"*. But better hardware isn't the same as more intelligence, and the effort wasn't constant. It rose eighteen-fold, which *"suggests increasing recalcitrance of hardware gains"*. In Bostrom's own model, those conditions *"would not even ground exponential intelligence growth"*.

## Philosophical implications

1. **Confidence should be low for now.**
*"[I]t would be inappropriate at this time to place substantial confidence in the singularity hypothesis."* That matters for hopeful and fearful versions of the idea alike.

2. **Hopeful plans become less urgent.**
It gets harder to justify paying to have your brain preserved in the hope of being uploaded. **Windfall clauses**, which would oblige technology companies to share extreme profits, *"remain important proposals, but the urgency and value of passing them will tend to recede"*.

3. **The best-known case for AI catastrophe is weakened.**
That argument, from Bostrom and Eliezer Yudkowsky, needs superintelligence to arrive so quickly that a single system can dominate the world. Slower progress gives rivals time to compete, and *"more time for humanity to learn about and react to the growth of artificial systems"*.

4. **Other arguments about AI catastrophe have more to prove.**
Attempts to make the case without a singularity are *"in general to be commended"*, but they face three hurdles. They must explain how one system would come to dominate, how it could destroy humanity or permanently limit its future without extraordinary powers, and why the threat needs attention now. Showing that AI may *"cause financial disasters, manipulate humans, or misfire weapons"* isn't enough.

## Sources

1. Thorstad, D. (online 2024, journal issue 2025). "Against the singularity hypothesis". *Philosophical Studies* 182, 1627–1651. <https://doi.org/10.1007/s11098-024-02143-5> ([Author manuscript](https://philpapers.org/archive/THOATS-5.pdf))
2. von Foerster, H., Mora, P. M. and Amiot, L. W. (1960). "Doomsday: Friday, 13 November, A.D. 2026". *Science* 132, 1291–1295. <https://doi.org/10.1126/science.132.3436.1291> (Cited for its title.)
