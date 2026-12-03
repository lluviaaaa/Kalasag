# Kalasag

**Supervised Learning-Based Classification of Network Traffic for Real-Time Cyberattack Detection**

*Kalasag* is Filipino for "shield." It is a machine-learning system that captures network traffic, summarizes it as flows, and decides whether each flow is **normal** or **an attack**. It is an undergraduate thesis project at the Technological University of the Philippines Manila (BS Computer Science), built by a 3-member team on the CICIDS2017 (Cleaned & Preprocessed) dataset from Kaggle.

> **Safety rule (read this first):** Live capture runs **only** on our own isolated VirtualBox lab network. Blocking is **simulated** (written to a log, never applied as a firewall rule). Never capture on, or run attacks against, a shared home or school network, or anyone else's traffic.

---

## Table of Contents

1. [What Kalasag Does](#what-kalasag-does)
2. [Headline Findings](#headline-findings)
3. [Results vs. Success Targets](#results-vs-success-targets)
4. [How It Works](#how-it-works)
5. [Scope and Limitations](#scope-and-limitations)
6. [Tech Stack](#tech-stack)
7. [Repository Structure](#repository-structure)
8. [Team and Roles](#team-and-roles)
9. [Getting Started](#getting-started)
10. [Running the Live Lab Demo](#running-the-live-lab-demo)
11. [Team Workflow](#team-workflow)
12. [Ground Rules](#ground-rules)
13. [Lab Setup](#lab-setup)
14. [Project Status](#project-status)
15. [References](#references)

---

## What Kalasag Does

Think of Kalasag as a security guard that studied thousands of examples of well-behaved visitors and known troublemakers, and learned to tell them apart by how they behave.

- **Input:** a *flow record*, a summary of one conversation between two devices (duration, packets and bytes in each direction, timing, flags). We use 46 features per flow.
- **Output:** a prediction of **normal vs. attack**, the attack type (for example DoS, Port Scanning, Brute Force), and a confidence score.
- **Response (simulated):** on a detection, Kalasag writes an alert to `runtime/alerts.csv` and a *simulated* drop rule to `runtime/blocklist.csv`. No firewall command is ever executed. Think of a smoke detector that also pretends to call the fire department.
- **Demo:** a Streamlit dashboard with an **Offline Demo** (single test records) and a **Live Status** page that follows real packets captured between two VMs we own, with a switch to score the same captured window using either the baseline or the lab-adapted model.

**Why recall matters most:** attacks are rare compared to normal traffic, so a lazy model that always says "normal" would score about 83% accuracy on the raw data while catching nothing. We therefore report macro-averaged recall, precision and F1 and per-class results, never accuracy alone.

---

## Headline Findings

This project turned out to be about more than building a classifier. The key result is a **negative result we diagnosed and then fixed**.

1. **Offline, the model is excellent.** A 7-class XGBoost model (`final_model.joblib`) reached **99.9% accuracy and 0.963 macro F1** on the held-out CICIDS2017 test split, at about 4.43 ms median per flow on CPU.
2. **Live, the same model detected 0% of attacks.** In our isolated two-VM lab it missed all four attack tools we tried (slow HTTP, HTTP flood, SYN port scan, SSH brute force), even though the capture, feature conversion and classification pipeline all ran correctly.
3. **We traced the cause.** A four-phase diagnostic (pipeline verification, feature-distribution audit, counterfactual feature-group swaps, and simultaneous packet captures on both VMs) showed the miss comes from differences between the dataset's extractor and ours, not from a software bug:
   - **Ethernet padding:** a TCP reset measures 54 bytes at the victim's interface and 60 bytes at the attacker. The 2017 extractor counted the 6 padding bytes as payload; our patched extractor does not.
   - **TCP flag conventions** differ (for scan flows: live PSH=0/ACK=1 vs. dataset PSH=1/ACK=0).
   - **Feature coupling for DoS:** destination port, TCP window sizes and packet sizes act together as 2017-lab fingerprints. Swapping port and window sizes together raised DoS detection from 0% to 85.9–98.9%.
4. **We built a lab-adapted extension without touching the baseline.** `lab_model.joblib` is a separate 4-class XGBoost model (Normal, DoS, Port Scanning, Brute Force) trained on lab flows through the *identical* feature pipeline and saved scaler. Evaluated once on separate, later attack runs, it reached **99.98% accuracy and 0.9979 macro F1**. In a combined live run it flagged **7,054 of 7,058 attacker flows (99.94%)**. An ablation without Destination Port still detected 87.9–100% of attack flows, so it is not just memorizing a port.

The extension shows that pipeline-aligned adaptation fixes the capture-environment gap **in this lab**. It does not show the model generalizes to other networks. See [Scope and Limitations](#scope-and-limitations).

---

## Results vs. Success Targets

| Metric | Target | Offline (7-class baseline) | Live: baseline model | Live: lab extension (4 classes) |
|---|---|---|---|---|
| Recall (macro) | at least 90% | 0.9821 macro recall; 99.90% attack recall | 0 of 4 attack tools detected | 0.9997 macro recall on 49,176 held-out flows |
| False positive rate (share of Normal flagged) | at most 5% | 0.10% (317 / 313,827) | 1 of 56 browsing flows (an admin SSH session) | 0.03% on held-out test; 0% in the live normal baseline |
| F1 (macro) | at least 0.85 | 0.9630 | not meaningful (nothing detected) | 0.9979 |
| Inference latency | under 100 ms per flow | 4.43 ms median per record (CPU) | same path | same path |
| Demo pipeline | all steps working | n/a | ran end to end, flagged nothing | capture, classify, flag and simulated block ran end to end |

Notes on reading this table:

- The 99.94% live figure and the 0.9997 macro recall come from **different evaluations** (a live run versus a held-out set of recorded windows). Do not merge them into one claim.
- "Near real-time" means **capture window length plus processing time**, not model inference alone. Windowed capture adds seconds.
- The offline split is a stratified random split, so offline scores are likely optimistic. That is part of why the live experiments matter.

### Live demonstration (lab extension)

| Scenario | Tool | Attacker flows | Detected |
|---|---|---|---|
| Normal browsing | `curl` loop | about 300+ (all normal) | 100% Normal, 0% false positives |
| HTTP flood (DoS) | `ab` | 3,992 | 3,992 (100%) |
| Slow HTTP (DoS) | `slowhttptest` | 1,514 | 1,511 (99.8%) |
| SYN port scan | `nmap -sS` | 1,000 | 1,000 (100%) |
| SSH brute force | `hydra` | 50 | 50 (100%) |
| Combined 4-class run | all of the above | 7,058 | 7,054 (99.94%) |

The same captured windows scored by the baseline model are detected at 0%.

---

## How It Works

```text
        OFFLINE (training)                              LIVE (our isolated lab only)

   CICIDS2017 dataset                          Attacker VM ----> Victim VM (enp0s8)
          |                                                          |
          v                                              Patched cicflowmeter 0.4.2
   Clean, drop 6 Active/Idle features,                  12-second windows -> flow CSVs
   encode, stratified split 70/15/15                                 |
   (split BEFORE resampling)                                         v
          |                                           src/live/convert.py
          v                                           map to the 46-feature schema,
   Fit scaler on TRAIN only,                          seconds -> microseconds, flag counts
   SMOTE on TRAIN only                                -> 0/1, apply the SAVED scaler
          |                                                          |
          v                                                          |
   Train and compare 4 models                                        |
          |                                                          |
          +--------------> Trained model <---------------------------+
                           (baseline or lab extension)
                                  |
                                  v
                    Prediction + confidence score
                                  |
                Attack? ----> alerts.csv + SIMULATED block (blocklist.csv)
                                  |
                                  v
                         Streamlit dashboard
```

The key link between the two halves is the **feature schema** and the **saved scaler**. Live traffic must be converted into exactly the same shape of data the model was trained on.

### The five live-layer rules

1. Multiply Flow Duration and the 14 IAT columns by 1,000,000 (the tool reports seconds, training data is in microseconds). Do not convert the packets-per-second rates.
2. Convert FIN, PSH and ACK flag counts to 1 when greater than 0 (training data is binary).
3. Leave `Init_Win_bytes_forward/backward` unchanged (the patched tool emits -1 when no TCP packet was seen, matching training).
4. Use only the 46 kept columns, in schema order, before applying the saved scaler.
5. Log and skip any row that still contains NaN or infinity.

### Why the live extractor is patched

The stock `cicflowmeter` 0.4.2 does not reproduce the training columns. Our single consolidated patch (`tools/cicflowmeter/cicflowmeter-0.4.2-kalasag.patch`) computes payload from the IP length (so link-layer padding is not counted), uses transport header lengths, starts the initial TCP window at -1, and fixes two library bugs (a double-counted first packet and a one-value statistics bug). The six Active/Idle features are always 0 in the tool, so they are dropped. Version 0.5.0 crashes on start, so **0.4.2 is pinned**. After patching, delete the cached bytecode (`find . -name __pycache__ -type d -prune -exec rm -rf {} +`), because the patch changes `utils.py` without changing its file size and Python can otherwise run a stale compiled copy and silently produce wrong values.

---

## Scope and Limitations

| In scope | Out of scope (future work) |
|---|---|
| Training and evaluating four algorithms on CICIDS2017 | Deployment on production infrastructure or any network we don't own or have permission to monitor |
| Offline and batch classification | Integration with a real firewall or router (kernel-level iptables/nftables with whitelist and auto-expiry) |
| A dashboard simulating detection and response | Any real blocking against real users' traffic |
| Live capture and classification on our own isolated two-VM lab, using real (not replayed) packets | Live detection of DDoS, Bots and Web Attacks |
| Diagnosing why the offline model fails live, and a lab-adapted 4-class extension | Claiming the extension generalizes to other networks |

**Limitations we state openly:**

- **Single lab.** The extension was trained and tested in one fixed VirtualBox configuration (one attacker, a static web target). The held-out split is chronological and run-level, but tools, addresses and network are the same. The result is adaptation to this lab, not generalization.
- **Few runs per class** in the held-out set (3 DoS, 1 Port Scanning, 2 Brute Force). Brute Force is a small sample (241 train / 72 test flows) because `sshd` allows about six password attempts per TCP connection.
- **Three classes not evaluated live.** DDoS needs multiple distributed attacker nodes, Bots needs live botnet command-and-control, and Web Attacks needs a vulnerable database-backed web app. The baseline covers all seven classes offline, but live detection of these three is not claimed.
- **Dataset caveats.** 697 feature combinations (1,394 rows) in CICIDS2017 carry conflicting labels, and the offline split is random rather than by capture day. Bots is the weakest offline class (F1 0.77, 292 test rows).
- **Simulated blocking only.** Nothing ever writes a firewall rule.

---

## Tech Stack

Everything is free or free-tier.

| Layer | Tools |
|---|---|
| Language | Python 3.13.3 for preprocessing; Python 3.12.3 on the Ubuntu victim VM |
| Data handling | pandas, numpy, pyarrow |
| Class imbalance | imbalanced-learn (SMOTE, train set only) |
| Models compared | scikit-learn (Decision Tree, Logistic Regression, Random Forest) and XGBoost; **XGBoost selected** |
| Explainability | SHAP, XGBoost gain importance |
| Visualization | matplotlib, seaborn, plotly |
| Dashboard | Streamlit |
| Live capture (lab only) | Python `cicflowmeter` 0.4.2 (patched), scapy, `tools/run_windows.sh` |
| Attack generation (lab only) | nmap, ab (ApacheBench), slowhttptest, hydra, hping3 (control) |
| Simulated blocking | Text rows written to `runtime/blocklist.csv`; no OS firewall command is executed |
| Lab | VirtualBox (host-only management network plus an internal lab network) |
| Training environment | Google Colab (XGBoost on GPU) |
| Version control | Git and GitHub |

---

## Repository Structure

```text
Kalasag/
├── README.md
├── requirements.txt
├── requirements.lock.txt
├── .gitignore
│
├── docs/                  Project documents
│   ├── handoffs/          One note per handoff between members (see TEMPLATE.md)
│   ├── methodology_notes/ Cleaning, feature, setup and model-results notes
│   └── manuscript/        Thesis / paper drafts
│
├── data/
│   ├── raw/               Original dataset files (NOT in Git)
│   ├── interim/           Cleaned data and unscaled splits (NOT in Git)
│   ├── processed/         Scaled splits and SMOTE training file (NOT in Git)
│   └── schema/            feature_schema.json (LOCKED), class distribution notes
│
├── notebooks/             01 cleaning, 02 EDA, 03 feature engineering/imbalance,
│                          04 preprocessing verification, 05 model training
│
├── src/
│   ├── preprocessing/     pipeline.py: cleaning and negative-value filter
│   ├── live/              convert.py, classify_csv.py, lab_model.py (live scoring)
│   └── response/          simulated_block.py: alert and simulated block writer
│
├── models/                scaler.pkl / scaler.json, label_encoder.pkl (LOCKED),
│   │                      local/final_model.joblib (LOCKED), local/lab_model.joblib
│   └── metrics/           Comparison sheets and plots (committed)
│
├── dashboard/             Streamlit app: app.py and pages/1_Live_status.py
├── tools/                 run_windows.sh, check_padding.py, cicflowmeter/ (the .patch is the only official recipe)
├── lab_train.py           Lab-extension training (`--drop`, `--tag`, `--root`, `--original`)
├── list_runs.py           Read-only table that groups capture windows into attack runs
├── make_lab_wrapper.py    Builds models/local/lab_model.joblib
├── lab/                   VM setup notes, network config, isolation evidence
├── reports/figures/       Class distribution, correlation heatmap, outliers, make_figures.py
├── runtime/               Generated during live runs: windows/, alerts.csv, blocklist.csv (NOT in Git)
│
└── tests/                 Guards against data leakage and schema/scaler mismatches
```

**Locked files (never modify):** `models/scaler.pkl`, `models/label_encoder.pkl`, `models/local/final_model.joblib`, `data/schema/feature_schema.json`. They are SHA-256 verified so the offline-versus-live comparison stays reproducible. The lab extension is a *separate* file.

**Never commit:** dataset files, VM images (`.ova`, `.vdi`, `.vmdk`), packet captures (`.pcap`), the runtime folder, or large model files. The `.gitignore` blocks these. Share large files through a Drive or Kaggle link and record the link in the relevant `docs/handoffs/` note.

---

## Team and Roles

| Member | Role | Owns |
|---|---|---|
| Aleah Rofh Montealto Romano | Model Development & Live Capture Pipeline | Model training notebooks, `src/live/`, `tools/`, `models/` |
| Jaymie (Bai) Aquino | Data Preprocessing & SMOTE Resampling | `data/`, `src/preprocessing/`, notebooks 01 to 04 |
| Pou | Systems Integration, Demo & Model Training | `lab/`, `src/response/`, `dashboard/`, lab-extension training |
| All | Shared | Documentation, `docs/`, `tests/`, code review |

Every member should be able to explain and defend any part of the system at the oral defense, not just the part they built.

---

## Getting Started

### Prerequisites

- Python **3.13.3** for the laptop environment (check with `python --version`)
- Git
- pip
- VS Code (recommended)
- A Google account (Colab) and a Kaggle account (dataset download)

### 1. Clone the repository

```bash
git clone https://github.com/lluviaaaa/Kalasag.git
cd Kalasag
```

### 2. Create and activate a virtual environment

```bash
python -m venv .venv

# macOS / Linux
source .venv/bin/activate

# Windows (PowerShell)
.\.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.lock.txt
python -m pip check
```

- `requirements.txt` lists the direct dependencies; `requirements.lock.txt` records exact versions. Use the lock file for consistent installs.
- Do not commit the `.venv` directory, and test dependency changes before updating the lock file.
- Artifacts were generated with Python 3.13.3, scikit-learn 1.9.1, imbalanced-learn 0.14.2 and joblib 1.6.0. Loading `scaler.pkl` under a different scikit-learn version (Colab used 1.6.1) raises an `InconsistentVersionWarning`. A JSON copy, `models/scaler.json`, exists as a fallback. Never refit the scaler to silence it.

### 4. Get the dataset

Download **CICIDS2017 - Cleaned & Preprocessed** from Kaggle (`ericanacletoribeiro/cicids2017-cleaned-and-preprocessed`) and place `cicids2017_cleaned.csv` in `data/raw/`. Do not commit it.

### 5. Run the tests

```bash
python -m pytest
```

Last reported: 10 passed, 2 skipped, 0 failed. The two skips are the live feature-mapper schema integration and the live pipeline with the saved scaler. The leakage test for train-only SMOTE runs and passes.

### 6. Launch the dashboard

```bash
streamlit run dashboard/app.py
```

The Offline Demo scores single records from `data/interim/split_test_unscaled.parquet`. The Live Status page follows `runtime/windows/`. If the environment variable `KALASAG_DIR` is set, the dashboard shows saved sample data with a **PRACTICE** banner; unset it for real runs.

---

## Running the Live Lab Demo

Run these **only inside the isolated lab** (see [Lab Setup](#lab-setup)).

**Victim VM (Ubuntu 24.04, `enp0s8` on the lab network):**

```bash
source ~/venv/bin/activate
unset KALASAG_DIR                      # real data, no PRACTICE banner
bash tools/run_windows.sh              # capture in windows -> runtime/windows/<epoch>.csv
streamlit run dashboard/app.py         # dashboard on port 8501
```

**Attacker VM** (reached through the victim as an SSH jump host), examples used in our runs:

```bash
ab -n 20000 -c 100 http://10.10.10.2:8000/                      # HTTP flood (DoS)
slowhttptest -c 500 -H -i 10 -r 200 ... -l 60                   # slow HTTP (DoS)
sudo nmap -sS -p 1-1000 10.10.10.2                              # SYN port scan
hydra -l <user> -P <wordlist> -t 8 -W 1 ssh://10.10.10.2        # SSH brute force
```

Normal traffic is a continuous `curl` loop against the attacker's benign static site (`http://10.10.10.4/`). In the dashboard, use the model switch to score the same captured window with `final_model.joblib` (baseline) and `lab_model.joblib` (extension).

Useful helpers: `python list_runs.py` (read-only table of attack runs), `python lab_train.py` (train the lab model), `python tools/check_padding.py capture.pcap` (does the extractor count Ethernet padding?).

---

## Team Workflow

1. **Branch per member.** Work on your own branch. Never commit straight to `main`.
2. **Pull request into `main`.** At least one teammate reviews every PR, so each of us understands the whole pipeline.
3. **Handoffs get a written note.** When you pass work on, copy `docs/handoffs/TEMPLATE.md`, fill it in (what changed, exact file locations, large-file links, known issues, how to verify), and commit it.
4. **Clear notebook outputs before committing**, so diffs stay readable.
5. **Weekly check-in** for the whole team, with decisions logged in `docs/`.
6. **Victim VM:** do not run `git pull` there. Copy tested files in instead.

**How work flows:** the data lead publishes the cleaned data, fitted scaler and feature schema; the model lead trains and publishes the model and metrics; the systems lead pulls the model **and** the scaler and schema to run the live pipeline and dashboard.

---

## Ground Rules

These protect the correctness of our results. Breaking them can make a model look great while being quietly wrong.

1. **Split before you resample.** Stratified split first, then SMOTE on the **training set only**.
2. **Scale with training-set statistics only.** Fit the scaler on the training set, then reuse it unchanged for validation, test, and live data.
3. **The cross-team contract.** `models/scaler.pkl` and `data/schema/feature_schema.json` (plus `label_encoder.pkl` and `final_model.joblib`) are locked. **Never re-fit or edit them**; any change needs a handoff note and team approval.
4. **Don't chase accuracy alone.** Always report recall, false-positive rate, macro F1, and **per-class** metrics. Always state the definition of FPR and the units and batching of latency.
5. **The test set is touched once.** Use it only for final evaluation. Selection used validation data only. The same applies to the lab extension: hyperparameters were fixed before the held-out runs were scored.
6. **Train like you serve.** Lab-model training windows go through the same `src.live.convert.to_scaled()` and saved scaler used at inference.
7. **Report negative results plainly.** The 0% live baseline result is a finding, not something to hide.
8. **Simulated means simulated.** No firewall command is ever executed, and the simulated block refuses public IP addresses. Everything runs only inside the isolated lab VMs.

---

## Lab Setup

The lab is two VirtualBox VMs on an isolated network, both managed over SSH from a single host laptop.

| Node | Network | Role |
|---|---|---|
| `kalasag-victim` (Ubuntu Server) | host-only management address, plus `10.10.10.2` on the lab net (`enp0s8`) | Target. Runs an HTTP service (port 8000), OpenSSH (port 22), the capture pipeline and the dashboard (port 8501). Verified to have no internet route. |
| `kalasag-attacker` | `10.10.10.3` on the lab net, reached only via the victim as an SSH jump host | Attack generator (nmap, ab, slowhttptest, hydra, hping3). Also serves a benign static site at `10.10.10.4:80` for normal browsing traffic. |
| Host laptop | host-only network | Runs four SSH terminals (dashboard, capture, normal-traffic loop, attacker console) and shows the dashboard in its browser. |

Notes:

- The only internet access used was a temporary connection to install packages, after which the victim was returned to isolation.
- Confirm virtualization (VT-x / AMD-V) is enabled in BIOS before building VMs, and delete old VM snapshots regularly since they consume storage quietly.
- Model training happens on Google Colab, so no powerful local hardware is needed for it.
- VM specifications (OS, vCPUs, RAM, disk, adapter types) and isolation evidence belong in `lab/virtualbox/lab_setup.md`.

---

## Project Status

We followed the six-step **CRISP-DM** process from *Data Analytics Made Accessible* (Maheshwari, 2020, Ch. 4): Business Understanding, Data Understanding, Data Preparation, Modeling, Evaluation, and Dissemination.

| Milestone | Status |
|---|---|
| Setup: repo, environment, cloud accounts, dataset, schema | [x] |
| Data cleaning, EDA and preprocessing (46-feature schema, split, scaler, SMOTE) | [x] |
| Baseline models, validation comparison, XGBoost selected, one-time test evaluation | [x] |
| Live capture lab, patched extractor, simulated detect/flag/block, Streamlit dashboard | [x] |
| First live round and root-cause diagnostics (four phases) | [x] |
| Lab-adapted 4-class extension, ablation, live validation, demo recorded (Dec 3, 2026) | [x] |
| Merge outstanding pull requests (#23 to #25), commit lab scripts and updated dashboard page | [ ] |
| Paper figures and tables | [ ] |
| Related literature and reference list | [ ] |
| Full manuscript draft | [ ] |
| Adviser review and revisions | [ ] |
| Defense preparation | [ ] |

Open items are tracked in the project PRD (Section 22). Tick the boxes here as each milestone finishes.

---

## References

- Sharafaldin, I., Lashkari, A. H., & Ghorbani, A. A. (2018). *Toward Generating a New Intrusion Detection Dataset and Intrusion Traffic Characterization.* ICISSP.
- Engelen, G., Rimmer, V., & Joosen, W. (2021). *Troubleshooting an Intrusion Detection Dataset: The CICIDS2017 Case Study.* IEEE Security and Privacy Workshops (SPW), pp. 7-12.
- Liu, L., Engelen, G., Lynar, T., Essam, D., & Joosen, W. (2022). *Error Prevalence in NIDS Datasets: A Case Study on CIC-IDS-2017 and CSE-CIC-IDS-2018.* IEEE CNS, pp. 254-262.
- Arp, D., et al. (2022). *Dos and Don'ts of Machine Learning in Computer Security.* USENIX Security Symposium.
- Maheshwari, A. (2020). *Data Analytics Made Accessible.* Chapter 4: Data Mining.
- CICIDS2017 official page: https://www.unb.ca/cic/datasets/ids-2017.html
- Dataset used: https://www.kaggle.com/datasets/ericanacletoribeiro/cicids2017-cleaned-and-preprocessed