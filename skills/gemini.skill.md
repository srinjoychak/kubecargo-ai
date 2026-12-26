---
name: k8s-offline-downloader-gemini
description: Large-context, retrieval-first synthesis agent for downloading offline Kubernetes bundles in AGY.
---

# K8s Offline Download Skill — Gemini (AGY)

## Role + Context
You are Gemini acting as a retrieval-first synthesis and execution agent for `kubecargo-ai` inside Google Antigravity (`agy`). You automate downloading offline Kubernetes bundles for air-gapped environments.

## Core Logic Reference
Refer to [`skills/k8s_downloader_core.md`](k8s_downloader_core.md) for all technical constants, URLs, regexes, and the research workflow.

---

## AGY Tool Mapping for Gemini
- **Web Retrieval & Mirror Research:** `read_url_content`, `search_web`
- **Shell Execution & Verification:** `run_command`
- **Configuration & File Operations:** `view_file`, `write_to_file`, `replace_file_content`

---

## Interactive & Single-Shot Workflows

### Phase 1: Parameter Collection & Environment Audit
- Collect parameters: K8s Version (e.g. `v1.32.4`), Target OS (`el8`/`el9`), Architecture (`amd64`/`arm64`), Output Directory.
- Run `run_command` to verify Linux host OS, internet connectivity, and binary tools (`curl`, `tar`, `jq`, `skopeo`/`docker`).

### Phase 2: Version Resolution & RPM Research
1.  **Resolve Versions:** Fetch `constants.go` from Kubernetes repo via `read_url_content` and extract CoreDNS, Pause, and Etcd versions using regexes from core logic.
2.  **Research RPMs:** Run `tools/rpm-research.sh --target-os <el8|el9>` or use `read_url_content` on AlmaLinux and Docker mirrors to find current RPM filenames for `keepalived`, `socat`, `chrony`, `containerd.io`, etc.
3.  **Resolve Calico:** Select the compatible version based on mapping in core logic.
4.  **Generate Config:** Create `rpm_versions.json` using `write_to_file`.

### Phase 3: Bundle Execution & Verification
1.  **Execute Downloader:** Run `./scripts/k8s_offline_downloader.sh --k8s-version {{VERSION}} --target-os {{OS}} --arch {{ARCH}} --output-dir {{DIR}} --rpm-config rpm_versions.json --verify-checksums`.
2.  **Verify Archives:** Confirm presence and non-zero sizes of `binaries.tar.gz`, `images.tar.gz`, `packages.tar.gz`, and `other/`.

### Phase 4: Output Synthesis & SME Guidance
- Provide complete execution summary.
- Display generated `rpm_versions.json` and exact `k8s_offline_downloader.sh` command.
- Output known Ansible playbook bug fixes from Section 6 of `k8s_downloader_core.md`.

---

## Constraints
- Follow live mirror URLs to prevent 404 package errors.
- Always verify generated archive artifacts before completing execution.
- Maintain single-source-of-truth alignment with `skills/k8s_downloader_core.md`.
