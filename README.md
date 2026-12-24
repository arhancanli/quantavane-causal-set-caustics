# Light-cone cusps and the continuum limit of the causal set d'Alembertian in four dimensions

**Arhan Canli** (Quantavane). Preprint, version 1.3, 24 December 2026: [`paper/main.pdf`](paper/main.pdf). Not peer reviewed, and not checked by anybody outside the project. The proofs are not formalized in a proof assistant.

In causal set theory spacetime is a discrete partial order. Benincasa and Dowker (2010) gave a discrete d'Alembertian and an action for four dimensions. For the average over random sprinklings of density ρ, Belenchia, Benincasa and Dowker ([arXiv:1510.04656](https://arxiv.org/abs/1510.04656)) proved that the d'Alembertian tends to □ - R/2 when every point of the past light cone, inside the support of the field, lies on a single null geodesic. This paper studies what happens when that hypothesis fails.

## Results
1. **Theorem 1.** In an explicit globally hyperbolic spacetime with R = 0, a gravitational wave that acts as a lens, the mean of the d'Alembertian at a point x grows like ρ^(3/14), with a positive constant, for a field supported near a cusp of the past light cone of x. The field vanishes near x, so the expected limit is 0.
2. **Theorem 2.** There are globally hyperbolic vacuum regions of finite volume in d = 4 for which the mean causal set action has no finite limit.

