<p align="center">
  <img src="https://user-images.githubusercontent.com/4206926/49877604-10457580-fe26-11e8-92d7-cd876c4f6454.png" width="320"/>
</p>

<h1 align="center">ScoutSuite (Enhanced with Web UI & Windows Support)</h1>

<p align="center">
  <b>Multi-Cloud Security Auditing Engine with a Modern Web GUI, Real-Time Scan Terminal, and Native Windows / WSL Integration.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.9%20%7C%203.10%20%7C%203.11%20%7C%203.12-blue?logo=python&logoColor=white" alt="Python Versions" />
  <img src="https://img.shields.io/badge/Frontend-React%2018%20%7C%20Vite%20%7C%20TailwindCSS-61DAFB?logo=react&logoColor=black" alt="React Vite" />
  <img src="https://img.shields.io/badge/Backend-FastAPI%20%7C%20WebSockets-009688?logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/OS-Windows%20%28WSL2%29%20%7C%20Linux%20%7C%20macOS-informational?logo=windows&logoColor=white" alt="OS Compatibility" />
</p>

---

## 🌟 What's New in this Version

This fork enhances NCC Group's battle-tested **ScoutSuite** security audit engine with a complete modern graphical interface, Windows operating system compatibility, and streamlined scan orchestration:

- 🖥️ **Full-Featured Web GUI**: A modern React-based management interface powered by a high-performance FastAPI backend.
- 🪟 **Windows-Friendly Out-of-the-Box**:
  - `launch_gui.bat` provides a **1-click launch** experience on Windows using WSL2.
  - Windows Python asynchronous event-loop compatibility fixes (resolves standard Windows asyncio loop runtime errors).
  - Automated dependency setup script (`gui/setup_wsl.sh`).
- ⚡ **Real-Time WebSocket Terminal**:
  - Watch scans execute in real time with colorized severity levels (`INFO`, `WARN`, `ERROR`).
  - Search/filter output, toggle auto-scroll, copy logs, and safely cancel running scans with graceful cleanup.
- 🔐 **Credentials & Profile Vault**:
  - Securely save and reuse AWS Named Profiles / Access Keys, Azure Service Principals, GCP Service Account JSON keys, and Kubernetes configs.
- 📊 **Centralized Reports Archive**:
  - Automatically indexes past audit reports in a dedicated workspace directory (`User/reports/`).
  - 1-click interactive HTML report viewer embedded right from your browser.
- 🎯 **Updated CIS Benchmarks & Testing**:
  - Integrated support for the latest CIS Foundations Benchmarks: AWS Foundations v7.1.0 (`cis-7.1.0.json`), Azure Foundations v7.0.0 (`cis-7.0.0.json`), and GCP Foundation v5.0.0 (`cis-5.0.0.json`), along with generic `cis.json` aliases and automated test validation suites.
- 💻 **Dual Execution Modes**: Use the intuitive Web GUI or continue using the traditional CLI for automated CI/CD pipelines.

---

## ☁️ Supported Cloud Providers

- **Amazon Web Services (AWS)**
- **Microsoft Azure**
- **Google Cloud Platform (GCP)**
- **Kubernetes (K8s)**
- **Alibaba Cloud (Aliyun)** *(alpha)*
- **Oracle Cloud Infrastructure (OCI)** *(alpha)*
- **DigitalOcean** *(alpha)*

---

## 🚀 Quick Start (Web GUI)

### Option A: Windows (Recommended 1-Click Launch)

1. Ensure **WSL2** is installed (`wsl --install` in PowerShell if you don't have it).
2. Double-click:
   ```cmd
   launch_gui.bat
   ```
   *The launcher will automatically configure the WSL environment, launch the backend server, and open your browser at **`http://localhost:8000`**.*

### Option B: Linux / macOS / WSL Manual Setup

1. **Clone the repository**:
   ```bash
   git clone <YOUR_REPOSITORY_URL>
   cd ScoutSuite
   ```

2. **Run the automated setup script**:
   ```bash
   bash gui/setup_wsl.sh
   ```
   *This initializes a Python virtual environment (`.venv-scout`), installs core dependencies, and compiles the React frontend.*

3. **Start the server**:
   ```bash
   bash gui/start_server.sh
   ```
   Navigate to **`http://localhost:8000`** in your browser.

---

## 🔑 Default GUI Credentials

Upon first launching the Web GUI, log in with:
- **Username**: `admin`
- **Password**: `admin123`

> [!TIP]
> You can change the default credentials by setting environment variables before starting:
> ```bash
> export SCOUT_ADMIN_USER="your_username"
> export SCOUT_ADMIN_PASS="your_secure_password"
> export SCOUT_GUI_SECRET="your_custom_jwt_secret"
> ```

---

## 🛠️ CLI Usage (Traditional Mode)

The original ScoutSuite CLI remains fully accessible. You can run scans directly from your terminal:

```bash
# Activate your virtual environment
source .venv-scout/bin/activate

# AWS Audit (using environment or default profile)
python -m ScoutSuite aws

# AWS Audit with specific profile and latest CIS benchmark ruleset (v7.1.0)
python -m ScoutSuite aws --profile prod-account --ruleset cis-7.1.0.json

# Azure Audit
python -m ScoutSuite azure --cli

# GCP Audit
python -m ScoutSuite gcp --user-account
```

---

## 📁 Repository Structure

```text
├── ScoutSuite/              # Core multi-cloud auditing engine & rule definitions
│   ├── core/                # Processing engine, rule parsers, and ruleset generators
│   └── providers/           # Cloud provider implementations (aws, azure, gcp, etc.)
│       └── aws/rules/       # AWS rulesets (CIS benchmarks, default, filters)
├── gui/                     # Web GUI application
│   ├── backend/             # FastAPI backend, WebSocket log streamer, DB & Vault
│   ├── frontend/            # React 18, Vite, Tailwind CSS dashboard SPA
│   ├── setup_wsl.sh         # One-shot WSL environment installer
│   └── start_server.sh      # GUI server launcher
├── tests/                   # Unit tests & ruleset validation suites
├── launch_gui.bat           # 1-click Windows launcher
└── User/                    # Runtime storage (credentials, SQLite DB, audit reports)
```

---

## 🧪 Testing & Validation

Run the test suite to verify provider rule logic and CIS benchmark definitions:

```bash
python -m unittest tests/test_rules_ruleset.py
```

---

## 🛡️ Security & Privacy Notice

All scan reports, saved credentials, and SQLite databases are stored locally in the `User/` folder. This folder is git-ignored by default to prevent inadvertent disclosure of confidential infrastructure details or credentials.

---

## 📜 Credits & Acknowledgments

This project is an enhanced distribution built upon [NCC Group's ScoutSuite](https://github.com/nccgroup/ScoutSuite).
All original cloud provider auditing engines and rules are credited to NCC Group and the open-source ScoutSuite contributors.
