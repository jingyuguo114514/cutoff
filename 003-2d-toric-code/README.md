# 003 · 2D Davies · Toric code

*Curated by* Li Gao · Jingyu Guo · et al.

[Proof guide · 2 pages](003-2d-toric-code-proof-guide.pdf) · [Full proof · Raw draft · 26 pages](003-2d-toric-code-raw-draft.pdf) · [All projects](../README.md)

## Main result

The rectangular toric code with local $X$ and $Z$ Davies couplings exhibits cutoff at every fixed positive inverse temperature. Here $N$ counts retained edge qubits. The bounds are uniform over the side lengths and the boundary modifications specified in Section 1.1.

Write $d_N(t)$ for the worst-case trace distance to the Gibbs state over all physical initial states, $t_N(\epsilon)$ for its first crossing of $\epsilon$, and $m_N=t_N(1/2)$. For fixed $0 < \epsilon < 1/2$,

$$
m_N=\Theta(\log N),\qquad
0 \lt c_{\epsilon} \le t_N(\epsilon) - t_N(1-\epsilon) \le C_{\epsilon} \lt \infty.
$$

## Where to find the argument

| In the proof | Page |
| --- | ---: |
| Theorem 1.1 · Main result | 2 |
| (I) · Distance at logarithmic time | 3 |
| (II) · Entropy one unit before the threshold | 20 |
| (III) · Temporal regularity | 24 |
| Proof of Theorem 1.1 | 25 |

Download both PDFs into the same directory to use the guide's page links in a compatible PDF reader. In a browser, use the printed page numbers.

## LaTeX sources

[Guide](003-2d-toric-code-proof-guide.tex) · [Proof](003-2d-toric-code-raw-draft.tex)

Run the following commands in this directory with Tectonic installed.

```sh
tectonic 003-2d-toric-code-raw-draft.tex
tectonic 003-2d-toric-code-proof-guide.tex
```

**AI statement.** The authors used GPT-6.2 Sol in this work.

## Lean 4

[ZIP · 195 modules](003-2d-toric-code-lean.zip) · [Theorem signatures and axiom audit](Lean-audit.txt)

The main entry point is `Cutoff.Toric.Main.cutoff`. The formal result uses explicit mathematical inputs. Applications must supply the following data.

CSS and bath data, regional and closed-patch coordinates, tensor and entropy inequalities.

Extract the archive and open `003-2d-toric-code/Lean/`. The archive contains the sources, a dependency manifest, a theorem index, build records and an audit driver. The manifest pins dependency revisions. Lake retrieves the packages separately.

```sh
lake exe cache get
lake build
lake env lean Audit.lean
```

The default targets passed an incremental build with Lean 4.19.0. The audit covered all 195 local proof modules. Its axiom check does not discharge the hypotheses shown in the signatures.

Archive SHA-256 | `3e96c2c23a796fa7ad9f14404bbb49540fac272efea1fc61cbf1a3316cbb5f73`
