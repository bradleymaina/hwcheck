# Laptop Inspector — Complete Documentation

## Overview

**Laptop Inspector** is a comprehensive diagnostic tool available in two variants:

### Variant 1: Windows CMD Tool (Main Branch)
A portable, single-file Windows diagnostic tool for running hardware and software audits directly in Windows. Requires no installation—simply run `LaptopInspector.bat` and get detailed inspection reports.

**Key Characteristics:**
- **Portable**: USB-friendly, runs directly from any Windows machine
- **Lightweight**: Single `.bat` file (~150KB)
- **Standalone**: No dependencies or installation required
- **Fast**: Complete inspection in seconds
- **Multi-format Output**: TXT, CSV, and HTML reports

### Variant 2: Linux Bootable ISO (This Branch - iso-bootable)
A bootable ISO based on Ubuntu/Debian for **pre-OS hardware audits**. Run on any PC/laptop without an installed operating system to verify hardware before OS installation.

**Key Characteristics:**
- **Bootable**: USB-bootable ISO, no OS dependencies
- **Pre-OS Environment**: Full diagnostics before OS installation
- **Live System**: Runs entirely from RAM/USB (non-destructive)
- **Complete Feature Parity**: Preserves all Windows variant checks (CPU, RAM, Battery, Storage, Security, Network, Peripherals, Performance)
- **Multi-format Output**: TXT, CSV, HTML reports (saved to USB or network)
- **Comprehensive**: 50+ hardware and software checks adapted for UEFI/BIOS level diagnostics

---

## ℹ️ About This Branch: ISO Bootable Variant

**This is the `iso-bootable` branch**, specialized for creating a bootable diagnostic ISO. Use this for:
- ✅ Pre-OS hardware inspection (no OS required)
- ✅ Diagnosing broken/non-booting systems
- ✅ Full audit before committing to OS installation
- ✅ BIOS/firmware-level hardware verification
- ✅ Multi-machine fleet auditing via bootable USB

**Not on this branch?** Switch to main branch (`main` or `master`) for the Windows CMD variant.

---

## Quick Start — ISO Bootable Variant

### Building the ISO

#### Prerequisites
- Linux machine (Ubuntu/Debian-based recommended)
- `live-build` package installed
- ~5GB free disk space
- ~30 minutes build time

#### Build Process

```bash
# Clone this repository
git clone https://github.com/yourusername/hwcheck.git
cd hwcheck

# Checkout iso-bootable branch (you're likely already here)
git checkout iso-bootable

# Navigate to ISO build directory
cd iso-build/

# Install dependencies
sudo apt-get install live-build live-config

# Build the ISO
sudo lb build

# The resulting ISO will be in:
# live-image-amd64.hybrid.iso (~1.5GB)
```

### Creating Bootable USB

#### ✅ Recommended: GUI Tools (Easiest for All Users)

The easiest way to create a bootable USB is using graphical tools. These work on Windows, Linux, and macOS:

##### **Balena Etcher** (Recommended - User-Friendly)
- **Download**: https://www.balena.io/etcher/
- **Platforms**: Windows, macOS, Linux
- **How to use**:
  1. Download and install Etcher
  2. Insert USB drive
  3. Click "Select image" and choose the ISO
  4. Click "Select drive" and choose your USB
  5. Click "Flash" and wait for completion
  6. Safe and prevents accidental data loss

##### **Rufus** (Windows - Feature-Rich)
- **Download**: https://rufus.ie/
- **Platforms**: Windows only
- **How to use**:
  1. Download Rufus (portable or installer)
  2. Insert USB drive
  3. Select USB device from dropdown
  4. Click "Select" and choose the ISO
  5. Click "Start" and confirm
  6. Wait for completion
- **Features**: Partition scheme options, label customization

##### **Ventoy** (Advanced - Multi-Boot Support)
- **Download**: https://www.ventoy.net/
- **Platforms**: Windows, Linux, macOS
- **How to use**:
  1. Download Ventoy
  2. Insert USB drive
  3. Run Ventoy installer
  4. Select USB drive and click "Install"
  5. Copy the ISO file to the USB drive
  6. Boot and select ISO from menu
- **Advantage**: Multiple ISOs on one USB (no re-flashing needed)

