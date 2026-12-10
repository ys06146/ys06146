# Seojin Bae

**Software Engineering · Computer Vision · Applied AI**

I'm a **Data Science B.S. student at the University of Wisconsin–Madison**, graduating in **May 2027**. I build backend tools, data pipelines, and on-device vision features that connect models and system data to practical applications.

**Seeking 2027 new-grad software engineering and data engineering opportunities.**

## Focus

- **Backend & Cloud** — APIs, data migration, PostgreSQL, and reproducible validation.
- **Computer Vision** — event-camera processing, mobile inference, and temporal tracking.
- **Applied ML** — pretrained-model integration, retrieval, reranking, and quantitative evaluation.

## Selected Projects

### Bat Ears · Acoustic Hand Tracking
**Project lead · Data collection & classification · MadHacks 2026 team project**

A browser-based prototype that estimates 3D hand movement using a laptop's built-in speakers and microphone, with the camera used only to collect training labels.

- **My role:** set the 3D-tracking project direction and collected real-device recordings for the team's data and classification work.
- The team combined stereo acoustic sensing, I/Q phase features, and a webcam-supervised neural mapping with an interactive three.js hologram.
- **Team evaluation:** leave-one-session-out testing across **16 sessions** measured **3.3 / 4.2 / 2.9 cm RMS error** for left-right / depth / vertical movement over 250 ms windows.

