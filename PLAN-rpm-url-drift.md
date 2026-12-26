# RPM URL Drift & Script Gaps — Implementation Plan

> **For agentic workers:** Use `/dispatch` or subagent-driven-development to implement task-by-task.

**Goal:** Fix 9 confirmed bugs in `scripts/k8s_offline_downloader.sh` and `tools/rpm-research.sh` that cause silent 404 failures, confusing host-OS detection, incomplete dry-run output, and dead code.

**Architecture:** All changes are within two bash scripts. No new files are created. Each fix is an isolated, verifiable edit. Tests are bash-level: `bash -n` (syntax), `--dry-run` output inspection, and `curl -I` HTTP checks.

**Tech Stack:** Bash 4+, curl, jq, AlmaLinux mirror (repo.almalinux.org), Docker RPM mirror

---

## File Map

| File | Tasks |
|------|-------|
| `scripts/k8s_offline_downloader.sh` | T1, T2, T3, T4, T5, T6, T7 |
| `tools/rpm-research.sh` | T3-rpm, T8 |

---

## Task 1: Fix el9 `unzip` URL (404 confirmed)

**Files:**
- Modify: `scripts/k8s_offline_downloader.sh`

**Evidence:** `curl -I .../unzip-6.0-56.el9.x86_64.rpm` → HTTP 404. `unzip-6.0-59.el9.x86_64.rpm` → HTTP 200.

- [ ] **Step 1: Locate the UNZIP_RPM_URLS block for el9**
  In `setup_rpm_tables()`, find the else-branch (el9), around line 676:
  ```bash
  UNZIP_RPM_URLS=(
      "${ALMA_BASEOS_BASE}/unzip-6.0-56.el9.x86_64.rpm"
      "${ALMA_VAULT_BASE}/9.5/BaseOS/${ARCH_RPM}/os/Packages/unzip-6.0-56.el9.x86_64.rpm"
      "${ALMA_VAULT_BASE}/9.4/BaseOS/${ARCH_RPM}/os/Packages/unzip-6.0-56.el9.x86_64.rpm"
  )
  ```

- [ ] **Step 2: Replace with correct version**
  ```bash
  UNZIP_RPM_URLS=(
      "${ALMA_BASEOS_BASE}/unzip-6.0-59.el9.x86_64.rpm"
      "${ALMA_VAULT_BASE}/9.5/BaseOS/${ARCH_RPM}/os/Packages/unzip-6.0-59.el9.x86_64.rpm"
      "${ALMA_VAULT_BASE}/9.4/BaseOS/${ARCH_RPM}/os/Packages/unzip-6.0-59.el9.x86_64.rpm"
  )
  ```

- [ ] **Step 3: Verify syntax**
  Run: `bash -n scripts/k8s_offline_downloader.sh`
  Expected: (no output, exit 0)

- [ ] **Step 4: Verify the new URL resolves**
  Run: `curl -sS -o /dev/null -w "%{http_code}" "https://repo.almalinux.org/almalinux/9/BaseOS/x86_64/os/Packages/unzip-6.0-59.el9.x86_64.rpm"`
  Expected: `200`

- [ ] **Step 5: Commit**
  ```
  git add scripts/k8s_offline_downloader.sh
  git commit -m "fix: update el9 unzip RPM version 56→59 (6.0-56 returns 404)"
  ```

---

## Task 2: Fix el9 perl RPM versions (50+ packages, all `480.el9` → `481.1.el9_6`)

**Files:**
- Modify: `scripts/k8s_offline_downloader.sh`

**Evidence:**  
- `perl-interpreter-5.32.1-480.el9.x86_64.rpm` → HTTP 404 in both BaseOS and AppStream  
- `perl-interpreter-5.32.1-481.1.el9_6.x86_64.rpm` in AppStream → HTTP 200  
- Same pattern for `perl-B`, `perl-AutoLoader`, and all packages bearing build suffix `480.el9`  
- Packages on independent release cadence (`perl-Carp-1.50-460.el9`, `perl-Digest-1.19-4.el9` etc.) are unaffected — leave them alone.

