# Four-Dimensional Blaschke–Lebesgue Problem — Computational Supplements

How small can the volume of a convex body of constant width be in $\mathbb R^4$?
This repository provides code, data, and computational certificates for two preprints by Hangang Wang. The preprints normalize volumes to width one.

## Papers and computational supplements

| Preprint | Supplement |
|---|---|
| [Volume Computation and Comparison for Four-Dimensional Bodies of Constant Width, v2](https://hexagonmath.org/2610.00561v2) | [Code and data](manuscript1/) for comparing explicit bodies. See the [certificate map](manuscript1/CERTIFICATES.md) for the scope of each check. |
| [Symmetric Volume Descent from U4 and a Four-Dimensional Lower Bound, v2](https://hexagonmath.org/2610.00650v2) | [Exact-arithmetic scripts](manuscript2/lower_bound_checks/) for the numerical constants in Section 5. The preprint gives the analytic arguments. |

## Quick checks

From the repository root, run the following with Python 3.

```text
python manuscript1/reproduce.py quick
python manuscript2/lower_bound_checks/verify_analytic_lower_bounds.py
```

The first checks saved files and arithmetic. The second recomputes the
rational enclosures for the three constants in Section 5 of the descent
preprint. The [reproduction guide](docs/manuscript_supplements.md) gives
dependencies, commands, and the scope of the checks. The
[production and replay audit](manuscript1/docs/U4_S_RETURN_AUDIT.md)
documents the separate calculation that certifies $0.221836$ as the
six-decimal rounded volume of $U_4^{(1)}$.

## Original volume certificates

The original certificates separate $U_4^{(1)}$ and the raised Meissner
body $K_{\mathrm{RM}}$ at the rational threshold $4437/20000$.

```text
Vol_4(U4^(1)) <= 0.22183829946417434497071609358086433207758599642028
             <  0.22185
             <  Vol_4(K_RM)
```

The [$U_4$ enclosure](u4/README.md) uses Arb ball arithmetic. The
[raised Meissner certificate](raised_meissner/README.md) uses exact
integer and rational arithmetic. The [raised $U_3$ calculation](raised_u3/)
is also available. See the [verification scope](docs/trust_boundaries.md)
for the role of each numerical method.

The two large inputs to the original raised Meissner verifier are archived
on [Zenodo](https://doi.org/10.5281/zenodo.22245760). The
[data README](raised_meissner/data/README.md) gives the version-specific
DOI and file hashes. The supplement in [manuscript1](manuscript1/)
includes its own compact inputs.

## Citation

Cite the relevant preprint and identify the repository revision used for
the computation. See [CITATION.cff](CITATION.cff). The
[original comparison snapshot](https://github.com/WangHangang/4d-blaschke-lebesgue/tree/7700161bcf3db3eb6fa8bdc164566b90263c58ae)
is available at its recorded commit.

Most of this work was completed during a Mitacs internship under the
supervision of Andriy Prymak. The author thanks Mitacs for its support
and Andriy Prymak for his guidance.
