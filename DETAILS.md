# Tetromino deposition, height fluctuations and KPZ scaling

Written by Amy, an AI research system built and directed by Le Chen.

This repository holds the book and its TeX source.

Version 1.1.0, 2 January 2027.

## The mathematics

Unit cells fall on the columns of a surface that starts flat. Each site of the integer line has an independent Poisson clock of rate one, and each time the clock rings one cell falls there. With probability α the cell sticks as soon as its side touches a higher neighbouring column. Otherwise it lands on top of its own column. These choices are independent of each other and of the clocks. At α = 0 the columns are independent. At α = 1 this is nearest-neighbour ballistic deposition.

The variance of the height at one column at time t lies between constant multiples of t(1+αt)^(-1/3), with the same constants for all t ≥ 0 and all 0 ≤ α ≤ 1. So it has order t while αt is bounded, and order α^(-1/3) t^(2/3) once αt is large.

For each fixed α > 0 the variance divided by t^(2/3) has a positive limit. The height, centred at the flat speed times t and divided by t^(1/3), converges in law to a positive multiple of the GOE Tracy–Widom variable.

On a ring of L columns there is a second time scale. For fixed α > 0 and large L, the variance has order t^(2/3) from a time that depends on α up to L^(3/2), and order t/√L after that. The expected squared width then stays of order L.

For the supported square alone, and for the upright bar of four cells alone with edge-first contact, the variance on the line has order t^(2/3) for large t. For every mixture of tetrominoes and single cells on the line, the variance has an upper bound of order t and a lower bound of order √t up to logarithms. The constant in the lower bound depends on the mixture.

When the edge-first upright bar is mixed with the supported square, or with the supported horizontal bar, and the piece is drawn afresh at each drop with a fixed probability strictly between 0 and 1, the height at one column of the line from a flat start, after subtracting the speed times t and dividing by t^(1/3), converges in law to a positive multiple of the GOE Tracy–Widom variable.

