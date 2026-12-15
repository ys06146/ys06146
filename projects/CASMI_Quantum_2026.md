# CASMI & Quantum Project Notes
Selected work by Seojin Bae. The CASMI results were checked on December 15, 2026. The quantum project section reflects the December 10, 2026 evaluation. Research repositories remain private.

## CASMI 2026
**Molecular structure retrieval from tandem mass spectra**

### Kaggle result
Our five-person team, **seojinskr**, ranked **15th among 7,400+ teams** on the [Enveda CASMI 2026 private leaderboard](https://www.kaggle.com/competitions/enveda-CASMI26-molecule-id-mass-spectra/leaderboard) with **MRR@25 of 0.443**. As of December 15, 2026, the competition had closed and Kaggle marked the standings as preliminary pending verification.

[The competition](https://www.kaggle.com/competitions/enveda-CASMI26-molecule-id-mass-spectra) asked each team to rank up to 25 possible molecular structures for each spectrum. The score averages the reciprocal rank of the correct structure, with zero credit if it is absent from the top 25.

### My contribution
I combined pretrained spectral models with FPNet retrieval and mass-filtered PubChem searches, deduplicated candidate structures, and fused rankings. I also tracked the source of each candidate score so I could compare reranking strategies without repeating inference.

My submissions improved from **0.239 to 0.496 public MRR@25**. An [earlier submission](https://www.kaggle.com/code/seojinskr/bravo-casmi26-safe87-v22r9bc2g2r15?scriptVersionId=375585620) scored 0.426. The public and private scores measure different test subsets.

### Local evaluation
- I trained a spectrum-to-structure model on **82,951 distinct structures** and reserved **1,188 unique structures** for six evaluation conditions.
- On a subset of **750 compounds** with reference and catalog information masked, the v91 reranker improved MRR from **0.3115 to 0.3197** and first-place matches from **123 to 130**. It retained all **536 top-25 matches**.
- The paired-bootstrap 95% interval for the MRR difference on that subset was **+0.0047 to +0.0123**. MRR rose under all six conditions, with three intervals excluding zero. The same 750 compounds were also tested with reference and catalog information available.

### Attribution and limits
The pipeline used pretrained components from MIST, FRIGID, ICEBERG, and DreaMS. I excluded the held-out structures when training my model. Overlap with public pretraining corpora remains unverified. The v91 results above come from a local experiment.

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
