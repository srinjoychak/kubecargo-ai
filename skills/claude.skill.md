---
name: k8s-offline-downloader-claude
description: Download all required Kubernetes binaries, container images, and system packages for air-gapped deployments using Claude in AGY.
---

# K8s Offline Download Skill — Claude (AGY)

## Purpose
This skill enables Claude models running inside Google Antigravity (`agy`) to automate downloading ALL required files (binaries, container images, RPM packages) needed for an air-gapped Kubernetes deployment.

## Single Source of Truth
Claude MUST follow the centralized logic, URLs, regexes, and workflows defined in:
[`skills/k8s_downloader_core.md`](k8s_downloader_core.md)

---

## AGY Tool Mapping for Claude
- **Execution & System Checks:** `run_command`
- **Mirror & Version Research:** `read_url_content` / `search_web`
- **File Inspection & Generation:** `view_file`, `write_to_file`, `replace_file_content`

---

## Instructions & Workflow

### 1. Read Core Logic
Immediately reference [`skills/k8s_downloader_core.md`](k8s_downloader_core.md) for version regexes, RPM mirror tables, and script execution rules.

### 2. Environment Audit
Verify the local host environment:
- Check if Linux x86_64 or arm64 with active internet access.
- Confirm presence of `curl`, `tar`, `jq`, and `skopeo`/`docker`.
- If non-Linux, prompt user for SSH connection details to a Linux build host.

### 3. Gather & Normalize Inputs
- **K8s Version:** e.g., `v1.32.4` (Must prefix with `v`).
- **Target OS:** `el8` or `el9` (Default: `el9`).
- **Architecture:** `amd64` or `arm64` (Default: `amd64`).
- **Output Directory:** Destination directory.

### 4. Dynamic Version & RPM Research
- Fetch `constants.go` to extract CoreDNS, Pause, and Etcd versions.
- Map Calico version based on K8s version compatibility table.
- Research live RPM filenames from AlmaLinux AppStream/BaseOS and Docker mirrors using `tools/rpm-research.sh` or `read_url_content`.
- Generate `rpm_versions.json`.

### 5. Execute Downloader
Run the execution command:
```bash
./scripts/k8s_offline_downloader.sh \
  --k8s-version {{K8S_VERSION}} \
  --target-os {{TARGET_OS}} \
  --arch {{ARCH}} \
  --output-dir {{OUTPUT_DIR}} \
  --rpm-config rpm_versions.json \
  --verify-checksums
```

### 6. Verify Output Bundles
Verify generated archives:
- `binaries.tar.gz` (~115 MB)
- `images.tar.gz` (~400 MB)
- `packages.tar.gz` (~60 MB)
- `other/` directory files (`cfssl`, `calico.yml`, etc.)

### 7. Post-Download SME Advisory
Report completion summary and advise user on known Ansible playbook bug fixes detailed in Section 6 of `k8s_downloader_core.md`.