- [ ] **Step 1: Replace the entire el9 PERL_RPMS array**
  In `setup_rpm_tables()`, locate the `else` branch (el9) around line 586. Replace the PERL_RPMS array with the corrected versions below. Only packages whose build tag was `480.el9` get bumped to `481.1.el9_6`; all others stay as-is.

  ```bash
  PERL_RPMS=(
      "perl-interpreter-5.32.1-481.1.el9_6.${ARCH_RPM}.rpm"
      "perl-libs-5.32.1-481.1.el9_6.${ARCH_RPM}.rpm"
      "perl-AutoLoader-5.74-481.1.el9_6.noarch.rpm"
      "perl-B-1.80-481.1.el9_6.${ARCH_RPM}.rpm"
      "perl-base-2.27-481.1.el9_6.noarch.rpm"
      "perl-Carp-1.50-460.el9.noarch.rpm"
      "perl-Class-Struct-0.66-481.1.el9_6.noarch.rpm"
      "perl-constant-1.33-461.el9.noarch.rpm"
      "perl-Data-Dumper-2.174-462.el9.${ARCH_RPM}.rpm"
      "perl-Digest-1.19-4.el9.noarch.rpm"
      "perl-Digest-MD5-2.58-4.el9.${ARCH_RPM}.rpm"
      "perl-Encode-3.08-462.el9.${ARCH_RPM}.rpm"
      "perl-Errno-1.30-481.1.el9_6.${ARCH_RPM}.rpm"
      "perl-Exporter-5.74-461.el9.noarch.rpm"
      "perl-Fcntl-1.13-481.1.el9_6.${ARCH_RPM}.rpm"
      "perl-File-Basename-2.85-481.1.el9_6.noarch.rpm"
      "perl-FileHandle-2.03-481.1.el9_6.noarch.rpm"
      "perl-File-Path-2.18-4.el9.noarch.rpm"
      "perl-File-stat-1.09-481.1.el9_6.noarch.rpm"
      "perl-File-Temp-0.231.100-4.el9.noarch.rpm"
      "perl-Getopt-Long-2.52-4.el9.noarch.rpm"
      "perl-Getopt-Std-1.12-481.1.el9_6.noarch.rpm"
      "perl-HTTP-Tiny-0.076-461.el9.noarch.rpm"
      "perl-if-0.60.800-481.1.el9_6.noarch.rpm"
      "perl-IO-1.43-481.1.el9_6.${ARCH_RPM}.rpm"
      "perl-IO-Socket-IP-0.41-5.el9.noarch.rpm"
      "perl-IO-Socket-SSL-2.073-1.el9.noarch.rpm"
      "perl-IPC-Open3-1.21-481.1.el9_6.noarch.rpm"
      "perl-libnet-3.13-4.el9.noarch.rpm"
      "perl-MIME-Base64-3.16-4.el9.${ARCH_RPM}.rpm"
      "perl-Mozilla-CA-20200520-6.el9.noarch.rpm"
      "perl-mro-1.23-481.1.el9_6.${ARCH_RPM}.rpm"
      "perl-NDBM_File-1.15-481.1.el9_6.${ARCH_RPM}.rpm"
      "perl-Net-SSLeay-1.92-2.el9.${ARCH_RPM}.rpm"
      "perl-overload-1.31-481.1.el9_6.noarch.rpm"
      "perl-overloading-0.02-481.1.el9_6.noarch.rpm"
      "perl-parent-0.238-460.el9.noarch.rpm"
      "perl-PathTools-3.78-461.el9.${ARCH_RPM}.rpm"
      "perl-Pod-Escapes-1.07-460.el9.noarch.rpm"
      "perl-podlators-4.14-460.el9.noarch.rpm"
      "perl-Pod-Perldoc-3.28.01-461.el9.noarch.rpm"
      "perl-Pod-Simple-3.42-4.el9.noarch.rpm"
      "perl-Pod-Usage-2.01-4.el9.noarch.rpm"
      "perl-POSIX-1.94-481.1.el9_6.${ARCH_RPM}.rpm"
      "perl-Scalar-List-Utils-1.56-461.el9.${ARCH_RPM}.rpm"
      "perl-SelectSaver-1.02-481.1.el9_6.noarch.rpm"
      "perl-Socket-2.031-4.el9.${ARCH_RPM}.rpm"
      "perl-Storable-3.21-460.el9.${ARCH_RPM}.rpm"
      "perl-subs-1.03-481.1.el9_6.noarch.rpm"
      "perl-Symbol-1.08-481.1.el9_6.noarch.rpm"
      "perl-Term-ANSIColor-5.01-461.el9.noarch.rpm"
      "perl-Term-Cap-1.17-460.el9.noarch.rpm"
      "perl-Text-ParseWords-3.30-460.el9.noarch.rpm"
      "perl-Text-Tabs+Wrap-2013.0523-460.el9.noarch.rpm"
      "perl-Time-Local-1.300-7.el9.noarch.rpm"
      "perl-URI-5.09-3.el9.noarch.rpm"
      "perl-vars-1.05-481.1.el9_6.noarch.rpm"
  )
  ```

