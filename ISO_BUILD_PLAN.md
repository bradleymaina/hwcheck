# Laptop Inspector ISO Build Plan

**Version**: 1.0  
**Date**: April 19, 2026  
**Target**: Debian 12 (Bookworm)-based Live ISO with integrated Laptop Inspector  
**ISO Size**: ~1.5GB (bootable, USB-ready)  
**Build Time**: 20-45 minutes  

---

## Phase 1: Prerequisites & Environment Setup

### 1.1 System Requirements Check
- [ ] Running Debian 12 (Bookworm) host or Ubuntu 22.04+ build host
- [ ] 10GB+ free disk space (for build artifacts and ISO)
- [ ] 4GB+ RAM available for build process
- [ ] Internet connectivity (for downloading packages)
- [ ] sudo/root access (required for live-build)

### 1.2 Install Build Dependencies
```bash
sudo apt-get update
sudo apt-get install -y \
  live-build \
  live-config \
  live-boot \
  isolinux \
  syslinux \
  syslinux-common \
  xorriso \
  grub-pc-bin \
  grub-efi-amd64-bin \
  mtools \
  python3 \
  python3-jinja2
```

### 1.3 Verify Installation
```bash
lb --version  # Should show live-build version
which isolinux  # Should return path
```

### 1.4 Create Build Workspace
```bash
# Create clean build directory
mkdir -p ~/hwcheck-iso-build
cd ~/hwcheck-iso-build
```

---

## Phase 2: Directory Structure Creation

### 2.1 Create ISO Build Skeleton
```
iso-build/
├── auto/
│   ├── config              # Live-build configuration (created in Phase 3)
│   └── clean               # Clean script (created in Phase 3)
│
├── config/
│   └── hooks/live/         # Live-build hooks (created in Phase 3)
│       ├── 10-install-packages.hook.chroot
│       ├── 20-install-app.hook.chroot
│       ├── 30-setup-skel.hook.chroot
│       ├── 40-register-service.hook.chroot
│       ├── 50-setup-desktop.hook.chroot
│       └── 60-cleanup.hook.chroot
│
├── includes.chroot/        # Files to include in ISO
│   ├── usr/local/bin/
│   │   ├── laptop-inspector        # Main diagnostic script (Phase 4)
│   │   └── laptop-inspector-cli    # CLI wrapper (Phase 4)
│   │
│   ├── opt/laptop-inspector/
│   │   ├── diagnostics/            # Diagnostic modules (Phase 4)
│   │   ├── reports/                # Report templates (Phase 4)
│   │   ├── hwinfo/                 # Hardware detection lib (Phase 4)
│   │   └── utils/                  # Utility scripts (Phase 4)
│   │
│   ├── etc/
│   │   ├── hostname                # Set to "laptop-inspector"
│   │   └── systemd/system/
│   │       └── laptop-inspector.service  # Auto-start service
│   │
│   └── etc/skel/
│       ├── Desktop/
│       │   └── Laptop_Inspector.desktop  # Copied to live user's Desktop
│       └── Reports/                      # Copied to live user's home at boot
│
├── Makefile                # Build automation script (Phase 3)
├── build.sh                # Wrapper for easy building (Phase 3)
├── README-ISO.md           # ISO-specific documentation (Phase 3)
│
└── live-image-amd64.hybrid.iso  # OUTPUT (generated after build)
```

### 2.2 Create Directory Tree
```bash
# Create all needed directories
mkdir -p iso-build/auto
mkdir -p iso-build/config/hooks/live
mkdir -p iso-build/includes.chroot/usr/local/bin
mkdir -p iso-build/includes.chroot/opt/laptop-inspector/{diagnostics,reports,hwinfo,utils}
mkdir -p iso-build/includes.chroot/etc/systemd/system
mkdir -p iso-build/includes.chroot/etc/skel/{Desktop,Reports}
```

---

## Phase 3: Configuration & Build Scripts

### 3.1 Create `auto/config` (Live-build Configuration)
**Purpose**: Configure what packages, locale, and behavior the ISO has

**Content**:
- Base packages (minimal Debian Bookworm)
- Diagnostic tools: `smartctl`, `dmidecode`, `lshw`, `inxi`, `acpi`, `hwinfo`
- Desktop environment: `lxde` (lightweight)
- Network tools: `curl`, `wget`, `iputils-ping`, `traceroute`, `netcat`
- Utilities: `ntfs-3g`, `dosfstools`, `vim`, `nano`, `git`
- Python 3 (required for rich HTML templating parity)
- Locale/timezone settings
- Boot configuration (UEFI + BIOS)

