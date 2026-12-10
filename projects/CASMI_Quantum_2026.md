# CASMI & Quantum Project Notes
Updated December 10, 2026. Selected work by Seojin Bae within team projects. These summaries distinguish submitted competition results from local experiments. Research repositories remain private.

## CASMI 2026
**Molecular structure retrieval from tandem mass spectra**

I worked on integrating pretrained spectral models, FPNet-based candidate retrieval, mass-constrained PubChem search, structure deduplication, score provenance, rank fusion, and reranking experiments.

### Submitted milestone
The own-line safe87 submission reached **public MRR@25 0.426**, compared with an earlier 0.239 baseline. The November 30 experiment record identifies submission **59128265** and [this Kaggle notebook version](https://www.kaggle.com/code/seojinskr/bravo-casmi26-safe87-v22r9bc2g2r15?scriptVersionId=375585620). This is a documented submitted milestone, not a newly refreshed leaderboard position. MRR is a ranking metric, not classification accuracy.

### Newer local work
- Trained a new spectrum/structure representation on **82,951 distinct training structures**, excluding structures reserved for the local validation.
- Evaluated pairwise reranking on **1,188 unique held-out structures** under six conditions. The same 750 natural-product structures are evaluated with and without catalog/reference information; they are not counted twice.
- On that **750-compound reference/catalog-masked panel**, local MRR increased **0.3115 to 0.3197**; top-1 correct results increased **123 to 130**, and top-25 correct results remained **536**.
- The paired-bootstrap 95% interval for the MRR difference was **+0.0047 to +0.0123**. All six evaluation-condition MRRs rose, but only three intervals excluded zero.
- The v91 reranker is **local and unsubmitted**. Its local scores should not be treated as a new Kaggle score or a forecast for the hidden test set.

### Attribution and limits
Public pretrained MIST, FRIGID, ICEBERG, and DreaMS components are used where applicable; I do not claim to have invented them. Training exclusion for the new model does not establish non-overlap with every public pretrained corpus. No final competition rank, award, or measured GPU speedup is claimed.

**Technologies:** Python, PyTorch, RDKit, candidate retrieval, rank fusion, cached scoring, experimental validation.

## Quantum Circuit Compilation
**Reversible finite-field decoder implementation and resource optimization**

My current work line develops, integrates, benchmarks, and reproduces reversible decoding circuits, trading off qubit allocation, Toffoli cost, and value/phase correctness.

### December 10 local snapshot
- Frozen candidate: **d163q922**. The filename reflects a synthesis bound; actual measured usage is **918 qubits**.
- Four local runs of the competition verifier, **102,400 shots per run**, gave **zero observed value errors and zero observed phase errors** across **409,600 shots**.
- The **minimum baseline-cost / candidate-cost ratio** for DQI across those runs was **66.33411615**, rounded to **66.33×**. This is a local verifier cost ratio, not wall-clock acceleration, a Kaggle aggregate score, or quantum hardware execution.
- An additional **1,024 fixed failure-regression cases** and **2,304 error-weight-balanced cases** had zero observed errors.
- A clean, independent rebuild reproduced the circuit byte for byte, checked using SHA-256.
- **This candidate has not been submitted to Kaggle. The 100× research target has not been achieved.**

### Verification limits
Sampled and fixed regression checks do not establish correctness for all possible inputs. A prior approximately 75× candidate later produced a counterexample, so that number is not presented as a validated outcome. A separately forced corner-case model remains unresolved; the current changes have not been demonstrated to resolve it.

### Earlier submitted team contribution
In November, I reproduced and independently verified a teammate's inverse-square-root candidate, integrated it into a team submission, and built a team-progress dashboard. The documented November 12 public score increased **4.02469 to 4.11623**. Candidate discovery in that inverse-square-root work belongs to teammate Yechan; it is separate from the current decoder work. The old public score is a historical milestone, not a statement about the current leaderboard.

[Earlier public team integration dashboard](https://ys06146.github.io/quantum-team-dashboard/progress.html)

**Technologies:** Python, KickMix, Linux/WSL, reversible finite-field arithmetic, resource benchmarking, regression testing, reproducible builds.

## How these projects relate to engineering roles
- **ML / data / scientific AI:** CASMI retrieval, learned representations, reranking, held-out evaluation, and experiment provenance.
- **Systems / compiler / optimization:** reversible arithmetic, memory/resource tradeoffs, failure reproduction, and cost-aware benchmarking.
- **Backend / data infrastructure:** reproducible pipelines, structure identity checks, cached scoring, verification automation, and artifact provenance.

These are ongoing team projects. Performance figures retain their evaluation scope, and individual work is distinguished from team milestones.
