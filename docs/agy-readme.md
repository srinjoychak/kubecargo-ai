# Google Antigravity (AGY) Setup Guide for kubecargo-ai

This guide details how to setup and use **Codex**, **Claude**, and **Gemini** inside Google Antigravity (`agy`) for automated air-gapped Kubernetes bundle generation.

---

## Architecture Overview

All model skills in `kubecargo-ai` share a centralized **Single Source of Truth**:
[`skills/k8s_downloader_core.md`](../skills/k8s_downloader_core.md)

Each model has a specialized AGY skill manifest with frontmatter that maps model capabilities to AGY tools (`run_command`, `read_url_content`, `view_file`, `write_to_file`, etc.).

---

## AGY Skills Configuration

### 1. Codex Skill (`skills/codex.skill.md`)
- **Name:** `k8s-offline-downloader-codex`
- **Role:** Implementation and execution agent.
- **Key Actions:** Audits host environment, executes `./tools/rpm-research.sh`, runs `./scripts/k8s_offline_downloader.sh`, and validates output tarballs.

### 2. Claude Skill (`skills/claude.skill.md` & `skills/claude-code.skill.md`)
- **Name:** `k8s-offline-downloader-claude`
- **Role:** Interactive tech lead / orchestration agent.
- **Key Actions:** Gathers user parameters, audits execution requirements, orchestrates dynamic mirror research, executes the downloader script, and provides post-download Ansible bug fix guidance.

### 3. Gemini Skill (`skills/gemini.skill.md` & `skills/gemini.prompt.md`)
- **Name:** `k8s-offline-downloader-gemini`
- **Role:** Large-context, retrieval-first synthesis agent.
- **Key Actions:** Fetches Kubernetes `constants.go` source files via URL retrieval, scrapes AlmaLinux and Docker mirrors for live RPM versions, synthesizes `rpm_versions.json`, and triggers the script execution.

---

## Workflow Step-by-Step

1. **Invoke AGY CLI / IDE** in the project directory.
2. **Issue prompt** to any supported model (Codex, Claude, Gemini):
   ```text
   Download all packages for Kubernetes v1.32.4 offline deployment targeting el9 at /tmp/k8s-bundle
   ```
3. **Skill Execution:**
   - AGY loads the model's `.skill.md` manifest.
   - The model reads `skills/k8s_downloader_core.md`.
   - Environment is audited (Linux x86_64/arm64, internet access, required tools).
   - CoreDNS, Pause, and Etcd versions are resolved from K8s GitHub repository.
   - RPM filenames are researched dynamically from mirrors.
   - `./scripts/k8s_offline_downloader.sh` is executed.
   - Generated artifacts (`binaries.tar.gz`, `images.tar.gz`, `packages.tar.gz`, `other/`) are verified.