---

#### 💻 Command-Line Methods (For Advanced Users)

**On Linux:**
```bash
# Find USB device
lsblk

# Write ISO (replace sdX with your device, e.g., sdb)
sudo dd if=live-image-amd64.hybrid.iso of=/dev/sdX bs=4M status=progress
sudo sync
```

*Alternative (safer with progress):*
```bash
sudo pv -tpreb live-image-amd64.hybrid.iso | sudo dd of=/dev/sdX bs=4M
```

**On macOS:**
```bash
diskutil list
diskutil unmountDisk /dev/diskX

sudo dd if=live-image-amd64.hybrid.iso of=/dev/rdiskX bs=4m
diskutil ejectDisk /dev/diskX
```

**Note**: On Linux/macOS, ensure you select the correct device (e.g., `/dev/sdb` not `/dev/sdb1`) to avoid data loss.

### Running Pre-OS Diagnostics

1. **Insert USB** on target machine (no OS required)
2. **Boot from USB**
   - During startup, press `F12`, `DEL`, `ESC`, or `BOOT` (varies by manufacturer)
   - Select USB drive from boot menu
3. **Wait** for live system to load (~30 seconds)
4. **Run Laptop Inspector**
   - Desktop shortcut available
   - Or run from terminal: `laptop-inspector`
5. **View Results**
   - Reports folder: `/home/liveuser/Reports/`
   - Export to USB drive or network

### Output (Pre-OS)
- **Console**: Real-time inspection progress
- **Reports folder** (`/home/liveuser/Reports/`): Three formats created per run
- **USB Export**: Save reports to USB for transfer to Windows/Linux machines

---

## Quick Start — Windows CMD Variant (Main Branch)

If using the **main branch** Windows tool:

1. **Download** `LaptopInspector.bat` to any folder
2. **Double-click** the file
3. **Wait** for completion (usually under 10 seconds)
4. **Check Reports** folder for generated reports

### Output
- **Console**: Real-time inspection progress
- **Reports folder**: Three formats created per run

*See main branch README for details on Windows variant.*

---

## File Structure

### Overall Repository (Both Variants)

```
hwcheck/                      # Repository root
├── LaptopInspector.bat       # Windows CMD tool (Main branch)
├── README.md                 # Quick overview and feature summary
├── DOCS.md                   # This comprehensive documentation
├── LICENSE                   # MIT License
├── .gitignore                # Git ignore rules
│
├── Reports/                  # Auto-created on Windows variant
│   ├── report_YYYY-MM-DD_HH-mm-ss.txt
│   ├── report_YYYY-MM-DD_HH-mm-ss.html
│   ├── battery_report_YYYY-MM-DD_HH-mm-ss.html
│   └── history.csv
│
└── iso-build/                # ISO BOOTABLE VARIANT (This Branch)
    ├── auto/                 # Live-build configuration
    │   ├── config            # Build settings
    │   └── build             # Build hooks and customization
    │
    ├── includes.chroot/      # Files to include in ISO
    │   ├── usr/local/bin/
    │   │   ├── laptop-inspector        # Main diagnostic script (shell)
    │   │   └── laptop-inspector-cli    # CLI runner
    │   │
    │   ├── opt/laptop-inspector/
    │   │   ├── hwinfo/                 # Hardware detection libraries
    │   │   ├── diagnostics/            # Diagnostic modules
    │   │   ├── reports/                # Report generation templates
    │   │   └── utils/                  # Utility scripts
    │   │
    │   ├── etc/                        # System configuration
    │   │   ├── hostname
    │   │   └── systemd/system/
    │   │       └── laptop-inspector.service  # Auto-start service
    │   │
    │   └── home/liveuser/
    │       ├── Desktop/
    │       │   └── Laptop_Inspector.desktop  # GUI shortcut
    │       └── Reports/                      # Default output location
    │
    ├── Makefile              # Build automation
    ├── build.sh              # Build script wrapper
    ├── README-ISO.md         # ISO variant specific docs
    │
    └── live-image-amd64.hybrid.iso  # Generated bootable ISO (~1.5GB)
```

### ISO Build Directory Details

