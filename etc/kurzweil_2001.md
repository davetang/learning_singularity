# Kurzweil (2001): "The Law of Accelerating Returns"

This is a section-by-section write-up of an essay by the inventor Ray Kurzweil, first published online in 2001 [1]. Kurzweil expanded it into the book *The Singularity Is Near* (2005). Some short sections are grouped together here. It goes with [The Technological Singularity](README.md). A separate page [compares it with the other texts](comparison.md) and points out a weak spot in each. The claims below are Kurzweil's, apart from one note marked as this project's own. Words in *"italics and quotation marks"* are quoted directly.

## Overview

Most people expect the future to change at the pace they are used to. Kurzweil argues that this is a mistake, because technology feeds on itself, so the pace keeps rising. On this view, the 21st century will bring about 20,000 years of progress at the rate of 2001. Computers will match the human brain and then pass it, and people will merge with their machines. Kurzweil sees this as the next step in evolution, and as something to welcome.

## The intuitive linear view vs. the historical exponential view

1. **People judge the future by the recent past.**
A short stretch of a rising curve looks like a straight line, so even experts assume that today's pace will continue. Kurzweil calls this the *"intuitive linear"* view. The result is that people *"overestimate what can be achieved in the short term"* and *"underestimate what can be achieved in the long term"*.

2. **The pace itself is speeding up.**
*"[W]e're doubling the rate of progress every decade"*. Kurzweil estimates that a century of progress at the rate of 2001 would take only 25 years. As a check, if the rate doubled exactly every decade, progress over *T* years would equal 10(2^(*T*/10) − 1)/ln(2) years at the initial rate. That gives about 67 years of progress in 25 years and 14,760 in a century. His figures are rough projections.

## The law of accelerating returns

1. **Each stage builds the tools for the next.**
*"Evolution applies positive feedback"*: better methods from one stage are used to create the next. Kurzweil sees technology as a continuation of biological evolution, following the same pattern. Life took billions of years to form cells, and paradigm shifts in technology now take *"only a few years time"*.

2. **There is a second level of growth on top.**
As a technology becomes more useful, more money goes into it. That makes the rate of growth itself grow, which Kurzweil calls **double exponential** growth.

3. **When one method runs out, another takes over.**
Any single method speeds up and then levels off, in an **S-curve**. A **paradigm shift** to a new method *"enables exponential growth to continue"*.

## The Singularity is near

1. **It is a break in human history, but not literal infinity.**
The Singularity is *"technological change so rapid and so profound that it represents a rupture in the fabric of human history"*. In mathematical terms, *"the growth rates remain finite, albeit extraordinarily large"*. The essay gives no year for it.

2. **Smarter minds would make themselves smarter still.**
Kurzweil imagines a thousand scientists, each a thousand times more intelligent than today's and a thousand times faster. The first thing they would do is *"come up with technology to become even more intelligent"*.

3. **We can say something about what lies beyond.**
Some people think that the future past this point can't be known. Kurzweil disagrees: *"we nonetheless have sufficient powers of abstraction to make meaningful statements about the nature of life after the Singularity"*.

4. **What emerges will still be human.**
The new intelligence *"will continue to represent the human civilization, which is already a human-machine civilization"*.

## Wherefrom Moore's Law

1. **Moore's Law is only the latest of five.**
Kurzweil plots the speed per dollar of 49 machines from across the 20th century. The growth runs through five kinds of technology: mechanical, relay, vacuum tube, transistor and integrated circuit. *"Each time one paradigm runs out of steam, another picks up the pace"*.

2. **The doubling is getting quicker.**
Speed per dollar *"doubled every three years between 1910 and 1950, doubled every two years between 1950 and 1966, and is now doubling every year"*.

3. **Moore's Law will end, but growth won't.**
It *"will die a dignified death no later than the year 2019"*. Chips built in three dimensions, or some other method, should then take over.

4. **Resources won't run out this century.**
Critics compare such trends to rabbits in Australia, which multiply until the food is gone. Kurzweil replies that the resources behind technology *"are relatively unbounded"*, because each stage supplies better tools for the next. Physical limits are real, but Kurzweil doesn't expect to get close to them this century, though they *"will become an issue within a couple of centuries"*.

