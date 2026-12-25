# The Technological Singularity

*Last updated: 25 December 2026. The "Where things stand" section will age fastest.*

This page is an overview. It includes [a table of the main arguments for and against](#the-main-arguments-for-and-against) and [one summary of all twenty-five texts](#all-the-texts-in-one-summary). Each text also has a longer write-up:

- [Good's 1965 paper](good_1965.md)
- [Vinge's 1993 essay](vinge_1993.md)
- [Kurzweil's 2001 essay](kurzweil_2001.md)
- [Chalmers's 2010 paper](chalmers_2010.md)
- [Yudkowsky's 2013 report](yudkowsky_2013.md)
- [Nordhaus's 2015 paper](nordhaus_2015.md)
- [Aghion, Jones and Jones's 2019 paper](aghion_et_al_2019.md)
- [Bloom and colleagues' 2020 paper](bloom_et_al_2020.md)
- [Erdil and colleagues' 2024 paper](erdil_et_al_2024.md)
- [Thorstad's 2024 paper](thorstad_2024.md)
- [MacAskill and Moorhouse's 2025 paper](macaskill_moorhouse_2025.md)
- [Eth and Davidson's 2025 paper](eth_davidson_2025.md)
- [Narayanan and Kapoor's 2025 essay](narayanan_kapoor_2025.md)
- [Davidson and Houlden's 2025 paper](davidson_houlden_2025.md)
- [Whitfill and Wu's 2025 paper](whitfill_wu_2025.md)
- [Grace and colleagues' 2025 survey](grace_et_al_2025.md)
- [Ho and Whitfill's 2025 article](ho_whitfill_2025.md)
- [Davidson and colleagues' 2026 paper](davidson_et_al_2026.md)
- [Ord's 2026 paper](ord_2026.md)
- [Cunningham and colleagues' 2026 paper](cunningham_et_al_2026.md)
- [METR's 2026 assessment of Anthropic](metr_2026.md)
- [The AI Futures Project's 2026 forecast](ai_futures_project_2026.md)
- [Imas and Garicano's 2026 article](imas_garicano_2026.md)
- [Surina and colleagues' 2026 paper](surina_et_al_2026.md)
- [Jones and colleagues' 2026 paper](jones_et_al_2026.md)

A separate page [compares them all](comparison.md).

## Executive Summary

The technological singularity is a hypothesized point at which technological progress, usually driven by AI, becomes so fast and self-reinforcing that we can't predict what follows. I. J. Good argued in the 1960s that a machine able to design better machines could start a chain of ever smarter successors, producing an "intelligence explosion".

Whether that would happen depends mostly on one question: as improvements get harder to find, does AI's research ability grow fast enough to make up for it? Skeptics point to diminishing returns and physical bottlenecks. Proponents point to AI already taking over parts of AI research. Current estimates fall on both sides of the line, and AI researchers are split too, so the question is open.

As of late 2026, AI does a large and growing share of the hands-on work at leading AI labs. An outside review found that one of them, Anthropic, is probably improving its models on well-specified tasks about twice as fast as before, mostly thanks to AI. Some forecasters now expect AI to be capable of doing a lab's AI research without human researchers in 2027, while others point out how much more Anthropic has been spending. Faster progress isn't the same as a loop that sustains itself. Humans still set direction and approve most results, and no source reviewed here shows that such a loop has started.

## What the word means

The term is borrowed from mathematics and physics. A singularity can mark a point where a function becomes unbounded or a physical theory breaks down, as in the classical description of the center of a nonrotating black hole. The analogy is about prediction failing. It doesn't require anything to literally become infinite.

People use the word for at least three different ideas, a split described by Eliezer Yudkowsky [1]:

| School | Core claim | Associated with |
|---|---|---|
| Accelerating change | Technology improves exponentially, so the future arrives sooner than intuition suggests | Ray Kurzweil |
| Event horizon | Once something is smarter than us, we can't foresee what it will do | Vernor Vinge |
| Intelligence explosion | AI that improves AI creates a runaway feedback loop | I. J. Good |

You can accept one and reject the others. When someone says "the singularity is near", first ask which one they mean.

## Where the idea came from

**John von Neumann (1950s).** After von Neumann's death, Stanislaw Ulam recalled a conversation about accelerating technology "approaching some essential singularity in the history of the race beyond which human affairs, as we know them, could not continue" [2]. This was about progress in general, not smart machines.

**I. J. Good (1965).** Good, a statistician, supplied the core argument [3]. This collection follows the year Good used in his retrospective [18]. The publisher dates the chapter to 1966.

> Let an ultraintelligent machine be defined as a machine that can far surpass all the intellectual activities of any man however clever. Since the design of machines is one of these intellectual activities, an ultraintelligent machine could design even better machines; there would then unquestionably be an "intelligence explosion," and the intelligence of man would be left far behind [...]. Thus the first ultraintelligent machine is the last invention that man need ever make, provided that the machine is docile enough to tell us how to keep it under control.

The final condition is an early statement of what is now called the **alignment problem**: making sure a very capable AI does what we want. It is often dropped when the passage is quoted [18], as it is in Chalmers's paper [6] and Nordhaus's [26]. Good's paper has its own [write-up](good_1965.md).

**Vernor Vinge (1993).** Vinge, a mathematician and science fiction writer, popularized the term, and wrote: "I'll be surprised if this event occurs before 2005 or after 2030" [2]. The essay has its own [write-up](vinge_1993.md).

**Ray Kurzweil (2001 and 2005).** In a 2001 essay, Kurzweil argued that the pace of technology itself keeps speeding up [25]. The essay has its own [write-up](kurzweil_2001.md). The book that followed, *The Singularity Is Near* (2005), predicted that a machine would pass the Turing test (being mistaken for a human in conversation) by 2029, with the singularity around 2045 [4]. He reaffirmed both dates in 2024. His version is a merger, in which human brains connect to computing in the cloud [5].

## How the feedback loop works

The loop is simple: better AI does more AI research, which produces better AI. Whether it runs away depends on what philosopher David Chalmers called the "most crucial assumption", the **proportionality thesis**: that gains in intelligence, or in a relevant kind of intelligence, always lead to proportionate gains in the ability to design intelligent systems [6].

Some economic models ask a related question. If cumulative research effort doubles, how many times does software quality double? The answer is *r*, the **returns to research** [7]. Chalmers asks how intelligence affects design ability. These models ask how research effort translates into better software.

Suppose AI does all the research on fixed hardware, each doubling of software quality doubles the rate of research effort, and *r* stays constant. This example also assumes that two researchers working together contribute twice as much effort per month as one. The model gives three possible paths.

- ***r* > 1:** each doubling comes faster than the last, so progress accelerates.
- ***r* = 1:** progress is steadily exponential.
- ***r* < 1:** each doubling takes longer. Progress continues at a falling percentage rate.

The table shows how long six successive doublings would take if the first took 12 months.

| *r* | Effort each doubling takes, compared with the last | Months taken by doublings 1 to 6 | Result |
|---|---|---|---|
| 0.7 | 2.7 times | 12, 16.2, 21.7, 29.3, 39.4, 53.0 | Slows down |
| 1.0 | 2 times | 12, 12, 12, 12, 12, 12 | Steady |
| 1.2 | 1.8 times | 12, 10.7, 9.5, 8.5, 7.6, 6.7 | Speeds up gradually |
| 2.0 | 1.4 times | 12, 8.5, 6.0, 4.2, 3.0, 2.1 | Speeds up sharply |

*(Calculated for this document. Each doubling takes 2^(1/r) times the effort of the one before. By then the AI workforce has doubled, so it takes 2^(1/r − 1) times as long.)*

Improvements get harder to find in every row, even the ones that speed up. What matters is how much harder. The tipping point is 2: if the next doubling takes less than twice the effort of the last, a doubled AI workforce gets through it faster [17].

Small differences in *r* lead to very different futures. For *r* above 1, the formula reaches infinity in finite time. In the 2.0 row, that would take about 41 months. The philosopher Toby Ord points out why the calculation allows this. Infinitely many rounds fit into a finite time because their durations form a shrinking geometric series [32]. If a trip always takes at least some minimum time, as designing and training a new model does, progress can keep speeding up without ever reaching infinity. The paper has its own [write-up](ord_2026.md). In any case, something else would run out first. In models where adding researchers brings diminishing gains, the pace changes more gently for the same *r* [8].

A useful comparison is PCR, the lab technique for copying DNA. Ideally, the target doubles each cycle at first. As the reaction becomes less efficient, for instance when reagents run low, the curve flattens. Few people doubt that an AI feedback loop would plateau eventually. The disagreement is over how far it would go first.

## The main arguments, for and against

"For" means reasons to think that AI improving AI could run away. "Against" means reasons to think that it won't, or that it would matter less than people expect. The last column is this project's own reading. The two sections after the table say more about each side.

| Question | For | Against | Where it stands |
|---|---|---|---|
| **Do new ideas get harder to find faster than AI adds research ability?** | They can get harder and progress can still speed up, as long as *r* is above 1. Estimates for AI software run from about 0.5 to 2 ([Eth and Davidson](eth_davidson_2025.md)). Evolution kept improving our ancestors' brains without needing more and more time ([Yudkowsky](yudkowsky_2013.md)). | Keeping Moore's Law going took 18 times as much research ([Bloom et al.](bloom_et_al_2020.md)). Good ideas run short once the easy ones are used up ([Thorstad](thorstad_2024.md)). | This is the central question. Estimates fall on both sides of 1. |
| **Can AI do the research itself?** | Designing machines is work that a good enough machine could do ([Good](good_1965.md)). AI already does most of the work, under supervision, on about half of Anthropic's research [12]. | People still make most of the choices, such as what to work on next. No area of Anthropic's research is fully autonomous [12]. | Partly, and the share is growing fast. |
| **Would a shortage of computing power stop it?** | Extra researchers could get by with fewer or smaller experiments. One model finds that they easily make up for a shortage ([Whitfill and Wu](whitfill_wu_2025.md)). | Large experiments may be essential, as the same paper's other model finds. Allowing for the shortage could push every central estimate of *r* below 1 ([Ho and Whitfill](ho_whitfill_2025.md)). | Unknown. It needs experiments. |
| **Does the slowest step hold everything back?** | Gains in software, chips and the economy feed each other, and automation could keep ahead of the bottlenecks ([Davidson et al.](davidson_et_al_2026.md)). | Growth is limited by whatever is essential and hard to improve ([Aghion et al.](aghion_et_al_2019.md)). | It depends on whether every essential task can be automated. |
| **How far could it go?** | Human intelligence is probably not the ceiling ([Chalmers](chalmers_2010.md)). Software may have 6 to 16 years of progress left in it, at the recent pace ([Davidson and Houlden](davidson_houlden_2025.md)). | Resources and physics set limits, and intelligence grows more slowly than the computing power behind it ([Thorstad](thorstad_2024.md)). Each trip around the loop takes time, which limits how fast it can go ([Ord](ord_2026.md)). | It would level off eventually. How soon is a guess. |
| **Has it already begun?** | Anthropic's progress on well-specified tasks has probably doubled in pace, mostly thanks to AI ([METR](metr_2026.md)). AI could be far beyond human experts by the end of 2028 ([Jones et al.](jones_et_al_2026.md)), and could replace human AI researchers in 2027 ([AI Futures Project](ai_futures_project_2026.md)). | Anthropic's research spending grew sixfold over the same period, so each dollar buys less progress ([Imas and Garicano](imas_garicano_2026.md)). The loop looks too weak to sustain itself so far ([Cunningham et al.](cunningham_et_al_2026.md)). Self-improving agents didn't reliably get better at improving ([Surina et al.](surina_et_al_2026.md)). | Faster progress at one lab, probably. A loop that sustains itself hasn't been shown. |
| **Does history point that way?** | Technology has sped up throughout history, and new methods take over when old ones run out ([Kurzweil](kurzweil_2001.md)). | US productivity growth has slowed since the 1930s, even with far more research ([Bloom et al.](bloom_et_al_2020.md)). Good expected such a machine by the end of the twentieth century. | Some technologies fit the pattern, but the whole economy doesn't. |
| **Would the world change quickly?** | One model puts the threshold for explosive growth at about 13.3% automation in each sector ([Davidson et al.](davidson_et_al_2026.md)). Once total AI research effort matches human research effort, a century of technological progress could fit into ten years ([MacAskill and Moorhouse](macaskill_moorhouse_2025.md)). | New methods take decades to spread ([Narayanan and Kapoor](narayanan_kapoor_2025.md)). Five of seven warning signs were missing from US data up to about 2014 ([Nordhaus](nordhaus_2015.md)). | AI could race ahead without the economy following. |
| **Is "intelligence" the right thing to talk about?** | The loop needs only some ability that helps to create more of itself, such as programming ([Chalmers](chalmers_2010.md)). | Intelligence can't be put on a single scale, and people using AI are the right comparison ([Narayanan and Kapoor](narayanan_kapoor_2025.md)). | Newer models mostly avoid the problem by counting research output. |
| **Would people let it happen?** | Every step brings a competitive advantage, so nobody could stop it ([Vinge](vinge_1993.md)). | Each step is a human choice, and people may choose not to go on ([Chalmers](chalmers_2010.md), [Eth and Davidson](eth_davidson_2025.md)). In 2026, the heads of three leading AI companies said that it should be slowed down [37, 39]. | It is a choice, but stopping late may be hard. |
| **Is the evidence good enough?** | An explosion is at least "hard to rule out" ([Ho and Whitfill](ho_whitfill_2025.md)), and clear warning signs may come too late ([Eth and Davidson](eth_davidson_2025.md)). | An extraordinary claim needs extraordinary evidence ([Thorstad](thorstad_2024.md)). The estimates of *r* rest on thin data ([Erdil et al.](erdil_et_al_2024.md)). | Too weak to settle it either way. |

AI researchers are split as well. Of the 299 who answered this question in a 2023 survey, 29% found the argument for an explosion likely to be right, and 47% unlikely ([Grace et al.](grace_et_al_2025.md)).

## The case for taking it seriously

- **Research is work, and AI can do some of it.** Good's argument needs no exotic physics, only machines that are good at designing machines.
- **Human intelligence is probably not the ceiling.** Chalmers argues it is unlikely that human processing is close to the limits of what is physically possible [6].
- **Evolution didn't run out of improvements.** Eliezer Yudkowsky argues that evolution, which is slow and blind, kept making our ancestors smarter without needing more and more time for each step. AI that can redesign itself should do far better [36]. The report has its own [write-up](yudkowsky_2013.md).
- **AI workers can be copied and sped up.** A human expert takes decades to train. Software can be duplicated as fast as hardware allows.
- **Some models predict a substantial burst.** In a 2025 paper for the research group Forethought, Daniel Eth and Tom Davidson put the chance of an explosion driven by software alone at 30% to 60%, if hardware is frozen and nobody intervenes [17]. The paper has its own [write-up](eth_davidson_2025.md). A follow-up by Davidson and Tom Houlden estimated a median *r* of 1.2, with a range of 0.4 to 3.6. It gave about a 60% chance that fully automated AI research would compress more than three years of progress into one, and about 20% for more than ten years. Its authors say the results are "significantly influenced by guesswork" [8]. It also has a [write-up](davidson_houlden_2025.md).
- **Several loops could add up.** Better software helps to design better chips, and a richer economy pays for more of both. In one model, the threshold for explosive growth is about 13.3% automation in each sector [28]. The paper has its own [write-up](davidson_et_al_2026.md).
- **AI may already be speeding up its own development.** An outside review judged that Anthropic's progress on well-specified tasks has probably doubled in pace since October 2025, mostly thanks to AI [21]. A later paper, mostly by Anthropic economists, expects very fast progress over the next few years whether or not it turns into an explosion [24]. [Where things stand](#where-things-stand-december-2026) covers both, along with the doubts about them.

## The case for skepticism

- **Ideas get harder to find.** Keeping Moore's Law going (a doubling of transistor count per chip about every two years) took more than 18 times as many researchers by the 2010s as in the early 1970s. Across the US economy, research effort has to double about every 13 years just to keep growth steady [9]. Philosopher David Thorstad argues that patterns like these leave the singularity's growth assumptions "undersupported" [10]. Both papers have write-ups: [Bloom and colleagues](bloom_et_al_2020.md), and [Thorstad](thorstad_2024.md).
- **The slowest step sets the pace.** If AI makes 90% of a project instant, the whole project is still at most 10 times faster, because the other 10% remains. Economists make a similar point about growth: it may be limited "not by what we do well but rather by what is essential and yet hard to improve" [11]. How tight that limit is depends on whether other kinds of work can stand in for the slow step. The paper has its own [write-up](aghion_et_al_2019.md).
- **Physical limits don't care how smart you are.** Chips, energy and experiments take time. Testing an AI idea may require computing power close to that of a full-scale training run [7]. Whether extra researchers can make up for a shortage of computing power is unknown. The first attempt to measure it got two opposite answers [22], as its [write-up](whitfill_wu_2025.md) explains.
- **A decade ago, the wider economy showed few signs of it.** The economist William Nordhaus looked for seven signs of a coming singularity in US data up to about 2014. Five were missing, and the other two would take about a century to matter [26]. The paper has its own [write-up](nordhaus_2015.md).
- **New methods take decades to spread.** Arvind Narayanan and Sayash Kapoor argue that AI will change the world only as fast as people and organizations can adapt, even if AI research speeds up [29]. The essay has its own [write-up](narayanan_kapoor_2025.md).
- **"Intelligence" may not be one dial.** Many people doubt that it can be measured and compared between systems. Chalmers takes this seriously, but argues that an explosion needs only some ability that helps to create more of itself, such as programming [6]. The paper has its own [write-up](chalmers_2010.md).
- **The evidence is thin.** Writing for the research group Epoch AI, Anson Ho and Parker Whitfill estimate *r* in several fields. Their central values run from just under 1 to about 1.9, with wide ranges, and they call the data and models behind such estimates flawed. An appendix adds that a common way of allowing for limited computing power puts all the central estimates below 1, though one uncertainty range still extends above it [7]. The article has its own [write-up](ho_whitfill_2025.md). An earlier Epoch AI paper found that a common quick way of estimating *r* can be off by a factor of three [27]. It has a [write-up](erdil_et_al_2024.md) too.

## Where things stand (December 2026)

**AI does much of the hands-on work at leading labs.** Anthropic rates how automated its AI research is. The share where AI completes most of a task under human supervision rose from under 1% in February to about half by late November [12]. OpenAI reports that its researchers are contributing code faster and running more experiments [13].

**Humans still steer.** Anthropic says no area of its research is fully autonomous. In October, AI did most or all of the work on 78% of analysis tasks and 74% of building tasks. Only 14% of decisions, such as choosing what to work on next, reached that level [12]. OpenAI expects the least automatable tasks to become the important bottlenecks [13].

**Progress has probably sped up at one lab.** METR, a nonprofit that evaluates AI, spent eleven weeks assessing Anthropic with access to its internal data and staff. In November it reported that Anthropic is probably improving its models on well-specified tasks about twice as fast as it did from March 2024 to October 2025, and that AI is probably the main reason. METR wouldn't be surprised if the true figure were 1.3 or 3 times, and Anthropic redacted most of the evidence METR found most informative [21]. The report has its own [write-up](metr_2026.md).

**Faster progress isn't yet a self-sustaining loop.** The economists Alex Imas and Luis Garicano point out that Anthropic's research spending grew sixfold over the same period, so each dollar is buying less progress. They conclude that "we are not seeing an intelligence explosion (yet!)", but don't rule out that one is coming.

In December, they added an important caution. How much of the speed-up was simply paid for depends on how much earlier research you count. With the $2.1 billion starting value fitted by their model assuming no break in the trend, spending accounts for 93% of the speed-up. If you count only what Anthropic itself had spent before 2024, spending explains just 30%, and there is "some sign that AI is contributing to its own research input" [31]. The article has its own [write-up](imas_garicano_2026.md).

Three other recent texts also find that the loop isn't there yet, or leave the question open:

- In September, [Cunningham and colleagues](cunningham_et_al_2026.md) roughly estimated that the loop was below the strength it needs to sustain itself, but getting stronger [23].
- In December, [Surina and colleagues](surina_et_al_2026.md) found in a small experiment that AI agents that rewrite their own code get better at tasks, but not reliably better at improving [30].
- Also in December, [Jones and colleagues](jones_et_al_2026.md), most of them at Anthropic, found that the data can't yet tell an explosion from a move to a faster steady pace. They expect very fast progress either way [24].

**Others read the same evidence as a warning.** The AI Futures Project, the group behind the *AI 2027* scenario, moved its dates forward after METR's report. All six authors put their median date for a superhuman AI researcher in 2027, assuming no substantial deliberate slowdown [34]. Even so, their best guess is that the loop isn't quite sustaining itself yet. The forecast has its own [write-up](ai_futures_project_2026.md).

**Anthropic says it has crossed a threshold in its own safety policy.** In December, it announced that a new internal model had passed the policy's threshold for automating AI research [45]. There are two ways to pass. One is for AI to be able to replace all of the company's research scientists and engineers at a competitive cost, and Anthropic doesn't think that it can. The other is for progress to double in pace, with AI plausibly a large part of the reason. Anthropic judges that this has happened, "though uncertainty remains". Its own index suggests that its models have been improving 2.17 times as fast since about October 2025. Two other ways of fitting the same scores, which it says fit less well, give 1.1 and 4 times. It thinks that AI played little part when the speed-up began, but probably plays a large one now. In August it called the risk of a catastrophe from AI that automates research "low". Now it says "uncertain". This is the company's own judgment, and much of the evidence is redacted.

**There is now an open debate about slowing down.** In September, Anthropic's chief executive, Dario Amodei, wrote that AI companies must "slow the pace at which we improve the capabilities of AI models", so that work on safety can keep up [37]. Sam Altman of OpenAI and Elon Musk of xAI agreed [39]. In November, Amodei proposed laws that would, among other things, initially require a wait of 60 to 90 days before companies use a significantly more capable frontier model to improve future frontier models. He proposed exceptions for safety, security and alignment work. Anthropic announced a 14-day trial rule for models that advance the frontier [38]. Critics have objected from three directions:

- **It doesn't go far enough.** The AI Futures Project supports the wait, but estimates that 60 to 90 days would put off fully automated AI research by only about two months. It wants a pause, followed by an international agreement [40].
- **It could protect the leading companies.** David Sacks, the White House's AI adviser, said that they are free to slow down by themselves. Asking for special rules, Sacks warned, risks letting them shape regulation to suit themselves [41].
- **It could give away the lead.** President Trump rejected the idea, saying "WHOEVER WINS AI, WINS!" and that the US should stay ahead of China [41].

In late September, six companies signed a voluntary accord with the White House. It covers internal controls and outside checks, but says nothing about speed [42].

**Public measurements are mixed.** METR also tracks the length of task (measured in human working time) that AI can complete half the time. On METR's combined TH1.1 and TH2 test suites, the estimated doubling time was 3.6 months (95% confidence interval 2.1 to 4.9 months). However, METR's broader capability index shows no strong acceleration, and AI still shows worse judgment than human experts when feedback is slow or unclear. METR concludes that public evidence is "insufficient to rule out drastic AI R&D acceleration in the next couple of years" [14].

> **Read these figures with care.** Most of the lab numbers are self-reported by companies with a stake in the outcome, and Anthropic describes some of its own as approximate. METR's review was independent, but readers can't check most of its evidence. More activity, such as more code, is also not the same as faster progress.
>
> People can also be wrong about how much AI helps them. In a controlled trial by METR in early 2025, experienced open-source developers estimated that AI had cut task time by 20%. In the trial, access to AI increased completion time by 19% [43]. A follow-up with newer tools leaned toward a real speed-up, but METR called that data unreliable, partly because many programmers no longer wanted to work without AI [44].
>
> Claude, made by Anthropic, drafted this document. OpenAI's Codex reviewed and edited it. Both companies' research is discussed here.

## What experts think

In October 2023, 2,778 AI researchers took part in a survey. Most questions went to subsets of participants. The first two dates below come from combining individual forecasts [15].

- A 50% chance by **2047** that unaided machines could do every task better and more cheaply than people, assuming no major disruption to scientific activity.
- A 50% chance by **2116** that every occupation could be fully automated.
- Of 299 who rated the argument that AI doing nearly all research could make technology advance over ten times faster in under five years, 29% found it likely, 47% unlikely and 24% about even.
- 68% thought good outcomes were more likely than bad ones.
- Between 38% and 51%, depending on the wording, gave at least a 10% chance of outcomes as bad as human extinction.

These forecasts are soft. The first two questions sound similar, yet the answers are almost 70 years apart, and the authors can't say why. Even the first date depends on how people were asked. For those who had to name a year, it was 17 years away. For those who had to give the odds by a set year, it worked out at 34.

They are also moving. When the survey was repeated in December 2024, the two dates came forward to 2042 and 2098. Across three versions of the question about human extinction or similarly severe and permanent disempowerment, the pooled median rose from 5% to 10% [19].

Extinction still isn't most researchers' main worry. In the 2023 survey, false information topped the list. And when another survey asked more than 4,000 AI researchers for the one thing that worried them most about AI, only 3% named existential risk, such as human extinction [20].

The 2023 survey has its own [write-up](grace_et_al_2025.md).

Opinion also varies by workplace. In interviews with 25 leading researchers in 2025, 20 named the automation of AI research as one of the most severe and urgent AI risks. Academics were more skeptical of explosive growth than researchers at the leading labs [16].

Past predictions deserve some humility too. In his paper on ultraintelligent machines, Good thought it "more probable than not" that an ultraintelligent machine would be built within the twentieth century [3].

## Why it matters even if you're skeptical

A full singularity isn't needed for the underlying issues to matter. Will MacAskill and Fin Moorhouse list ten kinds of problem that rapid progress would bring, and argue that some can't be left for AI to solve later [33]. The main issues include:

- **Control:** can we check the work of systems that do more than we can review?
- **Concentration of power:** if progress speeds up inside a few organizations, who oversees them? And if machines do the work of an army or a police force, a leader would no longer need other people's support.
- **Pace:** laws and institutions adapt over years. What if the technology changes over months? At ten times the speed, the Cuban Missile Crisis would have lasted 31 hours.
- **AI's own standing:** could AI systems suffer, or deserve rights, and who should decide?

The paper has its own [write-up](macaskill_moorhouse_2025.md). Narayanan and Kapoor disagree about the pace, and would prepare for more ordinary harms instead [29].

## Key texts

Twenty-five texts are covered in depth. They are summed up together first, and then one at a time. The longer write-ups, with quotes, are in their own files.

### All the texts in one summary

The twenty-five texts follow one idea over sixty years, from a bold claim to a question that people are now trying to measure. The claim is that once machines can design better machines, progress could run away from us. The question is whether AI would add research ability faster than research gets harder. The newest texts estimate that with data from AI companies themselves. Their answers range from a loop that isn't yet strong enough to one that could take AI far past human experts by 2028. None of them can settle it, and even those whose models reach infinity don't take that literally.

**The idea.** [Good](good_1965.md) (1965) argued that a machine smarter than any person could design even better machines, setting off an "intelligence explosion". It would be "the last invention that man need ever make", provided that it could be kept under control [3]. In 1993, [Vinge](vinge_1993.md) made the idea famous as the Singularity, "a point where our models must be discarded and a new reality rules". AI was only one way to get there, alongside networks, close links between people and computers, and biology [2]. In 2001, [Kurzweil](kurzweil_2001.md) saw it as the next stage of a pattern as old as life, in which each step builds the tools for the next and the pace keeps rising [25]. In 2010, [Chalmers](chalmers_2010.md) set the argument out in steps, so that critics could say which one they reject. There will be human-level AI, it will lead to AI smarter than any person, and that will lead to superintelligence, unless something gets in the way [6]. In 2013, [Yudkowsky](yudkowsky_2013.md) turned it into a question about returns: when you invest thinking ability in improving thinking ability, how much do you get back? [36]

**The weak link.** Chalmers's route to superintelligence requires gains in design ability large enough to sustain the process until that point. Chalmers calls this the "most crucial assumption" [6]. Good and Vinge mostly took it for granted, and Kurzweil's model has no place for ideas getting harder to find. Yudkowsky defends it, mainly by pointing to evolution. The later texts test it with models and data.

**What economists add.** [Aghion, Jones and Jones](aghion_et_al_2019.md) (2019) show that AI could make economic growth explode in theory, and perhaps without automating everything. But anything that stays essential and hard to improve would hold the rest back. And if good ideas are running out, AI "may resolve a problem with the fishermen, but it would not change what is in the pond" [11]. [Bloom and colleagues](bloom_et_al_2020.md) (2020) measured that last problem. Keeping Moore's Law going took 18 times as much research effort in 2014 as in 1971. The difficulty rises much faster in some fields than in others, though, and chips are one of the mildest cases [9]. [Davidson and colleagues](davidson_et_al_2026.md) (2026) build on that. If AI improves software and chips together, and a growing economy pays for more of both, the loops add up, and modest automation could be enough to set off an explosion [28]. A decade ago, the wider economy showed little sign of one. [Nordhaus](nordhaus_2015.md) (2015) looked for seven signs in US data and found two, both about a century from mattering [26].

**The case against.** [Thorstad](thorstad_2024.md) (2024) is willing to assume that AI will approach human intelligence, but doubts that it would then keep improving itself ever faster. Good ideas run short, a single bottleneck can slow the whole process, resources and physics set limits, and intelligence grows much more slowly than the computing power behind it. A claim this extraordinary needs strong evidence, and Thorstad finds that its best-known defenders don't supply it [10]. [Narayanan and Kapoor](narayanan_kapoor_2025.md) (2025) object in a different way. Even if AI research sped up without limit, they say, its effects would arrive over decades, because people, companies and laws take time to change [29].

**The case that it could happen.** [Eth and Davidson](eth_davidson_2025.md) (2025) agree that improvements get harder to find, and ask how much harder. They look at software alone, with AI doing all the research and hardware frozen. The outcome depends on *r*, [explained above](#how-the-feedback-loop-works): above 1 the loop speeds up, and below 1 each doubling takes longer. They put *r* at about 0.5 to 2, and the chance of an explosion at 30% to 60% if nobody steps in [17]. [Davidson and Houlden](davidson_houlden_2025.md) (2025) then simulate how big it would be. They give about a 60% chance of more than three years' progress in one year, and about 20% for more than ten. Progress would slow again as software neared its limits [8]. [Ord](ord_2026.md) (2026) adds that every trip around the loop takes time. If each round takes at least some fixed positive time, progress can keep speeding up without reaching infinity on any date [32].

**How good the evidence is.** Not very, say the people who produce it. [Erdil and colleagues](erdil_et_al_2024.md) (2024) are the source of several estimates of *r*. They warn that most of these rest on thin data, and that a common shortcut can be off by a factor of three [27]. [Whitfill and Wu](whitfill_wu_2025.md) (2025) ask whether extra researchers can make up for a shortage of computing power. One estimate suggests easy substitution. The other is statistically consistent with no substitution [22]. [Ho and Whitfill](ho_whitfill_2025.md) (2025) warn that the debate "rests on data and assumptions that are shakier than most people realize". Their estimates of *r* run from just under 1 to about 1.9, but a common way of allowing for limited computing power would push all their central estimates below 1. They call for experiments [7].

**What is happening now.** Six texts from late 2026 look at AI that is already helping to build AI. [METR](metr_2026.md) judges that Anthropic is probably improving its models on well-specified tasks about twice as fast as before, mostly thanks to AI, though Anthropic redacted most of the evidence METR found most informative [21]. [Cunningham and colleagues](cunningham_et_al_2026.md) estimate, very roughly, that the loop isn't yet strong enough to sustain itself. They approximate the threshold as 15% more research productivity per point on the Epoch Capabilities Index. Staff self-reports suggest roughly 9%, possibly an overestimate [23]. [Surina and colleagues](surina_et_al_2026.md) run one of the first direct tests. AI agents that rewrote their own code got better at their tasks, but not reliably better at improving [30]. [Jones and colleagues](jones_et_al_2026.md), most of them at Anthropic, fit a model to the recent speed-up. They find that it could be the start of an explosion or a move to a faster steady pace, and that AI could pass far beyond human experts by the end of 2028 in either case [24]. Two more texts approach METR's report from different angles. [Imas and Garicano](imas_garicano_2026.md) look at what the speed-up cost, and conclude that we aren't in an explosion yet [31]. The [AI Futures Project](ai_futures_project_2026.md) expects AI capable of doing a lab's AI research without human researchers in 2027, assuming no substantial deliberate slowdown [34].

**What it would mean.** [MacAskill and Moorhouse](macaskill_moorhouse_2025.md) (2025) wrote the only text here that is mainly about the consequences of an explosion. Once total AI research effort matches human research effort, they think that a century of technological progress would more likely than not fit into ten years. New weapons, the use of AI to seize power, and questions about the rights of AI would all arrive close together [33].

**What AI researchers expect.** [Grace and colleagues](grace_et_al_2025.md) (2025) surveyed 2,778 of them in 2023. Together, the answers gave even odds that machines could do every task better and more cheaply than people by 2047. For every job, though, the date was 2116, and the authors can't explain the gap. They warn that wording alone can change an answer a great deal. Of 299 who rated the argument for an explosion, 29% found it likely to be right and 47% unlikely. The typical one expects a dramatic speed-up within thirty years of human-level AI, but not within two [15].

**Could people control it, or stop it?** Good first wrote that human survival depended on building such a machine soon, but by 1998 suspected that it would mean extinction instead [18]. Vinge and Chalmers both doubt that people could reliably confine a superintelligence that wanted to escape. Kurzweil sees real dangers in new technology, but expects people to merge with the machines, not to lose to them [25]. Narayanan and Kapoor think that people will stay in charge, and that "superintelligence" is a muddled idea [29]. On stopping it, Vinge says that competition makes it unstoppable, if it is possible at all [2]. Chalmers thinks the likeliest obstacle is a choice not to go on [6], and Eth and Davidson stress that the steps toward an explosion "would all be human choices" [17]. Jones and colleagues agree that it is a choice. In their model, though, in the explosive cases, freezing staff and computers delays a score of 300 on Anthropic's index by a median of about three months. A one-month wait before using each new model for AI research has a similar effect [24].

**What they advise.** Vinge hopes that people can at least shape how it starts, and suggests working on tools that amplify human minds [2]. Chalmers would give machines good values, and start them off in sealed virtual worlds [6]. Eth and Davidson want companies to measure software progress, and to agree on safeguards and a speed limit in advance, because clear warning signs may come too late [17]. MacAskill and Moorhouse would start now on problems that AI couldn't help with in time, such as preventing seizures of power [33]. The AI Futures Project wants the whole industry to pause [34]. Several of the newest texts ask AI companies to publish the figures that would settle the question, such as how much of the research AI does. Thorstad draws a different lesson: plans built on a coming singularity deserve less urgency [10]. Narayanan and Kapoor would prepare for ordinary harms, such as inequality and surveillance, and warn that locking AI away in a few hands would make those worse [29]. In the survey, 70% of researchers wanted AI safety research to get more priority [15].

**Where this leaves the question.** Nearly all the later texts allow that improvements get harder to find. The disagreement is over how fast that happens, and over how far extra AI researchers can make up for a shortage of computing power. The texts also don't all mean the same thing by an explosion. Thorstad asks whether intelligence could grow by orders of magnitude. Nordhaus, Aghion and colleagues, and Davidson and colleagues ask about the whole economy. Eth and Davidson need only software that keeps doubling faster. What has changed is that the test has begun. Progress has probably sped up at one leading lab, with AI as the main cause, but the lab has also spent far more. No one has yet shown a loop that would keep going by itself, and Anthropic says that no area of its research is fully autonomous [12].

The [comparison page](comparison.md) sets the twenty-five side by side in a table and points out a weak spot in each. Both that page and this summary are this project's own reading, not the authors'.

### Good (1965): "Speculations Concerning the First Ultraintelligent Machine"

Good's argument for an intelligence explosion takes one paragraph, [quoted above](#where-the-idea-came-from). Most of the paper is about how to build the first such machine. Good expects a very large neural network that is taught partly by reward and punishment, is fluent in ordinary language, and works with meanings, not just words.

The paper calls this more likely than not by the end of the twentieth century. It says that such a machine would be worth a vast amount, "although the sign is uncertain".

It opens with the line "The survival of man depends on the early construction of an ultraintelligent machine." By 1998, Good suspected that "survival" should be replaced by "extinction", because competition between countries would make it impossible to stop machines from taking over [18].

**Full write-up:** [good_1965.md](good_1965.md)

### Vinge (1993): "The Coming Technological Singularity"

Vinge expects technology to create minds greater than human ones, whether through AI, networks, human-computer links or biology. Progress would then run away from us. Writing in 1993, he forecast this within thirty years and said dates before 2005 or after 2030 would surprise him. He relied mainly on trends in computer hardware.

If this can happen at all, Vinge argues, nobody can stop it, because every step toward it brings a competitive advantage. Nor could a superhuman mind be kept safely locked up, since it would find a way to talk itself free. What people can still influence is how it begins.

The second half is about **Intelligence Amplification**, which means raising human ability through better networks and interfaces. That may get there before AI does. Vinge doesn't find it clearly safer, though, and expects even the best outcome to be deeply strange.

**Full write-up:** [vinge_1993.md](vinge_1993.md)

### Kurzweil (2001): "The Law of Accelerating Returns"

Kurzweil argues that people misjudge the future because they expect today's pace to continue. In fact, the pace itself keeps rising, because each generation of technology builds the tools for the next. On that view, the 21st century would bring about 20,000 years of progress at the rate of 2001.

Any one method, such as shrinking transistors, eventually runs out. Kurzweil expects a new one to take over each time, as has happened four times before in computing. A thousand dollars should buy as much computing as a human brain by about 2023, and people would then merge with their machines.

Unlike Vinge, Kurzweil thinks that we can say something about life after the Singularity, and sees it as "the goal of our civilization".

**Full write-up:** [kurzweil_2001.md](kurzweil_2001.md)

### Chalmers (2010): "The Singularity: A Philosophical Analysis"

Chalmers turns Good's idea into a formal argument, so that critics can say exactly which step they reject. There will be human-level AI, it will lead to AI smarter than any person, and that will lead to superintelligence, unless something prevents it. The time scale is loose: centuries for the first step, and decades for the others.

The step that matters most is the proportionality thesis, [described above](#how-the-feedback-loop-works). Chalmers accepts that diminishing returns are a serious objection to it, but thinks the likeliest obstacle is that people, or the machines themselves, will choose not to go on.

The rest of the paper is about living with the result. Machines should be given good values, and the first ones built in sealed virtual worlds, though he doubts that would hold a superintelligence bent on escape. To keep up, people would probably have to move their own minds to computers. Chalmers thinks that doing this gradually offers the best chance of survival.

**Full write-up:** [chalmers_2010.md](chalmers_2010.md)

### Yudkowsky (2013): "Intelligence Explosion Microeconomics"

Yudkowsky turns Good's claim into a question about returns. If you invest thinking ability in improving thinking ability, how much do you get back? Below a certain level the process dies out, and above it the process feeds itself, much like a nuclear chain reaction. The later estimates of *r* address one part of that question, how research effort translates into improvements. The full loop also depends on how much those improvements add to research effort.

Yudkowsky thinks that the return is far above that level. The main evidence is evolution, which kept improving our ancestors' brains without needing more and more time for each step. An AI could also be copied, sped up and redesigned, which people can't be.

The report offers arguments, not measurements, and asks others to build proper models. On the date, it says: "I don't know which decade and you don't know either!"

**Full write-up:** [yudkowsky_2013.md](yudkowsky_2013.md)

### Nordhaus (2015): "Are We Approaching an Economic Singularity?"

Nordhaus asks what we would see in economic data if computers were about to send growth soaring. It would happen only if information could easily stand in for everything else, such as labor, energy and materials.

The paper lists seven signs and looks for them in US data. Five are missing, including faster growth in productivity and wages. Two are there: a growing share of income goes to the owners of capital, and information technology makes up a growing share of capital. Extrapolating the trends available to Nordhaus in 2015 put the implied transition roughly a century or more away.

The conclusion is that "the Singularity is not near", but Nordhaus calls it tentative and invites others to keep the score.

**Full write-up:** [nordhaus_2015.md](nordhaus_2015.md)

### Aghion et al. (2019): "Artificial Intelligence and Economic Growth"

Three economists use models of growth to ask where AI could lead. They separate two kinds of explosion. In one, growth keeps getting faster but stays finite. In the other, it reaches infinity by a fixed date.

In theory, AI could cause either. It might not even have to automate everything, if some kinds of work can stand in for others. But the authors also set out several obstacles. Some tasks may never be automated, and growth may be held back by whatever proves hardest to improve. New ideas may also get harder to find. As they put it, AI "may resolve a problem with the fishermen, but it would not change what is in the pond".

The paper gives no odds. It is more useful as a list of what would have to be true.

**Full write-up:** [aghion_et_al_2019.md](aghion_et_al_2019.md)

### Bloom et al. (2020): "Are Ideas Getting Harder to Find?"

This economics paper isn't about AI, but several of the other texts draw on it. It asks whether a given amount of research still buys as much progress as it used to. The authors look at computer chips, farming, medicine, individual firms and the whole US economy, and the answer is nearly always no.

Keeping Moore's Law going took 18 times as much research effort in 2014 as in 1971. The difficulty varies a lot between fields, though, and chips turn out to be one of the mildest cases. In cancer research, ideas seem to have become easier to find for a while before they became harder.

The authors generally measure ideas by percentage gains. For specific diseases, they count years of life saved. They say that a more accurate title might be "Is Exponential Growth Getting Harder to Achieve?"

**Full write-up:** [bloom_et_al_2020.md](bloom_et_al_2020.md)

### Erdil et al. (2024): "Estimating Idea Production: A Methodological Survey"

This paper is about how to measure *r*, the returns to research [described above](#how-the-feedback-loop-works), and how easily it goes wrong. Several of the estimates that Eth and Davidson use come from here.

In computer chess, where the data are best, *r* comes out at 0.83. For four other kinds of software, the central estimates run from 1.1 to 3.5, but each rests on a single measured rate of progress, and the ranges are wide. A common shortcut would have put chess at 2.4, almost three times the fitted estimate.

The authors also find only weak evidence that the growing number of researchers explains US growth, which casts some doubt on Bloom and colleagues' figure for the whole economy.

**Full write-up:** [erdil_et_al_2024.md](erdil_et_al_2024.md)

### Thorstad (2024): "Against the singularity hypothesis"

Thorstad doesn't call an intelligence explosion impossible, and is willing to assume that AI will approach human intelligence. The doubt is whether self-improvement would then keep accelerating for long enough to leave people far behind. The paper gives five reasons for skepticism:

1. Growth that fast and that lasting is an extraordinary claim, so it needs extraordinary evidence.
2. Good ideas become harder to find once the easy ones are used up.
3. A single bottleneck is enough to slow everything down.
4. Resources and the laws of physics set limits.
5. Intelligence grows more slowly than the computing power behind it.

It then argues that the best-known philosophical defenses, by Chalmers and Nick Bostrom, don't overcome these. Plans built on a coming singularity, hopeful or fearful, therefore deserve less urgency.

**Full write-up:** [thorstad_2024.md](thorstad_2024.md)

### MacAskill and Moorhouse (2025): "Preparing for the Intelligence Explosion"

This paper asks what an explosion would bring. MacAskill and Moorhouse argue that once AI's total research effort matches humanity's, a century of technological progress would more likely than not be squeezed into ten years. They don't think that this needs a runaway loop, because their estimate of potential AI research effort grows hundreds of times faster than human research effort.

They describe ten kinds of problem that would arrive close together, including new weapons, the use of AI to seize power, and what rights AI should have. Making sure that AI does what we want is only one of them. Some would come before AI could help, and some, such as deals to share power, can only be settled in advance.

They would start preparing now, since much of it costs little if the explosion never comes.

**Full write-up:** [macaskill_moorhouse_2025.md](macaskill_moorhouse_2025.md)

### Eth and Davidson (2025): "Will AI R&D Automation Cause a Software Intelligence Explosion?"

Eth and Davidson ask what would happen if AI could do all AI research while computer hardware stayed fixed. Better software would then mean more AI researchers, who would improve the software again.

They agree that improvements get harder to find. What matters is how much harder, which they measure with the number *r* [described above](#how-the-feedback-loop-works). Past software progress suggests that *r* is about 1 to 4. Frozen hardware would limit experiments, so they lower that to about 0.5 to 2, on either side of the tipping point of 1.

They put the chance of an explosion at 30% to 60%, while stressing that the data are rough. Even without one, they think there could be a year or so of progress at about the pace of 2025, starting from AI that can already do AI research. They want companies to measure software progress and agree on safeguards early, because clear warning signs may come too late.

**Full write-up:** [eth_davidson_2025.md](eth_davidson_2025.md)

### Narayanan and Kapoor (2025): "AI as Normal Technology"

Narayanan and Kapoor think that the speed of AI research is the wrong thing to watch. A new method changes the world only when people build products with it and reorganize their work around it. For electricity, that took nearly 40 years, and they expect AI to take decades too.

They don't rule out AI that improves itself, but say that it wouldn't change this. They also doubt that "superintelligence" means much. People with AI, not people alone, are the right comparison, and they expect people to stay in control.

The risks that worry them are ordinary ones, such as inequality, surveillance and concentrated power. They would prepare society to absorb shocks, and not try to keep AI in a few hands.

**Full write-up:** [narayanan_kapoor_2025.md](narayanan_kapoor_2025.md)

### Davidson and Houlden (2025): "How quick and big would a software intelligence explosion be?"

This follow-up to Eth and Davidson's paper asks how large an explosion would be. Davidson and Houlden simulate what happens after AI takes over all AI research, with the amount of hardware held fixed.

Their best guess for *r* is 1.2, so progress would probably speed up at first, then slow as software nears its limits. They give about a 60% chance of more than three years' worth of progress in one year, and about 20% for more than ten. For scale, three years is roughly the gap between GPT-2 and ChatGPT.

They describe the model as "a back-of-the-envelope calculation". It also assumes that nobody pauses to check that the AI is safe.

**Full write-up:** [davidson_houlden_2025.md](davidson_houlden_2025.md)

### Whitfill and Wu (2025): "Will Compute Bottlenecks Prevent an Intelligence Explosion?"

If AI supplied unlimited research ability, but computing power stayed fixed, would progress stall? It depends on how well one can stand in for the other. Whitfill and Wu make the first attempt to measure this, using data on four AI companies.

They get two opposite answers. If what matters is raw computing power, researchers can easily make up for a shortage, and an explosion is possible. If what matters is the number of experiments near the size of the biggest models, the estimate is consistent with a model in which extra researchers cannot make up for a shortage of experiments.

The authors can't say which is right. The data are few, and a key figure is a guess. They want to run controlled trials.

**Full write-up:** [whitfill_wu_2025.md](whitfill_wu_2025.md)

### Grace et al. (2025): "Thousands of AI Authors on the Future of AI"

In October 2023, Grace and colleagues asked 2,778 AI researchers when they expect machines to reach various milestones, and how they think things will turn out. The main results are [above](#what-experts-think).

On an intelligence explosion, the researchers are split. They do expect a big speed-up in the end, but not a sudden one. The median respondent gave a 20% chance that technology would advance dramatically faster within two years of human-level AI, and an 80% chance within thirty.

The authors are open about the limits. The wording of a question can move a date by decades, which suggests that even the averages "are not an accurate guide to the answer". They still think that AI researchers are among the best people to ask.

**Full write-up:** [grace_et_al_2025.md](grace_et_al_2025.md)

### Ho and Whitfill (2025): "The software intelligence explosion debate needs experiments"

Ho and Whitfill look at the evidence behind estimates like Eth and Davidson's. Their article appeared in a newsletter from the research group Epoch AI.

They estimate *r* themselves and get central values from just under 1 to about 1.9, with wide ranges. At face value, that makes an explosion plausible. But the data are poor. For language models alone, two ways of measuring research effort give about 1.9 and just under 1. The standard model is also being used far beyond what it was built for.

The most striking result is in an appendix. Under a common assumption about how much research depends on computing power, frozen hardware would cut each central estimate to about a third of its original value, putting all the central estimates below 1. That correction is itself a rough guess, though, so the authors call for experiments. They don't expect experiments to settle everything, but think they would now teach us more than theory or existing data can.

**Full write-up:** [ho_whitfill_2025.md](ho_whitfill_2025.md)

### Davidson et al. (2026): "When Does Automating AI Research Produce Explosive Growth?"

This paper widens the question from software to the whole economy. Better software helps to design better chips, better chips run more AI, and a richer economy pays for more of both. Each loop may be too weak alone, but they add up.

In the authors' baseline model, explosive growth requires more than about 13.3% automation in each of four sectors, or more than 20% in chip research alone. Chip research counts most, because ideas there have been getting harder to find so slowly. Automating software research alone is right on the edge.

The main threat is bottlenecks. If human work stays essential, automation has to keep spreading fast enough to stay ahead of them.

**Full write-up:** [davidson_et_al_2026.md](davidson_et_al_2026.md)

### Ord (2026): "The Dynamics of Intelligence Explosions"

Many models have progress racing to infinity by a fixed date. Ord shows that in a model with finite gains per round, that requires the durations of infinitely many rounds to sum to a finite time. A real AI has to be designed and trained before it can help to build the next one.

If that always takes some minimum time, progress can still get faster and faster, but it never reaches infinity. Ord thinks that this is the likelier kind of explosion, and that it would later settle into fast but steady growth, and then level off.

Ord gives examples of loops with different durations, but no estimate of a minimum generation time for AI as a whole. Ord wants AI companies to report how long theirs take, and warns that even the milder kind could be dangerously fast.

**Full write-up:** [ord_2026.md](ord_2026.md)

### Cunningham et al. (2026): "The Economics of Recursive Self-Improvement"

Nine researchers break the feedback loop into links: better algorithms make AI more capable, and more capable AI finds better algorithms. If the links are strong enough together, progress sustains itself without adding staff or computers.

On their rough estimate, it isn't there yet. They put the threshold at roughly 15% more effective research effort per point on the Epoch Capabilities Index. Staff self-reports suggest about 9% per point, but the authors suspect those reports overstate the gains. The effect could grow over time.

Much of the paper is a list of numbers that AI companies could publish to settle the question.

**Full write-up:** [cunningham_et_al_2026.md](cunningham_et_al_2026.md)

### METR (2026): "Independent Assessment of AI R&D Acceleration at Anthropic in October 2026"

METR, a nonprofit that evaluates AI, spent eleven weeks examining internal evidence at Anthropic to find out whether AI is speeding up AI research. It concludes that progress on well-specified tasks has probably doubled in pace since October 2025, mostly thanks to AI. METR saw no clear bottleneck for the next year, but its assessment changed several times.

The uncertainty is wide. A figure of 1.3 or 3 times wouldn't surprise METR, and counting other companies' models as well brings its main measure down from 1.9 times to 1.4. The researchers it interviewed didn't agree with each other either.

Anthropic also removed most of the evidence that METR found most useful, so readers have to rely on METR's judgment.

**Full write-up:** [metr_2026.md](metr_2026.md)

### AI Futures Project (2026): "Looks Like the Intelligence Explosion Will Happen in 2027 After All"

The group's 2025 scenario *AI 2027* depicts AI taking over AI research in 2027 [35]. Its members later moved their dates back, and METR's report made them move forward again.

They extend recent trends in several ways, and most of them point to 2027 or 2028. All six authors' median dates for a superhuman AI researcher fall in 2027, assuming no substantial deliberate slowdown. Their test requires full coding automation and the collective research judgment of a team of top researchers. They want the whole industry to pause.

They are frank about the weak points. The analysis was quick, their own model had given this speed-up a chance of less than 4%, and most of METR's evidence is hidden.

**Full write-up:** [ai_futures_project_2026.md](ai_futures_project_2026.md)

### Imas and Garicano (2026): "Are we approaching an intelligence explosion?"

Two economists ask what the speed-up at Anthropic cost. The pace of progress nearly doubled, but research spending grew sixfold, so progress per dollar fell by about 69%. That weighs against an explosion in their simplest model. In their broader model, AI could also expand the effective research effort that each dollar buys.

They conclude that ideas are still getting harder to find, and that we aren't in the middle of an explosion. But whether spending explains nearly all of the speed-up or only 30% of it depends on how much earlier research is counted, which nobody knows for sure.

They set a test for 2027. If each doubling of total research spending brings clearly more than 15 points on Anthropic's test index, returns are rising, and an explosion looks more likely.

**Full write-up:** [imas_garicano_2026.md](imas_garicano_2026.md)

### Surina et al. (2026): "Waiting for Gödel: Do Self-Improving Agents Improve at Improving?"

One proposed route to an explosion is for AI to get better at improving itself. This experiment tests that possibility directly. AI agents rewrote their own code, and each rewritten agent was then compared with the original at improving the same targets.

The rewritten agents did better at their tasks, but not reliably better at improving. They generally generated fewer tokens per edit. An earlier study had reported a bigger effect, but most of it went away once the original agent was told where to find past results.

The test was narrow, because the AI models themselves stayed fixed. The authors warn against reading it as a sign that stronger forms of self-improvement are impossible or safe.

**Full write-up:** [surina_et_al_2026.md](surina_et_al_2026.md)

### Jones et al. (2026): "Recursive Self-Improvement and the Pace of AI Progress"

Most of these economists work at Anthropic, and two of them also wrote Aghion, Jones and Jones's paper. They fit a model to the recent speed-up in Anthropic's test scores, and ask where it leads.

The data can't tell the start of an explosion from a move to a faster steady pace. But the authors expect very fast progress either way. In 69% of their scenarios, AI passes a level far beyond today's by the end of 2028. They stress that this isn't a probability. Their own guess is a better than even chance that AI will then be far more capable than the best people at most mental work, if nobody slows it down further.

They also test ways to slow it. In the explosive cases, a one-month wait before using each new model for AI research delays a score of 300 by as much as freezing staff and compute does at the median. Longer waits buy more time.

**Full write-up:** [jones_et_al_2026.md](jones_et_al_2026.md)

## Key Takeaways

- "The singularity" covers several separate claims, so ask which one is meant.
- The strongest version is the intelligence explosion: AI improving AI in a runaway loop.
- It hinges on a race. Improvements get harder to find, while better AI adds more research ability. Current estimates can't settle which wins.
- Progress speeding up isn't proof of an explosion. It can also come from more spending, or from a one-time jump.
- The same evidence now leads careful people to very different forecasts. Data from 2027 should help to show how progress changes as spending grows.
- You can doubt runaway growth, as Thorstad does, and still share Vinge's worry about minds we can't predict.
- AI is now doing much of the hands-on work of AI research, and has probably sped up progress at one leading lab. Judgment and direction remain mostly human.
- Between "nothing happens" and "infinite progress" lies a wide middle: a fast but limited burst.
- Treat confident dates with suspicion, in either direction. Even AI researchers' own forecasts can shift by decades with the wording of the question.

## Sources

1. LessWrong. "Singularity" (summarizes Yudkowsky's "Three Major Singularity Schools", 2007). <https://www.lesswrong.com/w/singularity>
2. Vinge, V. (1993). "The Coming Technological Singularity". <https://edoras.sdsu.edu/~vinge/misc/singularity.html> (Also the source here for the Ulam quote, originally in *Bulletin of the American Mathematical Society* 64, 1958.)
3. Good, I. J. (1965). "Speculations Concerning the First Ultraintelligent Machine". *Advances in Computers* 6. <https://gwern.net/doc/ai/1966-good.pdf> ([Publisher record](https://www.sciencedirect.com/science/article/pii/S0065245808604180), dated 1966.)
4. AI Impacts. "Kurzweil, The Singularity is Near". <https://aiimpacts.org/kurzweil-the-singularity-is-near/>
5. Science Friday (2024). Interview with Ray Kurzweil. <https://www.sciencefriday.com/segments/ray-kurzweil-the-singularity-is-nearer-book/>
6. Chalmers, D. J. (2010). "The Singularity: A Philosophical Analysis". *Journal of Consciousness Studies* 17. <https://consc.net/papers/singularity.pdf>
7. Ho, A. and Whitfill, P. (2025). "The software intelligence explosion debate needs experiments". Epoch AI, *Gradient Updates* newsletter. <https://epoch.ai/gradient-updates/the-software-intelligence-explosion-debate-needs-experiments>
8. Davidson, T. and Houlden, T. (2025). "How quick and big would a software intelligence explosion be?" Forethought. <https://www.forethought.org/research/how-quick-and-big-would-a-software-intelligence-explosion-be>
9. Bloom, N., Jones, C. I., Van Reenen, J. and Webb, M. (2020). "Are Ideas Getting Harder to Find?" *American Economic Review* 110. <https://web.stanford.edu/~chadj/IdeaPF.pdf>
10. Thorstad, D. (online 2024, journal issue 2025). "Against the singularity hypothesis". *Philosophical Studies* 182. <https://doi.org/10.1007/s11098-024-02143-5>
11. Aghion, P., Jones, B. F. and Jones, C. I. (2019). "Artificial Intelligence and Economic Growth". In *The Economics of Artificial Intelligence: An Agenda*. <https://web.stanford.edu/~chadj/AJJ-AIandGrowth.pdf>
12. Anthropic (21 December 2026). "How AI is changing AI research". <https://www.anthropic.com/research/ai-changing-ai-research>
13. OpenAI (September 2026). "Research acceleration: The view inside OpenAI". <https://openai.com/index/research-acceleration-view-inside-openai/>
14. METR (20 November 2026). "AI R&D-relevant model capabilities are improving rapidly and are getting harder to measure". <https://metr.org/blog/2026-11-20-q4-2026-capability-update/>
15. Grace, K. et al. (2025; preprint 2024). "Thousands of AI Authors on the Future of AI". *Journal of Artificial Intelligence Research* 84. <https://jair.org/index.php/jair/article/view/19087>
16. Field, S., Douglas, R. and Krueger, D. (2026). "AI Researchers' Perspectives on Automating AI R&D and Intelligence Explosions". <https://arxiv.org/abs/2603.03338>
17. Eth, D. and Davidson, T. (2025). "Will AI R&D Automation Cause a Software Intelligence Explosion?" Forethought. <https://www.forethought.org/research/will-ai-r-and-d-automation-cause-a-software-intelligence-explosion>
18. Barrat, J. (2013). *Our Final Invention*. Excerpt: <https://gizmodo.com/why-a-superintelligent-machine-may-be-the-last-thing-we-1440091472> (Quotes Good's 1998 statement.)
19. Grace, K. et al. (September 2026). "Advanced AI according to 1,580 researchers: uncertain, unsafe, and sooner than we thought". AI Impacts. <https://aiimpacts.org/wp-content/uploads/2026/09/ESPAI2024.pdf>
20. O'Donovan, C. et al. (March 2026). "What are AI researchers worried about?" <https://arxiv.org/abs/2603.06223>
21. METR (5 November 2026). "Independent Assessment of AI R&D Acceleration at Anthropic in October 2026". <https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/>
22. Whitfill, P. and Wu, C. (August 2025). "Will Compute Bottlenecks Prevent an Intelligence Explosion?" <https://arxiv.org/abs/2507.23181>
23. Cunningham, T. et al. (September 2026). "The Economics of Recursive Self-Improvement". <https://arxiv.org/abs/2609.15802>
24. Jones, C. I. et al. (10 December 2026). "Recursive Self-Improvement and the Pace of AI Progress". The Anthropic Institute, Working Paper 2026-04. <https://www.anthropic.com/research/working-papers/2026-04/recursive-self-improvement-and-the-pace-of-ai-progress.pdf>
25. Kurzweil, R. (2001). "The Law of Accelerating Returns". <https://www.writingsbyraykurzweil.com/the-law-of-accelerating-returns>
26. Nordhaus, W. D. (2015; published 2021 in *American Economic Journal: Macroeconomics* 13). "Are We Approaching an Economic Singularity? Information Technology and the Future of Economic Growth". <https://elischolar.library.yale.edu/cowles-discussion-paper-series/2462>
27. Erdil, E., Besiroglu, T. and Ho, A. (2024). "Estimating Idea Production: A Methodological Survey". Epoch AI. <https://arxiv.org/abs/2405.10494>
28. Davidson, T., Halperin, B., Houlden, T. and Korinek, A. (October 2026). "When Does Automating AI Research Produce Explosive Growth? Feedback Loops in Innovation Networks". <https://www.basilhalperin.com/papers/singularities.pdf>
29. Narayanan, A. and Kapoor, S. (April 2025). "AI as Normal Technology". Knight First Amendment Institute. <https://knightcolumbia.org/content/ai-as-normal-technology>
30. Surina, A. et al. (3 December 2026). "Waiting for Gödel: Do Self-Improving Agents Improve at Improving?" <https://arxiv.org/abs/2612.06167>
31. Imas, A. and Garicano, L. (13 November 2026, updated 2 December). "Are we approaching an intelligence explosion?" <https://aleximas.substack.com/p/are-we-approaching-an-intelligence>
32. Ord, T. (August 2026). "The Dynamics of Intelligence Explosions". <https://arxiv.org/abs/2608.14426>
33. MacAskill, W. and Moorhouse, F. (March 2025). "Preparing for the Intelligence Explosion". Forethought. <https://www.forethought.org/research/preparing-for-the-intelligence-explosion>
34. Lifland, E. et al. (10 November 2026). "Q3.5 Timelines Update: Looks Like the Intelligence Explosion Will Happen in 2027 After All". AI Futures Project. <https://blog.aifutures.org/p/q35-timelines-update-looks-like-the>
35. Kokotajlo, D. and Lifland, E. (April 2025). "Takeoff Forecast". AI 2027. <https://ai-2027.com/research/takeoff-forecast>
36. Yudkowsky, E. (2013). "Intelligence Explosion Microeconomics". Machine Intelligence Research Institute. <https://intelligence.org/files/IEM.pdf>
37. Amodei, D. (September 2026). "We Must Pace the Frontier". <https://darioamodei.com/post/we-must-pace-the-frontier>
38. Amodei, D. (November 2026). "We Must Pace the Frontier, Part 2". <https://darioamodei.com/post/we-must-pace-the-frontier-part-2>
39. SiliconANGLE (13 September 2026). "Sam Altman and Elon Musk back Dario Amodei's call to slow down the frontier of AI development". <https://siliconangle.com/2026/09/13/sam-altman-and-elon-musk-back-dario-amodeis-call-to-slow-down-the-frontier-of-ai-development/>
40. Lifland, E. (1 December 2026). "Reacting to Dario's 'We Must Pace the Frontier, Part 2'". AI Futures Project. <https://blog.aifutures.org/p/reacting-to-darios-we-must-pace-the>
41. Teather, N. (2 October 2026). "Pacing the frontier: the limits of voluntary restraint". Oxford Insights. <https://oxfordinsights.com/insights/pacing-the-frontier-the-limits-of-voluntary-restraint/>
42. "White House Accord on Super Intelligence" (29 September 2026). The American Presidency Project. <https://www.presidency.ucsb.edu/documents/white-house-accord-super-intelligence>
43. Becker, J. et al. (July 2025). "Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity". METR. <https://arxiv.org/abs/2507.09089>
44. METR (24 February 2026). "We are Changing our Developer Productivity Experiment Design". <https://metr.org/blog/2026-02-24-uplift-update/>
45. Anthropic (10 December 2026). "AI R&D Risk Update: December 2026". <https://anthropic.com/dec-2026-aird-risk-update>

## Further Reading

Roughly in the order I'd suggest:

1. **Vinge's essay [2]:** about 5,000 words, and the source of the modern idea. It is worth reading in full, even after the [write-up](vinge_1993.md). Section 2 of **Good's paper [3]** makes a good companion: it is about four pages long and holds the original argument.
2. **Thorstad's paper [10]:** free to read. It makes the case against Bostrom in much more detail than the [write-up](thorstad_2024.md) does.
3. **Eth and Davidson's paper [17]:** a good counterweight to Thorstad, and also free to read. If you go past the [write-up](eth_davidson_2025.md), use the PDF version, since some of the key numbers are in the footnotes. The follow-up by Davidson and Houlden [8] comes with an [online tool](https://thoulden.github.io/Accelerated_AI_Progress/) for trying your own numbers.
4. **METR's assessment of Anthropic [21]:** the closest look so far at whether AI is speeding up AI research. Read it alongside Imas and Garicano's article [31] and the AI Futures Project's forecast [34], which ask different questions about the same speed-up.
5. **Ho and Whitfill's article [7]:** an accessible guide to what the evidence can and can't show. The [write-up](ho_whitfill_2025.md) also covers the technical appendix, which holds the most important result.
6. **Narayanan and Kapoor's essay [29]:** the best case for thinking about something else, namely how slowly technology spreads. Part I is the relevant one.
7. **Chalmers's paper [6]:** a careful step-by-step version of the argument. Sections 1 to 4 cover the core, and the [write-up](chalmers_2010.md) covers all eleven.
8. **MacAskill and Moorhouse's paper [33]:** the fullest account of what an explosion might bring. Section 4 lists the problems, and can be read by itself.
9. **Nick Bostrom, *Superintelligence* (2014):** a book-length treatment of the risks and the control problem.