### 3.2 Create `config/hooks/live/` (Build Hooks)
**Purpose**: Custom scripts to run during ISO build process

**Hooks**:
1. `10-install-packages.hook.chroot` — Install additional APT packages
2. `20-install-app.hook.chroot` — Set executable bits and install app assets
3. `30-setup-skel.hook.chroot` — Populate `/etc/skel` (Desktop shortcut, Reports folder)
4. `40-register-service.hook.chroot` — Enable laptop-inspector.service
5. `50-setup-desktop.hook.chroot` — Configure LXDE desktop startup
6. `60-cleanup.hook.chroot` — Remove APT cache, clean artifacts

**Important**: Hook files must be placed under `config/hooks/live/` for live-build to run them.

### 3.3 Create `auto/clean` (Clean Script)
**Purpose**: Reset build state for fresh build

```bash
#!/bin/bash
lb clean --all
rm -f live-image-*.iso
rm -f live-image-*.hybrid.iso
```

### 3.4 Create `Makefile` (Build Automation)
**Targets**:
- `make config` — Run live-build config
- `make build` — Build the ISO
- `make clean` — Clean build artifacts
- `make rebuild` — Clean + build
- `make verify` — Check ISO integrity

### 3.5 Create `build.sh` (User-Friendly Wrapper)
**Features**:
- Check prerequisites
- Validate disk space
- Show build progress
- Handle errors gracefully
- Generate build report

**Execution relationship**:
- `build.sh` is the operator entrypoint and calls Make targets (`make config`, then `make build`).
- `Makefile` remains the single source of truth for build commands.

---

## Phase 4: Laptop Inspector Scripts & Components

### 4.1 Create Main Diagnostic Script
**File**: `includes.chroot/usr/local/bin/laptop-inspector`

**Components**:
```bash
#!/bin/bash

# Main entry point for diagnostics
# Includes:
# - CPU detection (dmidecode, lscpu)
# - RAM information (dmidecode, free)
# - GPU detection (lspci, glxinfo)
# - Display info (xrandr, EDID)
# - Battery health (/sys/class/power_supply/)
# - Storage audit (lsblk, smartctl, nvme-cli)
# - Security checks (TPM, encryption status)
# - Network tests (ping, DNS, connectivity)
# - Peripheral detection (USB, webcam, Bluetooth, audio)
# - Process monitoring (top consumers, count)
# - Battery fallback logic (return "Not Available in VM" if no battery device exists)
# - Health scoring (weighted calculation)
# - Report generation (TXT, HTML, CSV)
```

### 4.2 Create Report Generation Module
**File**: `includes.chroot/opt/laptop-inspector/reports/generator.sh`

**Features**:
- Text report template
- HTML report with styling
- CSV append for history
- Export to USB/network
- Summary statistics

### 4.3 Create Hardware Detection Library
**File**: `includes.chroot/opt/laptop-inspector/hwinfo/detection.sh`

**Utilities**:
- Safe command execution
- Error handling
- Hardware parsing
- Caching results
- Fallback rules

### 4.4 Create Utility Scripts
**Files**:
- `utils/colors.sh` — Terminal color formatting
- `utils/logger.sh` — Logging infrastructure
- `utils/config.sh` — Configuration defaults
- `utils/export.sh` — Export reports (USB, network, archive)

### 4.5 Create Desktop Shortcut
**File**: `includes.chroot/etc/skel/Desktop/Laptop_Inspector.desktop`

**Content**:
```ini
[Desktop Entry]
Version=1.0
Type=Application
Name=Laptop Inspector
Comment=Run hardware diagnostics
Exec=x-terminal-emulator -e laptop-inspector
Icon=utilities-system-monitor
Categories=System;
Terminal=true
```

### 4.6 Create Systemd Service
**File**: `includes.chroot/etc/systemd/system/laptop-inspector.service`

**Purpose**: Optional auto-start service (can be enabled/disabled by user)

---

## Phase 5: System Configuration

### 5.1 Configure Live User
**Content**:
- Do not pre-create `/home/liveuser` in includes.chroot
- Let `live-config` create the live user dynamically at boot
- Seed default user files via `/etc/skel` (Desktop shortcut, Reports folder)
- Ensure runtime ownership is applied to created home files

### 5.2 Configure Desktop Environment
**Content**:
- Set LXDE as default desktop manager
- Add menu shortcuts
- Configure wallpaper (optional branding)
- Set default terminal

