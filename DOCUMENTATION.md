# 📖 Complete Technical Documentation & User Manual
**Project:** Repository Intelligence & Telemetry CLI Tool (`repo_analysis_tool`)  
**Directory:** `C:\Users\PC\Documents\linkedin project\`  
**Engine Version:** v3.0.0 Production  
**Document Classification:** Technical Architecture, Developer Reference & Operational Guide  

---

## 📑 Table of Contents
1. [System Overview & Purpose](#1-system-overview--purpose)
2. [High-Level Architecture](#2-high-level-architecture)
3. [6-Stage Analysis Pipeline](#3-6-stage-analysis-pipeline)
4. [Environment Setup & Installation](#4-environment-setup--installation)
5. [Command-Line Interface (CLI) Guide](#5-command-line-interface-cli-guide)
6. [Data Output Specifications](#6-data-output-specifications)
7. [Heuristic Scoring & Rating Algorithms](#7-heuristic-scoring--rating-algorithms)
8. [Security, Privacy & Secret Scanning](#8-security-privacy--secret-scanning)
9. [Troubleshooting & FAQs](#9-troubleshooting--faqs)

---

## 1. System Overview & Purpose

The **Repository Intelligence CLI Tool (`repo_analysis_tool`)** is an automated multi-stage static code analysis pipeline. It evaluates source code repositories across Git version history, volume and LLM token density, architectural frameworks, heuristic AI generation probability, test coverage, and security risk profiles.

### Primary Objectives:
* **Ground-Truth Telemetry**: Produces deterministic lines-of-code (LOC) and token counts for LLM training dataset preparation.
* **Architecture Mapping**: Identifies frontend vs. backend distribution, database integrations, and third-party SaaS APIs.
* **Integrity & Authenticity**: Verifies long-term organic Git commit history and flags AI-generated or copy-pasted code.
* **Security Auditing**: Detects leaked API keys, tokens, and database credentials without exposing sensitive strings.

---

## 2. High-Level Architecture

```mermaid
flowchart TD
    subgraph InputLayer ["1. Input Ingestion"]
        In1["Local Directory Path"]
        In2["Remote Git Repository URL"]
        In3["Batch File (repos.txt)"]
    end

    subgraph CoreEngine ["2. Processing Engine (Repo_analysis_tool.py)"]
        S0["Stage 0: Git Metadata Engine"]
        S05["Stage 0.5: PR/MR Analytics (GitHub/GitLab/Bitbucket)"]
        S1["Stage 1: File Filter & Manifest Scanner"]
        S2["Stage 2: LOC (cloc.exe) & Tokenizer (tiktoken)"]
        S3["Stage 3: AI Code Detection Heuristics"]
        S4["Stage 4: Stack & Rating Intelligence"]
        S5["Stage 5: Regex Secret & Vulnerability Scanner"]
    end

    subgraph OutputLayer ["3. Output Generation (./outputs)"]
        Out1["summary_all.csv (45 Parameters)"]
        Out2["summary_metadata.csv (Executive View)"]
        Out3["{repo}_report.json (AST Telemetry)"]
        Out4["all_prs_{repo}.json (PR Metadata)"]
    end

    In1 --> S0
    In2 --> S0
    In3 --> S0

    S0 --> S05 --> S1 --> S2 --> S3 --> S4 --> S5

    S5 --> Out1
    S5 --> Out2
    S5 --> Out3
    S5 --> Out4
