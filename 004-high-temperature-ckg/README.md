# 004 · Higher-dimensional CKG · High temperature, noncommuting

*Curated by* Li Gao · Jingyu Guo · et al.

[Proof guide · 2 pages](004-high-temperature-ckg-proof-guide.pdf) · [Full proof · Raw draft · 51 pages](004-high-temperature-ckg-raw-draft.pdf) · [All projects](../README.md)

## Main result

For $D\ge 2$, the Gaussian CKG sampler exhibits cutoff on rectangular boxes when $\beta J_0\le\theta_0(D,d,r_0)$. The interactions may fail to commute. The temperature threshold is independent of the accuracy, and the window bounds hold for every $N\ge 1$.

Write $d_N(t)$ for the worst-case trace distance to the Gibbs state over all physical initial states, $t_N(\epsilon)$ for its first crossing of $\epsilon$, and $m_N=t_N(1/2)$. For fixed $0 < \epsilon < 1/2$,

$$
m_N=\Theta(\log N),\qquad
0 \lt c_{\epsilon} \le t_N(\epsilon) - t_N(1-\epsilon) \le C_{\epsilon} \lt \infty.
$$

## Where to find the argument

| In the proof | Page |
| --- | ---: |
| Theorem 1.1 · Main result | 2 |
| (I) · Distance at logarithmic time | 20 |
| (II) · Entropy one unit before the threshold | 47 |
| (III) · Temporal regularity | 47 |
| Proof of Theorem 1.1 | 48 |

Download both PDFs into the same directory to use the guide's page links in a compatible PDF reader. In a browser, use the printed page numbers.

## LaTeX sources

[Guide](004-high-temperature-ckg-proof-guide.tex) · [Proof](004-high-temperature-ckg-raw-draft.tex)

Run the following commands in this directory with Tectonic installed.

```sh
tectonic 004-high-temperature-ckg-raw-draft.tex
tectonic 004-high-temperature-ckg-proof-guide.tex
```

**AI statement.** The original research run used Pharos with GPT-6.1 Sol. GPT-6.2 Sol was used in manuscript preparation.