**Stack:** JavaScript, Web Audio API, AudioWorklet, Python, MediaPipe, three.js  
**Status:** experimental prototype; 3D evaluation covers one person and one laptop, within roughly 45 cm.  
[Project repository](https://github.com/ys06146/Bat_ears) · [Acoustic tracking engine](https://github.com/ys06146/Bat_ears/blob/main/web/bat3d.js) · [Team roles & evaluation](https://github.com/ys06146/Bat_ears/blob/main/TEAM.md)

### MoDoc AI · FeverCoach Web & CMS Migration
**Full-stack & cloud contribution · Industry-academic collaboration · Oct 2026–present**

Moving a multilingual content site from Wix to a custom web and CMS stack.

- **My work:** integrated a Next.js frontend with a teammate-built Payload CMS, deployed the CMS to GCP staging, and connected Cloud SQL PostgreSQL, private GCS, and a Vercel Preview.
- Migrated **3,679 posts and 7,128 media assets** to staging with SHA-256 integrity checks; validated **3,688 content URLs** for HTTP status, headings, and canonical metadata.

**Stack:** Next.js, TypeScript, Payload CMS, PostgreSQL, GCP, GCS, Vercel  
**Status:** staging/Preview verified; production domain cutover remains pending.  
[MoDoc AI](https://www.modoc-ai.com/) · [FeverCoach](https://www.fevercoach.us/)

### AI Incident Copilot
**Backend contributor · Team 1st Place, UW–Madison LikeLion Hackathon 2026**

A team-built incident-response prototype that turns logs into diagnosis and recovery workflows.

- **My work:** designed a Python/FastAPI pipeline for ranked root-cause hypotheses, supporting evidence, and runbook-based action plans.
- Implemented severity/confidence scoring, human approval gates for remediation, and post-action health checks.

**Stack:** Python, FastAPI, Next.js, Server-Sent Events  
[Original team repository](https://github.com/joannemiki57/IncidentCopilot) · [Backend implementation](https://github.com/joannemiki57/IncidentCopilot/tree/main/backend)

### SENSEA
**Computer vision contributor · Team accessibility app**

A mobile navigation prototype for blind and low-vision users.

- **My work:** integrated on-device object detection and temporal tracking with speech and vibration feedback, including repeated-alert suppression.
- Built camera analysis with a **200 ms scheduling interval**, reusable input buffers, stale-result rejection, and camera/model resource cleanup.

**Stack:** React Native, TypeScript, VisionCamera, TensorFlow Lite  
**Status:** assistive prototype; formal user evaluation is in preparation.  
[Original team repository](https://github.com/jjaeyun01/SENSEA) · [Camera & inference pipeline](https://github.com/jjaeyun01/SENSEA/blob/main/mobile/src/vision/createNativeSession.ts) · [Tracking logic](https://github.com/jjaeyun01/SENSEA/blob/main/mobile/src/vision/hazards.mjs)

### CASMI 2026 · Molecular Structure Retrieval
**ML retrieval & reranking contribution · Team competition project**

Ranking molecular structures from tandem mass spectra using learned representations, candidate retrieval, and evidence-based reranking.

- **My work:** integrated pretrained spectral models with FPNet-based retrieval, mass-constrained PubChem candidates, structure deduplication, and rank fusion. The submitted own-line pipeline improved **official public MRR@25 from 0.239 to 0.426**.
- Trained a new spectrum-to-structure representation on **82,951 training structures**, excluding the local validation structures; evaluated pairwise reranking on **1,188 unique held-out structures** across six conditions.
- **Local v91 result:** on 750 reference/catalog-masked compounds, MRR increased **0.3115 → 0.3197** and top-1 hits **123 → 130**, with all **536 top-25 hits** retained. This reranker has **not been submitted** and does not change the official score.

**Stack:** Python, PyTorch, RDKit, molecular retrieval, rank fusion  
**Status:** ongoing team competition; no final rank or award claimed.  
[Project summary & evaluation scope](projects/CASMI_Quantum_2026.md#casmi-2026) · [Submitted Kaggle notebook](https://www.kaggle.com/code/seojinskr/bravo-casmi26-safe87-v22r9bc2g2r15?scriptVersionId=375585620)

### Quantum Circuit Compilation · Reversible Decoder Optimization
**Circuit implementation, resource optimization & validation · Team competition project**

Building and evaluating reversible finite-field decoding circuits for Google's Verifiable Quantum Circuit Compilation competition.

- **My work:** developed and benchmarked decoding circuits, balancing qubit allocation, Toffoli cost, and value/phase correctness.
- **Latest reviewed local candidate:** **918 qubits**, with a minimum **66.33× baseline-to-candidate DQI cost ratio** across four **102,400-shot** verifier runs; **zero observed value/phase errors** in those 409,600 shots.
- Replayed **1,024 fixed failure-regression cases** and **2,304 error-weight-balanced cases** with zero observed errors; independently rebuilt the circuit and confirmed an identical SHA-256 hash.

**Stack:** Python, KickMix, Linux/WSL, reversible arithmetic, reproducible verification  
**Status:** December 10 local research snapshot; **not submitted to Kaggle**. Cost ratio is not runtime speedup or a leaderboard score. Sampled checks do not prove correctness for every input; additional corner-case validation remains open.  
[Project summary & verification limits](projects/CASMI_Quantum_2026.md#quantum-circuit-compilation) · [Earlier team integration dashboard](https://ys06146.github.io/quantum-team-dashboard/progress.html)

## Work Highlights

### DeePix · Software Development
**Cheongju, South Korea · June–August 2026**

- Built **C#/C++ sensor-data viewing tools** for Metavision RAW, DAT, and HDF5 recordings, with playback, polarity filtering, event-rate monitoring, and packaged delta updates.
- Developed **C++ and Python/Cython workflows** for IMX636 event-camera data: EVT3 decoding, denoising, multi-object tracking, and trajectory/velocity visualization.
- Contributed to DeePix's project recognized with the **Smart Factory Machine Vision Hardware Category Grand Prize** at the **20th Science and Technology Innovation Awards** in October 2026 — a company/team award.

## More Project Contributions

<details>
<summary><strong>Contoro Robotics · ROS-MCP / RobotMCP</strong></summary>

**Industry-academic collaboration with a Texas-based robotics company**

Configured ROS 2/rosbridge simulation tests, contributed Noetic/Gemini setup documentation, and implemented Docusaurus website improvements and GA4 event instrumentation.

This work is listed as a collaboration project.

</details>

<details>
<summary><strong>OralQ · Image Analysis Web Prototype</strong></summary>

**Team project · Flutter, Python, Docker**

Improved session restoration/expiry handling, image previews, saved-result comparison/deletion, and mobile layouts. Added upload validation and replaced hard-coded findings with actual model output.

**Verification:** 17 backend tests + 16 Flutter tests, web build, and Docker build passed. Changes remain in an open draft PR; clinical accuracy has not been established.

[My draft PR](https://github.com/ys06146/likelion/pull/2) · [CI validation](https://github.com/ys06146/likelion/actions/runs/39190369730)

</details>

## Tech Stack

- **Languages:** Python · C++ · Cython · TypeScript · SQL · C# · Java
- **Web & Cloud:** FastAPI · Next.js · Payload CMS · PostgreSQL · GCP · GCS · Vercel
- **Vision & ML:** PyTorch · NumPy · pandas · RDKit · TensorFlow Lite · Metavision SDK
- **Mobile & Tools:** React Native · VisionCamera · Flutter · .NET 8 · ROS 2 · Docker · Git · Linux

## Contact & Code

[LinkedIn](https://www.linkedin.com/in/seojin-bae-904546297/) · [Repositories](https://github.com/ys06146?tab=repositories)

This is my primary GitHub account. Earlier academic contributions may appear under [@sbae56-art](https://github.com/sbae56-art). Team projects above link to their original repositories, with my contribution described separately.
