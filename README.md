# Mathematical proofs and research notes

**Letian Cheng** · [Number theory](#number-theory) · [Diophantine equations](#diophantine-equations) · [Algebra and combinatorics](#algebra-and-combinatorics) · [Complex analysis](#complex-analysis) · [Harmonic analysis](#harmonic-analysis) · [Functional analysis](#functional-analysis) · [Convex geometry](#convex-geometry) · [Topology and dynamics](#topology-and-dynamics)

Each project title opens its current repository. The folders above preserve the revisions collected here. Each repository documents its assumptions and the scope of its verification.

## Number theory

| Project | Focus | Read or verify |
| --- | --- | --- |
| [Bellman–Shapiro and fixed divisor iterates](https://github.com/LetianCheng-Math/bellman-shapiro-iterates) | Bounds for all fixed real moments and a disproof of Campbell’s odd reciprocal cases. The companion paper bounds exceptional intervals and gives two equivalent pointwise criteria. The pointwise Bellman–Shapiro limit remains open for five or more iterations | [PDF](https://github.com/LetianCheng-Math/bellman-shapiro-iterates/blob/main/bellman-shapiro.pdf) · [Exceptional intervals](https://github.com/LetianCheng-Math/bellman-shapiro-iterates/blob/main/exceptional-intervals.pdf) · [Sources and scope](https://github.com/LetianCheng-Math/bellman-shapiro-iterates/blob/main/NOTES.md) · [Exponent checks](https://github.com/LetianCheng-Math/bellman-shapiro-iterates/blob/main/check_exponents.py) · [Checks](https://github.com/LetianCheng-Math/bellman-shapiro-iterates/blob/main/verify.py) |
| [Erdős–Kátai and the divisor function](https://github.com/LetianCheng-Math/erdos-katai-divisor-iterations) | Lean proof of the 1969 mean stopping time conjecture, interval moments and density result. The maximum is partially formalized | [PDF](https://github.com/LetianCheng-Math/erdos-katai-divisor-iterations/blob/main/divisor-iterations.pdf) · [Sources](https://github.com/LetianCheng-Math/erdos-katai-divisor-iterations/blob/main/NOTES.md) · [Review](https://github.com/LetianCheng-Math/erdos-katai-divisor-iterations/blob/main/AUDIT.md) · [Lean theorem](https://github.com/LetianCheng-Math/erdos-katai-divisor-iterations/blob/main/DivisorIterations/ErdosKatai.lean#L58) · [Build](https://github.com/LetianCheng-Math/erdos-katai-divisor-iterations/blob/main/LEAN.md) · [Verification](https://github.com/LetianCheng-Math/erdos-katai-divisor-iterations/blob/main/verification.txt) · [Checks](https://github.com/LetianCheng-Math/erdos-katai-divisor-iterations/blob/main/verify.py) |
| [Three shifted primes and a question of Sierpiński](https://github.com/LetianCheng-Math/three-shifted-primes) | Proposed three-prime representation of positive rationals using a recent prime comparison estimate | [PDF](https://github.com/LetianCheng-Math/three-shifted-primes/blob/main/three-shifted-primes.pdf) · [Dependencies](https://github.com/LetianCheng-Math/three-shifted-primes/blob/main/DEPENDENCIES.md) · [Checks](https://github.com/LetianCheng-Math/three-shifted-primes/blob/main/verify.py) |
| [Cilleruelo–Granville and Bombieri–Granville–Pintz](https://github.com/LetianCheng-Math/cilleruelo-granville-conjecture-10-lean) | Congruences in short intervals, extremal progressions and the sharp gap | [Squares](https://github.com/LetianCheng-Math/cilleruelo-granville-conjecture-10-lean/blob/main/paper/squares-in-arithmetic-progressions.pdf) · [Congruences](https://github.com/LetianCheng-Math/cilleruelo-granville-conjecture-10-lean/blob/main/paper/cyclotomic-polynomials-and-congruences.pdf) · [Lean guide](https://github.com/LetianCheng-Math/cilleruelo-granville-conjecture-10-lean/blob/main/LEAN.md) |
| [Squares in arithmetic progressions](https://github.com/LetianCheng-Math/squares-in-progressions-lean) | Short proof draft and a Lean theorem for polynomially bounded common differences | [PDF](https://github.com/LetianCheng-Math/squares-in-progressions-lean/blob/main/paper/Squares.pdf) · [Lean](https://github.com/LetianCheng-Math/squares-in-progressions-lean/blob/main/Squares/RootBounds.lean) |
| [Erdős’s squarefree problems](https://github.com/LetianCheng-Math/erdos-squarefree-lean) | Least representatives and first return times under the abc conjecture, with an unconditional upper bound | [Lean](https://github.com/LetianCheng-Math/erdos-squarefree-lean/blob/main/SquarefreeStandalone.lean) · [Checks](https://github.com/LetianCheng-Math/erdos-squarefree-lean/blob/main/verify.py) |
| [Highly abundant numbers](https://github.com/LetianCheng-Math/highly-abundant-numbers) | Prime powers and the 1944 questions of Alaoglu and Erdős | [PDF](https://github.com/LetianCheng-Math/highly-abundant-numbers/blob/main/highly-abundant.pdf) · [Certificate](https://github.com/LetianCheng-Math/highly-abundant-numbers/blob/main/verify_73080.py) |
| [Dilogarithm ranks](https://github.com/LetianCheng-Math/zagier-dilogarithm) | S-units in five imaginary quadratic fields | [PDF](https://github.com/LetianCheng-Math/zagier-dilogarithm/blob/main/paper.pdf) · [Rank calculator](https://github.com/LetianCheng-Math/zagier-dilogarithm/blob/main/ranks.py) |

## Diophantine equations

| Project | Focus | Read or verify |
| --- | --- | --- |
| [Scott–Styer for prime bases](https://github.com/LetianCheng-Math/scott-styer-prime-bases) | Conditional classification of the six exceptional triples | [PDF](https://github.com/LetianCheng-Math/scott-styer-prime-bases/blob/main/prime-bases.pdf) · [Checks](https://github.com/LetianCheng-Math/scott-styer-prime-bases/blob/main/check.py) |
| [Fermat’s equation over quadratic fields](https://github.com/LetianCheng-Math/fermat-quadratic-fields) | Proposed classification for exponents ≥ 4 via a spectral inequality proved in Lean | [PDF](https://github.com/LetianCheng-Math/fermat-quadratic-fields/blob/main/QuadraticFermat.pdf) · [Checks](https://github.com/LetianCheng-Math/fermat-quadratic-fields#reproduction) · [Lean input](https://github.com/LetianCheng-Math/fermat-quadratic-fields#external-theorem) |
| [Jeśmanowicz’s conjecture](https://github.com/LetianCheng-Math/jesmanowicz-lean) | Lean reduction for Pythagorean triples under three explicit hypotheses | [Lean](https://github.com/LetianCheng-Math/jesmanowicz-lean/blob/main/JesAudit.lean) · [Checks](https://github.com/LetianCheng-Math/jesmanowicz-lean/blob/main/recheck.sh) |

## Algebra and combinatorics

| Project | Focus | Read or verify |
| --- | --- | --- |
| [Schlickewei–Viola](https://github.com/LetianCheng-Math/schlickewei-viola) | A proposed degree-nine counterexample using generalized Vandermonde determinants | [PDF](https://github.com/LetianCheng-Math/schlickewei-viola/blob/main/paper.pdf) · [Checks](https://github.com/LetianCheng-Math/schlickewei-viola/blob/main/verify.py) |
| [Dynkin quiver Grassmannians](https://github.com/LetianCheng-Math/quiver-plucker-lean) | Plücker sections and a partial Lean formalization | [PDF](https://github.com/LetianCheng-Math/quiver-plucker-lean/blob/main/Quiver.pdf) · [Lean](https://github.com/LetianCheng-Math/quiver-plucker-lean/blob/main/Sections.lean) |
| [One induced edge in a tree](https://github.com/LetianCheng-Math/1-nearly-independent-tree-conjecture-lean) | Mean size of 1-nearly independent sets in trees | [Lean](https://github.com/LetianCheng-Math/1-nearly-independent-tree-conjecture-lean/blob/main/Tree.lean) |

## Complex analysis

| Project | Focus | Read or verify |
| --- | --- | --- |
| [Fermant’s principal star problem](https://github.com/LetianCheng-Math/fermant-scottish-book-189) | Proposed counterexample to Scottish Book Problem 189. The principal star can have arbitrarily small inradius even for polynomials on the unit disc | [PDF](https://github.com/LetianCheng-Math/fermant-scottish-book-189/blob/main/output/pdf/Fermant189.pdf) · [Source](https://github.com/LetianCheng-Math/fermant-scottish-book-189/blob/main/paper.tex) · [Prior work and checks](https://github.com/LetianCheng-Math/fermant-scottish-book-189/blob/main/SOURCES.md) |
| [Korevaar’s Laurent power problem](https://github.com/LetianCheng-Math/korevaar-laurent-powers) | Proposed solution of Hayman–Lingham 7.18. A weighted length criterion for infinite omissions on Jordan curves and an exact maximum in the finite case | [PDF](https://github.com/LetianCheng-Math/korevaar-laurent-powers/blob/main/output/pdf/paper.pdf) · [Proof audit](https://github.com/LetianCheng-Math/korevaar-laurent-powers/blob/main/AUDIT.md) · [Checks](https://github.com/LetianCheng-Math/korevaar-laurent-powers/blob/main/check.py) |
| [Growth of areally mean univalent functions](https://github.com/LetianCheng-Math/mean-univalent-growth) | Proposed sharp growth bound for Hayman–Lingham 6.24 and counterexample to the integral comparison asked about by Baernstein | [PDF](https://github.com/LetianCheng-Math/mean-univalent-growth/blob/main/output/pdf/paper.pdf) · [Arithmetic checks](https://github.com/LetianCheng-Math/mean-univalent-growth/blob/main/check.py) |
| [Nevanlinna’s two-value problem](https://github.com/LetianCheng-Math/nevanlinna-two-values) | Proposed sharp two-value and deficiency bounds near each positive integer, with prescribed lower and upper orders | [PDF](https://github.com/LetianCheng-Math/nevanlinna-two-values/blob/main/output/pdf/nevanlinna.pdf) · [Exact checks](https://github.com/LetianCheng-Math/nevanlinna-two-values/blob/main/exact_checks.py) |

## Harmonic analysis

| Project | Focus | Read or verify |
| --- | --- | --- |
| [The measurable Steinhaus tiling problem in the plane](https://github.com/LetianCheng-Math/steinhaus-plane) | Revised proof proposal for nonexistence of a measurable tile, with the single-annulus pairing and an explicit block estimate in Proposition 2 | [PDF, 15 pages](https://github.com/LetianCheng-Math/steinhaus-plane/blob/main/output/pdf/paper.pdf) · [Proof audit](https://github.com/LetianCheng-Math/steinhaus-plane/blob/main/AUDIT.md) · [Checks](https://github.com/LetianCheng-Math/steinhaus-plane/blob/main/check.py) |
| [Steinhaus’s second question on periodic functions](https://github.com/LetianCheng-Math/steinhaus-scottish-book-162) | A three-valued counterexample to Scottish Book Problem 162 in Lean. The paper classifies the possible cluster sets and gives trigonometric polynomials with prescribed upper and lower limits | [PDF](https://github.com/LetianCheng-Math/steinhaus-scottish-book-162/blob/main/paper.pdf) · [Lean proof](https://github.com/LetianCheng-Math/steinhaus-scottish-book-162/blob/main/Steinhaus162.lean) · [Sources and scope](https://github.com/LetianCheng-Math/steinhaus-scottish-book-162/blob/main/NOTES.md) |
| [Delsarte’s two-radius theorem](https://github.com/LetianCheng-Math/delsarte-two-radius) | Proposed removal of exceptional ratios for spherical and ball means in every dimension ≥ 2, with a sharp threshold for equal-modulus multipliers | [PDF](https://github.com/LetianCheng-Math/delsarte-two-radius/blob/main/paper.pdf) · [Exact checks](https://github.com/LetianCheng-Math/delsarte-two-radius/blob/main/verify.py) |

## Functional analysis

| Project | Focus | Read or verify |
| --- | --- | --- |
| [Chebyshev sets in Banach spaces](https://github.com/LetianCheng-Math/chebyshev-banach) | Proposed construction in every infinite-dimensional reflexive strictly convex real Banach space and a classification of spaces where Chebyshev sets coincide with nonempty closed convex sets | [PDF](https://github.com/LetianCheng-Math/chebyshev-banach/blob/main/output/pdf/paper.pdf) · [Proof audit](https://github.com/LetianCheng-Math/chebyshev-banach/blob/main/AUDIT.md) · [Checks](https://github.com/LetianCheng-Math/chebyshev-banach/blob/main/check.py) |

## Convex geometry

| Project | Focus | Read or verify |
| --- | --- | --- |
| [Borsuk partitions in four dimensions](https://github.com/LetianCheng-Math/borsuk-four-small-radius) | Partial result. Five parts for squared circumradius at most 0.30936 times squared diameter, and a limitation of the three-phase argument | [PDF](https://github.com/LetianCheng-Math/borsuk-four-small-radius/blob/main/output/pdf/paper.pdf) · [Verifier](https://github.com/LetianCheng-Math/borsuk-four-small-radius/blob/main/verify.cpp) · [Nine-point example](https://github.com/LetianCheng-Math/borsuk-four-small-radius/blob/main/obstruction.py) |
| [Auerbach’s plane sections problem](https://github.com/LetianCheng-Math/auerbach-scottish-book-84) | Lean proof of Scottish Book Problem 84 on projectively equivalent plane sections, with a theorem for orthogonal projections | [PDF](https://github.com/LetianCheng-Math/auerbach-scottish-book-84/blob/main/output/pdf/paper.pdf) · [Proof notes](https://github.com/LetianCheng-Math/auerbach-scottish-book-84/blob/main/NOTES.md) · [Lean proof](https://github.com/LetianCheng-Math/auerbach-scottish-book-84/blob/main/Auerbach/Ambient.lean) · [Verification guide](https://github.com/LetianCheng-Math/auerbach-scottish-book-84/blob/main/LEAN.md) |

## Topology and dynamics

| Project | Focus | Read or verify |
| --- | --- | --- |
| [Choquet’s boundary diameter problem](https://github.com/LetianCheng-Math/choquet-new-scottish-book-4) | Lean-checked counterexample to New Scottish Book Problem 4 (1946), equality with Hausdorff measure on rectifiable sets in spaces of bounded turning, and the full range of cost ratios in a geodesic class | [PDF](https://github.com/LetianCheng-Math/choquet-new-scottish-book-4/blob/main/paper.pdf) · [Lean proof](https://github.com/LetianCheng-Math/choquet-new-scottish-book-4/blob/main/Choquet4.lean) · [Scope and checks](https://github.com/LetianCheng-Math/choquet-new-scottish-book-4/blob/main/NOTES.md) |
| [Ruziewicz’s problem on infinite chains](https://github.com/LetianCheng-Math/ruziewicz-scottish-book-58b) | Proposed ZFC solution to Scottish Book Problem 58(b). A two-step chain and an infinite sequence of immediate successors start at the same Fréchet dimension type and share an upper bound | [PDF](https://github.com/LetianCheng-Math/ruziewicz-scottish-book-58b/blob/main/paper.pdf) · [Proof audit](https://github.com/LetianCheng-Math/ruziewicz-scottish-book-58b/blob/main/NOTES.md) · [Finite checks](https://github.com/LetianCheng-Math/ruziewicz-scottish-book-58b/blob/main/verify.py) |
| [Banach’s automatic continuity problem](https://github.com/LetianCheng-Math/banach-scottish-book-45) | Scottish Book Problem 45. A Lean-checked counterexample on a nonseparable complete metric group. The pointwise product of four endomorphisms is of Baire class one and discontinuous | [PDF](https://github.com/LetianCheng-Math/banach-scottish-book-45/blob/main/paper.pdf) · [Lean proof](https://github.com/LetianCheng-Math/banach-scottish-book-45/blob/main/Banach45.lean) · [Scope and checks](https://github.com/LetianCheng-Math/banach-scottish-book-45/blob/main/NOTES.md) |
| [Schreier and Ulam on smooth generators](https://github.com/LetianCheng-Math/schreier-ulam-scottish-book-98) | Proposed solution to the first question of Scottish Book Problem 98. Two smooth maps suffice for uniform approximation on every closed ball | [PDF](https://github.com/LetianCheng-Math/schreier-ulam-scottish-book-98/blob/main/output/pdf/paper.pdf) · [Sources and search record](https://github.com/LetianCheng-Math/schreier-ulam-scottish-book-98/tree/main/literature) |
| [Ulam’s greedy extension problem](https://github.com/LetianCheng-Math/ulam-scottish-book-165) | Proposed counterexamples from extendable initial data on balls and spheres in every positive dimension, with a polynomial lower bound on the cost | [PDF](https://github.com/LetianCheng-Math/ulam-scottish-book-165/blob/main/output/pdf/Ulam165.pdf) · [Source](https://github.com/LetianCheng-Math/ulam-scottish-book-165/blob/main/paper.tex) · [Prior work and checks](https://github.com/LetianCheng-Math/ulam-scottish-book-165/blob/main/SOURCES.md) |
| [Ulam’s problem on function stabilizers](https://github.com/LetianCheng-Math/ulam-scottish-book-166) | Proposed solution to Scottish Book Problem 166. A single function distinguishes a connected positive-dimensional manifold from every other connected manifold up to homeomorphism | [PDF](https://github.com/LetianCheng-Math/ulam-scottish-book-166/blob/main/paper.pdf) · [Proof notes](https://github.com/LetianCheng-Math/ulam-scottish-book-166/blob/main/NOTES.md) |
| [Ward’s surface parametrization problem](https://github.com/LetianCheng-Math/ward-scottish-book-156) | Proposed counterexample to Scottish Book Problem 156 (1937) and a sharp Osgood condition on the variation of tangent planes that guarantees regular coordinates | [PDF](https://github.com/LetianCheng-Math/ward-scottish-book-156/blob/main/paper.pdf) · [Proof notes](https://github.com/LetianCheng-Math/ward-scottish-book-156/blob/main/NOTES.md) |

## Download the collection

Clone the repository with its Git submodules to get the recorded versions of all projects.

```sh
git clone --recurse-submodules https://github.com/CCCLTRAY/math-proofs.git
```

If you already cloned the collection, run `git submodule update --init --recursive` inside it. Each project keeps its own Git history, build instructions and dependencies.
