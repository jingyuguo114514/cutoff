# 001 · 1D CKG · Noncommuting

*Curated by* Li Gao · Jingyu Guo · Sihao Wang

[Proof guide · 2 pages](001-1d-ckg-proof-guide.pdf) · [Full proof · Raw draft · 33 pages](001-1d-ckg-raw-draft.pdf) · [All projects](../README.md)

## Main result

On paths and cycles, the Gaussian and shifted-Metropolis CKG samplers exhibit cutoff at every fixed positive inverse temperature. The local terms may fail to commute and may vary with the system size. The window bounds hold for every $N\ge 2$.

Write $d_N(t)$ for the worst-case trace distance to the Gibbs state over all physical initial states, $t_N(\epsilon)$ for its first crossing of $\epsilon$, and $m_N=t_N(1/2)$. For fixed $0 < \epsilon < 1/2$,

$$
m_N=\Theta(\log N),\qquad
0 \lt c_{\epsilon} \le t_N(\epsilon) - t_N(1-\epsilon) \le C_{\epsilon} \lt \infty.
$$

## Where to find the argument

| In the proof | Page |
| --- | ---: |
| Theorem 1.1 · Main result | 3 |
| (I) · Distance at logarithmic time | 4 |
| (II) · Entropy one unit before the threshold | 27 |
| (III) · Temporal regularity | 30 |
| Proof of Theorem 1.1 | 31 |

Download both PDFs into the same directory to use the guide's page links in a compatible PDF reader. In a browser, use the printed page numbers.

## LaTeX sources

[Guide](001-1d-ckg-proof-guide.tex) · [Proof](001-1d-ckg-raw-draft.tex)

Run the following commands in this directory with Tectonic installed.

```sh
tectonic 001-1d-ckg-raw-draft.tex
tectonic 001-1d-ckg-proof-guide.tex
```

**AI statement.** The authors used GPT-6.1 in this work. The manuscript also acknowledges the Danus system.

## Lean 4

[ZIP · 100 modules](001-1d-ckg-lean.zip) · [Theorem signatures and axiom audit](Lean-audit.txt)

The main entry point is `CKGCutoff.Article.main`. The formal result uses explicit mathematical inputs. Applications must supply the following data.

Finite-dimensional background, locality and literature inputs including GGW mixing.

Extract the archive and open `001-1d-ckg/Lean/`. The archive contains the sources, a dependency manifest, a theorem index, build records and an audit driver. The manifest pins dependency revisions. Lake retrieves the packages separately.

```sh
lake exe cache get
lake build
lake env lean Audit.lean
```

The default targets passed an incremental build with Lean 4.19.0. The audit covered all 100 local proof modules. Its axiom check does not discharge the hypotheses shown in the signatures.

Archive SHA-256 | `7e05bfbd35e3ce33a4e8260261a81901ef2d5295e8558f4891e67f8431ae2dab`
