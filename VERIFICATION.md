# The main results and what has been checked

Chapter 1 states 29 main results. The first table lists all 29. The second lists seven further propositions with Lean proofs. The two review columns give report numbers where available. The last column is for readers who wish to report a check. All Lean names begin with `TetrominoDeposition.`.

- **Statement review:** a language model compared the Lean statement with the statement in the book.
- **Proof review:** a language model read the Lean proof and what it rests on. By our rule it was not the author of the proof; some records name no author. Lean's kernel checked the proof. A number that stands in both columns belongs to one report on both.
- **Read by a person:** nobody has reported a complete check yet. This column is for you; see [CONTRIBUTING.md](CONTRIBUTING.md).

For the written proofs, the appendix "Checks by statement" of the book lists the readings up to 21 December 2026, result by result. They vary in scope: some cover a part of a proof or an earlier version, and a blank makes no claim. The written proofs of 1.3, 1.4, 1.5 and 1.19 to 1.23 are outside that list. The numbers R-… name reports of the working record, which is not in this version; [REDACTIONS.md](REDACTIONS.md) says why.

| No. | Label | Statement review | Proof review | Lean theorem or theorems | Read by a person |
|---|---|---|---|---|---|
| 1.1 | `T:tt-order` | R-1309 | R-1317 | `Endgame.lineOrder` | |
| 1.2 | `T:rc-powers` | R-1310 | R-1324 | `Ring.rcPowers` | |
| 1.3 | `T:goe-flat` | R-1301, R-1878 | R-1937, R-1967 | `Goe.flatLaw` | |
| 1.4 | `C:goe-variance` | R-1878, R-1964 | R-1937, R-1967 | `Goe.flatLawAndVariance` | |
| 1.5 | `T:mix-order` | R-1058 | R-1274 | `Mix.mixOrder` | |
| 1.6 | `T:exit-up` | R-1904 | R-1928 | `Later.Crossover.exitUp` | |
| 1.7 | `T:no-spatial-limit` | R-1908 | R-1918 | `Mix.noSpatialLimit` | |
| 1.8 | `T:single-variance` | R-1865 | R-1189 | `Mix.singleVariance` | |
| 1.9 | `T:fixed-comparison` | R-1280 | R-1288 | `Cell.fixedComparison` | |
| 1.10 | `T:power-velocity` | R-1299 | R-1302 | `Mix.powerVelocity` | |
| 1.11 | `P:ring-variance` | R-1281 | R-1290 | `Ring.ringVariance` | |
| 1.12 | `T:independence` | R-1874 | R-1901 | `Later.Basic.ringIndependence` | |
| 1.13 | `T:width-classification` | R-1929, R-1888 | R-1929, R-1906 | `FiniteRing.anchorWidth` | |
| 1.14 | `T:rate-classification` | R-1890 | R-1934 | `FiniteRing.rateClassification` | |
| 1.15 | `T:width-limit` | R-1939 | R-1942 | `FiniteRing.widthLimit` | |
| 1.16 | `T:line-variance` | R-1393 | R-1547 | `LineVariance.heightVarianceOnLine` | |
| 1.18 | `T:ring-sign` | R-1307 | R-1339 | `Ring.ringSign` | |
| 1.19 | `T:sh-order` | R-721 | R-1858 | `TwoPieces.shOrder` | |
| 1.20 | `T:mixture-pair` | R-2370, R-3159, R-3178 | R-3109, R-3160 | `Mixtures.mixtureOrder`, `Mixtures.Surface.geometricReferences` | |
| 1.21 | `T:mixture-speed` | R-3150, R-3178 | R-3158 | `Mixtures.fasterGrowth` | |
| 1.22 | `T:mixture-forecast` |  |  | Proved on paper | |
| 1.23 | `T:mixture-equilibria` |  |  | Proved on paper | |
| 1.24 | `T:power-upper` | R-1285 | R-1292 | `Mix.powerUpperAll` | |
| 1.25 | `T:uniform-lower` | R-1286 | R-1294 | `Mix.uniformLower` | |
| 1.26 | `T:fixed-gain` | R-1282 | R-1284 | `FixedLine.fixedGain` | |
| 1.27 | `T:position` | R-1282 | R-1284 | `FixedLine.positionPower` | |
| 1.28 | `T:fixed-space` | R-1289 | R-1295 | `Cell.fixedSpace` | |
| 1.29 | `T:fixed-scale` | R-1293 | R-1297 | `Cell.fixedScale` | |
| 1.30 | `T:rc-scales` | R-1279 | R-1287, R-1968 | `Ring.rcScales` | |

Number 1.17 is a remark. The book proves Theorems 1.22 and 1.23. This version includes no Lean proof of either theorem.

## Seven further propositions

| No. | Label | Lean theorem |
|---|---|---|
| 17.9.1 | `P:rc-speed-limit` | `Ring.rcSpeedLimit` |
| 17.10.1 | `P:rc-bridge` | `Limits.RingBridge.ringBridge` |
| 17.11.1 | `P:rc-profile` | `Limits.RingProfile.ringProfile` |
| 17.11.2 | `P:rc-diffusion` | `Limits.RingDiffusion.ringDiffusion` |
| 18.26.1 | `P:goe-small-slopes` | `Goe.smallSlopes` |
| 18.27.1 | `P:goe-profile-law` | `Goe.profileLaw` |
| 27.2.1 | `P:mixture-profile` | `Mixtures.Surface.geometricReferences` |

Theorem 1.20 uses two Lean theorems. The first gives the order of the variance. The limit law comes from the second, which also gives Proposition 27.2.1. In all, the two tables use 34 distinct Lean theorems.

The [list of claims](https://github.com/chenle02/tetromino-deposition-lean/blob/v1.1.0/claims.yaml) names 39 results. The [comparator settings](https://github.com/chenle02/tetromino-deposition-lean/blob/v1.1.0/comparator.json) name the 34 in these tables. The [receipt](https://github.com/chenle02/tetromino-deposition-lean/blob/v1.1.0/.lean-receipts/8e5152dd845d-comparator.json) records the check at commit `8e5152dd845dadea53326959c647272cff8f23d8`.

A program copied the definitions and statements into two files that need only Mathlib, `ChallengeDefs.lean` and `Challenge.lean`. A separate check compared the copies with the originals. The comparator checked that the proofs establish the copied statements. It does not compare the statements with the book.

The reports in the two review columns concern the proofs in the private working repository.
