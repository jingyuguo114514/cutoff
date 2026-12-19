# 002 · 1D Davies · Commuting

*Curated by* Jingyu Guo · Sihao Wang

[Proof guide · 2 pages](002-1d-davies-proof-guide.pdf) · [Full proof · Raw draft · 31 pages](002-1d-davies-raw-draft.pdf) · [All projects](../README.md)

## Main result

The Davies sampler for open restrictions of a fixed commuting interaction on the line exhibits cutoff at every fixed positive inverse temperature. The window bounds hold for every $N\ge 2$. Adding the Hamiltonian evolution preserves the distance profile.

Write $d_N(t)$ for the worst-case trace distance to the Gibbs state over all physical initial states, $t_N(\epsilon)$ for its first crossing of $\epsilon$, and $m_N=t_N(1/2)$. For fixed $0 < \epsilon < 1/2$,

$$
m_N=\Theta(\log N),\qquad
0 \lt c_{\epsilon} \le t_N(\epsilon) - t_N(1-\epsilon) \le C_{\epsilon} \lt \infty.
$$

## Where to find the argument

| In the proof | Page |
| --- | ---: |
| Theorem 1.1 · Main result | 2 |
| (I) · Distance at logarithmic time | 4 |
| (II) · Entropy one unit before the threshold | 28 |
| (III) · Temporal regularity | 29 |
| Proof of Theorem 1.1 | 30 |

Download both PDFs into the same directory to use the guide's page links in a compatible PDF reader. In a browser, use the printed page numbers.

## LaTeX sources

[Guide](002-1d-davies-proof-guide.tex) · [Proof](002-1d-davies-raw-draft.tex)

Run the following commands in this directory with Tectonic installed.

```sh
tectonic 002-1d-davies-raw-draft.tex
tectonic 002-1d-davies-proof-guide.tex
```

**AI statement.** The authors used GPT-6.1 in this work.

## Lean 4

[ZIP · 132 modules](002-1d-davies-lean.zip) · [Theorem signatures and axiom audit](Lean-audit.txt)

The main entry point is `Cutoff.Davies.Hamiltonian.cutoff`. The formal result uses explicit mathematical inputs. Applications must supply the following data.

A commuting family, analytic inputs, common entropy decay and Pinsker bounds.

Extract the archive and open `002-1d-davies/Lean/`. The archive contains the sources, a dependency manifest, a theorem index, build records and an audit driver. The manifest pins dependency revisions. Lake retrieves the packages separately.

```sh
lake exe cache get
lake build
lake env lean Audit.lean
```

The default targets passed an incremental build with Lean 4.19.0. The audit covered all 132 local proof modules. Its axiom check does not discharge the hypotheses shown in the signatures.

Archive SHA-256 | `837c83b6edc4129b321f3248f4953cd6de9d254617183c97c0b793b8005198dd`