### 5.3 Configure Network
**Content**:
- Enable systemd-resolved (DNS)
- Configure Wi-Fi driver loading
- Set up automatic ethernet at boot (if connected)

### 5.4 Configure Hostname
**Content**:
- Set to `laptop-inspector`
- Configure `/etc/hosts`

---

## Phase 6: Build Execution

### 6.1 Pre-Build Validation
```bash
# Check prerequisites
[ -d "auto/" ] && echo "✓ auto/ exists"
[ -d "includes.chroot/" ] && echo "✓ includes.chroot/ exists"
which lb && echo "✓ live-build installed"
sudo -n true && echo "✓ sudo access available"
```

### 6.2 Initialize Live-Build
```bash
sudo lb config \
  --architectures amd64 \
  --distribution bookworm \
  --archive-areas "main contrib non-free non-free-firmware" \
  --binary-images iso-hybrid \
  --iso-application "Laptop Inspector" \
  --iso-preparer "Laptop Inspector Project" \
  --iso-publisher "hwcheck" \
  --iso-volume "LAPTOP_INSPECTOR" \
  --bootappend-live "boot=live components quiet splash" \
  --bootloaders "grub-efi syslinux"
```

### 6.3 Execute Build
```bash
sudo lb build 2>&1 | tee build.log
```

**Build Steps** (automatic):
1. Bootstrap Debian system
2. Install packages
3. Run hook scripts
4. Configure bootloader
5. Create ISO filesystem
6. Compress and package
7. Generate manifest
8. Create hybrid ISO

### 6.4 Post-Build Validation
```bash
# Verify ISO exists and size
ls -lh live-image-amd64.hybrid.iso

# Verify ISO integrity
sha256sum live-image-amd64.hybrid.iso > SHA256SUMS
file live-image-amd64.hybrid.iso

# Test mounting (optional)
mkdir -p /tmp/iso-test
sudo mount -o loop,ro live-image-amd64.hybrid.iso /tmp/iso-test
ls /tmp/iso-test
sudo umount /tmp/iso-test
```

---

## Phase 7: Testing & Validation

### 7.1 ISO Structure Validation
- [ ] ISO boots in UEFI mode (simulation)
- [ ] ISO boots in BIOS/Legacy mode (simulation)
- [ ] File structure intact
- [ ] Scripts have correct permissions (755)
- [ ] No build artifacts in final ISO

### 7.2 Functional Testing (Virtual Machine)
- [ ] QEMU: Boot with UEFI
- [ ] QEMU: Boot with BIOS
- [ ] VirtualBox: Allocate 2GB RAM, boot from ISO
- [ ] Verify liveuser login works
- [ ] Desktop loads successfully
- [ ] Terminal opens correctly

**Note**: Keep hybrid ISO output (`--binary-images iso-hybrid`) for reliable QEMU `-cdrom` tests across BIOS and UEFI.

### 7.3 Script Execution Testing
- [ ] `laptop-inspector` command available
- [ ] Scripts run without errors
- [ ] Reports generate in ~/Reports
- [ ] CSV history file created
- [ ] HTML report renders in browser
- [ ] Battery section reports "Not Available in VM" in QEMU/VirtualBox (not FAIL)

### 7.4 Hardware Detection (If Possible)
- [ ] Test on actual hardware (if available)
- [ ] Verify all diagnostics run
- [ ] Check USB export functionality

---

## Phase 8: Deployment Artifacts

### 8.1 Generate ISO Release Files
```bash
# Create deliverables directory
mkdir -p releases/v1.0/

# Copy ISO
cp live-image-amd64.hybrid.iso releases/v1.0/laptop-inspector-1.0-amd64.iso

# Generate checksums
sha256sum releases/v1.0/laptop-inspector-1.0-amd64.iso > releases/v1.0/SHA256SUMS

# Create README for release
cat > releases/v1.0/README.txt << 'EOF'
Laptop Inspector ISO v1.0
==========================
Bootable diagnostic tool for pre-OS hardware inspection

Files:
- laptop-inspector-1.0-amd64.iso (~1.5GB)
- SHA256SUMS (for verification)

Using Etcher, Rufus, or Ventoy:
1. Download ISO
2. Use Etcher/Rufus to write to USB
3. Boot from USB on target machine
4. Click "Laptop Inspector" desktop shortcut
5. Reports saved to ~/Reports/

For details, see DOCS.md
EOF
```