```

---

## 3. 6-Stage Analysis Pipeline

### Stage 0: Git History & Metadata Engine
* **Execution**: Executes native `git log`, `git shortlog`, `git branch` commands via subprocesses.
* **Extracted Attributes**:
  * Total commit count & meaningful commits (filtering out messages like "update", "initial commit", "wip").
  * Unique contributor count & author list (`all_contributors`).
  * First commit timestamp, latest commit timestamp, and active span (months).
  * History integrity verification (verifies commits are distributed across dates rather than a single bulk push).

### Stage 0.5: Pull Request & Code Review Analytics
* **Execution**: Queries official GitHub v3, GitLab v4, or Bitbucket 2.0 REST APIs using `PyGithub` or `requests`.
* **Extracted Attributes**:
  * Counts of Total, Open, Closed, and Merged PRs/MRs.
  * PR creation dates, merge timestamps, comments, and changed files.
  * Serializes complete pull request lists to individual JSON dumps.

### Stage 1: Structural & Manifest Analysis
* **Execution**: Recursively traverses the file system while excluding build artifacts (`node_modules`, `vendor`, `dist`, `__pycache__`, `.git`, `.venv`).
* **Manifest Parsing**: Reads package definitions from `package.json`, `requirements.txt`, `Pipfile`, `pom.xml`, `build.gradle`, `Cargo.toml`, `go.mod`, `Gemfile`, and `composer.json`.

### Stage 2: Code Metrics & LLM Tokenization
* **CLOC Execution**: Invokes `cloc.exe` to calculate ground-truth counts for executable code, comments, and blank lines by language.
* **BPE Tokenization**: Uses OpenAI's `tiktoken` library (`cl100k_base`) to compute exact LLM token counts for model context windows.
* **Duplication Engine**: Computes token-weighted cross-file duplication percentages.

### Stage 3: Heuristic AI Detection
* **Execution**: Calculates code entropy, token uniformity, and repetitive structural patterns.
* **Scoring**: Yields an AI content probability score (`0.0%` to `100.0%`) to differentiate human craftsmanship from AI-generated code.

### Stage 4: Stack Intelligence & Scoring
* **Frontend vs. Backend**: Classifies technologies into frontend (React, Vue, Next.js, HTML/CSS) and backend (FastAPI, Django, Laravel, Express, Go, Java).
* **Infrastructure**: Detects databases (PostgreSQL, MySQL, MongoDB, Redis, SQLite) and cloud APIs (Stripe, AWS, SendGrid, Firebase).
* **Composite Rating**: Generates a weighted score from **0.0 to 10.0**.

### Stage 5: Secret & Credential Scanning
* **Execution**: Evaluates source files against 15 regular expression patterns for AWS secret keys, Stripe tokens, private keys, database connection strings, and generic API keys.
* **Output**: Flags repository status as `Clean` or `Review Required (N)` without storing or exporting raw secrets.

---

## 4. Environment Setup & Installation

### Prerequisites
* **Python**: Python 3.8 or newer.
* **Git**: Git installed and accessible in the system PATH (`git --version`).
* **CLOC Utility**: `cloc.exe` (included in `repo_analysis_tool/` or installable via package managers).

### Step-by-Step Installation

```powershell
# 1. Navigate to the tool directory
cd "C:\Users\PC\Documents\linkedin project\repo_analysis_tool"

# 2. (Optional) Create and activate a Python virtual environment
python -m venv venv
.\venv\Scripts\Activate.ps1

# 3. Install required Python packages
pip install -r requirements.txt

