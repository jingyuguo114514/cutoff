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
