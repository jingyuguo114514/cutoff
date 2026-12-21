# Trace-distance cutoff for quantum Gibbs samplers

Four results on the time it takes a quantum spin system to approach thermal equilibrium. Each project contains a full proof, a two-page guide and both LaTeX sources. The numbering follows the order in which the results were obtained.

| Project | Authors | Guide | Proof | Lean 4 |
| --- | --- | --- | --- | --- |
| [001 · 1D CKG · Noncommuting](001-1d-ckg/) | *Curated by* Li Gao · Jingyu Guo · Sihao Wang | [2 pp.](001-1d-ckg/001-1d-ckg-proof-guide.pdf) | [Raw draft · 33 pp.](001-1d-ckg/001-1d-ckg-raw-draft.pdf) | [ZIP](001-1d-ckg/001-1d-ckg-lean.zip) · [Audit](001-1d-ckg/Lean-audit.txt) |
| [002 · 1D Davies · Commuting](002-1d-davies/) | *Curated by* Jingyu Guo · Sihao Wang | [2 pp.](002-1d-davies/002-1d-davies-proof-guide.pdf) | [Raw draft · 31 pp.](002-1d-davies/002-1d-davies-raw-draft.pdf) | [ZIP](002-1d-davies/002-1d-davies-lean.zip) · [Audit](002-1d-davies/Lean-audit.txt) |
| [003 · 2D Davies · Toric code](003-2d-toric-code/) | *Curated by* Li Gao · Jingyu Guo · et al. | [2 pp.](003-2d-toric-code/003-2d-toric-code-proof-guide.pdf) | [Raw draft · 26 pp.](003-2d-toric-code/003-2d-toric-code-raw-draft.pdf) | [ZIP](003-2d-toric-code/003-2d-toric-code-lean.zip) · [Audit](003-2d-toric-code/Lean-audit.txt) |
| [004 · Higher-dimensional CKG · High temperature, noncommuting](004-high-temperature-ckg/) | *Curated by* Li Gao · Jingyu Guo · et al. | [2 pp.](004-high-temperature-ckg/004-high-temperature-ckg-proof-guide.pdf) | [Raw draft · 51 pp.](004-high-temperature-ckg/004-high-temperature-ckg-raw-draft.pdf) | [ZIP](004-high-temperature-ckg/004-high-temperature-ckg-lean.zip) · [Audit](004-high-temperature-ckg/Lean-audit.txt) |

## Common result

Write $d_N(t)$ for the worst-case trace distance to the Gibbs state over all physical initial states, $t_N(\epsilon)$ for its first crossing of $\epsilon$, and $m_N=t_N(1/2)$. For fixed $0 < \epsilon < 1/2$,

$$
m_N=\Theta(\log N),\qquad
0 \lt c_{\epsilon} \le t_N(\epsilon) - t_N(1-\epsilon) \le C_{\epsilon} \lt \infty.
$$

For each fixed $0 < \delta < 1$, the distance at $(1-\delta)m_N$ tends to one and the distance at $(1+\delta)m_N$ tends to zero. The model assumptions and the range of volumes are stated separately in each project.

## Reading the proofs

Each guide gives the main result and three estimates on its first page. The second page shows how the estimates yield logarithmic mixing, both window bounds and cutoff. For links between PDFs, download the two files from one project into the same directory. Each project includes its own build instructions and AI statement.

## Lean verification

Each project includes a standalone source archive and a report with the main theorem signatures. Start with the project page for build commands and model assumptions.

The four projects share code. Their 727 module copies represent 395 distinct proof modules. The default targets passed incremental builds with Lean 4.19.0 and pinned mathlib dependencies. The audits found only `propext`, `Quot.sound` and `Classical.choice` in the transitive dependencies of safe declarations. The results are conditional on the stated analytic and model inputs.