- [ ] **Step 2: Fix PERL_RPM_BASE for el9 (perl moved from BaseOS to AppStream)**
  In the same el9 else-branch, change:
  ```bash
  PERL_RPM_BASE="${ALMA_BASEOS_BASE}"
  PERL_RPM_APPSTREAM="${ALMA_APPSTREAM_BASE}"
  ```
  To:
  ```bash
  PERL_RPM_BASE="${ALMA_APPSTREAM_BASE}"
  PERL_RPM_APPSTREAM="${ALMA_BASEOS_BASE}"
  ```
  Rationale: perl-interpreter and all `481.1.el9_6` packages are now in AppStream. BaseOS is the fallback.

- [ ] **Step 3: Verify syntax**
  Run: `bash -n scripts/k8s_offline_downloader.sh`
  Expected: exit 0, no output

- [ ] **Step 4: Spot-check 3 representative URLs**
  Run:
  ```bash
  curl -sS -o /dev/null -w "%{http_code}\n" \
    "https://repo.almalinux.org/almalinux/9/AppStream/x86_64/os/Packages/perl-interpreter-5.32.1-481.1.el9_6.x86_64.rpm"
  curl -sS -o /dev/null -w "%{http_code}\n" \
    "https://repo.almalinux.org/almalinux/9/AppStream/x86_64/os/Packages/perl-libs-5.32.1-481.1.el9_6.x86_64.rpm"
  curl -sS -o /dev/null -w "%{http_code}\n" \
    "https://repo.almalinux.org/almalinux/9/AppStream/x86_64/os/Packages/perl-AutoLoader-5.74-481.1.el9_6.noarch.rpm"
  ```
  Expected: three `200` responses

- [ ] **Step 5: Commit**
  ```
  git add scripts/k8s_offline_downloader.sh
  git commit -m "fix: update el9 perl RPMs 480.el9→481.1.el9_6 and move PERL_RPM_BASE to AppStream"
  ```

---

## Task 3: Fix `rpm-research.sh` perl-interpreter search (wrong repo)

**Files:**
- Modify: `tools/rpm-research.sh`

**Evidence:** `find_rpm "$BASEOS" "^perl-interpreter-"` returns nothing. The package is in AppStream (confirmed by live mirror scrape).

- [ ] **Step 1: Locate and update perl-interpreter search**
  Find (~line 200):
  ```bash
  echo "[perl-interpreter]"
  perl_rpm=""
  if find_rpm "$BASEOS" "^perl-interpreter-" "perl-interpreter"; then
      perl_rpm="$LAST_RPM_FILENAME"
  fi
  ```
  Change `"$BASEOS"` to `"$APPSTREAM"`:
  ```bash
  echo "[perl-interpreter]"
  perl_rpm=""
  if find_rpm "$APPSTREAM" "^perl-interpreter-" "perl-interpreter"; then
      perl_rpm="$LAST_RPM_FILENAME"
  fi
  ```

- [ ] **Step 2: Verify syntax**
  Run: `bash -n tools/rpm-research.sh`
  Expected: exit 0