**`iso-build/`** contains everything needed to create a bootable ISO:
- **`auto/config`** — Live-build configuration (packages, hostname, locale)
- **`auto/build`** — Custom build hooks (install scripts, service registration)
- **`includes.chroot/`** — Files embedded in the ISO root filesystem
- **`Makefile`** — Automated build orchestration
- **`build.sh`** — User-friendly build wrapper

**Output:**
- `live-image-amd64.hybrid.iso` — Bootable ISO (~1.5GB, ready to write to USB)

---

## ISO Variant: Architecture & Adaptation

### Overview

The **ISO bootable variant** runs a lightweight Ubuntu/Debian live environment that contains all diagnostics adapted for pre-OS execution. Instead of Windows WMI/PowerShell APIs, it uses Linux hardware detection tools.

### How It Works (ISO)

```
1. Boot from USB (UEFI or BIOS)
   ↓
2. Live system loads into RAM (~30 sec)
   ↓
3. Desktop environment starts (LXDE - minimal overhead)
   ↓
4. Run "Laptop Inspector" from shortcut or terminal
   ↓
5. Query hardware via Linux tools (dmidecode, lshw, smartctl, etc.)
   ↓
6. Execute diagnostic checks (CPU, RAM, battery, disk, network, etc.)
   ↓
7. Calculate weighted health score (same algorithm as Windows)
   ↓
8. Generate reports (TXT, CSV, HTML)
   ↓
9. Export reports to USB or network
```

### Tool Mapping: Windows → Linux

| Check | Windows Source | Linux Source | ISO Status |
|-------|---|---|---|
| **CPU Info** | `Win32_Processor` WMI | `dmidecode`, `/proc/cpuinfo`, `lscpu` | ✅ Full |
| **RAM Capacity** | `Win32_ComputerSystem` WMI | `dmidecode`, `free -h` | ✅ Full |
| **GPU/Video** | `Win32_VideoController` WMI | `lspci`, `glxinfo` | ✅ Full |
| **Display** | WMI Display Mode | `xrandr`, `EDID` parsing | ✅ Full |
| **Manufacturer/Model** | WMI System Info | `dmidecode`, `dmi` | ✅ Full |
| **Battery Health** | `powercfg /batteryreport` | `/sys/class/power_supply/`, `acpi -b` | ✅ Full |
| **Battery Wear** | PowerCfg HTML parse | Battery capacity ratio | ✅ Full |
| **Disk Detection** | `Get-Disk` WMI | `lsblk`, `fdisk -l` | ✅ Full |
| **S.M.A.R.T. Status** | `Get-StorageEnclosure` WMI | `smartctl`, `nvme-cli` | ✅ Full |
| **Disk Free Space** | `Get-Volume` WMI | `df -h`, `lsblk -f` | ✅ Full |
| **Windows Activation** | `slmgr.vbs` | N/A (pre-OS) | ⚠️ Skipped |
| **Antivirus/Firewall** | WMI Security Center | N/A (pre-OS) | ⚠️ Skipped |
| **BitLocker** | Registry queries | Partition inspection | ✅ Partial |
| **TPM** | Registry + WMI | `/sys/class/tpm/`, hardware detection | ✅ Full |
| **Wi-Fi Info** | `Get-NetAdapter` | `iw dev`, `iwconfig` | ✅ Full |
| **Internet Test** | `Test-Connection` | `ping`, `curl`, `wget` | ✅ Full |
| **Webcam** | `Get-PnpDevice` WMI | `lsusb`, `ls /dev/video*` | ✅ Full |
| **Bluetooth** | `Get-Service` | `hciconfig`, `bluetoothctl` | ✅ Full |
| **Audio Devices** | `Get-AudioDevice` WMI | `pactl list`, `arecord -l` | ✅ Full |
| **Running Processes** | `Get-Process` | `ps aux` | ✅ Full |
| **Memory Consumers** | Task Manager | `ps aux --sort=-%mem` | ✅ Full |
| **Startup Programs** | WMI + Registry | `/etc/init.d/`, `systemctl list-unit-files` | ✅ Full |
| **System Events** | Event Log | `journalctl` | ✅ Full |

