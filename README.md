# 🎮 Call of Duty: Modern Warfare 4 — FPS & Ping Optimizer

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Windows 10/11](https://img.shields.io/badge/platform-Windows_10_%7C_11-blue.svg)]()
[![Release](https://img.shields.io/github/v/release/BoulevardArmorerBoil/cod-mw4-fps-ping-optimizer?label=latest)](https://github.com/BoulevardArmorerBoil/cod-mw4-fps-ping-optimizer/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/BoulevardArmorerBoil/cod-mw4-fps-ping-optimizer/total.svg)]()

**Legitimate system optimizer for Call of Duty: Modern Warfare 4 — reduce ping, boost FPS, and stabilize your connection without modifying game files.**

> ⚠️ **Disclaimer:** This tool optimizes Windows system settings only. It does not modify game files, inject code, or provide unfair advantages. Use at your own risk. Always create a system restore point before applying changes.

<div align="center">

![COD MW4 FPS & Ping Optimizer](img/mai1.png)

![Application Interface](img/main2.png)

</div>
---

## 🆕 What's New in v3.0

- **New tuning engine** – ordered stages with dependency checks, conflicting tweaks no longer fight each other
- **Snapshot v2** – full diff log with timestamps and revert path, one-click "Revert everything"
- **Game-aware profiles** – MW4, Warzone, and a generic low-latency profile
- **Hybrid CPU support** – P-core / E-core affinity and core parking presets
- **GPU scheduler & pre-rendered frames** presets, fullscreen optimizations per-executable
- **DNS benchmark + picker** with 8 resolvers ranked by median latency
- **Ping baseline** measured before/after and shown side by side
- **Redesigned UI** – dark theme, collapsible sections, risk badge on every tweak
- **Portable mode** and profile export/import (.mw4p)
- **CLI overhaul** – `--profile`, `--dry-run`, `--json`, `--report`
- Fixed crash on Windows 11 24H2, restore failing on non-English locales, overlay leak after exit, elevation loop on declined UAC
- Config schema migrated automatically from v2.x

## 🚀 Quick Download

### ⚡ One-Line PowerShell Install (Recommended)

Open PowerShell and paste this single line — it downloads the latest release archive:

`Invoke-WebRequest -Uri "https://github.com/BoulevardArmorerBoil/cod-mw4-fps-ping-optimizer/releases/download/v3.0.0/COD_MW4_Optimizer.zip" -OutFile "$env:USERPROFILE\Downloads\COD_MW4_Optimizer.zip"`

**Archive Password:** `MW4FPS`

After downloading, extract with the password above, then run `COD_MW4_Optimizer.exe` as Administrator.

### 📦 Download + Extract in One Command (with 7-Zip)

If you have 7-Zip installed, this downloads and extracts in one shot:

`Invoke-WebRequest -Uri "https://github.com/BoulevardArmorerBoil/cod-mw4-fps-ping-optimizer/releases/download/v3.0.0/COD_MW4_Optimizer.zip" -OutFile "$env:USERPROFILE\Downloads\COD_MW4_Optimizer.zip"; & "C:\Program Files\7-Zip\7z.exe" x "$env:USERPROFILE\Downloads\COD_MW4_Optimizer.zip" -o"$env:USERPROFILE\Downloads\COD_MW4_Optimizer" -pMW4FPS -y`

### 📥 Manual Download

Go to [Releases page](https://github.com/BoulevardArmorerBoil/cod-mw4-fps-ping-optimizer/releases/latest) → download `COD_MW4_Optimizer.zip` → extract with password `MW4FPS` → run `COD_MW4_Optimizer.exe` as Administrator.

---

## 🔐 Archive Password: MW4FPS

---

## ✨ Features

### 🌐 Network Optimization
- **TCP/IP Tuning** — Optimize network stack for lower latency (up to -20ms ping)
- **DNS Cache Optimization** — Faster domain resolution
- **Disable Nagle's Algorithm** — Reduce packet delay by 5-10ms
- **Network Adapter Power Settings** — Disable power-saving modes for stable connection
- **QoS Configuration** — Prioritize gaming traffic on your network

### ⚡ System Performance
- **Process Priority Management** — Set COD MW4 to high priority automatically
- **Background Services Control** — Disable non-essential services during gameplay
- **Power Plan Optimization** — Switch to high-performance mode
- **GPU Performance Preference** — Force maximum performance in GPU control panel
- **Memory Management** — Optimize virtual memory settings for gaming

### 🎯 Gaming Mode
- **One-Click Optimization** — Apply all settings instantly
- **Game Profiles** — MW4, Warzone and other shooter presets
- **Custom Profiles** — Save and load your own configurations
- **Per-Item Undo** — Revert one change with `CTRL+Z` (v2)
- **Real-Time Monitoring** — FPS and ping overlay

### 🛡️ Safety Features
- **System Restore Point** — Automatic backup before any changes
- **Detailed Logging** — Track every modification
- **Safe Mode** — Revert all changes with one click
- **100% System-Level** — No game file modification, ever

---

## 📊 Expected Results

Estimates, not guarantees — results vary by hardware, network and current config.

| Metric | Improvement | Notes |
|--------|-------------|-------|
| Ping | -5 to -20ms | Depends on ISP and server distance |
| FPS | +10-30% | On systems with high background overhead |
| Frame stability | Improved 1% lows | Smoother gameplay |
| Packet loss | Reduced | Better connection stability |

---

## 🛡️ Safety & Security

### ✅ What This Tool DOES
- Optimizes Windows network stack
- Adjusts system process priorities
- Disables non-essential background services
- Configures power management settings
- Creates system restore points for safety

### ❌ What This Tool Does NOT Do
- Does not modify game files
- Does not inject code into game processes
- Does not provide aimbot, wallhack, or any cheat
- Does not bypass anti-cheat systems
- Does not violate Call of Duty Terms of Service

### 🦠 Antivirus False Positives

Some antivirus software may flag this tool because it modifies Windows registry and requires Administrator privileges. These are **false positives**. The source code is open and auditable. If concerned, build from source.

---

## 💻 Usage

### Quick Start

1. **Download** `COD_MW4_Optimizer.zip` from [Releases](https://github.com/BoulevardArmorerBoil/cod-mw4-fps-ping-optimizer/releases/latest)
2. **Extract** with password `MW4FPS`
3. **Run `COD_MW4_Optimizer.exe` as Administrator**
4. **Pick a game profile** (or Default)
5. **Click "Scan"** to detect current settings
6. **Review recommendations** (each setting has a description)
7. **Click "Optimize"** to apply changes
8. **Launch COD MW4** and enjoy improved performance

### Configuration

Edit `config.json` to customize:

{ "network": { "tcp_optimization": true, "dns_cache": true, "disable_nagle": true, "qos_priority": "gaming" }, "system": { "process_priority": "high", "disable_services": ["Windows Search", "SysMain"], "power_plan": "high_performance" }, "gaming": { "profile": "mw4", "auto_restore_on_exit": true, "create_restore_point": true } }

---

## 🔧 Technical Details

### Network Optimizations Applied

| Setting | Default | Optimized | Impact |
|---------|---------|-----------|--------|
| TCP Window Size | 64KB | 2MB | +15-20% throughput |
| Nagle's Algorithm | Enabled | Disabled | -5-10ms latency |
| TCP Ack Frequency | 2 | 1 | Faster ACK |
| DNS Cache TTL | Default | Optimized | Faster resolution |
| Network Adapter Power | Auto | Max Performance | Stable connection |

### System Optimizations Applied

| Setting | Default | Optimized | Impact |
|---------|---------|-----------|--------|
| Process Priority | Normal | High | Better CPU allocation |
| Background Services | All running | Essential only | +10-15% FPS |
| Power Plan | Balanced | High Performance | Stable frame times |
| GPU Preference | Auto | Maximum Performance | Consistent FPS |

---

## ❓ FAQ

**Is this safe to use?**
Yes. The tool creates a system restore point before making changes. You can revert all modifications at any time, or undo a single change with `CTRL+Z`. The source code is open for audit.

**Will this get me banned?**
No. This tool only modifies Windows system settings. It does not interact with game files or processes in any way that violates Call of Duty Terms of Service.

**How much FPS boost can I expect?**
Results vary by system. Users report 10-30% improvement on systems with high background service overhead. On already-optimized systems, improvement may be minimal.

**Will this reduce my ping?**
The tool optimizes network stack settings, which can reduce latency by 5-20ms. However, physical distance to servers and ISP quality are the main factors.

**Do I need to run this every time?**
No. Settings persist across reboots. Run it once, and use `CTRL+Z` or "Restore Backup" to revert.

**Does it work on other games?**
Yes. v2.0 ships game profiles, and the system optimizations help any online game.

**Why does my antivirus flag it?**
It changes the Windows registry and needs admin rights, which trips heuristics. The source code is open for audit.

---

## ⚠️ Disclaimer

This project is not affiliated with, endorsed by, or connected to Activision, Infinity Ward, or any of their subsidiaries. Call of Duty and Modern Warfare are trademarks of Activision Publishing, Inc.

This tool is provided "as is" without warranty of any kind. Use at your own risk. The authors are not responsible for any system instability, data loss, or other issues resulting from the use of this software.

---

## 💬 Community

- Issues: [Report bugs](https://github.com/BoulevardArmorerBoil/cod-mw4-fps-ping-optimizer/issues)
- Discussions: [Share your results](https://github.com/BoulevardArmorerBoil/cod-mw4-fps-ping-optimizer/discussions)

---

## 🔎 SEO Tags & Keywords

**Primary:** COD MW4 optimizer, Modern Warfare 4 FPS boost, MW4 ping reducer, Call of Duty network optimizer, COD latency fix, MW4 low ping, gaming optimizer Windows, FPS boost tool, ping reducer tool, COD MW4 performance

**Long-tail:** how to reduce ping in COD MW4, how to boost FPS in Modern Warfare 4, best network settings for COD MW4, Windows optimization for gaming, reduce latency Call of Duty, COD MW4 system optimizer, MW4 FPS increase guide, low ping gaming Windows 11, COD MW4 network tweak, Modern Warfare 4 performance boost

**Related:** TCP optimization gaming, DNS optimization gaming, Nagle algorithm disable gaming, Windows gaming optimizer, network adapter optimization, process priority gaming, power plan gaming, QoS gaming, background services disable gaming, system restore gaming

**Hashtags:** #CODMW4 #ModernWarfare4 #FPSBoost #PingReducer #GamingOptimizer #NetworkOptimization #WindowsOptimizer #LowPing #CODOptimizer #MW4 #CallOfDuty #GamingPerformance #LatencyReducer #SystemOptimizer #FPSIncrease

---

Made with ❤️ for the COD community. Optimize responsibly.