- [ ] **Step 3: Run rpm-research and confirm perl-interpreter is found**
  Run: `bash tools/rpm-research.sh --target-os el9 --output /tmp/rpm_test_fix.json 2>&1 | grep -E "perl-interpreter|Found"`
  Expected output includes: `OK  perl-interpreter: perl-interpreter-5.32.1-481.1.el9_6.x86_64.rpm` and `Found 14/14`

- [ ] **Step 4: Commit**
  ```
  git add tools/rpm-research.sh
  git commit -m "fix: search AppStream (not BaseOS) for perl-interpreter in rpm-research.sh"
  ```

---

## Task 4: Fix Host OS detection on non-RHEL systems

**Files:**
- Modify: `scripts/k8s_offline_downloader.sh`

**Evidence:** On WSL Ubuntu 24, `/etc/os-release` has `VERSION_ID="24.04"` → `HOST_OS_EL="el24"`, logged confusingly as "Host OS (el24) != target".

- [ ] **Step 1: Locate `detect_host_os()`** (~line 367)
  Current code:
  ```bash
  detect_host_os() {
      HOST_OS_VERSION_ID=""
      HOST_OS_EL=""
      if [[ -f /etc/os-release ]]; then
          HOST_OS_VERSION_ID=$(grep -oP 'VERSION_ID="\K[^"]+' /etc/os-release 2>/dev/null | cut -d. -f1 || echo "")
      fi
      if [[ -n "$HOST_OS_VERSION_ID" ]]; then
          HOST_OS_EL="el${HOST_OS_VERSION_ID}"
      fi
      IS_EL9=0
      if [[ "$HOST_OS_VERSION_ID" == "9" ]]; then
          IS_EL9=1
      fi
      log_debug "Host OS: el${HOST_OS_VERSION_ID:-unknown}, IS_EL9=${IS_EL9}"
  }
  ```

- [ ] **Step 2: Replace with version-guard**
  ```bash
  detect_host_os() {
      HOST_OS_VERSION_ID=""
      HOST_OS_EL=""
      if [[ -f /etc/os-release ]]; then
          HOST_OS_VERSION_ID=$(grep -oP 'VERSION_ID="\K[^"]+' /etc/os-release 2>/dev/null | cut -d. -f1 || echo "")
      fi
      # Only set HOST_OS_EL for known RHEL-family versions (8 or 9).
      # Non-RHEL hosts (Ubuntu, Debian, macOS) must use the mirror-download fallback path.
      if [[ "$HOST_OS_VERSION_ID" == "8" || "$HOST_OS_VERSION_ID" == "9" ]]; then
          HOST_OS_EL="el${HOST_OS_VERSION_ID}"
      else
          HOST_OS_EL=""
          log_info "Host OS: non-RHEL (VERSION_ID=${HOST_OS_VERSION_ID:-unknown}) — RPMs will be fetched from AlmaLinux mirrors"
      fi
      IS_EL9=0
      if [[ "$HOST_OS_VERSION_ID" == "9" ]]; then
          IS_EL9=1
      fi
      log_debug "HOST_OS_EL=${HOST_OS_EL:-<non-rhel>}, IS_EL9=${IS_EL9}"
  }
  ```

- [ ] **Step 3: Verify syntax + dry-run output no longer says `el24`**
  Run: `bash scripts/k8s_offline_downloader.sh --k8s-version v1.32.4 --target-os el9 --output-dir /tmp/k8scargo-test --dry-run 2>&1 | grep -i "host os"`
  Expected: `[INFO]  Host OS: non-RHEL (VERSION_ID=24) — RPMs will be fetched from AlmaLinux mirrors`
  Must NOT contain: `el24`

- [ ] **Step 4: Commit**
  ```
  git add scripts/k8s_offline_downloader.sh
  git commit -m "fix: suppress garbage HOST_OS_EL on non-RHEL hosts (WSL/Ubuntu/macOS)"
  ```

---

## Task 5: Add dry-run output for Phase 3 keepalived+perl URLs

**Files:**
- Modify: `scripts/k8s_offline_downloader.sh`

**Problem:** When `HOST_OS_EL != TARGET_EL` and no existing bundle, `download_packages()` reaches the else-branch that downloads keepalived+perl from AlmaLinux mirrors. The entire URL loop is inside `[[ $DRY_RUN -eq 0 ]]`, so dry-run shows the section header but no URLs.