**Legend:**
- ✅ **Full** — Feature completely available in ISO
- ⚠️ **Skipped** — Not applicable pre-OS (e.g., Windows activation)
- ✅ **Partial** — Available with limitations

### ISO Diagnostic Modules

```
/opt/laptop-inspector/

├── diagnostics/
│   ├── cpu.sh              # CPU info via dmidecode, lscpu
│   ├── memory.sh           # RAM via dmidecode, free
│   ├── gpu.sh              # GPU via lspci, glxinfo
│   ├── display.sh          # Display via xrandr, EDID
│   ├── battery.sh          # Battery health via /sys/class/power_supply/
│   ├── storage.sh          # Disk detection via lsblk, smartctl
│   ├── security.sh         # Security checks (TPM, encryption status)
│   ├── network.sh          # Network connectivity tests
│   ├── peripherals.sh      # USB, webcam, Bluetooth, audio detection
│   ├── performance.sh      # Process monitoring, memory usage
│   └── scoring.sh          # Weighted score calculation
│
├── reports/
│   ├── template.html       # HTML report template
│   ├── generator.sh        # TXT/HTML/CSV report creation
│   └── exporter.sh         # USB/network export utilities
│
├── hwinfo/
│   └── detection.sh        # Core hardware detection library
│
└── utils/
    ├── colors.sh           # Terminal colors
    ├── logger.sh           # Logging utilities
    └── config.sh           # Default configuration
```

### Live System Components

| Component | Size | Purpose |
|-----------|------|---------|
| Ubuntu/Debian Base | ~400MB | Live OS kernel + core utilities |
| Diagnostic Tools | ~150MB | `smartctl`, `dmidecode`, `lshw`, `inxi`, etc. |
| Laptop Inspector Scripts | ~5MB | Diagnostic and reporting modules |
| Desktop Environment | ~200MB | LXDE (minimal UI, X11 graphics) |
| Utilities | ~350MB | curl, vim, ntfs-3g, network tools |
| **Total ISO Size** | **~1.5GB** | Bootable, fits on standard USB |

### Pre-OS Limitations & Adaptations

| Limitation | Windows | ISO Adaptation |
|-----------|---------|---|
| **OS Not Running** | Full OS APIs available | Limited to kernel/firmware level |
| **Network Required** | Often available | May need ethernet adapter or pre-boot network |
| **OS Licenses** | Can verify activation | Not applicable (pre-OS) |
| **System Event Log** | Full Event Viewer history | Only kernel ring buffer + journalctl |
| **Installed Software** | Can scan all programs | Can only inspect partition metadata |

### Report Export Options (ISO)

Since the ISO runs from RAM, reports must be explicitly exported:

```bash
# Option 1: Save to USB stick
cp -r ~/Reports/ /mnt/usb/

# Option 2: Copy to network share (if available)
scp -r ~/Reports/ user@192.168.1.100:/shared/

# Option 3: Create tarball for later import
tar -czf Reports_2026-04-19.tar.gz ~/Reports/
```

---

## How It Works (Windows Variant)

1. **Batch Header** (first line): Launches PowerShell with bypass execution policy
2. **PowerShell Script** (rest of file): Performs all diagnostics and generates reports
3. **Self-Extracting**: No separate files needed—everything embedded in one `.bat`

### Execution Flow

```
1. Start LaptopInspector.bat
   ↓
2. Batch header triggers PowerShell
   ↓
3. Query Windows WMI for system info
   ↓
4. Run diagnostic checks (CPU, RAM, battery, disk, security, network, etc.)
   ↓
5. Calculate weighted health score
   ↓
6. Generate reports (TXT, CSV, HTML)
   ↓
7. Open HTML report in default browser
```

---

## Diagnostic Categories

### 1. System Information
**What's checked**: CPU, RAM, GPU, display, manufacturer details
- CPU model, core count, threads
- Total RAM capacity
- GPU model and driver version
- Display resolution and refresh rate
- Laptop manufacturer, model, serial number

### 2. Battery Health (Deep Analysis)
**What's checked**: Battery capacity, wear, cycle count, chemistry
- Current charge percentage
- Battery chemistry (Li-ion, LiPo, etc.)
- Design capacity vs. current full charge
- **Wear level %** (key indicator of health)
- Cycle count (charge/discharge cycles)
- Current power output
- Practical remaining lifespan estimate
- Power plan in use

