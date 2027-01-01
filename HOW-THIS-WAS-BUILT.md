# How this was built

This page explains the way of working behind the book, and the numbers of reports that the book cites. The book does not depend on it.

## The way of working

1. **A statement** was fixed first. For Lean, the rule was to freeze the statement in a file of its own before its proof began. It was not always kept: some proofs were begun earlier, at risk, and some statements were reviewed together with their proof.
2. **A request** asked for a review. It said what was to be checked and at which commit.
3. **A reviewer** answered in a report. It was a rule that nobody reviews their own work. In the early weeks the reviewer saw the statement before the argument.
4. **A finding** was answered by a repair, and the reviewer looked again.
5. **A route that failed** stayed in the notes, with the reason.

The requests, the reports and the notes form the working record. It is not in this version; [REDACTIONS.md](REDACTIONS.md) says why. So the counts and dates that these pages and the book give about the work are our own report. A reader cannot check them from this version.

## The numbers and codes in the book

| Code | Meaning |
|---|---|
| R-001, R-002 and so on | a review request and the report that answers it; the tables of the appendix "Checks by statement" drop the R, and the key before them keeps it |
| B02, B04s, BD and similar codes | the reading of a chapter or a section of the book |
| codes of seven letters and digits in that appendix, such as `f0a6f1f` | commits of the private repository; they cannot be opened from here. In Chapter 1 and in the bibliography such codes belong to the public repositories of others, which are cited there |
| `T:tt-order`, `L:transpose` | labels of results in the TeX source; they stay when numbers change |

[`paper/number-map.csv`](paper/number-map.csv) gives the number of each label today.
