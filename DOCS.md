# Laptop Inspector — Complete Documentation

## Overview

**Laptop Inspector** is a portable, single-file Windows diagnostic tool designed to perform comprehensive hardware and software audits of any laptop. It requires no installation—simply run `LaptopInspector.bat` and get a detailed inspection report in multiple formats.

### Key Characteristics
- **Portable**: USB-friendly, runs directly from any Windows machine
- **Lightweight**: Single `.bat` file (~150KB)
- **Standalone**: No dependencies or installation required
- **Fast**: Complete inspection in seconds
- **Comprehensive**: 50+ hardware and software checks
- **Multi-format Output**: TXT, CSV, and HTML reports
- **Smart Scoring**: Weighted, contextual health assessment

---

## Quick Start

### Running the Tool

1. **Download** `LaptopInspector.bat` to any folder
2. **Double-click** the file
3. **Wait** for completion (usually under 10 seconds)
4. **Check Reports** folder for generated reports

### Output
- **Console**: Real-time inspection progress
- **Reports folder**: Three formats created per run

---

## File Structure

```
hwcheck/                      # Repository root
├── LaptopInspector.bat       # Main executable (PowerShell + batch hybrid)
├── README.md                 # Quick overview and feature summary
├── DOCS.md                   # This file - comprehensive documentation
├── LICENSE                   # MIT License
├── .gitignore                # Git ignore rules
└── Reports/                  # Auto-created, contains inspection outputs
    ├── report_YYYY-MM-DD_HH-mm-ss.txt    # Full text report
    ├── report_YYYY-MM-DD_HH-mm-ss.html   # Styled HTML report
    ├── battery_report_YYYY-MM-DD_HH-mm-ss.html  # Battery deep-dive
    └── history.csv           # Append-only history for tracking
```

---

## How It Works

### Architecture

The tool uses a **hybrid batch/PowerShell approach**:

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

### 1. 🛒 Buying a Used Laptop
Run Laptop Inspector before purchasing to verify:
- Genuine Windows license
- Battery health and cycle count
- Disk S.M.A.R.T. status (avoid failing drives)
- Hardware specs match seller's claims
- No major security issues (antivirus, firewall, TPM)

### 2. 🔧 IT Field Technician
Quickly audit machines on-site:
- Comprehensive hardware inventory
- Performance baseline (RAM, processes)
- Security compliance (antivirus, firewall, activation)
- Generate reports for documentation
- Track inspections in CSV history

### 3. 📊 Fleet Management
Track multiple laptops over time:
- Use CSV history to monitor health trends
- Identify failing drives before catastrophic failure
- Plan hardware refresh cycles based on battery wear
- Ensure security compliance across fleet

### 4. 🏫 Schools & Enterprises
Inspect donated or returned equipment:
- Verify specs before accepting donations
- Ensure data security (BitLocker status)
- Generate audit trail (CSV history)
- Identify refurbishment needs

### 5. 🔍 Fraud Detection
Verify refurbished laptop authenticity:
- Validate original specs against claims
- Check Windows genuine activation
- Assess battery health for age mismatch
- Detect component replacements (GPU, CPU mismatches)

---

## Requirements & Compatibility

### System Requirements
- **OS**: Windows 10 or Windows 11
- **PowerShell**: Version 5.1 or later (built-in)
- **Privileges**: Standard user privileges are sufficient
  - Admin required only for certain WMI queries (auto-handled)
- **Storage**: ~1MB for reports per inspection

### Supported Hardware
- Laptops and desktops
- Virtual machines (Hyper-V, VirtualBox, VMware)
- Workstations
- Any Windows-based device

### Known Limitations
- **Linux/macOS**: Not supported (Windows-only tool)
- **Network Connectivity**: Some checks require internet access (ping to 8.8.8.8)
- **Battery Info**: Only available on laptops with battery hardware
- **Admin Checks**: Some WMI queries may be limited on restricted accounts
- **Storage Path**: Must have write permissions to run directory for Reports folder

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