**Note**: Battery data comes from `powercfg /batteryreport` in HTML format, parsed to extract key metrics.

### 3. Storage Diagnostics
**What's checked**: Physical drives, S.M.A.R.T. status, capacity, usage
- Physical disk count and type (SSD vs HDD)
- S.M.A.R.T. status (healthy/failing/warning)
- Per-drive total capacity
- Free vs. used space
- Usage percentage with alerts

### 4. Security & OS
**What's checked**: Activation, antivirus, firewall, encryption, TPM
- Windows activation status (genuine/non-genuine)
- Windows Defender antivirus status
- Firewall profile (Domain/Private/Public)
- BitLocker encryption status
- TPM version (1.2, 2.0, or absent)
- OS build number
- OS installation date

### 5. Network
**What's checked**: Connectivity, adapters, signal strength, latency
- Wi-Fi adapter detection and signal strength (RSSI)
- Ethernet adapter status
- Internet connectivity test
- Ping latency to 8.8.8.8
- DNS resolution test

### 6. Peripherals
**What's checked**: Webcam, Bluetooth, audio, USB devices
- Webcam detection and availability
- Bluetooth adapter status
- Audio input/output devices count
- USB hub and device enumeration

### 7. Performance Metrics
**What's checked**: Running processes, memory usage, startup programs, system events
- Total running process count
- Top 5 RAM-consuming processes
- Startup programs count and status
- Critical system errors (last 48 hours)

---

## Report Formats

### 1. Text Report (`.txt`)
**File**: `report_YYYY-MM-DD_HH-mm-ss.txt`

Plain-text report with:
- All check results (PASS/FAIL)
- Detailed diagnostic data
- Weighted scoring breakdown
- Final health assessment
- Timestamps

**Use case**: Archival, email attachments, terminal viewing

### 2. HTML Report (`.html`)
**File**: `report_YYYY-MM-DD_HH-mm-ss.html`

Styled, browser-viewable report with:
- Color-coded results (green/blue/orange/red)
- Organized sections with collapsible details
- Visual scoring gauge
- Interactive elements
- Professional formatting

**Use case**: Presentations, visual inspection, sharing with clients

### 3. Battery Report (`.html`)
**File**: `battery_report_YYYY-MM-DD_HH-mm-ss.html`

Deep-dive battery analysis with:
- Detailed capacity metrics
- Wear over time analysis
- Design vs. current specs
- Cycle count information
- Power history graph (if available)

**Use case**: Battery health assessment, replacement decisions

### 4. History CSV (`.csv`)
**File**: `history.csv`

Append-only CSV with one row per inspection:
```
Timestamp,CPU,RAM,DiskStatus,BatteryHealth,SecurityScore,FinalResult
2026-04-19 14:32:15,Intel i7-12700H,16GB,PASS,Good,PASS,PASS
2026-04-20 09:15:42,Intel i7-12700H,16GB,WARNING,Fair,PASS,WARNING
```

**Use case**: Fleet tracking, historical comparisons, trend analysis

---

## Scoring System

### Weighted Evaluation

Each check has a **weight** reflecting its importance to overall laptop health:

| Weight | Importance | Checks |
|--------|-----------|--------|
| **x3** | Critical | Disk S.M.A.R.T. status |
| **x2** | High | CPU match, RAM capacity, Battery level, Battery wear, Windows activation, System errors |
| **x1** | Medium | GPU, Display resolution, Wi-Fi, Internet connectivity, Antivirus status, Firewall profile, TPM, Webcam, Bluetooth, Audio, Storage capacity |

### Score Calculation

```
Raw Score = (Passed Checks × Weight) / (Total Possible Weight) × 100

Final Result:
  🟢 PASS    → Score ≥ 80%
  🟡 WARNING → Score 60-79%
  🔴 FAIL    → Score < 60%
```

### Example Scoring

```
Scenario: Used laptop inspection

PASS (Weight x3):  Disk S.M.A.R.T. = 3 points
PASS (Weight x2):  CPU, RAM, Battery, Windows = 8 points
PASS (Weight x1):  GPU, Wi-Fi, Firewall, TPM, Webcam, Audio, Storage = 7 points
FAIL (Weight x2):  Battery wear critical = 0 points (-2)

Score: (18/28) × 100 = 64% → WARNING
```

