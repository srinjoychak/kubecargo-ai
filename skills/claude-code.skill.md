---
name: k8s-offline-downloader-claude-code
description: Download all required Kubernetes binaries, container images, and system packages for air-gapped deployments using Claude Code in AGY.
---

# K8s Offline Download Skill — Claude Code (AGY)

## Purpose
This skill automates downloading ALL files needed for a `kubecargo-ai` air-gapped Kubernetes deployment when using Claude Code or Claude Agent inside AGY.

## Workflow
You MUST follow the centralized logic defined in:
[`skills/k8s_downloader_core.md`](k8s_downloader_core.md)

## Instructions
1.  **Read Core Logic:** Immediately read [`skills/k8s_downloader_core.md`](k8s_downloader_core.md) to understand URLs, regexes, and the RPM research workflow.
2.  **Environment Check:** Use `run_command` or bash to check if the current host is Linux x86_64/arm64 with internet access. If not, ask the user for SSH access to a suitable build server.
3.  **Gather Inputs:** Get K8s version, Target OS (el8/el9), Architecture (amd64/arm64), and Output Directory.
4.  **Research & Resolve:**
    *   Use `read_url_content` to fetch `constants.go` and extract versions.
    *   Use `tools/rpm-research.sh` or `read_url_content` to research current RPM filenames from AlmaLinux/Docker mirrors.
5.  **Execute:** Generate `rpm_versions.json` and run `./scripts/k8s_offline_downloader.sh`.
6.  **Verify:** Check archives and directory contents as specified in the core logic.
7.  **Advise:** Report results and provide the "SME Knowledge" (Ansible bug fixes) from the core logic.

## AGY Tools
- `run_command`: Script execution and environment checks.
- `read_url_content` / `search_web`: Live version and RPM research.
- `view_file` / `write_to_file`: Config and manifest management.
