# Dr. Roi Castrellon, DDS
**Healthcare Data Engineer & Applied AI Engineer**  
Miami, FL · US Permanent Resident · [LinkedIn](https://linkedin.com/in/roicast) · [roisasha@gmail.com](mailto:roisasha@gmail.com)

**Live Interactive Studios:** [3D Caries Biophysics Studio](https://drcirosmith.github.io/DrNemo-Caries-Foundry/) · [Chairside Clinical AI HUD](https://drcirosmith.github.io/DentAssist/) · [Oral Genomics Workbench](https://drcirosmith.github.io/OralCell-Perturb-Bench/) · [Selected Systems](#selected-systems)

<p align="center">
  <a href="#gh-light-mode-only">
    <img src="assets/architecture_flow_light.svg" alt="Healthcare Data Platform and Clinical AI Architecture" width="100%">
  </a>
  <a href="#gh-dark-mode-only">
    <img src="assets/architecture_flow_dark.svg" alt="Healthcare Data Platform and Clinical AI Architecture" width="100%">
  </a>
</p>

---

### Background
I practiced clinical dentistry (DDS) for six years before moving full-time into healthcare data engineering and applied clinical AI. I build multi-client ingestion pipelines, claims reconciliation marts, and Popperian clinical AI benchmarks.

- **AWS RDS & PostgreSQL:** I run raw, clean, and reporting schemas serving 24+ provider clients across 300+ governed tables and 1.8M+ clinical and scheduling records.
- **Claims Mapping:** I ingested and mapped 180,000+ medical and dental billing claims into AHRQ CCSR categories with zero financial data loss.
- **Deployment Gates:** My pipeline runs over 1,000 pytest checks for schema contracts, SHA-256 deduplication, and HIPAA privacy boundaries before data hits production.

---

### Selected Systems

| Repository | Domain & Architecture | Core Stack | Live Verified CI & Demos |
| :--- | :--- | :--- | :--- |
| [**DrNemo-Caries-Foundry**](https://github.com/DrCiroSmith/DrNemo-Caries-Foundry) | **Computational Biophysics (`v1.0.0`):** Negative-control cyclic peptide docking & 12-angle Popperian falsification benchmark against *S. mutans* GTF-SI (3AIC) and human salivary amylase (1SMD, `p = 0.600` scrambled null, `232` tests) | AutoDock Vina v1.2.7 · Vinardo · OpenMM Amber14 · WebGL | [![CI](https://github.com/DrCiroSmith/DrNemo-Caries-Foundry/actions/workflows/ci.yml/badge.svg)](https://github.com/DrCiroSmith/DrNemo-Caries-Foundry/actions)<br>[![Live Demo](https://img.shields.io/badge/Demo-3D%20WebGL%20Studio-0D9488?style=flat&logo=webgl&logoColor=white)](https://drcirosmith.github.io/DrNemo-Caries-Foundry/) |
| [**DentAssist**](https://github.com/DrCiroSmith/DentAssist) | **Clinical Safety & OralAgent-Bench (`v1.0.1`):** Chairside dental safety harness pairing Google MedGemma 2 E4B (`95.0%` citation faithfulness, `100.0%` radiograph/OOD triage, `25.0%` raw [`7.5%` overdose] to `97.5%` Python tool-gated [`0.0%` overdose]) with deterministic SQLite/Python gates and C++17 RAM zeroization (`41.59 ms`, `70` pytest checks) | MedGemma 2 · LiteLLM · Python · C++17 · Flutter | [![CI](https://github.com/DrCiroSmith/DentAssist/actions/workflows/ci.yml/badge.svg)](https://github.com/DrCiroSmith/DentAssist/actions)<br>[![Live Demo](https://img.shields.io/badge/Demo-Chairside%20HUD%20Studio-0F766E?style=flat)](https://drcirosmith.github.io/DentAssist/) |
| [**OralCell-Perturb-Bench**](https://github.com/DrCiroSmith/OralCell-Perturb-Bench) | **Translational Oral Genomics (`v1.0.3`):** Out-of-distribution clinical falsification benchmark testing Google CellGemma E4B zero-shot on `GSE103322` OSCC and `GSE164241` healthy-vs-periodontitis gingival leukocytes (`2.8x/1.3x` Recall@100, `53%/51%` sign, `22.7x` tahoe shrinkage, `67` pytest checks) against `Delta_0` and `100x` permutation nulls | CellGemma · NumPy · scRNA-seq · OpenTargets | [![CI](https://github.com/DrCiroSmith/OralCell-Perturb-Bench/actions/workflows/ci.yml/badge.svg)](https://github.com/DrCiroSmith/OralCell-Perturb-Bench/actions)<br>[![Live Demo](https://img.shields.io/badge/Demo-Genomics%20Workbench-0F766E?style=flat)](https://drcirosmith.github.io/OralCell-Perturb-Bench/) |
| [**internado-investigacion**](https://github.com/DrCiroSmith/internado-investigacion) | **Surgical Forecasting:** 156-week longitudinal surgical admission forecast trained on hospital volume data | SARIMA · Python 3.12 · MySQL 8.0 · Docker Compose | [![CI](https://github.com/DrCiroSmith/internado-investigacion/actions/workflows/ci.yml/badge.svg)](https://github.com/DrCiroSmith/internado-investigacion/actions)<br>[![Benchmark](https://img.shields.io/badge/Holdout-17.7%25%20MAPE-059669?style=flat)](https://github.com/DrCiroSmith/internado-investigacion) |
| [**apollo-multiscreen-bridge**](https://github.com/DrCiroSmith/apollo-multiscreen-bridge) | **Display Streaming:** Hardware-accelerated 144Hz NVENC video streaming with sub-10ms frame pacing | C++ / PowerShell · NVENC · VDD · P1 Preset | [![CI](https://github.com/DrCiroSmith/apollo-multiscreen-bridge/actions/workflows/ci.yml/badge.svg)](https://github.com/DrCiroSmith/apollo-multiscreen-bridge/actions)<br>[![Latency](https://img.shields.io/badge/Latency-%3C10ms%20Jitter-D97706?style=flat)](https://github.com/DrCiroSmith/apollo-multiscreen-bridge) |

---

### Stack

- **Data Engineering:** Python (pandas, SQLAlchemy, psycopg2, NumPy), PostgreSQL on AWS RDS, AWS S3, MySQL, idempotent migrations, AHRQ CCSR claims mapping, Power BI, DAX, Docker.
- **Applied AI & Biophysics:** MedGemma 2, CellGemma, LiteLLM, ONNX Runtime, AutoDock Vina v1.2.7, Vinardo, OpenMM Amber14/GBn2, ARIMA/SARIMA time-series models.
- **Testing & Privacy:** pytest (1,000+ checks), HIPAA boundary and suppression controls, DoD 5220.22-M 3-pass memory sanitization.

---

### Availability & Work Authorization
- **Status:** I am a US Permanent Resident and require no sponsorship.
- **Target Roles:** Healthcare Data Engineer, Applied AI Engineer, or Clinical Analytics Engineer.
- **Location:** Miami, FL (open to full-time US-Remote or South Florida hybrid/on-site roles).