- [ ] **Step 1: Locate the keepalived else-branch in `download_packages()`** (~line 1692)
  Find the block:
  ```bash
  else
      # Download keepalived RPMs from AlmaLinux mirrors for target OS
      log_info "  Downloading keepalived ${TARGET_EL} RPMs from AlmaLinux mirrors..."
      if [[ $DRY_RUN -eq 0 ]]; then
          # Core keepalived RPMs (from setup_rpm_tables)
          for url in "${KA_CORE_RPMS[@]}"; do
              ...
          done
          # Perl dependency RPMs (from setup_rpm_tables)
          ...
      fi
  fi
  ```

- [ ] **Step 2: Add dry-run echo branch before the real download block**
  Replace the inner block with:
  ```bash
  else
      # Download keepalived RPMs from AlmaLinux mirrors for target OS
      log_info "  Downloading keepalived ${TARGET_EL} RPMs from AlmaLinux mirrors..."
      if [[ $DRY_RUN -eq 1 ]]; then
          for url in "${KA_CORE_RPMS[@]}"; do
              echo "  [DRY-RUN] Would download: $(basename "$url")"
              echo "            URL: ${url}"
          done
          echo "  [DRY-RUN] Would download: ${#PERL_RPMS[@]} perl dependency RPMs from ${PERL_RPM_BASE}"
      elif [[ $DRY_RUN -eq 0 ]]; then
          # Core keepalived RPMs (from setup_rpm_tables)
          for url in "${KA_CORE_RPMS[@]}"; do
              local rpm_name
              rpm_name=$(basename "$url")
              download_file "$url" "${pkgdir}/${rpm_name}" "${rpm_name}" || true
          done

          # Perl dependency RPMs (from setup_rpm_tables)
          local perl_downloaded=0
          local perl_failed=0
          for rpm_name in "${PERL_RPMS[@]}"; do
              if download_file "${PERL_RPM_BASE}/${rpm_name}" "${pkgdir}/${rpm_name}" "${rpm_name}"; then
                  perl_downloaded=$((perl_downloaded + 1))
              else
                  # Try AppStream as fallback
                  if download_file "${PERL_RPM_APPSTREAM}/${rpm_name}" "${pkgdir}/${rpm_name}" "${rpm_name}"; then
                      perl_downloaded=$((perl_downloaded + 1))
                  else
                      perl_failed=$((perl_failed + 1))
                      log_debug "  Could not download: ${rpm_name}"
                  fi
              fi
          done
          log_info "  Downloaded ${perl_downloaded} perl RPMs (${perl_failed} failed)"
          keepalived_downloaded=1
      fi
  fi
  ```

  Do the same for the tier-3 fallback block inside the `[[ "$HOST_OS_EL" == "$TARGET_EL" ]]` branch (same logic — it also silently skips dry-run for the per-RPM loops).

- [ ] **Step 3: Verify dry-run now shows keepalived URLs**
  Run: `bash scripts/k8s_offline_downloader.sh --k8s-version v1.32.4 --target-os el9 --output-dir /tmp/k8scargo-test --dry-run 2>&1 | grep -A2 "keepalived.*el9"`
  Expected: Lines starting with `[DRY-RUN] Would download:` for core RPMs

- [ ] **Step 4: Commit**
  ```
  git add scripts/k8s_offline_downloader.sh
  git commit -m "fix: show keepalived+perl RPM URLs in dry-run mode (Phase 3)"
  ```

---

## Task 6: Add dry-run output for Phase 4 tar/unzip/zip URLs

**Files:**
- Modify: `scripts/k8s_offline_downloader.sh`

**Problem:** In `download_other_files()`, when host OS is non-RHEL and no existing bundle, the tar/unzip/zip download loops are inside `[[ $DRY_RUN -eq 0 ]]` and produce no output in dry-run.

