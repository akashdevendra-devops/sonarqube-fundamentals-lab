# SonarQube Fundamentals Lab Assessment

**Trainee:** Akash Devendra
**Trainer:** Reagan
**Project Key:** `sonar-lab-project`

## Overview
This repository contains the sample application, SonarScanner configuration, Jenkins pipeline (`Jenkinsfile`), and generated SonarQube analysis reports for the SonarQube Fundamentals Lab Assessment.

## Tasks Completed
1. **Install SonarQube & Verify Service Status** — Deployed SonarQube Community Build on `http://localhost:9000` and verified operational status.
2. **Configure Admin User & Create Project** — Updated default `admin` credentials, created local project `sonar-lab-project`, and generated authentication tokens.
3. **Install & Configure Sonar Scanner** — Installed SonarScanner CLI `8.4.0.16527` under `/opt/sonar-scanner` and configured `sonar.host.url=http://localhost:9000`.
4. **Analyze Sample Project** — Created `src/app.js` and `sonar-project.properties`, then executed local static code analysis via `sonar-scanner`.
5. **Integrate SonarQube with Jenkins Pipeline** — Installed `SonarQube Scanner for Jenkins` plugin, configured SonarQube Server & `SonarScanner` tool, added token credentials (`sonar-token`), and executed the declarative `Jenkinsfile` pipeline (`sonarqube-pipeline`).
6. **Review Code Quality, Bugs, Vulnerabilities & Code Smells** — Inspected issues detected on the SonarQube Dashboard:
- **1 Major Bug:** Identical conditional branches in `calculateDiscount()` (`src/app.js`, Line 4).
- **1 Critical Vulnerability:** Unsafe dynamic code execution via `eval()` (`src/app.js`, Line 11).
7. **Generate Analysis Report & Verify Quality Gate** — Exported Quality Gate status (`ERROR`), project metrics, and issue details via SonarQube REST API into `reports/analysis-report.md` and JSON files.

## Repository Structure
- `src/app.js` — Sample JavaScript application analyzed by SonarQube
- `sonar-project.properties` — SonarScanner project configuration
- `Jenkinsfile` — Declarative Jenkins CI pipeline for SonarQube analysis & Quality Gate check
- `reports/analysis-report.md` — Generated Markdown summary of metrics, Quality Gate, and detected issues
- `reports/quality-gate.json`, `reports/measures.json`, `reports/issues.json` — Raw SonarQube API outputs
- `screenshots/` — Verification screenshots (SonarQube Dashboard, Scanner Config, Jenkins Pipeline, Quality Gate)