# 4. Verify installation
python Repo_analysis_tool.py --help
```

---

## 5. Command-Line Interface (CLI) Guide

### A. Interactive Mode (Menu-driven)
Run without arguments to launch the interactive prompt:
```powershell
python Repo_analysis_tool.py
```

### B. Analyze a Local Project Folder
```powershell
python Repo_analysis_tool.py -i "C:\path\to\your\project" -o .\outputs --mode full
```

### C. Analyze a Remote Git Repository
```powershell
python Repo_analysis_tool.py -i https://github.com/owner/repository.git -o .\outputs --mode full
```

### D. Analyze a Private Repository with GitHub Token
```powershell
$env:GITHUB_TOKEN="ghp_yourPersonalAccessToken"
python Repo_analysis_tool.py -i https://github.com/owner/private-repo.git -o .\outputs
```

### E. Batch Mode (Multiple Repositories)
Create a text file `repos.txt` containing one local path or URL per line:
```text
C:\projects\web-app
https://github.com/example/api-service.git
C:\projects\mobile-client
```
Run batch processing:
```powershell
python Repo_analysis_tool.py --batch repos.txt -o .\outputs
```

### CLI Options Summary

| Flag | Description | Default |
| :--- | :--- | :--- |
| `-i`, `--input` | Target local folder path OR Git repository URL | `None` |
| `-o`, `--output-dir` | Directory where reports and CSVs are written | `./outputs` |
| `-c`, `--clone-dir` | Directory where remote git repos are cloned | `./cloned_repos` |
| `-m`, `--mode` | Pipeline mode: `stage1` (structure), `stage2` (metrics), `full` (all) | `full` |
| `--max-files` | Soft limit on maximum files processed | `None` |
| `--github-token` | GitHub Personal Access Token (or set `GITHUB_TOKEN` env) | `None` |
| `--gitlab-token` | GitLab Personal Access Token (or set `GITLAB_TOKEN` env) | `None` |
| `--bitbucket-token`| Bitbucket App Password (or set `BITBUCKET_TOKEN` env) | `None` |
| `--batch` | Path to text file for batch repository analysis | `None` |

---

## 6. Data Output Specifications

### 1. `summary_all.csv` (Master 45-Column Dataset)

| Column Index | Field Name | Data Type | Description |
| :---: | :--- | :---: | :--- |
| 1 | `repo_name` | String | Name of the analyzed repository or project folder |
| 2 | `is_git` | Boolean | `True` if valid Git repository with history |
| 3 | `license_type` | String | Detected license (e.g., MIT, Apache 2.0, Proprietary) |
| 4 | `first_commit_date` | Timestamp | Date and time of the initial repository commit |
| 5 | `last_commit_date` | Timestamp | Date and time of the most recent commit |
| 6 | `loc_code` | Integer | Lines of executable code (verified via CLOC) |
| 7 | `loc_comment` | Integer | Lines of comments and docstrings |
| 8 | `loc_blank` | Integer | Count of blank spacing lines |
| 9 | `loc_files` | Integer | Total number of source files analyzed |
| 10 | `lang_count` | Integer | Number of distinct programming languages |
| 11 | `languages` | String | Pipe-separated list of all detected languages |
| 12 | `languages_frontend` | String | Languages dedicated to UI/frontend (JS, TS, HTML, CSS) |
| 13 | `languages_backend` | String | Languages dedicated to server logic (Python, PHP, Go) |
| 14 | `commits` | Integer | Total commit count across the main branch |
| 15 | `contributors` | Integer | Unique contributor email count |
| 16 | `all_contributors_count`| Integer | Total contributor identity count |
| 17 | `all_contributors` | String | Comma-separated list of contributor names/emails |
| 18 | `branch_count` | Integer | Total number of branches found |
| 19 | `meaningful_commit_count` | Integer | Commits with descriptive messages |
| 20 | `development_span_months` | Integer | Active repository lifespan in months |
| 21 | `commits_per_month` | String | Average commit velocity per month |
| 22 | `git_history_intact` | Boolean | `True` if Git history is continuous and organic |
| 23 | `tokens_llm` | Integer | BPE token count using `cl100k_base` (GPT-4) |
| 24 | `lexical_token` | Integer | Count of code symbols, operators, and identifiers |
| 25 | `duplication_weighted_percent` | String | Percentage of duplicated code blocks |
| 26 | `code_complexity` | String | Heuristic rating (`Low`, `Moderate`, `High`) |
| 27 | `ai_detection_percent` | String | Probability score of AI-generated content |
| 28 | `frameworks` | String | Detected frameworks grouped by manifest source |
| 29 | `framework_frontend` | String | Frontend frameworks (e.g., React, Vue, Next.js) |
| 30 | `framework_backend` | String | Backend frameworks (e.g., FastAPI, Laravel, Express) |
| 31 | `databases_used` | String | Detected database engines (PostgreSQL, Redis, MySQL) |
| 32 | `third_party_apis` | String | External integrations (Stripe, Twilio, AWS, SendGrid) |
| 33 | `setup_guidelines` | String | `Present` or `Not found in README` |
| 34 | `security_findings` | String | `Clean` or `Review Required (N)` |
| 35 | `documentation_quality`| String | Documentation rating (`High`, `Medium`, `Low`) |
| 36 | `repo_rating_score` | Float | Composite rating score from `0.0` to `10.0` |
| 37 | `repo_rating_label` | String | Quality classification (`Poor`, `Fair`, `Good`, `Excellent`) |
| 38 | `languages_percentage_bytes(>5%)` | String | Language proportion by file size |
| 39 | `frameworks_percentage_bytes(>5%)` | String | Framework code proportion |
| 40 | `total_time_seconds` | Float | Execution time taken by the analysis pipeline |
| 41 | `total_pr_count` | Integer | Total GitHub/GitLab Pull Requests |
| 42 | `open_pr_count` | Integer | Open Pull Requests count |
| 43 | `closed_pr_count` | Integer | Closed Pull Requests count |
| 44 | `merged_pr_count` | Integer | Merged Pull Requests count |
| 45 | `github_pr_analysis_available` | Boolean | `True` if PR analytics succeeded |

---

## 7. Heuristic Scoring & Rating Algorithms

### Composite Repository Rating Formula
The rating score (0.0 to 10.0) evaluates overall engineering health based on weighted criteria:

$$\text{Rating Score} = \sum (\text{Metric Score} \times \text{Weight}) \times 10$$

| Metric | Minimum Target | Preferred Target | Weight |
| :--- | :---: | :---: | :---: |
| **Commit Count** | 75 commits | 200 commits | **20%** |
| **Lines of Code (LOC)** | 5,000 LOC | 50,000 LOC | **20%** |
| **Development Span** | 6 months | 24 months | **15%** |
| **Contributor Diversity**| 2 contributors | 5 contributors | **15%** |
| **Unit / Integration Tests** | Present | Configured | **10%** |
| **CI / CD Pipelines** | Present (GitHub Actions, etc.) | Configured | **10%** |
| **Test File Count** | 20 files | 200 files | **5%** |
| **Source File Ratio** | 40% | 60% | **5%** |

### Score Mapping
* **9.0 – 10.0**: `Excellent`
* **8.0 – 8.9**: `Good`
* **6.5 – 7.9**: `Fair`
* **< 6.5**: `Poor`

---

## 8. Security, Privacy & Secret Scanning

### Regular Expression Pattern Set
Stage 5 scans text files (`.py`, `.js`, `.ts`, `.env`, `.yml`, `.json`, etc.) against:
1. **AWS Access Keys**: `AKIA[0-9A-Z]{16}`
2. **AWS Secret Keys**: `(?i)aws.{0,20}secret.{0,20}['\"][0-9a-zA-Z/+]{40}['\"]`
3. **GitHub Tokens**: `ghp_[0-9a-zA-Z]{36}`, `gho_...`, `ghu_...`
4. **Slack Tokens**: `xox[baprs]-[0-9a-zA-Z\-]{10,48}`
5. **Stripe Keys**: `sk_live_[0-9a-zA-Z]{24,}`, `pk_live_...`
6. **Google API Keys**: `AIza[0-9A-Za-z\-_]{35}`
7. **Database Connection Strings**: `(mongodb|postgres|mysql|redis)://[^\s'\"]{10,}`
8. **Private Keys**: `-----BEGIN (RSA|EC|OPENSSH)? PRIVATE KEY-----`

### Privacy Guarantees
* **No Raw Key Retention**: Findings only record the file path and secret category.
* **No Remote Telemetry**: Does not send telemetry to arbitrary third-party endpoints.

---

## 9. Troubleshooting & FAQs

### Q1: "cloc failed or returned empty"
* **Solution**: Ensure `cloc.exe` is in the tool folder or installed in your system PATH (`choco install cloc` on Windows, `brew install cloc` on macOS).

### Q2: "GitHub rate limit exceeded"
* **Solution**: Set your Personal Access Token via `$env:GITHUB_TOKEN="ghp_xxx"` to increase your GitHub API rate limit from 60 requests/hr to 5,000 requests/hr.

### Q3: "Can I run the tool on an offline local repository?"
* **Yes**: Pass `-i "C:\path\to\project"`. The tool runs fully offline without requiring an internet connection or Git access tokens.
