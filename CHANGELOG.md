# Changes

## 1.1.0

2 January 2027.

New since version 1.0.0: Section 1.12, "What can one pile tell us?", states four new main results.

- Two mixtures (Theorem 1.20). On the line, upright bars that stick at the first edge contact are mixed with squares, or with horizontal bars, that land on support. At each launch draw afresh, with a fixed probability strictly between zero and one for the supported piece. The start is flat. For both mixtures the variance of the height at one column has order t^(2/3) for large t. The height, after subtracting the speed times t and dividing by t^(1/3), converges in law to a positive multiple of the GOE Tracy–Widom variable. The multiple may depend on the mixture.
- Less material, faster growth (Theorem 1.21). On the line or any ring of at least three columns, start empty and draw a sticky single cell with probability 1/20 and a supported upright bar otherwise, independently at each launch. At the same launch rate the pile grows faster than with either piece alone, although fewer cells fall on average than with bars alone.
- How much must we see? (Theorem 1.22). Start empty on the line. At each arrival choose the supported square or, in the other experiment, the supported horizontal bar, with a fixed probability from zero to one. Otherwise drop the edge-first upright bar. If we know the time and anchor of every launch but cannot see the pieces, how much of the variance of the height at one column can we explain? At large times the theorem gives the orders of the fractions explained and left unexplained, uniformly in the mixing probability.
- One pile gives every equilibrium (Theorem 1.23). On the line, take any mixture of tetrominoes and single cells in which, with positive probability, a piece has width at least two or sticks at the first edge contact. There is one deterministic initial pile for which the subsequential limits of the laws of its height differences as time tends to infinity are exactly the equilibrium laws. Convergence is in total variation on every finite set of bonds.

Also new:

- Chapters 27 to 30 with the proofs: Less material, faster growth; How much must we see?; One pile gives every equilibrium; Proofs for one pile and its copies.
- Two results on a large ring, Propositions 17.11.1 (The profile through saturation) and 17.11.2 (One Brownian motion for the ring).
- Under two strict bounds on the speed, the step between neighbouring columns has a uniform exponential moment (Lemma 10.6.4). For the single sticky cell, Lemma 12.5.5 verifies three of the four hypotheses of the strip argument near zero slope.
- For single cells on an empty line, as the sticky fraction α tends to zero the Brownian approximation to the height variance at one column has vanishing relative error uniformly over all positive times (Proposition 31.2.1). As t tends to infinity as well, Remark 31.2.2 follows the fluctuations from the Gaussian law through the Brownian model to the GOE Tracy–Widom law as αt goes from small to large.
- Lean proofs of four propositions that were already in version 1.0.0: 17.9.1, 17.10.1, 18.26.1 and 18.27.1.

Changed numbers: Theorems 1.20 to 1.26 are now 1.24 to 1.30, Sections 1.12 to 1.17 are now 1.13 to 1.18, and the chapter on open questions, 27 in version 1.0.0, is now Chapter 31. Every other result of version 1.0.0 keeps its number.

The Lean proofs are version 1.1.0 of [tetromino-deposition-lean](https://github.com/chenle02/tetromino-deposition-lean/tree/v1.1.0). They prove 27 of the 29 main results of Chapter 1. The book proves Theorems 1.22 and 1.23. This version includes no Lean proof of either theorem.

## 1.0.0

Released on 31 December 2026.

The Lean proofs that belong to it are the release `v1.0.0` of [tetromino-deposition-lean](https://github.com/chenle02/tetromino-deposition-lean).

The first public version of the book. The record of the work behind it is not in this version.
