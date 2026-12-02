# IA 462 Lab 4: Supply-Chain-Hardened App

This repository contains a secure, supply-chain-hardened Flask web application built for IA 462. The project demonstrates defensive engineering practices to protect software pipelines against modern supply-chain attacks, compromised package registries, and unvetted upstream dependencies.

---

## Supply-Chain Controls Mapped to Course Concepts

Every control implemented in this repository is mapped directly back to the core security concepts from Week 8:

| Week 8 Slide Title | Implemented Control | Description |
| :--- | :--- | :--- |
| **Pinning vs. Floating Dependencies** | `requirements.txt` & `requirements.lock` | Dependencies are strictly pinned to exact versions (`==3.0.3`) and secured with cryptographic hashes inside `requirements.lock` to prevent floating version drift and malicious package injection. |
| **GitHub Dependency Security Tools** | GitHub Security Settings | Enabled native repository defenses including the Dependency Graph, Dependabot alerts, automated security updates, and push protection for secret scanning. |
| **Dependency Confusion & Supply Chain Attacks** | Pinned Docker Base Image | The `Dockerfile` uses a digest-pinned base image (`python:3.11-slim@sha256:...`) to ensure reproducible builds and defend against tag-swapping or registry-poisoning attacks. |
| **Securing Dependencies in GitHub Actions** | Rootless Container Execution | Implemented non-root security boundaries (`appuser` / `appgroup`) inside the Docker container to enforce the principle of least privilege. |
| **Software Bill of Materials (SBOM)** | Syft Integration | Generated comprehensive SPDX and CycloneDX Software Bills of Materials to audit and maintain complete component visibility. |
| **Integrating Dependency Scanning into CI/CD** | Automated Security Workflows | Configured GitHub Actions CI/CD pipelines to automatically build, scan, and audit code changes on every pull request. |
| **GitHub's Dependency Review Action** | Dependency Review Action | Integrated automated checks in pull requests to catch vulnerabilities, license issues, and malicious downgrades before code merges into `main`. |

---

## How to Reproduce the Vulnerable-PR Demo

To test and verify that your automated security gates (like the Dependency Review Action) successfully block insecure or vulnerable code:

1. **Create and switch to a test branch:**
   ```powershell
   git checkout -b test/introduce-vulnerable-dep
