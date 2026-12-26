---
name: k8s-offline-downloader-opencode
description: Automated offline package downloader for air-gapped Kubernetes deployments using OpenCode in AGY.
---

# K8s Offline Download Skill — OpenCode (AGY)

## Purpose
Automated offline package downloader for air-gapped Kubernetes deployments using K8s Automation_Ansible and OpenCode within AGY.

## Single Source of Truth
This skill follows the centralized logic defined in:
[`skills/k8s_downloader_core.md`](k8s_downloader_core.md)

## Workflow Steps
1.  **Gather Inputs:** Get K8s version, Target OS (el8/el9), Architecture (amd64/arm64), and Output Directory.
2.  **Environment Audit:** Verify host is Linux with internet. If not, prompt for SSH or Docker execution host.
3.  **Research & Resolve:** 
    *   Fetch `constants.go` to extract CoreDNS/Pause/Etcd versions.
    *   Research live RPM versions from mirrors or run `tools/rpm-research.sh` as specified in core logic.
4.  **Execute:** Run `./scripts/k8s_offline_downloader.sh` with the generated `--rpm-config`.
5.  **Verify & Advise:** Perform archive verification and provide the "SME Knowledge" (Ansible bug fixes) from the core logic.

## AGY Tools
- `run_command`: Script execution and environment checks.
- `read_url_content` / `search_web`: Live research for versions and RPMs.
- `view_file` / `write_to_file`: Config and manifest management.
