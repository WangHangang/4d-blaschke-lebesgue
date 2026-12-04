# Four-Dimensional Blaschke–Lebesgue Problem — Computational Supplements

How small can the volume of a convex body of constant width be in $\mathbb R^4$?
This repository provides code, data, and computational certificates for two preprints by Hangang Wang. The preprints normalize volumes to width one.

## Papers and computational supplements

| Preprint | Supplement | Fixed version |
|---|---|---|
| [Volume Computation and Comparison for Four-Dimensional Bodies of Constant Width, v2](https://hexagonmath.org/2610.00561v2) | [Code and data](manuscript1/) for comparing explicit bodies. See the [certificate map](manuscript1/CERTIFICATES.md) for the scope of each check. | [`02dbab2`](https://github.com/WangHangang/4d-blaschke-lebesgue/tree/02dbab220d59791e72e11795939a14954ea6002a/manuscript1) |
| [Symmetric Volume Descent from U4 and a Four-Dimensional Lower Bound, v2](https://hexagonmath.org/2610.00650v2) | [Exact-arithmetic scripts](manuscript2/lower_bound_checks/) for the numerical constants in Section 5. The preprint gives the analytic arguments. | [`8db06f5`](https://github.com/WangHangang/4d-blaschke-lebesgue/tree/8db06f5bd825cbb705b819fc12bf99302e0c4a49/manuscript2/lower_bound_checks) |

## Reproduce the checks

Run these commands with Python 3 from the repository root.

| Preprint | Command | What it checks |
|---|---|---|
| Volume computation and comparison | `python manuscript1/reproduce.py quick` | Checks packaged files and stored arithmetic. See the [certificate map](manuscript1/CERTIFICATES.md) for the claims and evidence. |
| Symmetric descent and lower bound, v2 | `python manuscript2/lower_bound_checks/verify_analytic_lower_bounds.py` | Recomputes the three rational enclosures for Section 5 using the Python standard library. |

The [reproduction guide](docs/manuscript_supplements.md) lists dependencies and commands for longer runs. The [production and replay audit](manuscript1/docs/U4_S_RETURN_AUDIT.md) documents the separate six-decimal certificate for $U_4^{(1)}$.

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

## Reuse and licensing

| Material | Where to check reuse terms |
|---|---|
| Repository software and associated documentation | See the [root MIT license](LICENSE) and any notices specific to the material. |
| Supplement code, archived records, data, and third-party material | See [Manuscript 1 notices](manuscript1/LICENSE.md), [Manuscript 2 notices](manuscript2/LICENSE.md), and the original file or dataset notices. Contact the author where terms are unspecified. |
| Preprints and separately hosted datasets | Check the terms on the corresponding publication or dataset record. |
| Standalone research note | See [the note's source](research/bl4/curvature-saturation/curvature-saturation.tex) for attribution. Contact the author about reuse if terms are unspecified. |

## Citation

Cite the relevant preprint and identify the repository revision used for
the computation. See [CITATION.cff](CITATION.cff). The
[original comparison snapshot](https://github.com/WangHangang/4d-blaschke-lebesgue/tree/7700161bcf3db3eb6fa8bdc164566b90263c58ae)
is available at its recorded commit.

Most of this work was completed during a Mitacs internship under the
supervision of Andriy Prymak. The author thanks Mitacs for its support
and Andriy Prymak for his guidance.
