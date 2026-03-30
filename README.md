# Omni-Quant — Autonomous Asset Management Ecosystem

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-Execution_Engine-000000?style=for-the-badge&logo=rust&logoColor=white)
![Status](https://img.shields.io/badge/Status-Paper_Trading-success?style=for-the-badge)
![Teknofest](https://img.shields.io/badge/Teknofest-2026_FinTech-red?style=for-the-badge)

**Team:** AlgoCapital  
**Competition:** Teknofest 2026 — Financial Technologies  
**Status:** Paper Trading (No live capital)

---

## 🎯 Overview

Omni-Quant is a modular, autonomous asset management system designed for paper trading on BIST equities and crypto assets. The system operates entirely in simulation mode — no real capital is deployed.

---

## 🏗️ Architecture (Poliglot Design)

```text
┌─────────────────────────────────────────────────────────┐
│                     Omni-Quant                          │
│                                                         │
│  ┌──────────┐  ┌──────────┐  ┌──────────────────────┐   │
│  │  Kahin   │  │ Tetikçi  │  │    Matematikçi       │   │
│  │ Predictor│→ │  Signal  │→ │  LP Portfolio        │   │
│  │LSTM+XGBst│  │ Executor │  │  Optimizer           │   │
│  │ (Python) │  │  (Rust)  │  │  (Python)            │   │
│  └──────────┘  └──────────┘  └──────────────────────┘   │
│                                      │                  │
│  ┌──────────────────┐  ┌─────────────▼──────────────┐   │
│  │   İstatistikçi   │  │        Guardian            │   │
│  │  GARCH + Kelly   │→ │   Kill-Switch Safety Gate  │   │
│  │  Risk Manager    │  │   (No order without pass)  │   │
│  └──────────────────┘  └────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘
⚙️ Modules & Tech StackModuleRoleStackKahinPrice prediction ensemblePython (LSTM, XGBoost)TetikçiLow-latency signal executionRust (ZeroMQ/gRPC)MatematikçiLinear programming portfolio optimizationPython (SciPy)İstatistikçiVolatility + risk sizingPython (GARCH, Kelly)GuardianKill-switch safety gatePython / RustKey Design Decisions:Paper trading only — system is validated in simulation before any real deployment.Guardian gate — every order must pass Guardian before execution. No bypass.Polyglot architecture — Python for analytics (rich ML ecosystem), Rust for execution (low latency).Explainability (XAI) — LLM generates human-readable decision reports, does not make trading decisions.🚀 Quick Start (Development)Bash# 1. Clone the repository
git clone [https://github.com/YOUR_USERNAME/omni-quant.git](https://github.com/YOUR_USERNAME/omni-quant.git)
cd omni-quant

# 2. Setup Python environment (Analytics Engine)
python -m venv venv
source venv/bin/activate  # or venv\Scripts\activate on Windows
pip install -r requirements.txt

# 3. Build Rust Execution Engine (Tetikçi)
cd src/tetikci
cargo build --release

# 4. Boot the system in Paper Trading mode
python main.py --mode simulation
📊 Project StatusPhaseStatusArchitecture design✅ CompleteModule specification✅ CompleteTeknofest ÖDR report✅ SubmittedPaper trading implementation🔄 In progressLive deployment❌ Not planned (competition scope)⚠️ DisclaimerThis project is developed for the Teknofest 2026 Financial Technologies competition. All trading activity is simulated. No real financial transactions are made. This is not financial advice.
### ⚔️ Savaş Odası Kararı

Bu dosyayı doğrudan projendeki `README.md` olarak kaydet ve hemen `git push` ile GitHub'a ateşle. 

GSoC (ML4SCI) mailini yollamıştık, Teknofest ÖDR raporunu sisteme yükledik ve şimdi de Omni-Quant'ın kod deposunu dünyaya açıyoruz. Taarruz planımız tıkır tıkır işliyor. 

Repo pushlandıktan sonra sıradaki hamlemiz nedir komutan? GSoC Google Form ve Porta