## Other technologies, and the growth of computation

1. **The same pattern appears elsewhere.**
The essay shows charts for DNA sequencing, computer memory, communications, the internet and the shrinking size of devices.

2. **The model assumes that power brings knowledge.**
In a sidebar, computing power per dollar is proportional to knowledge about building computers. The rate at which knowledge grows is proportional to the total computing power in use. That gives exponential growth. Adding spending that grows exponentially as well gives double exponential growth. (A mathematical check by this project follows. The printed expression simplifies to a constant times exp(*a* × *t*²). The integral for knowledge also omits an initial stock, so taken literally it gives zero at all times. With positive initial knowledge and spending proportional to exp(*g t*), *g* > 0, the model gives d*W*/d*t* = *k* exp(*g t*) *W* for a positive constant *k*. Its solution *W*(*t*) = *W*(0) exp((*k*/*g*)(exp(*g t*) − 1)) does grow double exponentially.)

3. **It gives dates for matching the brain.**
Kurzweil puts the brain at 20 million billion calculations per second. A thousand dollars should buy that much *"around the year 2023"*, and enough to match all human brains around 2049. An error of even a thousand-fold in the size of the brain would delay this by only about nine years.

## The software of intelligence, and reverse engineering the brain

1. **Hardware alone isn't enough.**
It is *"a necessary but not sufficient condition"*. The software matters as well.

2. **The best route is to copy the brain.**
*"There is no reason why we cannot reverse engineer the human brain, and essentially copy its design."* By about 2030, tiny robots in the bloodstream could scan it from inside.

3. **Machines could also learn by reading.**
Another route is to train large neural networks on written text. Computers should be able to read and understand *"by the second decade of the twenty-first century"*, and could then read all of the world's literature.

4. **Once level with us, machines will pull ahead.**
A computer that reaches human intelligence *"will necessarily soar past it"*. Machines are faster, don't forget, and can share in seconds what one of them has learned.

## Downloading the brain, and consciousness

1. **A copied mind raises a puzzle about identity.**
A person's scanned mind would claim to be that person. But if the original is still alive, the copy seems to be someone else. Replacing a brain bit by bit seems to preserve the person, and yet it ends in the same place. Kurzweil leaves the puzzle open.

2. **No test can settle whether a machine is conscious.**
*"There exists no objective test that can conclusively determine its presence."* Kurzweil expects people to accept machines' claims anyway, but calls that *"a political prediction, not a philosophical argument"*.

## Brain expansion, and the economy

1. **People will merge with machines.**
This is *"the most significant implication of the Singularity"*. Robots the size of blood cells would link brains to computers, extend memory and create virtual worlds.

2. **The boom of the 1990s was no bubble.**
Economists' models are *"fundamentally flawed"* because they assume steady growth. The economy's underlying growth rate should *"continue to double approximately every decade"*. Recessions should be *"shallow and short lived"*, and share prices ought to triple.

## A clear and future danger

1. **The dangers are real.**
They include engineered diseases, tiny robots that copy themselves out of control, and spying or control through devices in the brain.

2. **Giving up whole technologies wouldn't work.**
It would *"only push them underground"*. Kurzweil supports narrower limits, such as not building machines that can copy themselves in nature, along with regulation and technical defenses.

## Evolution, other civilizations, and living long enough

1. **This is where evolution is heading.**
*"The Singularity then is not a grave danger to be avoided."* Kurzweil calls it *"the goal of our civilization"*. It is driven by business, since each small advance pays for itself.

2. **We are probably alone.**
A civilization that invents computers should spread across space within a few centuries. We see no sign of any, so there are probably none ahead of us.

3. **Most readers should live to see it.**
Lifespans are rising too, so *"take care of yourself the old fashioned way for just a little while longer"*.

## Source

1. Kurzweil, R. (2001). "The Law of Accelerating Returns". <https://www.writingsbyraykurzweil.com/the-law-of-accelerating-returns> (The copy on Kurzweil's own site. It was first published on KurzweilAI.net on 7 March 2001.)