### 8.2 Create Installation Instructions
- [ ] USB creation guide
- [ ] Boot key combinations (by manufacturer)
- [ ] Troubleshooting guide
- [ ] Post-run report export instructions

---

## Phase 9: Documentation Updates

### 9.1 Update Main DOCS.md
- [ ] Add ISO version info
- [ ] Add build date/commit hash
- [ ] Link to release artifacts

### 9.2 Create README-ISO.md
**Content**:
- ISO-specific quick start
- Supported hardware matrix
- Known issues
- Troubleshooting for ISO boot

### 9.3 Create CHANGELOG.md
**Content**:
- Version 1.0 initial release
- Features included
- Known limitations
- Future roadmap

---

## Phase 10: Git & Repository Management

### 10.1 Commit Build Changes
```bash
git add iso-build/
git add ISO_BUILD_PLAN.md
git commit -m "feat(iso): add ISO build structure and scripts"
```

### 10.2 Create Release Tag
```bash
git tag -a v1.0-iso -m "Laptop Inspector ISO v1.0"
git push origin v1.0-iso
```

### 10.3 Optional: CI/CD Pipeline
- [ ] GitHub Actions workflow for automated builds
- [ ] Build triggers on tag push
- [ ] Auto-upload to releases

---

## Estimated Timeline

| Phase | Task | Time | Notes |
|-------|------|------|-------|
| 1 | Prerequisites setup | 5-10 min | Depends on package download speed |
| 2 | Directory creation | 2 min | Quick |
| 3 | Config & scripts | 15-20 min | Creating files |
| 4 | Diagnostic scripts | 20-30 min | Shell script coding |
| 5 | System config | 5-10 min | Configuration files |
| 6 | Build execution | 20-45 min | Live-build does this |
| 7 | Testing & validation | 15-30 min | VM testing |
| 8-9 | Deployment & docs | 10-15 min | Finalization |
| 10 | Git & release | 5 min | Commit and tag |
| **TOTAL** | **Full Build** | **~2-3 hours** | First time (subsequent builds faster) |

---

## Critical Decision Points

### D1: Base Distribution
**Question**: Should we use Ubuntu 22.04 LTS, Ubuntu 24.04 LTS, or Debian 12?
- **Ubuntu 22.04 LTS**: Stable, long support, broad package availability
- **Ubuntu 24.04 LTS**: Newer but may have fewer tested packages
- **Debian 12 (recommended)**: More minimal, broader hardware support

**Decision**: Use **Debian 12 (Bookworm)** for first build consistency and stronger bare-metal compatibility.

---

### D2: Desktop Environment
**Question**: LXDE, Xfce, or minimal (no DE)?
- **LXDE** (recommended): Minimal overhead (~200MB), includes GUI
- **Xfce**: More polished but heavier
- **Minimal**: Smallest ISO, only CLI (loses desktop shortcut convenience)

**Decision**: Use **LXDE** for balance of functionality and size

---

### D3: ISO Size Target
**Question**: Keep ~1.5GB or minimize further?
- **~1.5GB** (current plan): All diagnostic tools + desktop
- **~800MB**: Remove desktop environment, CLI only
- **~2GB**: Add more tools (clonezilla, gparted, etc.)

**Decision**: Keep ~1.5GB (good balance for USB drives)

---

## Rollback Plan (If Build Fails)

1. Check `build.log` for error details
2. Run `make clean` to reset state
3. Verify prerequisites are installed
4. Check disk space (`df -h`)
5. Run individual hooks manually to isolate problem
6. Adjust config in `auto/config` if needed
7. Retry build

---

## Success Criteria

✅ **Build Successful if:**
1. ISO file created at `live-image-amd64.hybrid.iso` (~1.5GB)
2. ISO has valid hybrid format (dual UEFI + BIOS boot)
3. Boots in QEMU/VirtualBox
4. `laptop-inspector` command runs without errors
5. Reports generated to `/home/liveuser/Reports/`
6. Desktop shortcut visible and functional
7. SHA256 checksum matches re-generated sum

---

## Next Steps

**Upon Approval:**
1. Create all script files (Phases 3-5)
2. Initialize live-build configuration
3. Execute build (`make build` or `build.sh`)
4. Validate ISO artifacts
5. Document build results
6. Create release package

---

## Questions Before Proceeding?

- Any changes to directory structure?
- Different diagnostic tools to include?
- Different base OS/distribution?
- Additional build hooks needed?
- Specific testing requirements?
