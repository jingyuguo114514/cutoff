# 003 · 2D Davies · Toric code

Li Gao · *Curated by* Jingyu Guo · Cambyse Rouzé · Sebastian Stengele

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