- [ ] **Step 1: Locate the non-RHEL else-branch in `download_other_files()`** (~line 2007)
  Find:
  ```bash
  else
      # Not matching host and no existing bundle — download from AlmaLinux mirrors for target OS
      log_info "  Host OS (${HOST_OS_EL:-unknown}) != target (${TARGET_EL}). Downloading ${TARGET_EL} RPMs from AlmaLinux mirrors..."
      if [[ $DRY_RUN -eq 0 ]]; then
          # tar RPM — try multiple known versions
          local tar_ok=0
          for tar_url in "${TAR_RPM_URLS[@]}"; do
              ...
          done
          ...
      fi
  fi
  ```

- [ ] **Step 2: Add dry-run echo branch**
  Insert before the `[[ $DRY_RUN -eq 0 ]]` block:
  ```bash
  if [[ $DRY_RUN -eq 1 ]]; then
      echo "  [DRY-RUN] Would download tar RPM: $(basename "${TAR_RPM_URLS[0]}")"
      echo "            URL: ${TAR_RPM_URLS[0]}"
      echo "  [DRY-RUN] Would download unzip RPM: $(basename "${UNZIP_RPM_URLS[0]}")"
      echo "            URL: ${UNZIP_RPM_URLS[0]}"
      echo "  [DRY-RUN] Would download zip RPM: $(basename "${ZIP_RPM_URLS[0]}")"
      echo "            URL: ${ZIP_RPM_URLS[0]}"
  elif [[ $DRY_RUN -eq 0 ]]; then
      ... (existing download block, unchanged) ...
  fi
  ```

- [ ] **Step 3: Verify dry-run now shows tar/unzip/zip URLs**
  Run: `bash scripts/k8s_offline_downloader.sh --k8s-version v1.32.4 --target-os el9 --output-dir /tmp/k8scargo-test --dry-run 2>&1 | grep -E "DRY-RUN.*tar|DRY-RUN.*unzip|DRY-RUN.*zip"`
  Expected: 3 lines with `[DRY-RUN] Would download tar/unzip/zip RPM:`

- [ ] **Step 4: Commit**
  ```
  git add scripts/k8s_offline_downloader.sh
  git commit -m "fix: show tar/unzip/zip RPM URLs in dry-run mode (Phase 4)"
  ```

---

## Task 7: Remove dead `copy_rpms_from_bundle()` function

**Files:**
- Modify: `scripts/k8s_offline_downloader.sh`

**Evidence:** Function is defined inside `download_packages()` around line 1519 but is never invoked anywhere in the script. All bundle-copy logic uses inline `tar` commands.

- [ ] **Step 1: Locate and delete the dead function**
  Find and delete the block:
  ```bash
  # --- Helper: copy RPMs from existing bundle by wildcard ---
  copy_rpms_from_bundle() {
      local pattern="$1"
      local description="$2"
      local copied=0
      if [[ -n "$EXISTING_BUNDLE" && -f "${EXISTING_BUNDLE}/packages.tar.gz" ]]; then
          log_info "  Copying ${description} from existing bundle..."
          if [[ $DRY_RUN -eq 0 ]]; then
              # Use tar to list matching files first, then extract
              local matched
              matched=$(tar -tzf "${EXISTING_BUNDLE}/packages.tar.gz" 2>/dev/null | grep -E "${pattern}" || true)
              if [[ -n "$matched" ]]; then
                  echo "$matched" | while IFS= read -r entry; do
                      tar -xzf "${EXISTING_BUNDLE}/packages.tar.gz" -C "${WORK_DIR}" "$entry" 2>/dev/null || true
                  done
                  copied=$(echo "$matched" | wc -l)
                  log_info "  Copied ${copied} ${description} files from existing bundle"
              else
                  log_warn "  No ${description} found in existing bundle"
              fi
          fi
      fi
      return $copied
  }
  ```

- [ ] **Step 2: Verify syntax and grep confirms no call sites**
  Run:
  ```bash
  bash -n scripts/k8s_offline_downloader.sh && echo "syntax OK"
  grep -n "copy_rpms_from_bundle" scripts/k8s_offline_downloader.sh
  ```
  Expected: `syntax OK` and no output from grep

- [ ] **Step 3: Commit**
  ```
  git add scripts/k8s_offline_downloader.sh
  git commit -m "chore: remove dead copy_rpms_from_bundle() helper (was never called)"
  ```

---

