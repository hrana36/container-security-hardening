# Container Security: Image Scanning & Hardening Lab

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Docker](https://img.shields.io/badge/container-Docker%20%7C%20Trivy-blue.svg)]()
[![CI/CD](https://img.shields.io/badge/DevSecOps-GitHub%20Actions-purple.svg)]()

Container DevSecOps lab implementing multi-stage minimal Dockerfile builds, vulnerability scanning with Trivy, non-root user execution, and automated image security linting in CI/CD pipelines.

---

## 🐳 DevSecOps Pipeline Architecture

```mermaid
flowchart LR
    Source[Dockerfile Source] --> Linter[Hadolint Docker Linter]
    Linter --> MultiStage[Multi-Stage Minimal Build]
    MultiStage --> Trivy[Trivy Vulnerability Scanner]
    Trivy -- "Pass (0 High/Critical)" --> Registry[Secure Container Registry]
```

---

## 📁 Included Artifacts
- **`docker/Dockerfile.hardened`**: Multi-stage hardened Alpine Dockerfile running under non-root unprivileged user `appuser` (UID 10001).
- **`.github/workflows/container-security.yml`**: GitHub Actions pipeline scanning container images with Trivy and failing builds on critical vulnerabilities.
- **`LICENSE`** & **`.gitignore`**.
