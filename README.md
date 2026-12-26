# kubecargo-ai

> **This project is archived and no longer maintained.** The code is kept for reference only. Pinned versions and package URLs are out of date, and the fixes described in [`PLAN-rpm-url-drift.md`](PLAN-rpm-url-drift.md) were never applied.

`kubecargo-ai` is an AI-powered tool that generates complete offline Kubernetes bundles for air-gapped deployments. Given a Kubernetes version and target OS (`el8` or `el9`), it auto-resolves component dependencies and packages binaries, container images, and system packages into ready-to-use deployment archives.

---

## 🚀 Key Features

- **Single Source of Truth Core Logic:** Centralized AI logic in [`skills/k8s_downloader_core.md`](skills/k8s_downloader_core.md) defining version resolution, mirror URLs, package tables, and Ansible SME bug fixes.
- **Multi-Model AGY Integration:** Native AGY (`agy` / Google Antigravity) skills for **Codex**, **Claude**, **Gemini**, and **OpenCode**.
- **Dynamic RPM Resolution:** Automated mirror scraping via [`tools/rpm-research.sh`](tools/rpm-research.sh) to eliminate 404 package errors from broken upstream links.
- **Offline Bundle Generation:** Packages required binaries (`kubeadm`, `kubectl`, `kubelet`, `etcd`, `helm`), container images (raw tarballs), and RPM system packages (`containerd.io`, `chrony`, `keepalived`) into structured archives (`binaries.tar.gz`, `images.tar.gz`, `packages.tar.gz`).

---

## 📁 Repository Structure

```
kubecargo-ai/
├── README.md                          <-- Project Overview & Quickstart
├── CLAUDE.md                          <-- Tech Lead instructions
├── PLAN-rpm-url-drift.md              <-- Architecture & drift mitigation plan
├── docs/
│   ├── agy-readme.md                  <-- Comprehensive AGY setup guide
│   └── opencode-readme.md             <-- OpenCode execution guide
├── scripts/
│   └── k8s_offline_downloader.sh      <-- Main offline bundle downloader script
├── skills/                            <-- AGY Skills Directory
│   ├── k8s_downloader_core.md         <-- SINGLE SOURCE OF TRUTH Core AI Logic
│   ├── claude.skill.md                <-- Claude skill for AGY
│   ├── claude-code.skill.md           <-- Claude Code wrapper for AGY
│   ├── codex.skill.md                 <-- OpenAI Codex skill for AGY
│   ├── gemini.skill.md                <-- Gemini skill for AGY
│   ├── gemini.prompt.md               <-- Gemini synthesis prompt for AGY
│   └── opencode.skill.md              <-- OpenCode skill for AGY
└── tools/
    └── rpm-research.sh                <-- AlmaLinux & Docker mirror RPM researcher
```

---

## 🤖 Using with Google Antigravity (AGY)

When using AGY (`agy`), activate the skill corresponding to your active model:

| Model | Skill File | AGY Skill Name |
|---|---|---|
| **Codex** | [`skills/codex.skill.md`](skills/codex.skill.md) | `k8s-offline-downloader-codex` |
| **Claude** | [`skills/claude.skill.md`](skills/claude.skill.md) | `k8s-offline-downloader-claude` |
| **Gemini** | [`skills/gemini.skill.md`](skills/gemini.skill.md) | `k8s-offline-downloader-gemini` |
| **OpenCode** | [`skills/opencode.skill.md`](skills/opencode.skill.md) | `k8s-offline-downloader-opencode` |

### Example Prompt in AGY
```text
Download all packages for Kubernetes v1.32.4 offline deployment targeting el9 at /tmp/k8s-bundle
```

---

## ⚙️ Manual Execution

You can also run the downloader script directly on any Linux build server with internet access:

```bash
# 1. Research live RPM versions
./tools/rpm-research.sh --target-os el9 --output rpm_versions.json

# 2. Run downloader script
./scripts/k8s_offline_downloader.sh \
  --k8s-version v1.32.4 \
  --target-os el9 \
  --arch amd64 \
  --output-dir /tmp/k8s-bundle \
  --rpm-config rpm_versions.json \
  --verify-checksums
```

---

## 📄 Documentation

For full setup guidelines and architecture details, refer to:
- [`docs/agy-readme.md`](docs/agy-readme.md): AGY Multi-Model Setup Guide.
- [`skills/k8s_downloader_core.md`](skills/k8s_downloader_core.md): Core AI workflow logic and SME troubleshooting notes.