## Task 8: Add `--arch` parameter to `rpm-research.sh`

**Files:**
- Modify: `tools/rpm-research.sh`

**Problem:** All mirror URLs are hardcoded to `x86_64`. Users generating bundles for arm64 nodes get wrong RPM filenames in `rpm_versions.json`.

- [ ] **Step 1: Add ARCH variable and `--arch` argument parsing**
  After the existing defaults section (~line 18), add:
  ```bash
  ARCH_RPM="x86_64"   # default
  ```

  In the `while [[ $# -gt 0 ]]` arg-parse loop, add before the `*` catch-all:
  ```bash
  --arch)
      case "${2:?--arch requires a value (amd64 or arm64)}" in
          amd64)  ARCH_RPM="x86_64"  ;;
          arm64)  ARCH_RPM="aarch64" ;;
          x86_64) ARCH_RPM="x86_64"  ;;
          aarch64)ARCH_RPM="aarch64" ;;
          *)
              echo "ERROR: --arch must be 'amd64' or 'arm64', got: $2" >&2
              usage
              ;;
      esac
      shift 2
      ;;
  ```

- [ ] **Step 2: Update usage() to document the new flag**
  Add to the options block in `usage()`:
  ```
    --arch amd64|arm64    Target architecture (default: amd64 / x86_64)
  ```

- [ ] **Step 3: Replace all hardcoded `x86_64` in mirror URL construction with `${ARCH_RPM}`**
  Change:
  ```bash
  APPSTREAM="${ALMA_BASE}/AppStream/x86_64/os/Packages"
  BASEOS="${ALMA_BASE}/BaseOS/x86_64/os/Packages"
  DOCKER_BASE="https://download.docker.com/linux/centos/${ALMA_VER}/x86_64/stable/Packages"
  ```
  To:
  ```bash
  APPSTREAM="${ALMA_BASE}/AppStream/${ARCH_RPM}/os/Packages"
  BASEOS="${ALMA_BASE}/BaseOS/${ARCH_RPM}/os/Packages"
  DOCKER_BASE="https://download.docker.com/linux/centos/${ALMA_VER}/${ARCH_RPM}/stable/Packages"
  ```

  Also update the summary echo lines and JSON output to reference `${ARCH_RPM}`.

- [ ] **Step 4: Add `--arch` to the echo header**
  Change:
  ```bash
  echo "==> rpm-research.sh: target-os=${TARGET_OS}"
  ```
  To:
  ```bash
  echo "==> rpm-research.sh: target-os=${TARGET_OS}  arch=${ARCH_RPM}"
  ```

- [ ] **Step 5: Verify syntax**
  Run: `bash -n tools/rpm-research.sh`
  Expected: exit 0

- [ ] **Step 6: Smoke test with default (x86_64)**
  Run: `bash tools/rpm-research.sh --target-os el9 --output /tmp/rpm_arch_test.json 2>&1 | grep "arch="`
  Expected: `==> rpm-research.sh: target-os=el9  arch=x86_64`

- [ ] **Step 7: Commit**
  ```
  git add tools/rpm-research.sh
  git commit -m "feat: add --arch amd64|arm64 parameter to rpm-research.sh"
  ```

---

## Final Validation

After all tasks complete, run the full dry-run and confirm clean output:

```bash
bash scripts/k8s_offline_downloader.sh \
  --k8s-version v1.32.4 \
  --target-os el9 \
  --output-dir /tmp/k8scargo-final-test \
  --dry-run 2>&1
```

**Expected:**
- No `el24` in output
- Host OS line reads `non-RHEL`
- Phase 3 shows keepalived core RPM URLs
- Phase 4 shows tar/unzip/zip URLs
- `unzip-6.0-59.el9` appears (not `56`)
- Exit 0 (all phases ✓)

---

## Execution Options

**Option A — Inline (recommended — all changes are in 2 files):**
Implement Tasks 1–8 sequentially. Each task has a commit checkpoint.

**Option B — Parallel via `/dispatch`:**
Tasks 1+7 (unzip + dead code) and Task 8 (rpm-research.sh) are fully independent and can run in parallel. Tasks 2+3 share perl context and should run sequentially.
