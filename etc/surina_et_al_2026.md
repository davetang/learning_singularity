# Surina et al. (2026): "Waiting for Gödel: Do Self-Improving Agents Improve at Improving?"

This is a section-by-section write-up of a paper by Anja Surina, Thomas Foster, Louis Kirsch and Edward Hughes, of the company Inherent Laboratories [1]. (Surina is also at the Swiss university EPFL.) It goes with [The Technological Singularity](README.md). A separate page [compares it with the other texts](comparison.md) and points out a weak spot in each. The claims below are the authors'. Words in *"italics and quotation marks"* are quoted directly. Two of the five AI models tested were made by Anthropic, which also makes Claude, the AI that drafted this summary. OpenAI's Codex reviewed and edited it.

## Overview

One proposed route to an intelligence explosion involves AI getting better at improving itself. The authors test for this directly, in a small and controlled setting. They let AI agents rewrite their own code, then compare each rewritten agent with the original at the job of improving others. The rewritten agents did better at their tasks. But they were not consistently better at improving, even though they had been selected for it. They generally generated fewer tokens per edit. The authors stress that the test was narrow, and that this doesn't show stronger forms of self-improvement to be impossible.

## Introduction

1. **Rising scores don't prove a feedback loop.**
A higher score *"shows that the agent has become better at the benchmark tasks, but not necessarily that it has become a better improver"*. Scores can speed up for other reasons. They can also slow down when a test gets too easy, even though the AI is becoming a better improver.

2. **It would be safer to find out early.**
The authors would prefer to detect self-improvement *"in controlled lab settings, before it takes hold 'in the wild'"*.

## Measuring RSI: performance trajectory versus recursive mechanism

1. **The usual test mixes up two things.**
**RSI** is recursive self-improvement. Each time an agent rewrites itself, both the editor and the thing being edited change. If the next gain is smaller, the editor may be worse, or there may simply be less left to improve.

2. **Combined scores have the same problem.**
An index that blends many tests could rise quickly because AI gets better at coding, while it makes *"little progress in choosing promising research directions"*. A speed-up in such an index *"does not necessarily establish that systems are becoming better improvers"*, and the lack of one doesn't rule it out.

## Method

1. **Two editors are given the same job.**
The original agent and a rewritten one each edit a copy of the same target. The difference in the results is called the **editor advantage**. Holding the target fixed removes one source of bias. Individual runs can still differ by chance.

2. **Only the surrounding code can change.**
An agent is an AI model plus a **harness**: the prompts, tools and code that run it. The agents could rewrite the harness, but the model itself stayed fixed.

3. **The search favored good improvers.**
Agents were chosen to continue partly for how well they did their tasks, and partly for how well they improved others.

## Results

1. **Every model improved its validation scores.**
The authors tried five AI models as editors, on programming exercises, command-line tasks and puzzle games. All five improved validation performance, and stronger models produced larger gains.

2. **The improved agents weren't reliably better at improving.**
The rewritten editors came out slightly ahead in most cases, but the differences *"vary across models and benchmarks and are not uniformly distinguishable from zero"*. This was true *"[d]espite explicit selection for editor advantage"*.

3. **They did become more efficient.**
They mostly wrote less text per edit, *"suggesting gains in efficiency rather than edit quality"*. They had built useful tools, such as programs to analyze logs and check for errors. But these mainly sped up what the original agent could already do.

4. **An earlier success mostly disappears.**
A previous study, called Hyperagents, reported that agents did become better improvers. The authors repeated part of it and got the same gap. Then they added one sentence, telling the original agent where to find past results. That *"substantially narrows the gap"*, and a fuller prompt brought the median scores close together. Much of the reported gain came from information that the original agent could have been given at the start.

## Discussion and conclusion

1. **The model matters more than the code around it.**
*"[S]tronger base models improve which interventions an editor chooses, whereas evolved harnesses mainly streamline how those interventions are executed."*

2. **Efficiency could still speed things up.**
If each attempt is cheaper, more can be tried on the same budget, *"even without increasing the gain from any single edit"*.

3. **The test covers only a small part of the question.**
Agents couldn't change the model's own training or the way they were selected. The results *"do not rule out the possibility that current models could produce robustly better improvers given broader affordances"*, meaning more freedom to change themselves.

4. **One success wouldn't prove an explosion either.**
A better improver would show that one turn of the loop works, not that it would keep going. *"Recursive feedback is easiest to steer while it is still weak, which is when trajectories are least likely to reveal it."*

## Impact statement

1. **It isn't evidence of safety.**
The finding *"should neither be read as evidence that broader forms of self-improvement are safe, nor that they are impossible"*. The method could also help people to build more capable AI, so the authors ask for it to be used responsibly.

## Appendices

1. **The grading code was protected.**
They couldn't edit the code that graded them. Otherwise, an agent *"could raise its reward by changing how it is graded, lift its own time limits, or stop the experiment altogether"*.

## Source

1. Surina, A., Foster, T., Kirsch, L. and Hughes, E. (3 December 2026). "Waiting for Gödel: Do Self-Improving Agents Improve at Improving?" <https://arxiv.org/abs/2612.06167>