---

## Use Cases

### ISO Bootable Variant (This Branch)

#### 1. 🛒 Pre-Purchase Hardware Verification
**Scenario**: Buying a laptop at a discount/marketplace without proof of functionality
- Boots USB on target machine
- Runs full diagnostics (CPU, RAM, battery, storage, network)
- Generates comprehensive report
- No OS installation risk
- **Result**: Seller transfers device as-is, you verify before OS installation

#### 2. 🔧 Field Diagnostics for Broken Systems
**Scenario**: Technician needs to repair/refurbish a laptop that won't boot
- USB-boot on non-functional machine
- Detect hardware failures (disk errors, RAM issues)
- Generate baseline report for repair tracking
- **Result**: Identify root cause without installing OS

#### 3. 📊 Hardware Inventory Before OS Installation
**Scenario**: IT department receiving batch of new/refurbished laptops
- Boot each machine from diagnostic USB
- Record full hardware specs
- Verify S.M.A.R.T. health on all drives
- CSV export for fleet management database
- **Result**: Clean baseline before deploying to users

#### 4. 🔍 Used/Refurbished Hardware Authentication
**Scenario**: Prevent fraud when buying secondhand machines
- Boot from USB (no OS manipulation)
- Verify hardware specs match sale listing
- Check battery age via cycle count
- Detect component swaps (different CPU/RAM than claimed)
- Generate cryptographic hash for authenticity verification
- **Result**: Proof of actual hardware condition, dispute resolution

#### 5. 🏫 School/Enterprise Donated Equipment Intake
**Scenario**: Institution receives donated computers, needs baseline audit
- Rapid USB-based diagnostics for 50+ machines
- Track storage condition (S.M.A.R.T. status, capacity)
- Verify TPM and security capabilities
- Generate CSV history for fleet tracking
- **Result**: Data-driven decision on which machines to deploy, refurbish, or recycle

#### 6. 🛠️ Disk Health Screening (Before Data Recovery)
**Scenario**: Machine with failed OS, need to recover data
- Boot diagnostic USB
- Check S.M.A.R.T. status (safe to attempt recovery?)
- Verify partition integrity
- Assess drive reliability
- **Result**: Automated assessment of data recovery feasibility

---

### Windows Variant (Main Branch)

#### Use Cases Same as Windows Tool
- ✅ Buying a used laptop (within Windows)
- ✅ IT field technician audits
- ✅ Fleet management tracking
- ✅ Schools & enterprises inspection
- ✅ Fraud detection verification

**Note**: Windows variant requires functioning Windows OS. Use ISO variant for pre-OS scenarios.

---

## Requirements & Compatibility

### ISO Bootable Variant (This Branch)

#### Hardware Requirements (To Run Diagnostics)
- **CPU**: Any x86-64 Intel/AMD processor (2008+)
- **RAM**: 1GB minimum (2GB+ recommended)
- **Boot Method**: UEFI or BIOS (both supported)
- **Storage**: No requirement (runs entirely in RAM)
- **USB Port**: USB 2.0+ for bootable drive

#### Building the ISO (Developer Requirements)
- **OS**: Ubuntu 20.04 LTS or Debian 10+
- **Tools**: `live-build`, `live-config`, `live-boot`, `isolinux`
- **Disk Space**: ~10GB free (for build artifacts)
- **Build Time**: 20-45 minutes (varies by network, CPU)
- **User Privileges**: `sudo` required for ISO build

#### Boot Compatibility

| Boot Mode | Status | Notes |
|-----------|--------|-------|
| **UEFI (Secure Boot Off)** | ✅ Fully Supported | Modern laptops (2015+) |
| **UEFI (Secure Boot On)** | ⚠️ May Require Workaround | Disable Secure Boot or use signed kernel |
| **BIOS/Legacy** | ✅ Fully Supported | Older laptops (2008-2015) |
| **CSM (BIOS Emulation)** | ✅ Fully Supported | Compatibility mode on UEFI |