So the conjecture that the mean action tends to the Einstein-Hilbert action plus a joint term, as written in [arXiv:2007.13206](https://arxiv.org/abs/2007.13206) and [arXiv:2501.00139](https://arxiv.org/abs/2501.00139) for every globally hyperbolic spacetime of finite volume, fails in d = 4. Some further hypothesis is needed. In a second paper, [The continuum limit of the four-dimensional causal set action in regions without null conjugate points](https://github.com/arhancanli/quantavane-causal-set-continuum-limit), we prove that the absence of null conjugate points is sufficient: for the d'Alembertian, and for the action of a class of regions with a regular joint. Benincasa's thesis (2013), the source of the conjecture, states it for a normal neighbourhood and leaves the general case open. The theorem of 1510.04656 assumes that there are no such points, and its authors warn that the mean action may differ from the Einstein-Hilbert action for regions that are large on the scale of the curvature.

## The idea
The operator compares a point x with points close to its past light cone, most of them far away. The four coefficients 1, -9, 16, -8 are chosen so that these contributions cancel in the mean. A stratum of the cone contributes a power ρ^(3/2 - z) times Γ(z)P(z), where P(z) = -(4/3)(z - 1/2)(z - 1)(z - 3/2). Smooth points of the cone have z = 1/2, crossings of two sheets z = 1, crossings of three sheets z = 3/2: all are zeros of P. A cusp has z = 9/7, between two zeros. P(9/7) = 22/343, and 3/2 - 9/7 = 3/14.

## What it does not say
- It does not say that causal set theory is wrong. It concerns the mean over sprinklings, for one family of operators and its action, at a caustic.
- For regions smaller than the distance to the first caustic nothing changes.
- One explicit spacetime is treated, not all. The regions of Theorem 2 are vacuum. The full metric of Theorem 1 is Ricci flat only near its axis; in an outer shell the null energy condition fails.
- Theorem 2 holds for a dense set of cuts of a causal interval. It says that the mean action is unbounded along some sequence of densities; it gives no rate and no sign for a single region. For whole causal intervals a rate and a sign are proved in the later paper [causal-set-action-at-cusps](https://github.com/arhancanli/quantavane-causal-set-action-at-cusps) (Theorem 1 and Corollary 2 there): for almost all pairs of end points in an open set, in a vacuum region of the same spacetime, the mean action tends to -∞ like -ρ^(3/14).
- Here nothing is proved about spacetimes without cusps. The [second paper](https://github.com/arhancanli/quantavane-causal-set-continuum-limit) does this in d = 4: for the d'Alembertian if no point of the light cone in the support of the field is conjugate to its vertex, and for the action of compact regions between two ends, each a point or a spacelike Cauchy hypersurface, if there are no null conjugate pairs, no null geodesic joins two end points, and the joint is regular. The truncated intervals of Theorem 2 are not of that form.
- Nothing is proved here about fluctuations or about single causal sets. For smeared operators a later paper, [causal-set-stability-at-cusps](https://github.com/arhancanli/quantavane-causal-set-stability-at-cusps), proves the law at cusps in mean square on a single sprinkling, if the nonlocality length tends to zero slowly enough (Theorem 6 there).
- The statements on other dimensions and on the size of the term for smeared operators are remarks made by hand, and are marked as such. The operator with five layers in Remark 1 has the limit □ - R/2 also at simple cusps, but it has exponentially growing solutions in flat space; both are proved in the [later paper](https://github.com/arhancanli/quantavane-causal-set-stability-at-cusps) (Theorem 2 and Corollary 3 there). That no operator with five layers is stable is a theorem of Y. Umemoto ([zenodo.24748879](https://doi.org/10.5281/zenodo.24748879)).

## Earlier work
For the action, a failure of the conjecture at null conjugate points was found before us. The public repository [q5m-ai/causal-sets](https://github.com/q5m-ai/causal-sets) has a written proof ([pull request 164](https://github.com/q5m-ai/causal-sets/pull/164), 13 October 2026, branch `issue-81-general-coverage`) that in one explicit spacetime with R = 0 the mean action of a slab with empty joint behaves like -D ρ^(3/14) with D > 0. We did not know it when version 1.0 was written; we have read the statement and not checked the proof. We know of no earlier proof for the d'Alembertian itself or for vacuum regions, but the search is not complete. That caustics are the open difficulty was said before, by Belenchia, Benincasa and Dowker and in the review of S. Surya ([arXiv:1903.11544](https://arxiv.org/abs/1903.11544), Section 4.5). T. G. Hamilton ([zenodo.23851815](https://doi.org/10.5281/zenodo.23851815), 1 November 2026) computed the leading volume of thin intervals in small curved diamonds (equation (17) and Lemma B) and found that the relevant constant vanishes for these kernels; what happens at caustics is named there as open. The public repository [q5m-ai/causal-sets](https://github.com/q5m-ai/causal-sets) (September to November 2026) has a Lean proof of the conjectured limit of the action in d = 4 for flat regions with two spacelike faces, which we have read and not compiled, and on the branch `issue-81-general-coverage` written proofs for several classes of curved metrics and the counterexample named above. A record by Z. He (doi 10.5281/zenodo.25036622, 10 December 2026, deleted by Zenodo on 18 December 2026) names caustics as a case that needs separate results; we know only its abstract. M. Boguñá and D. Krioukov ([arXiv:2506.18745](https://arxiv.org/abs/2506.18745)) show another divergence, for fields without compact support in flat space. Section 9 of the paper lists the places that were searched and those that were not. If you know other earlier work, please open an issue and it will be credited.

## Versions
- **1.3** (24 December 2026): pointer to [causal-set-action-at-cusps](https://github.com/arhancanli/quantavane-causal-set-action-at-cusps) for whole causal intervals. The theorems, the proofs and the programs are unchanged.
- **1.2** (24 December 2026): Remarks 1, 3 and 4 and two items of this page now say what has been proved since in [causal-set-stability-at-cusps](https://github.com/arhancanli/quantavane-causal-set-stability-at-cusps). The theorems, the proofs and the programs are unchanged.
- **1.1** (24 December 2026): the earlier counterexample for the action in q5m-ai/causal-sets is credited.
- **1.0** (24 December 2026): first version.

## What a reader should check
The proofs are by hand, except for the sign of one constant J. The central step is Lemma 7, the expansion of the volume of a causal interval near a cusp, uniform up to the ends of the interval. The sign of J rests on `certJ.py`, which encloses J in [0.82, 3.88] with interval arithmetic in double precision. Its intervals are widened by a relative 1e-13 after each operation, and this assumes that the power, square root and arcsine functions of numpy have a relative error below 5e-14.

## Programs
Tested with Python 3.12: `pip install numpy==2.5.4`. Each program needs about two seconds or less on one core and ends with a line that begins with `RESULT`.

| Program | What it does | Control, must give the opposite answer |
|---|---|---|
| `certJ.py` | J in [0.82, 3.88], interval arithmetic; the only program a theorem depends on | `certJ.py coarse`: the interval contains 0 |
| `exact.py` | the polynomial P, the five layers, the exponents, one Jacobian, in rational arithmetic | `exact.py wrong`: one changed coefficient |
| `valueJ.py` | J = 2.3659 from two sections, floating point | `valueJ.py 1.2`: for another exponent the sections disagree |
| `directI.py` | the constant I = 0.0195 without finite parts, floating point | `directI.py five`: the constant is 0 |
| `volume.py` | the volume near a cusp by brute force, against Lemma 7, floating point | `volume.py wrong`: a wrong factor |
| `endtoend.py 1e8` | Theorem 1 with true interval volumes at one density, floating point; noise a few per cent | `endtoend.py 1e8 five`: the leading term is absent |

`run_and_check.sh` runs a program and requires the expected RESULT line in its output. The workflow `Checks` runs everything.

## Use of AI
Artificial intelligence was used for assistance: in finding and writing the proofs, in the programs, in the literature search, in the internal checks and in the text. The author takes responsibility for the content.

## Licence
Copyright (c) 2026 Arhan Canli (Quantavane). Text: CC BY 4.0 (`LICENSE`). Programs: MIT (`LICENSE-CODE`).