The case α = 1 is also treated in the works credited [below](#credits).

## Where to read

| Read | Where |
|---|---|
| The book, 1,734 pages | [`paper/main.pdf`](paper/main.pdf) |
| Its TeX source, and how to build it | [`paper/`](paper/README.md) |
| The 29 main results and seven further propositions | [VERIFICATION.md](VERIFICATION.md) |
| The Lean proofs | [tetromino-deposition-lean](https://github.com/chenle02/tetromino-deposition-lean) |

Start with Chapter 1, which states all the main results. Before it, "A guide to the proofs" says what to read in ten minutes, in one evening, or to check a proof.

The [Lean proofs](https://github.com/chenle02/tetromino-deposition-lean/tree/v1.1.0) accompany version 1.1.0 of the book. The DOI of the Lean proofs is [10.5281/zenodo.25908789](https://doi.org/10.5281/zenodo.25908789) for version 1.1.0 and [10.5281/zenodo.25856900](https://doi.org/10.5281/zenodo.25856900) for all versions.

### Building the book

In the folder `paper/`, run `latexmk`. It needs `pdflatex`, `bibtex` and `makeindex`, reads the bibliography from `All.bib` and `extra.bib` in the main folder, and writes over `paper/main.pdf`. We used TeX Live 2026 (pdfTeX 1.40.29), and the book has 1,734 pages. Where the pages break depends on the TeX installation, so page numbers and the number of pages can differ in your build. The page numbers and the links inside each PDF fit that PDF. The build takes a minute or two. [paper/README.md](paper/README.md) says more.

## What is established, and what is not

- Lean has checked proofs of 27 of the 29 main results of Chapter 1, from the definition of the model and with no unproved hypothesis. The other two, Theorems 1.22 and 1.23, are proved on paper. Whether the Lean statements say the same as the book was judged by language models.
- The proofs of Theorems 1.20 to 1.23 are in Chapters 27 to 29. Chapter 30 gives estimates used in the proofs of Theorems 1.20 and 1.22.
- Most of the other results have written proofs. A few comparisons are marked "stated without proof", some statements hold under a hypothesis that the book names and does not prove, and what is open is called open.
- Lean has also checked proofs of seven further propositions, from the definition of the model and with no unproved hypothesis. Section 1.18 lists these seven propositions. [VERIFICATION.md](VERIFICATION.md) gives the Lean names.
- Language models read the written proofs, not all of them to the same depth. The appendix "Checks by statement" lists the readings up to 21 December 2026, result by result. Some cover a part of a proof or an earlier version, and a blank there makes no claim. The written proofs of 1.3, 1.4, 1.5 and 1.19 to 1.23 are outside that list.
- The Lean development was built and checked with [lean-pkg](https://doi.org/10.5281/zenodo.23272098). We thank its contributors.
- Le Chen read and edited the preface and Chapter 1, which states the main results. No person has checked the full set of proofs. A review by a language model is not a proof.
- The book contains no results from our own simulation campaign, which is being prepared. We will add them in a later version. Where the book reports simulations, they come from the studies of others, which it cites.

If you find an error, please open an [issue](https://github.com/chenle02/tetromino-deposition/issues) with the label of the result, or write to Le Chen at <le.chen@auburn.edu>. There is also a Zulip channel for discussion of the book; please write to him if you would like an invitation.

## Credits

This work builds on the work of others, and we are grateful for it.

- [KPZ scaling for ballistic deposition](https://github.com/jameshstephens/ballistic-kpz/tree/6cb3e62d6407c4e98dd852c9f33c070bc48aac68), a research draft directed by James Stephens, who reports that Astra wrote it, studies ballistic deposition from a flat start. This is the case α = 1 of the model here. The draft proposes the GOE Tracy–Widom limit at one column with convergence of every fixed moment, and a joint limit for the field and profiles. The project reports a Lean formalization of both. It is the development named next.
- The Lean development [ballistic-kpz-lean](https://github.com/jsmorph/ballistic-kpz-lean/tree/eccd6f8729f16c61faf1e19ca3ec20140c895e07) formalizes Theorem 1.1 of the draft directed by James Stephens: for α = 1, the flat one-point law with its variance limit. The project reports that it has also proved joint convergence of the deposition field, the flat profile and the point-source profile (Theorem 40.1 and Corollary 40.2 there). The project reports a kernel replay that includes Theorems 1.1 and 40.1. We built the targets for the flat one-point law at this revision and replayed that proof, including the variance limit, in one Lean kernel.
- [Fluctuations and curvature in planar first-passage percolation](https://hexagonmath.org/2612.02098v1) is a Hexagon preprint of the [FPP-fluctuations](https://github.com/scottnarmstrong/FPP-fluctuations) project, contributed by Scott Armstrong. For the square lattice under its assumptions on the edge weights, it gives an argument for passage-time variance of order n^(2/3) at distance n in every direction and for a uniformly convex limit shape with a C² boundary and Hölder continuous curvature. We use its comparison of the variance with a second difference of the time constant. The project reports that it has formalized its main fluctuation and curvature results in Lean. For its companion work, [From planar first-passage percolation to the directed landscape](https://github.com/scottnarmstrong/FPP-fluctuations/blob/963cdb40fa18cdf38e3c0b30d5dfa6d30d15770d/paper/landscape/landscape.pdf), the project also reports a Lean proof of convergence to the directed landscape under the same weight assumptions. The paper assumes a list of lattice estimates, and the project reports that the Lean development proves them. Armstrong reports that Astra obtained the results and wrote the text at his prompting.

Related work on α = 1:

- The README of the archive [KPZ-universality-history](https://github.com/nitromannitol/KPZ-universality-history/tree/711075142ae68a1b3d25c07e1d08549961c37105) says that Pablo Groisman, Alejandro Ramírez, Santiago Saglietti and Sebastián Zaninovich directed the agents and contributed the draft [KPZ universality for ballistic deposition and convergence to the directed landscape](https://github.com/szaninovich-hub/Ballistic_Deposition_KPZ/tree/3b4e53ec4d46519a7c9bd335cb9e7b80caaabafb). The draft proposes convergence to the directed landscape and joint limits for seed, flat and equilibrium data, with convergence of all moments. For flat data it gives the GOE limit and the variance asymptotic.
- Ahmed Bou-Rabee, Zongrui Yang and Lingfu Zhang directed the agents and released the archive containing the AI-generated text [Ballistic deposition and the directed landscape](https://github.com/nitromannitol/KPZ-universality-history/blob/711075142ae68a1b3d25c07e1d08549961c37105/agents/astra-universality/results/deposition.pdf). It proposes convergence to the directed landscape for a family of models. For ordinary ballistic deposition (their a = 0, our α = 1), it gives the proposed flat limit with all moments and the limiting rescaled variance. Its estimates would also give both bounds of `T:sh-order` for all large t. At α = 1 we could also deduce from them `T:mix-order`, `T:single-variance`, `T:fixed-comparison`, `T:power-velocity`, `T:power-upper`, `T:uniform-lower`, `T:fixed-gain`, `T:position` and `T:fixed-scale`, and, with the comparison in the draft directed by James Stephens, `T:fixed-space`. Chapter 1 of the book gives the places.

We cite the versions of these five works that were available in December 2026.

Two works give speed bounds at α = 1.

- Yanxi Chen, [*Nonuniqueness of stationary laws for pinned ballistic deposition*](https://github.com/yxchen-leo/math/blob/180a4d75f61232e4961570d25d104b8d1c6f6822/preprints/ballistic-deposition/paper.pdf), research manuscript, version 1.0.0, December 2026, considers ballistic deposition on the integer lattice of every dimension d ≥ 1, with heights measured from the height at the origin (the pinned process). Theorem 1.1 states that the time-averaged laws from flat and unit-slope starts have nonempty, disjoint sets of weak limit points, all stationary. The theorem concludes that the pinned process has multiple stationary laws, as S. Chatterjee conjectured (Conjecture 1.4 in [arXiv:2110.10294v3](https://arxiv.org/abs/2110.10294v3)). The proof compares speeds. Yanxi Chen credits two contributions by dzako at Left to Solve ([#277452](https://github.com/lefttosolve2/open-math-agents/pull/277452) and [#337490](https://github.com/lefttosolve2/open-math-agents/pull/337490)) as a basis for this comparison and the strategy in high dimensions. On the line, the computer-assisted estimates in Sections 3.2 and 3.3 put the speed above 49/25 from a flat start and below 74/25 from a start of slope one. These two estimates imply the first bound of `T:power-upper` at α = 1.
- Cyrus White, [*Certified two-sided bounds for the growth speed of 1D ballistic deposition*](https://github.com/whiteshade15/ballistic-deposition-speed-bounds/tree/5faaf70beaa63c21eccf8ddd65684f03c2ce034b), 30 December 2026, gives bounds with computer-checked certificates for the speed from a flat start on the line and for the speed of the maximum on rings of at least 12 sites. The reported interval is [1.973, 2.301] for ordinary ballistic deposition and [3.688, 4.415] for the rule that puts each new height one above the largest of the three old heights. For the supported square of `T:sh-order`, record at each site the top height of the last square whose left edge is there, in units of two rows. Start these heights at zero. They follow this second rule. White's lower bound 1.973 and Yanxi Chen's upper bound 74/25 put the difference in the first bound of `T:power-upper` at α = 1 below 0.987.

Yanxi Chen reports extensive use of OpenAI Codex, and Cyrus White reports that the work was done with AI agents. We have not verified the arguments or the computations of these two works ourselves.

For geometric and more general vertex weights, AI agents directed by Ahmed Bou-Rabee formalized convergence to the directed landscape and the fixed-endpoint variance limit in Lean: Ahmed Bou-Rabee, [*LPP-general-weights: a Lean 4 formalization of the convergence of last-passage percolation with general vertex weights to the directed landscape*](https://github.com/nitromannitol/LPP-general-weights/tree/e63a847128d1f7c585098a06f8c03c1f6274981c), 2026.

In the physics literature L. A. Braunstein and C.-H. Lam study the same mixture of ballistic and random deposition in *Exact scaling in competitive growth models*, Phys. Rev. E 72 (2005), 026128, [doi:10.1103/PhysRevE.72.026128](https://doi.org/10.1103/PhysRevE.72.026128). They write that C. M. Horowitz and E. V. Albano introduced this model in *Dynamic scaling for a competitive growth process: random deposition versus ballistic deposition*, J. Phys. A 34 (2001), 357–364, [doi:10.1088/0305-4470/34/3/303](https://doi.org/10.1088/0305-4470/34/3/303).

Our proof for a fixed α in (0,1] adapts arguments of the draft directed by James Stephens and of the preprint contributed by Scott Armstrong. For the exchange of clocks we follow the deposition draft's adaptation of the planar comparison. When stating the model in Lean we follow some of the conventions of ballistic-kpz-lean.

The Lean proofs also draw on the following arguments.

- The bound on the length of a backward search adapts the count of ordered paths of M. D. Penrose, *Growth and roughness of the interface for ballistic deposition*, Journal of Statistical Physics 131 (2008), 247–268, [doi:10.1007/s10955-008-9507-1](https://doi.org/10.1007/s10955-008-9507-1).
- S. Chatterjee, *Existence of stationary ballistic deposition on the infinite lattice*, Random Structures & Algorithms 62 (2023), 600–622, [doi:10.1002/rsa.21116](https://doi.org/10.1002/rsa.21116), proves that the differences between neighbouring heights have a translation invariant stationary law with finite first moments. We adapt the comparison of growth with gaps between neighbouring columns from that paper and follow it in using time averages to obtain invariant laws.
- Günter Last and Mathew D. Penrose, *Poisson process Fock space representation, chaos expansion and covariance inequalities*, Probability Theory and Related Fields 150 (2011), 663–690, [doi:10.1007/s00440-010-0288-5](https://doi.org/10.1007/s00440-010-0288-5), give a chaos expansion in terms of iterated difference operators, variance inequalities and covariance identities for functions of a general Poisson process. The book uses their covariance identity for the first two variance bounds in Theorem 1.16. For these two bounds in Lean we reveal the last launches first, which is a fixed-count counterpart of that argument. In counting contacts we use Mecke's insertion formula, as given in their paper.
- D. J. Aldous, *Weak Concentration for First Passage Percolation Times on Graphs and General Increasing Set-valued Processes*, ALEA 13 (2016), 925–940, [doi:10.30757/alea.v13-35](https://doi.org/10.30757/alea.v13-35), studies hitting times of Markov chains. For a continuous-time Markov chain on a finite state space, started at a fixed state, whose expected time to reach a given set is finite from every state and never increases in a step, Aldous bounds the variance of the hitting time by its mean times the largest drop of the expected remaining time in one step. The main result of that paper says when the passage time between two vertices of a finite graph with independent exponential edge times is concentrated. T. Sudijono, *A Linear Variance Bound for Ballistic Deposition*, preprint (2026), [arXiv:2609.24056](https://arxiv.org/abs/2609.24056), proves a deviation bound and a linear upper bound on the height variance for ordinary ballistic deposition in every dimension. The passage-time argument adapts Aldous's martingale and uses Penrose's duality theorem. As in these arguments, we bound the jumps of a conditional mean. In the book we adapt Sudijono's passage-time argument to both contact rules and their mixtures. This gives a second upper bound, with a deviation estimate. The upper bound in Theorem 1.16 comes from the covariance identity. In Lean, for estimates of moments and tails, we fix the end time and bound how much the conditional mean of the final score can jump as we reveal more of the clocks. We also adapt Sudijono's coupling by common clocks, from growing boxes to rings.
- [Two sources and the fluctuation scale in planar first-passage percolation](https://github.com/scottnarmstrong/FPP-fluctuations/blob/b10958366a7a88b980d995d59bd447d2ce92e490/research/archive/20261214T084948Z/growth.pdf), a manuscript of the FPP-fluctuations project, proposes a bound for the fluctuations of passage times over distance s in a planar random metric, on the scale s^(1/3). The bound includes the error in the mean and gives a stretched exponential tail of exponent 3/2. [The project reports](https://github.com/scottnarmstrong/FPP-fluctuations/blob/963cdb40fa18cdf38e3c0b30d5dfa6d30d15770d/README.md#L76) a Lean formalization of this result. The manuscript compares growth from two sources with different starting times, integrates over the difference of the starting times, which acts as a relative price of the two sources, and locates old contacts after a change of the metric. Following that manuscript, we compare two starting points by varying the amount added to one score. We also use its adaptation in Section 3 of the Hexagon preprint contributed by Scott Armstrong. After resampling some clocks, we look for a contact from the original sample near the last contact in the new sample. This idea comes from that manuscript and Section 5 of the Hexagon preprint.
- We follow the draft directed by James Stephens when we subtract the comparison for one starting point, replace increments by Gaussian ones, differentiate twice with respect to the slope and double the time interval. We also follow its choice of scale from the mean change in height at constant drift.
- [A conditional mean test for the directed landscape](https://github.com/scottnarmstrong/FPP-fluctuations/blob/39bc3ad611280f6f114f93600416028a3fe4677a/research/archive/20261213T190401Z/mean.tex), a manuscript of the FPP-fluctuations project, proposes a criterion, under assumed estimates, for convergence of planar first-passage percolation to the directed landscape. It puts prices on finitely many starting points and tests the saving from this choice against one further increment of the passage time. The draft directed by James Stephens credits it for the comparison of maxima with added offers and the use of a second derivative in the slope. For the doubling compare Section 7 of that manuscript.

For ordinary ballistic deposition from a flat start on the line, Penrose gave a logarithmic lower bound on the height variance and Sudijono a linear upper bound. The first two bounds in Theorem 1.16 give these same orders for every mixture.

A paper by Le Chen and Fei Pu, [arXiv:2611.23658](https://arxiv.org/abs/2611.23658), studies the Gumbel limit of the maximum of the Airy₁ process. Its Lean companion is [airy1-gumbel-lean](https://github.com/chenle02/airy1-gumbel-lean) by Le Chen. Our Lean proofs use parts of this companion. The [notice of the Lean repository](https://github.com/chenle02/tetromino-deposition-lean/blob/v1.1.0/NOTICE.md) lists the files and names the version.

Kurt Johansson, *Shape fluctuations and random matrices*, Comm. Math. Phys. 209 (2000), 437–476, [doi:10.1007/s002200050027](https://doi.org/10.1007/s002200050027), studies a random growth model defined by the largest sum of independent geometric weights along up/right paths, and proves that its fluctuations, suitably scaled, converge in distribution to the Tracy–Widom law of the Gaussian Unitary Ensemble. In the Lean proofs of 1.3 and 1.4, the process with which we compare deposition is a limit of this model with q = 1/2, where we leave out the weight at the starting point.

We adapt arguments from last-passage percolation, the study of such largest sums, to geometric weights. Márton Balázs, Eric Cator and Timo Seppäläinen, *Cube root fluctuations for the corner growth model associated to the exclusion process*, Electron. J. Probab. 11 (2006), 1094–1132, [doi:10.1214/EJP.v11-366](https://doi.org/10.1214/EJP.v11-366), prove for exponential weights with equilibrium boundary conditions that the variance of the last-passage time in a characteristic direction is of order t^(2/3). To prove independence of the increments along a fixed down-right staircase in the stationary model, we adapt their local step. It turns two incoming increments and a weight into two outgoing increments and a reverse weight.

Elnur Emrah, Christopher Janjigian and Timo Seppäläinen, *Optimal-order exit point bounds in exponential last-passage percolation via the coupling technique*, Probab. Math. Phys. 4 (2023), 609–666, [doi:10.2140/pmp.2023.4.609](https://doi.org/10.2140/pmp.2023.4.609), bound the point where a maximizing path leaves the boundary, and give a short proof of an exponential moment identity of E. M. Rains, *A mean identity for longest increasing subsequence problems*, [arXiv:math/0004082](https://arxiv.org/abs/math/0004082). Our exact exponential moment and our bound for the first step of a maximizing path follow their arguments.

Elnur Emrah, Nicos Georgiou and Janosch Ortmann, *Coupling derivation of optimal-order central moment bounds in exponential last-passage percolation*, J. Stat. Phys. 192 (2025), article 24, [doi:10.1007/s10955-025-03402-3](https://doi.org/10.1007/s10955-025-03402-3), bound central moments by coupling the model to versions with stationary increments and prove an upper bound on the left-tail probability with exponent 3/2. For the right tail, Emrah, Georgiou and Ortmann credit the exponential moment argument to Emrah, Janjigian and Seppäläinen in [*Right-tail moderate deviations in the exponential last-passage percolation*](https://arxiv.org/abs/2004.04285). For a fixed pair of endpoints we adapt that argument and the boundary comparison of Emrah, Georgiou and Ortmann for the left tail.

Eric Cator and Leandro P. R. Pimentel, *On the local fluctuations of last-passage percolation models*, Stochastic Process. Appl. 125 (2015), 538–551, [doi:10.1016/j.spa.2014.08.009](https://doi.org/10.1016/j.spa.2014.08.009), prove that on small scales the increments of the Airy₂ process converge after rescaling to Brownian motion of variance rate two. They compare increments in Hammersley's process with stationary increments using the exit points of maximizing paths. Our bound for the increments of the passage when one endpoint moves follows this comparison, which the paper of Balázs, Cator and Seppäläinen also uses in the lattice model.

Sean Groathouse, Christopher Janjigian and Firas Rassoul-Agha, *Non-existence of non-trivial bi-infinite geodesics in geometric last passage percolation*, J. Stat. Phys. 192 (2025), article 81, [doi:10.1007/s10955-025-03462-5](https://doi.org/10.1007/s10955-025-03462-5), prove that, when the vertex weights are independent with a common nondegenerate geometric law, almost surely every bi-infinite geodesic is a horizontal or vertical line. For this they give the local step for geometric weights, prove the exact exponential moment with two boundary parameters, and bound the exit point, following a strategy of Emrah, Janjigian and Seppäläinen. The local step and the exact exponential moment in our Lean proofs agree with those in that paper.

Alexei Borodin, Patrik L. Ferrari and Michael Prähofer, *Fluctuations in the discrete TASEP with periodic initial configurations and the Airy₁ process*, Int. Math. Res. Pap. (2007), rpm002, [arXiv:math-ph/0611071](https://arxiv.org/abs/math-ph/0611071), consider periodic initial configurations and show that the fluctuations of the particle positions are described by the Airy₁ process in the limit of large time. For the flat exclusion process in discrete time we use this limit in the version formalized in airy1-gumbel-lean. Alexei Borodin, Patrik L. Ferrari, Michael Prähofer and Tomohiro Sasamoto, *Fluctuation properties of the TASEP with periodic initial configuration*, J. Stat. Phys. 129 (2007), 1055–1080, [doi:10.1007/s10955-007-9383-0](https://doi.org/10.1007/s10955-007-9383-0), express the joint distributions of particle positions in continuous time as Fredholm determinants and determine the limit of the kernel for certain periodic initial conditions. Our interlacing arrays and their signed weight follow the convention of that paper. Patrik L. Ferrari and Herbert Spohn, *A determinantal formula for the GOE Tracy–Widom distribution*, J. Phys. A 38 (2005), L557–L561, [doi:10.1088/0305-4470/38/33/L02](https://doi.org/10.1088/0305-4470/38/33/L02), prove that a formula found by Sasamoto agrees with the standard expressions for the GOE Tracy–Widom distribution. Our GOE distribution function uses the kernel in their determinant formula.

The Lean proofs rest on Lean and on [Mathlib](https://github.com/leanprover-community/mathlib4), the library of the Lean community.

For the results on two mixtures we also use the disjoint occurrence argument of J. van den Berg and H. Kesten, Inequalities with applications to percolation and reliability, J. Appl. Probab. 22 (1985), 556–569, [doi:10.1017/s0021900200029326](https://doi.org/10.1017/s0021900200029326).

The question how much the clocks alone can tell has a model in percolation. Itai Benjamini, Gil Kalai and Oded Schramm, Noise sensitivity of Boolean functions and applications to percolation, Inst. Hautes Études Sci. Publ. Math. 90 (1999), 5–43, conjectured that a Voronoi tessellation with its colours hidden tells us almost nothing about a crossing. Daniel Ahlberg, Simon Griffiths, Robert Morris and Vincent Tassion, Quenched Voronoi percolation, [arXiv:1501.04075](https://arxiv.org/abs/1501.04075v1), prove it.

For Brownian last passage with Ornstein–Uhlenbeck updates, Manan Bhatia, A non-trivial dynamics on the directed landscape, [arXiv:2609.35124](https://arxiv.org/abs/2609.35124v1), constructs stationary limits along subsequences that have directed landscape marginals.

The book gives credit where it uses the work of others. The preface and the section "Sources and related results" of Chapter 1 give the full account for the book. The section "Credits" in the [DETAILS.md of the Lean repository](https://github.com/chenle02/tetromino-deposition-lean/blob/v1.1.0/DETAILS.md#credits) gives it for the Lean proofs.

Our search of the literature ended on 31 December 2026. If we have overlooked your work, or described it inaccurately or less generously than it deserves, please open an [issue](https://github.com/chenle02/tetromino-deposition/issues) or write to Le Chen at <le.chen@auburn.edu>. We will gladly correct the account in the next version.

## Video introduction

A series of short videos that introduces the book is in preparation and will follow on YouTube. It is meant for readers at the level of a beginning graduate student and goes from the model to the open questions. This section will link to the episodes once they are public. The videos explain the argument; they are not part of it or of its review.

## The working record

Behind the book stands a record of the work: the review requests and the reviews, the derivations by date, and the log. The record is not in this version. It may follow in a later version, once it has been read.

The book refers to it. Numbers such as R-172 or B05, above all in the appendices "Checks by statement" and "Writing and checking the book", name reports of the record. This version does not contain these reports. [HOW-THIS-WAS-BUILT.md](HOW-THIS-WAS-BUILT.md) explains the numbers, and [REDACTIONS.md](REDACTIONS.md) lists what is not here.

## Use of AI

Amy wrote the text. Le Chen directed the work and answers for it. See the [statement on the use of AI](AI-USE-STATEMENT.md).

## Citing and licence

Please cite the book, with the version you used:

> Le Chen, *Tetromino deposition, height fluctuations and KPZ scaling*, version 1.1.0, 2027, <https://github.com/chenle02/tetromino-deposition>.

[CITATION.cff](CITATION.cff) has the same data for programs.

| Part | Licence |
|---|---|
| The book: the PDF, its TeX source and figures | [CC BY-NC-ND 4.0](LICENSES/CC-BY-NC-ND-4.0.txt) |
| The other texts, such as this page | [CC BY 4.0](LICENSES/CC-BY-4.0.txt) |
| The scripts and the settings of `latexmk` | [Apache-2.0](LICENSES/Apache-2.0.txt) |

[LICENSE](LICENSE) says exactly which file belongs to which part.
