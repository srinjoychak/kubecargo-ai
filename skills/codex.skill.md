---
name: k8s-offline-downloader-codex
description: Automated offline package downloader for air-gapped Kubernetes deployments using OpenAI Codex in AGY.
---

# K8s Offline Download Skill — Codex (AGY)

## Purpose
This skill enables OpenAI Codex running inside Google Antigravity (`agy`) to automate downloading ALL required binaries, container images, and RPM packages for an air-gapped Kubernetes deployment using `kubecargo-ai`.

## Single Source of Truth
Codex MUST follow the centralized logic, URLs, regexes, and workflows defined in:
[`skills/k8s_downloader_core.md`](k8s_downloader_core.md)

---

## AGY Tool Mapping for Codex
- **Command Execution & Host Audits:** Use `run_command` (or terminal execution).
- **Web Research & Mirror Checks:** Use `read_url_content` / `search_web`.
- **File Operations:** Use `view_file`, `write_to_file`, `replace_file_content`.

---

## Workflow Steps

### 1. Gather & Normalize Parameters
Extract from user prompt or set defaults:
- **K8s Version:** e.g., `v1.32.4` (Ensure leading `v`).
- **Target OS:** `el8` or `el9` (Default: `el9`).
- **Architecture:** `amd64` or `arm64` (Default: `amd64`).
- **Output Directory:** Target directory path for `K8s_Automation_Ansible`.

### 2. Environment Audit (CRITICAL)
Before downloading, execute `run_command` to verify:
- Host OS is Linux with internet access.
- Installed utilities: `curl`, `tar`, `jq`.
- Image pull tool: `skopeo` or `docker`.
- If on Windows/macOS, notify user to provide SSH access to a Linux build server.

### 3. Version & RPM Resolution
- Fetch `constants.go` from Kubernetes GitHub repo for the target K8s version using `read_url_content` to extract CoreDNS, Pause, and Etcd versions.
- Map Calico version according to Section 3.2 of `k8s_downloader_core.md`.
- Research current RPM filenames using `tools/rpm-research.sh --target-os <el8|el9>` or by querying AlmaLinux/Docker mirrors with `read_url_content`.
- Generate `rpm_versions.json`.

### 4. Script Execution
Execute the core downloader script:
```bash
./scripts/k8s_offline_downloader.sh \
  --k8s-version {{K8S_VERSION}} \
  --target-os {{TARGET_OS}} \
  --arch {{ARCH}} \
  --output-dir {{OUTPUT_DIR}} \
  --rpm-config rpm_versions.json \
  --verify-checksums
```

### 5. Artifact Verification
Inspect output archives and verify:
- `binaries.tar.gz` (~115 MB): `kubeadm`, `kubectl`, `kubelet`, `etcd`, `helm`.
- `images.tar.gz` (~400 MB): Raw tarballs for K8s & Calico images.
- `packages.tar.gz` (~60 MB): `containerd.io`, `chrony`, `keepalived` + dependency RPMs.
- `other/` directory: `cfssl`, `cfssljson`, `yq`, `calico.yml`, system RPMs.

### 6. SME Post-Download Advisory
Provide the user with known Ansible bug fixes from Section 6 of `k8s_downloader_core.md` (Jinja2 version, cfssl binary placement, etcd role indentation, hardening task fix, containerd import cleanup).