#### Internet Requirements
- **Required for**: Network tests (ping/DNS), package updates, report upload
- **Optional for**: Core diagnostics work offline
- **Ethernet Preferred**: Wi-Fi may not be available pre-OS (firmware limitations)

---

### Windows Variant (Main Branch)

#### System Requirements
- **OS**: Windows 10 or Windows 11
- **PowerShell**: Version 5.1 or later (built-in)
- **Privileges**: Standard user privileges are sufficient
  - Admin required only for certain WMI queries (auto-handled)
- **Storage**: ~1MB for reports per inspection

#### Supported Hardware
- Laptops and desktops
- Virtual machines (Hyper-V, VirtualBox, VMware)
- Workstations
- Any Windows-based device

---

### General Compatibility

#### ISO: Supported Architectures
- ✅ x86-64 (Intel/AMD 64-bit) - Primary
- ❌ ARM/ARM64 - Not supported
- ❌ i386 (32-bit) - Not supported

#### ISO: Known Limitations
- **No OS-level checks** — Activation, antivirus status, etc. unavailable
- **No scheduled tasks/startup programs** — Pre-OS environment
- **Limited network** — Depends on firmware and network card driver support
- **File system access** — Read-only for safety (unless explicitly enabled)
- **Multi-boot systems** — Can detect partitions but not installed OS versions

#### Windows: Known Limitations
- **Linux/macOS**: Not supported (Windows-only tool)
- **Network Connectivity**: Some checks require internet access
- **Battery Info**: Only available on laptops with battery hardware
- **Admin Checks**: Some WMI queries may be limited on restricted accounts

---

## Advanced Usage

### Running from Command Line

```batch
REM Run and close automatically
LaptopInspector.bat

REM Run with custom working directory
cd C:\USB_DRIVE && LaptopInspector.bat

REM Run in batch/scripted mode (capture output)
powershell -NoProfile -ExecutionPolicy Bypass -File LaptopInspector.bat
```

### CSV History Tracking

The `history.csv` file is append-only and tracks all runs:

```csv
Timestamp,ModelInfo,TotalScore,Result,Details
2026-04-19 14:32:15,Dell XPS 13,85,PASS,All systems nominal
2026-04-20 09:15:42,Dell XPS 13,72,WARNING,Battery wear 45%
```

Use Excel or any spreadsheet tool to analyze trends:
- Battery wear progression
- Storage capacity changes
- Security status updates
- Component changes/replacements

### Customization (For Contributors)

The `LaptopInspector.bat` file is a PowerShell script embedded in batch syntax. To modify:

1. Open file in text editor (VS Code, Notepad++)
2. Keep the first line unchanged (batch/PowerShell bridge)
3. Edit PowerShell code below
4. Save and test

Common extensions:
- Add new diagnostic categories
- Modify check weights
- Change report formatting
- Add new output formats (JSON, XML)

---

## Troubleshooting

### Issue: "PowerShell is disabled" error
**Solution**: Run Command Prompt as admin:
```batch
powershell -NoProfile -ExecutionPolicy Bypass -Command "(iex (Get-Content LaptopInspector.bat -Raw))"
```

### Issue: "Access Denied" on Reports folder
**Solution**: Ensure write permissions to the script directory, or run as admin

### Issue: Battery report shows "N/A"
**Solution**: Only laptops with batteries generate battery reports. Desktops will show "N/A"

### Issue: Network tests timeout
**Solution**: Some networks block ICMP (ping). Tool will continue with available results

### Issue: Reports folder not created
**Solution**: Run from a directory with write permissions. Try USB drive or user Documents folder

---

## Architecture & Technical Details

### File Structure (Internal)

```
LaptopInspector.bat
├── Batch Header (1 line)
│   └── Invokes PowerShell with bypass execution policy
│
└── PowerShell Script
    ├── Initialization
    │   ├── Error handling
    │   ├── Path setup
    │   └── Report directory creation
    │
    ├── Helper Functions
    │   ├── Safe-Query (error-safe WMI queries)
    │   ├── Add-Check (test registry)
    │   ├── Get-Rating (score calculation)
    │   └── Import-Html (template building)
    │
    ├── Diagnostic Modules
    │   ├── System Information Collector
    │   ├── Battery Health Analyzer
    │   ├── Storage & S.M.A.R.T. Checker
    │   ├── Security & OS Auditor
    │   ├── Network Connectivity Tester
    │   ├── Peripheral Detector
    │   └── Performance Monitor
    │
    ├── Reporting Engine
    │   ├── Text Report Generator
    │   ├── HTML Report Generator
    │   ├── CSV Appender
    │   └── Battery Report Extractor
    │
    └── Output & Display
        ├── Console messages
        ├── Report files written
        └── Browser launch (HTML)
```

