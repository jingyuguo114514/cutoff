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
