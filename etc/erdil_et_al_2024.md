# Erdil et al. (2024): "Estimating Idea Production: A Methodological Survey"

This is a section-by-section write-up of a paper by Ege Erdil, Tamay Besiroglu and Anson Ho of the research group Epoch AI [1]. It is the source of five estimates that [Eth and Davidson](eth_davidson_2025.md) rely on, and Ho also co-wrote [Ho and Whitfill's article](ho_whitfill_2025.md). It goes with [The Technological Singularity](README.md). A separate page [compares it with the other texts](comparison.md) and points out a weak spot in each. The claims below are the authors'. Words in *"italics and quotation marks"* are quoted directly.

## Overview

If research effort doubles, how much more progress do we get? Much of the debate about an intelligence explosion rests on the answer. This paper is about how to measure it, and how badly it can go wrong. The authors apply better statistical methods to computer chess, four other kinds of software and the US economy. Most of their central estimates for software exceed 1, the tipping point in some models of automated research, but the ranges are wide. For the US economy, they find surprisingly little evidence that counting researchers explains growth at all.

## Introduction and background

1. **The difficulties are serious.**
Measuring how ideas are produced *"is riddled with difficulties"*. The data are poor, the model may be wrong, and research effort and progress tend to rise together, which makes it hard to tell what causes what.

2. **The model has two effects and one key number.**
One effect is that ideas may get harder to find over time. The other is that adding researchers all at once may bring smaller and smaller gains. Together they give ***r***, the **returns to research**. In many models of growth, *r* above 1 is *"the cutoff for hyperbolic growth"*, meaning growth that feeds on itself without limit.

## Measurement challenges

1. **It isn't clear what counts as research effort.**
For chess programs, should we count the few people working on the best ones, or everyone who works on game-playing software? A narrow count can grow far faster than a broad one, and that changes the answer. It is also easy to miss other causes, such as growing computing power for experiments.

2. **It isn't clear what counts as progress.**
The efficiency of an economy, or of software, can't be observed directly. It has to be worked out from other data. For China, two respected sources give yearly growth of 3.6% and about zero over the same period.

3. **The problems can't be fixed yet.**
They *"appear largely intractable with current techniques"*. The authors try to describe the uncertainty, not remove it.

## Estimation strategies

1. **The simple method is quick but risky.**
The shortcut divides the growth rate of the measured output, such as software efficiency, by the growth rate of research inputs. This works if both have been growing steadily, but it can mislead when they haven't.

2. **Better methods need more data, or some assumptions.**
With plenty of data, the authors fit a model that allows for random ups and downs and sudden jumps. With little data, they start from a very broad guess and let the evidence narrow it.

3. **Two lines that rise together can't be separated.**
In [Bloom and colleagues'](bloom_et_al_2020.md) data on the US, research effort and productivity move almost in step. That cuts 67 years of data down to *"an effective sample size of only ≈ 3"*. It is still possible to estimate *r*, but not its two parts.

## Case studies

1. **The evidence for the US economy is weak.**
The authors get an *r* of about 0.25, close to Bloom and colleagues' figure of about 0.32. But the data *"only provides weak evidence that their input measure influences their output measure at all"*. Anyone who believes that more researchers have driven US growth *"must believe it for independent reasons"*.

2. **The best data are for chess, and *r* comes out below 1.**
Stockfish is a free chess program with detailed records of its progress and of the tests run on it. The estimate is 0.825, rounded to 0.83 below, with a bootstrap standard error of 0.15. The simple method gives 2.4, *"almost three times larger"*. The authors call this a good example of how that method can mislead.

3. **Other software mostly comes out above 1, with wide ranges.**
Here the data are so thin that each estimate rests on one measured rate of progress.

   | Kind of software | Central estimate of *r* | 90% range |
   |---|---|---|
   | Computer chess (Stockfish) | 0.83 | About 0.6 to 1.1 |
   | Image recognition | 1.4 | 0.8 to 2.4 |
   | Learning by trial and error | 1.6 | 0.5 to 3.7 |
   | Programs that solve logic problems | 3.5 | 1.3 to 6.9 |
   | Linear programming (planning and scheduling problems) | 1.1 | 0.2 to 3.1 |

   (The chess interval uses a normal approximation, 0.825 ± 1.645 × 0.15, based on the bootstrap standard error in Table 4. The other rows show posterior medians and central 90% credible intervals from Table 8. The authors use counts of distinct authors in OpenAlex as a proxy for effort in those four fields.)

4. **The ranges are narrower than the real uncertainty.**
They assume that the model is right. *"If the model itself is wrong or misspecified, the conclusions of the Bayesian method are of little value"*.

## Conclusion

1. **The simple method can be off by a factor of three.**
Dividing growth rates is *"a decent default baseline for back-of-the-envelope calculations"*. But it *"can diverge from more rigorous estimates by a factor of 3 or more in realistic scenarios"*.

2. **The software results are only a hint.**
In the field with the best data, chess, *r* is clearly above 0 but can't be shown to be below 1. Elsewhere, the central estimates are above 1, but *"model validity is hard to assess given the limited data, and conclusions drawn are tentative"*.

3. **Better statistics won't be enough.**
Advanced methods *"ultimately cannot resolve these core problems"*. What is needed is careful work on what to measure, by people who know each field.

## Appendices

1. **Bloom and colleagues used a shortcut that happened to work.**
The authors recommend *"never using this method"*, because it can go wrong. In the cases where Bloom and colleagues used it, though, *"the results of using it are good"*.

## Source

1. Erdil, E., Besiroglu, T. and Ho, A. (17 May 2024). "Estimating Idea Production: A Methodological Survey". Epoch AI. <https://arxiv.org/abs/2405.10494>