### Data Sources

| Category | Source | Method |
|----------|--------|--------|
| CPU/RAM/GPU | WMI | `Get-WmiObject Win32_Processor` |
| Battery | PowerCfg | `powercfg /batteryreport` (HTML parse) |
| Disk S.M.A.R.T. | WMI | `Get-WmiObject MSFT_PhysicalDisk` |
| Windows Activation | WMI/Registry | `slmgr /xpr`, Registry hives |
| Antivirus | WMI | `Get-WmiObject -Namespace "root\SecurityCenter2"` |
| Network | WMI | `Get-NetAdapter`, `Test-Connection` |
| Processes | WMI | `Get-Process`, Task Manager WMI |
| System Events | Event Log | `Get-EventLog`, filter critical errors |

### Performance Profile
- **Execution Time**: 5-15 seconds (depends on system speed)
- **Memory Usage**: ~50MB during run
- **Disk I/O**: Minimal (write ~200KB for reports)
- **Network I/O**: ~1 ping packet for connectivity test
- **CPU Usage**: Brief spike during WMI queries

---

## Contributing & Development

### Code Organization

The PowerShell code is organized into modules:

1. **Initialization Block**: Setup and error handling
2. **Function Definitions**: Reusable components
3. **Diagnostic Loop**: Execute all checks
4. **Scoring Engine**: Calculate results
5. **Report Generation**: Output formats
6. **Cleanup & Exit**: Final steps

### Adding a New Diagnostic Check

```powershell
# Example: Add a new check

$result = Safe-Query {
    # Your diagnostic code here
    # Return $true (PASS) or $false (FAIL)
    Get-SomeInfo | Where-Object { $_.Property -eq "expected" }
}

Add-Check -Name "My New Check" `
          -Passed $result `
          -Detail "Additional context here" `
          -Weight 2  # Importance multiplier
```

### Testing

1. Run on various Windows versions (10, 11)
2. Test on different hardware (laptop, desktop, VM)
3. Verify all report formats generate correctly
4. Check CSV history appending
5. Validate HTML in multiple browsers

---

## License

This project is licensed under the **MIT License**. See [LICENSE](LICENSE) for details.

**Copyright © 2026 Laptop Inspector Contributors**

You are free to:
- Use commercially and privately
- Modify the code
- Distribute copies
- Sublicense under compatible terms

---

## Support & Reporting Issues

For issues, questions, or feature requests:
1. Check this documentation
2. Review the [README.md](README.md) for quick reference
3. Examine generated reports for diagnostic details
4. Test on different paths/network conditions if applicable

---

## Version History

- **v2.5** (Current)
  - Full hardware & security audit
  - Multi-format reporting (TXT, CSV, HTML)
  - Weighted scoring system
  - Battery deep-dive analysis
  - Portable single-file execution

---

## FAQ

**Q: Is this tool safe to run?**  
A: Yes. It only queries system information (read-only operations). No modifications to system files.

**Q: Can I run this on multiple machines?**  
A: Yes. Copy the .bat file to any USB drive or network location and run on any Windows machine.

**Q: What happens to my personal data?**  
A: Reports are generated locally in the Reports folder. No data is sent anywhere unless you manually share reports.

**Q: Can I automate this?**  
A: Yes. Run via scheduled task or batch scripts using command line invocation.

**Q: What if the battery report is missing?**  
A: Some battery drivers don't expose data via `powercfg`. The tool will still generate other reports.

**Q: How do I interpret the CSV history?**  
A: Each row is a timestamped inspection. Monitor trends across rows to see how health changes over time.

---

## Related Documentation

- [README.md](README.md) — Quick start and feature overview
- [LICENSE](LICENSE) — MIT License terms
