# SASHA Background Research

## P2IM

~~~
* QEMU User space emulation - https://www.qemu.org/docs/master/user/main.html - might help?
~~~

## Autogram

* https://www.st.cs.uni-saarland.de/models/autogram/
* https://ieeexplore.ieee.org/abstract/document/7965250/

AUTOGRAM is a novel practical method that, given a set of program runs with inputs, automatically produces a context-free grammar that represents the language of the inputs seen. The resulting grammar facilitates understanding of the input structure; can serve as a base for automated test generation by feeding it into a producer; and can be used by a computer to parse, decompose, and analyze other inputs.

## Evaluating Fuzz Testing

Paper [link](https://arxiv.org/pdf/1808.09700.pdf)

* We targeted three binutils programs (nm, objdump, and cxxfilt) and two image processing programs (gif2png and FFmpeg) used in prior fuzzing evaluations [9, 44, 45, 55, 58].

* We similarly found substantial performance variations based on the seeds used; e.g., with an empty seed AFLFast found more than 1000 crashes in nm but with a small non-empty seed it found only 24, which was statistically indistinguishable from the 23 found by AFL.
And yet, most papers treated the choice of seed casually, apparently assuming that any seed would work equally well, without providing particulars

* Most papers instead counted the number of crashing inputs found, and then applied a heuristic procedure in an attempt to de-duplicate inputs that trigger the same bug (retaining a “unique” input for that bug).
The two most popular heuristics were AFL’s coverage profile (used by 7 papers) and (fuzzy) stack hashes [36] (used by 7 papers).
Unfortunately, there is reason to believe these de-duplication heuristics are ineffective.
Details about it in the papers.

* Researchers [...] should evaluate bug-finding performance using ground truth rather than heuristics such as “unique crashes” (Section 7).

* Topics of papers, organized by the part of the fuzzing procedure they most prominently aim to improve:
    * initSeedCorpus
        * Skyfire [[53](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=7958599&casa_token=fU5mR7xGVWIAAAAA:d3u1e68vs1GOba2cYGDFfjHaykhoIFfQzi53pxA4PqhuOANYQNT4tpojDOW5KVlt5RVPkpFEwi43Gg)] and Orthrus [[49](http://eprints.cs.univie.ac.at/5508/1/7-static.pdf)] propose to improve the initial seed selection by running an up-front analysis on the program to bootstrap information both for creating the corpus and assisting the mutators
        * QuickFuzz  [[20](https://people.kth.se/~buiras/publications/QFHaskell2016.pdf), [21](https://www.sciencedirect.com/science/article/pii/S0164121217302066?casa_token=R7sakd0y1QgAAAAA:W2NhMcTrhc3I24L9whHHFeZIIDZMGW5j_vNehXzOHtEx3emrxywGdKpqFamjgQTCJiQuKuerBok)] allows seed generation through the use of grammars that specify the structure of valid, or interesting, inputs
        * DIFUZE performs an up-front static analysis to identify the structure of inputs to device drivers prior to fuzzing [13].

## AflFast

Paper [link](https://mboehme.github.io/paper/CCS16.pdf)
