# The main results and what has been checked

The book has 25 main results, all stated in Chapter 1. For each one the table gives the number of the review of the Lean statement, the number of the review of the Lean proof, and the name of the Lean theorem. All Lean names begin with `TetrominoDeposition.`.

- **Statement review:** a language model compared the Lean statement with the statement in the book.
- **Proof review:** a language model read the Lean proof and what it rests on. By our rule it was not the author of the proof; some records name no author. Lean's kernel checked the proof. A number that stands in both columns belongs to one report on both.
- **Read by a person:** nobody has reported a complete check yet. This column is for you; see [CONTRIBUTING.md](CONTRIBUTING.md).

For the written proofs, the appendix "Checks by statement" of the book lists the readings up to 21 December 2026, result by result. They vary in scope: some cover a part of a proof or an earlier version, and a blank makes no claim. The written proofs of 1.3, 1.4, 1.5 and 1.19 are outside that list. The numbers R-… name reports of the working record, which is not in this version; [REDACTIONS.md](REDACTIONS.md) says why.

| No. | Label | Statement review | Proof review | Lean theorem | Read by a person |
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
| 1.20 | `T:power-upper` | R-1285 | R-1292 | `Mix.powerUpperAll` | |
| 1.21 | `T:uniform-lower` | R-1286 | R-1294 | `Mix.uniformLower` | |
| 1.22 | `T:fixed-gain` | R-1282 | R-1284 | `FixedLine.fixedGain` | |
| 1.23 | `T:position` | R-1282 | R-1284 | `FixedLine.positionPower` | |
| 1.24 | `T:fixed-space` | R-1289 | R-1295 | `Cell.fixedSpace` | |
| 1.25 | `T:fixed-scale` | R-1293 | R-1297 | `Cell.fixedScale` | |
| 1.26 | `T:rc-scales` | R-1279 | R-1287, R-1968 | `Ring.rcScales` | |

Number 1.17 is a remark.

The names of the Lean theorems are those in the public repository [tetromino-deposition-lean](https://github.com/chenle02/tetromino-deposition-lean), read at the commit `fca71db47bc2831186f4d647433292526400623b`. A script compared all 25 with the [list of claims](https://github.com/chenle02/tetromino-deposition-lean/blob/v1.0.0/claims.yaml) there and with the [receipt of the comparator](https://github.com/chenle02/tetromino-deposition-lean/blob/v1.0.0/.lean-receipts/fca71db47bc2-comparator.json), which describes this commit and was added in a later one. The [settings of the comparator](https://github.com/chenle02/tetromino-deposition-lean/blob/v1.0.0/comparator.json) name the 25 theorems. For the comparator, a program copied the definitions and statements from the library into two files that need only Mathlib, `ChallengeDefs.lean` and `Challenge.lean`, and a separate check compares the copies with the originals. The comparator then checked that our proofs prove the 25 copied statements. It does not compare them with the book.
The table belongs to the release `v1.0.0` of that repository.

The reviews are older than that repository. They read the proofs in our private repository.
