# Windows AD Remote Administration Control Center — Enterprise Administration Suite
## Complete Operator Reference Manual & Architecture Guide (v2.9.0)
**Created & Developed by Askarali Mattummal**

---

### 📑 Table of Contents
1. [Overview & Architecture](#1-overview--architecture)
2. [Launching & Portability](#2-launching--portability)
3. [User Interface, Navigation & Visual Indicators](#3-user-interface-navigation--visual-indicators)
4. [Complete Right-Click Smart Context Menu Reference Guide](#4-complete-right-click-smart-context-menu-reference-guide)
   - [A. Single Computer Context Menu (Full Directory)](#a-single-computer-context-menu-full-directory)
   - [B. Bulk Computers Context Menu (Multi-Device Operations)](#b-bulk-computers-context-menu-multi-device-operations)
5. [Remote Desktop Access & Session Management](#5-remote-desktop-access--session-management)
   - [A. Remote Shadow Session (Screen Mirroring)](#a-remote-shadow-session-screen-mirroring)
   - [B. Pre-Shadow Toast Alert Notification](#b-pre-shadow-toast-alert-notification)
   - [C. Standard Remote Desktop (RDP) & Console Session](#c-standard-remote-desktop-rdp--console-session)
   - [D. Quick Assist Remote Assistance](#d-quick-assist-remote-assistance)
   - [E. UAC Shadow Session Compatibility & Black Screen Remediation](#e-uac-shadow-session-compatibility--black-screen-remediation)
   - [F. Comparison Table of Connection Modes](#f-comparison-table-of-connection-modes)
   - [G. Remote Display Power & Screen Standby (Turn Off Monitor)](#g-remote-display-power--screen-standby-turn-off-monitor)
   - [H. Session-Safe Physical Mouse & Keyboard Input Lock](#h-session-safe-physical-mouse--keyboard-input-lock)
   - [I. Live Remote Desktop Status Probing & Dynamic Visual Indicator](#i-live-remote-desktop-status-probing--dynamic-visual-indicator)
6. [Interactive Remote Terminal Console (CMD & PowerShell)](#6-interactive-remote-terminal-console-cmd--powershell)
7. [Hardware Specs & Real-Time Performance Diagnostics Monitor](#7-hardware-specs--real-time-performance-diagnostics-monitor)
8. [Systems Administration & Controllers](#8-systems-administration--controllers)
   - [A. Remote Task Manager (Process Controller)](#a-remote-task-manager-process-controller)
   - [B. Remote Windows Services Controller & Print Spooler Fix](#b-remote-windows-services-controller--print-spooler-fix)
   - [C. Remote Startup Applications (Autorun Manager)](#c-remote-startup-applications-autorun-manager)
   - [D. Remote System Restore Point Manager](#d-remote-system-restore-point-manager)
   - [E. Remote Computer Management & Task Scheduler MMC Snap-ins](#e-remote-computer-management--task-scheduler-mmc-snap-ins)
   - [F. Enable Windows Server Task Manager Disk Performance Counters](#f-enable-windows-server-task-manager-disk-performance-counters)
   - [G. Rename Remote Computer](#g-rename-remote-computer)
   - [H. Edit / Set Computer Description in Active Directory](#h-edit--set-computer-description-in-active-directory)
9. [Installed Software Inventory & Silent Uninstaller](#9-installed-software-inventory--silent-uninstaller)
10. [Remote Windows Event Log Viewer & Security Audit Hub](#10-remote-windows-event-log-viewer--security-audit-hub)
    - [A. DFIR Incident Response & Live Forensic Triage Suite](#a-dfir-incident-response--live-forensic-triage-suite)
11. [Remote Printers, Print Queue & Ink/Toner Level Telemetry](#11-remote-printers-print-queue--inktoner-level-telemetry)
12. [Per-User Printing Report & Fleet Consumption Analytics Studio](#12-per-user-printing-report--fleet-consumption-analytics-studio)
13. [Active Directory User Profile Inspector & Attribute Editor](#13-active-directory-user-profile-inspector--attribute-editor)
14. [Active Directory Account Security & Password Management](#14-active-directory-account-security--password-management)
    - [A. Active Directory Account Unlocker](#a-active-directory-account-unlocker)
    - [B. Active Directory Password Reset](#b-active-directory-password-reset)
    - [C. Active Directory User Credentials Validation Tester](#c-active-directory-user-credentials-validation-tester)
    - [D. Password Expiration Date Inspection](#d-password-expiration-date-inspection)
    - [E. Windows LAPS Local Administrator Password Management](#e-windows-laps-local-administrator-password-management)
    - [F. BitLocker Drive Encryption & Recovery Keys](#f-bitlocker-drive-encryption--recovery-keys)
15. [Local Computer Users & Security Manager](#15-local-computer-users--security-manager)
16. [Remote File Explorer Quick Links & Mapped Drives Manager](#16-remote-file-explorer-quick-links--mapped-drives-manager)
    - [A. Administrative Share & User Folder Quick Links](#a-administrative-share--user-folder-quick-links)
    - [B. Remote Mapped Network Drives Manager](#b-remote-mapped-network-drives-manager)
17. [Customization, Automation & Software Deployment](#17-customization-automation--software-deployment)
    - [A. Silent Software & Script Deployer](#a-silent-software--script-deployer)
    - [B. Remote File & Script Transfer (Push to Remote PC)](#b-remote-file--script-transfer-push-to-remote-pc)
    - [C. Remote Group Policy Refresh (GPUpdate /force)](#c-remote-group-policy-refresh-gpupdate-force)
    - [D. Remote Group Policy Diagnostic Report Generator (GPResult HTML)](#d-remote-group-policy-diagnostic-report-generator-gpresult-html)
    - [E. Windows God Mode & Power Tweaks](#e-windows-god-mode--power-tweaks)
    - [F. Desktop Info HUD (BgInfo & Floating Companion Widget)](#f-desktop-info-hud-bginfo--floating-companion-widget)
    - [G. Remote Desktop Wallpaper Changer & Manager](#g-remote-desktop-wallpaper-changer--manager)
    - [H. Remote Screen Saver Configuration](#h-remote-screen-saver-configuration)
    - [I. Windows Win32 Long Path Support Manager](#i-windows-win32-long-path-support-manager)
    - [J. GPO Baseline Studio (Automated Security Policy Importer & Exporter)](#j-gpo-baseline-studio-automated-security-policy-importer--exporter)
18. [Inactivity & Idle Monitor Agent (Enterprise Feature)](#18-inactivity--idle-monitor-agent-enterprise-feature)
19. [Network Diagnostics & Connectivity Tools](#19-network-diagnostics--connectivity-tools)
    - [A. Ping Host & Latency Query](#a-ping-host--latency-query)
    - [B. Remote Network & IP Configuration Manager](#b-remote-network--ip-configuration-manager)
    - [C. DNS Name Resolution & Reverse Lookup (nslookup)](#c-dns-name-resolution--reverse-lookup-nslookup)
    - [D. Flush Remote DNS Resolver Cache](#d-flush-remote-dns-resolver-cache)
    - [E. One-Click Network Repair & Reset](#e-one-click-network-repair--reset)
    - [F. Enable Remote ICMP Ping Echo (Windows Firewall)](#f-enable-remote-icmp-ping-echo-windows-firewall)
    - [G. Remote Browser URL & Application Launcher](#g-remote-browser-url--application-launcher)
    - [H. Remote Network Profile Manager (Public / Private Switch)](#h-remote-network-profile-manager-public--private-network-switch)
20. [Domain Controller & DNS Server Troubleshooting Suite](#20-domain-controller--dns-server-troubleshooting-suite)
21. [Remote Power Actions & Scheduled Task Operations](#21-remote-power-actions--scheduled-task-operations)
    - [A. Immediate Remote Power Actions](#a-immediate-remote-power-actions)
    - [B. Remote Workstation Lock & Unlock Controller](#b-remote-workstation-lock--unlock-controller)
    - [C. Scheduled Remote Power Operations](#c-scheduled-remote-power-operations)
22. [Deep Temporary Files Cleaner (4-Path Cleanup)](#22-deep-temporary-files-cleaner-4-path-cleanup)
23. [Reverse-Chronological Activity Audit Log & Notification Broadcasts](#23-reverse-chronological-activity-audit-log--notification-broadcasts)
    - [A. Endpoint Activity Audit Log](#a-endpoint-activity-audit-log)
    - [B. Toast Notifications & In-App Broadcast Studio with Read Receipts](#b-toast-notifications--in-app-broadcast-studio-with-read-receipts)
24. [Seamless In-App GitHub Auto-Updater](#24-seamless-in-app-github-auto-updater)
25. [Universal Keyboard Shortcuts](#25-universal-keyboard-shortcuts)
26. [Group Policy, Firewall & Endpoint Setup Guide](#26-group-policy-firewall--endpoint-setup-guide)
27. [Enterprise Security & Role-Based Access Governance](#27-enterprise-security--role-based-access-governance)
28. [Community, Support & Feedback](#28-community-support--feedback)

---

### 1. Overview & Architecture

**Windows AD-Admin Control Center** (v2.9.0) is a standalone, high-performance Windows systems administration and remote assistance suite built specifically for Active Directory Domain Administrators, Systems Engineers, and IT Helpdesk specialists.

Unlike commercial remote assistance tools that require installing proprietary background services or paying recurring cloud subscriptions, Windows AD Remote Administration Control Center operates **100% agentlessly**. It interacts natively with Windows endpoints using standard enterprise protocols:
- **Active Directory / LDAP (ADSI)**: Discovers all domain-joined workstations and servers in real-time.
- **Terminal Services APIs**: Initiates Remote Shadow sessions and RDP console attachments.
- **Windows Management Instrumentation (WMI / DCOM / RPC)**: Executes remote commands, inspects hardware sensors, queries installed software across all user profiles, manages services, and controls processes.
- **Windows Event Log RPC**: Streams live event records reverse-chronologically.
- **SMB Administrative Shares (C$)**: Enables 1-click folder navigation and administrative file cleanup.
- **ICMP & ARP**: Performs concurrent real-time ping latency and MAC address resolution.

---

### 2. Launching & Portability

#### Single-File Native Executable
Launch the application simply by executing:
```text
"Windows AD-Admin Control Center.exe"
```
Or use the launcher batch file (which automatically launches the versioned executable):
```text
Run_AD_Remote_Control.bat
```

#### Zero External Dependencies
**Windows AD-Admin Control Center.exe** is compiled as a self-contained 64-bit Windows executable with the application icon and user guide embedded directly within the binary. You can copy the single .exe file to your Desktop, an IT management jump box, or a read-only network share (\\Domain\SYSVOL\IT_Tools\). No installers or third-party DLLs are required.

#### Structured Package Architecture
When extracting or deploying the public release package, assets are organized into dedicated subdirectories:
- **Release Root**: Contains the primary executable (Windows AD-Admin Control Center v2.9.0.exe), the 1-click convenience launcher (Run_AD_Remote_Control.bat), cryptographic integrity hashes (CHECKSUMS.txt), and quick start notes.
- **Documentation/**: Complete administrator reference manuals, version changelogs, architecture documentation, and software license files.
- **Tools/**: Auxiliary endpoint utilities, including the Activity & Inactivity Monitor Agent (ADRC_IdleAgent.exe).
- **PS Scripts/**: Automated domain deployment scripts, including the Group Policy and Windows Firewall setup utility (Configure_Endpoint_GPO.ps1).
- **Images/**: High-resolution interface previews and branding assets.

---

### 3. User Interface, Navigation & Visual Indicators

#### Top Header & Navigation Bar
- **🌓 Theme Selection Menu (🌓 Auto / 🌙 Dark / ☀️ Light)**: Dynamically switches the entire application theme between Auto (follows Windows system setting), Dark Mode, and Light Mode.
- **🚀 In-App GitHub Auto-Updater (🚀 Updates / 🏷️ v2.6.5 Notes)**: Opens version notes or checks GitHub releases for 1-click zero-browser updates.
- **📜 Endpoint Activity Audit Log (📜 Activity Log)**: Opens the reverse-chronological administrative action audit trail.
- **📊 CSV Data Export (📊 Export CSV)**: Exports the currently displayed computer grid view to a structured CSV file.
- **💬 In-App Feedback & Star Rating (💬 Feedback)**: Submit 1-to-5 star ratings, bug reports, or feature requests directly to developers.

#### Workstation State & Operational Presence Reference Table

The central table displays real-time presence indicators with standardized color coding, condition criteria, and duration formatting:

| Indicator Badge | State Name | Color Theme | Operating Condition | Duration Formatting Examples |
| :--- | :--- | :--- | :--- | :--- |
| 🟢 Active | **Active** | 🟢 Emerald Green | User actively moving mouse or typing within the last 5 minutes | Active session (< 5m) |
| 🔷 💤 Idle | **Idle** | 🔷 Sky Blue | User session inactive with no mouse or keyboard input for 5+ minutes | Idle (13m), Idle (1h 30m), Idle (1d 4h) |
| 🔷 💤 Idle (Screensaver) | **Idle (Screensaver)** | 🔷 Sky Blue | Workstation screen saver is actively running with an unlocked user session | Idle (Screensaver) |
| 🟡 💤 Locked (Screensaver) | **Locked (Screensaver)** | 🟡 Amber Gold | Workstation is locked and screen saver is actively running | Locked (Screensaver) |
| 🟡 🔒 Locked | **Locked** | 🟡 Amber Gold | Workstation screen is locked by user (Win + L) or screen saver security policy | Locked (18m), Locked (1h 30m), Locked (1d 4h) |
| 🌹 🚪 Disconnected | **Disconnected** | 🌹 Coral Red | User session is disconnected (RDP disconnect or session switch) | Disconnected session |
| ⚪ Logged Off | **Logged Off** | ⚪ Slate Gray | Workstation is powered on and online, but no interactive user is logged on | Console at Windows login screen |
| 🔴 Offline | **Offline** | 🔴 Crimson Red | Workstation is turned off, sleeping, or unreachable over ICMP/network | System unreachable |

#### Inventory DataGrid Columns Reference

| Column Name | Type / Format | Description & Interactivity |
| :--- | :--- | :--- |
| **Computer Name** | Multi-Mode Sortable Column | NetBIOS computer name with presence indicator dot (🟢 Active, 🟡 Stale, ⚫ Not Installed, 🔴 Offline) and RDP availability badge. Click column title repeatedly to cycle sorting: **Alphabetical (A–Z)** → **Reverse (Z–A)** → **Monitor Color Indication** → **Remote Desktop Status**. Double-click opens AD User Profile Card. |
| **IP Address** | IPv4 String | Real-time IP address resolved over ICMP/DNS queries. |
| **Ping Latency** | Numeric (ms) | Round-trip ping response time in milliseconds. Color-coded green (<30ms) or amber. |
| **Workstation State** | Dynamic Presence | Live user state (🟢 Active, 💤 Idle, 💤 Idle (Screensaver), 💤 Locked (Screensaver), 🔒 Locked, 🚪 Disconnected, ⚪ Logged Off, 🔴 Offline) with exact duration format. |
| **Logged-in User** | Domain Account | Authenticated console or RDP interactive user (DOMAIN\User). |
| **Phone** | String / Contact | Telephone number directly queried from the active user's Active Directory account profile. Fully indexed in search filtering and inventory CSV exports. |
| **Logon Time** | Date / Time | Timestamp of when the active user logged on to the session. |
| **Uptime** | Elapsed Time | Live system uptime (⏱️ 3d 12h). Click header for accurate numeric sorting. Hover tooltip reveals exact boot date/time. |
| **Operating System** | String / Edition | Windows edition, release version, and architecture (e.g. Windows 11 Pro 64-bit). |
| **Last User** | String / History | Most recently logged-on user account retrieved from historical directory attributes. |

#### Fast Action Search Bar & Multi-Selection Filtering
- **Quick Search Bar (Ctrl + S / Ctrl + F)**: Filter computer records in real-time by hostname, IP address, user name, or OS.
- **Organizational Unit / Category Filter**: Filter workstation list by Active Directory OU or functional category.
- **Multi-Selection Support**: Select multiple workstations using Shift + Click or Ctrl + Click to perform bulk actions (wallpaper change, deep temp clean, remote restart, software deployment, RDP enablement).

#### Dashboard Column Title Filters, Visibility & Custom Layout
- **Column Title Filtering**: Double-click any column title or right-click and select **Filter by [Column]...** to open a column filter window. Choose from multiple match modes (Contains, Equals, Starts With, Does Not Contain, Blanks / Empty Only, Non-Empty Only) or click on any of the fleet value suggestion pills to filter records instantly.
- **Active Filter Indicators & Summary**: Columns with active filters display a search indicator icon (`🔍`). When any filter is active, an interactive floating filter pill appears on the action bar indicating active counts. Click the pill to review or remove individual filters, or click the **✕** button to immediately clear all filters and restore the default view.
- **Column Visibility Checklist**: Click the **👁️ Columns** button on the toolbar or right-click any column title and select **Column Visibility...** to toggle individual columns on or off using checkable items. Quick actions allow showing all columns or resetting back to the default layout with a single click.
- **Per-User Layout & Filter Persistence**: Both your customized column visibility preferences and active column filters are automatically saved per user across sessions, ensuring your preferred layout and filtered view remain active when you close and reopen the application until you clear them.

---

### 4. Complete Right-Click Smart Context Menu Reference Guide

Right-clicking any workstation or server row in the inventory grid opens the **Smart Context Menu**. The menu dynamically tailors its actions based on whether a single computer or multiple computers are selected, and whether the target is an Active Directory Domain Controller / DNS Server.

Both Single and Bulk context menus feature an embedded **Fast Action Search Box** at the top (🔍 Type to filter menu actions...). Simply start typing any keyword (e.g. ping, event, wallpaper, laps, restore, reboot) to instantly filter all available actions in real time.

#### A. Single Computer Context Menu (Full Directory)

| Submenu Category | Action Title | Visual Accent | Purpose & Operational Capability |
| :--- | :--- | :--- | :--- |
| **Top-Level Remote Access** | ⚡ Shadow Session (Screen Mirror) | 🟢 Emerald Green | Attaches directly to the interactive display session without user logoff. |
| **Top-Level Remote Access** | 🛡️ Fix UAC Black Screen... | 🟢 Emerald Green | Configures UAC elevation consent prompt compatibility for shadowing. |
| **Top-Level Remote Access** | 🖥️ Remote Desktop (RDP Login) | 🔵 Royal Blue | Launches standard mstsc.exe session directly to the target machine. |
| **Top-Level Remote Access** | 🔓 Enable Remote Desktop (RDP) on Host... | 🟢 Emerald Green | Remotely configures Terminal Server registry, starts service, opens firewall. |
| **Top-Level Remote Access** | 💻 Remote Console Terminal (CMD & PS) | 🔷 Sky Cyan | Opens interactive remote command-line terminal for CMD and PowerShell. |
| **Top-Level Remote Access** | 🖥️ Turn Off Monitor (Power Saving) | 🌙 Dark Blue | Powers off the remote physical monitor to enter energy-saving mode. |
| **Top-Level Remote Access** | 🔒 Block Mouse & Keyboard Input | 🔴 Crimson Red | Temporarily disables physical input devices to prevent user interference. |
| **Top-Level Remote Access** | 🔓 Restore Mouse & Keyboard Input | 🟢 Emerald Green | Restores physical input devices back to normal operation. |
| **⚙️ Administration & Management** | 📊 Remote Task Manager / End Process | 🌸 Rose Pink | Live process list, working set memory, CPU time, and 1-click process termination. |
| **⚙️ Administration & Management** | ⚙️ Remote Services Manager | 🟡 Amber Gold | Full service inventory; Start, Stop, Restart, and change service startup modes. |
| **⚙️ Administration & Management** | 📦 Installed Software & Silent Uninstaller | 🟣 Indigo | 64-bit/32-bit/HKU software scan with 1-click silent uninstallation. |
| **⚙️ Administration & Management** | 🚀 Remote Startup Applications (Autorun Manager) | 🌸 Rose Pink | Inspects and manages autorun registry keys and startup folders. |
| **⚙️ Administration & Management** | 🖨️ Remote Printers & Print Queue Manager | 🌊 Ocean Teal | Manage printer queues, pause/resume, test print, and consumable supply chips. |
| **⚙️ Administration & Management** | 📊 Per-User Printing Report & Fleet Statistics | 🔵 Ocean Blue | Launches comprehensive print server auditing and consumption analytics. |
| **⚙️ Administration & Management** | 👥 Local Computer Users & Accounts Manager | 🔵 Royal Blue | Manage local users, create accounts with policy check, and reset passwords. |
| **⚙️ Administration & Management** | ⏮️ Remote System Restore Management | 🟣 Royal Purple | Inspect, create, and restore system checkpoints remotely. |
| **⚙️ Administration & Management** | 💻 Remote Computer Management MMC (compmgmt.msc) | 🔷 Sky Blue | Launches native Computer Management console connected to remote host. |
| **⚙️ Administration & Management** | ⏰ Remote Task Scheduler MMC (taskschd.msc) | 🟡 Amber Gold | Launches native Task Scheduler snap-in connected to remote host. |
| **⚙️ Administration & Management** | 📈 Enable Windows Server Task Manager Disk Counters | 🟢 Emerald Green | Invokes diskperf -Y to activate disk performance counters on Windows Server. |
| **⚙️ Administration & Management** | 🏷️ Rename Remote Computer (Domain / Workgroup)... | 🟡 Amber Gold | Remotely renames the computer hostname with optional automatic reboot. |
| **⚙️ Administration & Management** | 📝 Edit / Set Computer Description (Active Directory)... | 🔷 Sky Blue | Reads and updates the computer description attribute in Active Directory. |
| **🌐 DC & DNS Troubleshooting** *(DCs Only)* | 🔄 Restart DNS Server Service (DNS) | 🟡 Amber Gold | Restarts the Windows DNS Server service on the Domain Controller. |
| **🌐 DC & DNS Troubleshooting** *(DCs Only)* | 🔄 Restart DNS Client Cache Service (Dnscache) | 🔷 Sky Cyan | Restarts the local DNS client resolver cache service. |
| **🌐 DC & DNS Troubleshooting** *(DCs Only)* | 🧹 Clear DNS Client Resolver Cache | 🟢 Emerald Green | Flushes the local DNS client resolver cache. |
| **🌐 DC & DNS Troubleshooting** *(DCs Only)* | 🔍 Resolve DNS Name (Custom Query Host)... | 🔷 Sky Blue | Executes custom DNS name resolution lookups against the DC. |
| **🌐 DC & DNS Troubleshooting** *(DCs Only)* | 📡 Ping 8.8.8.8 (External DNS Reachability Test) | 🟣 Royal Purple | Verifies external internet WAN gateway connectivity from the server. |
| **🛡️ Server Security & Compliance** *(Servers / DCs)* | 📜 GPO Baseline Studio (Importer & Exporter)... | 🔷 Sky Blue | Opens the security baseline studio to audit, import, customize, and export Group Policy hardening templates and deployment scripts. |
| **🛡️ Server Security & Compliance** *(Servers / DCs)* | 🚨 DFIR Incident Response & Live Forensic Triage... | 🔴 Crimson Red | Performs rapid live forensic acquisition (Defender exclusions, malware detections, USB history, persistence, PowerShell history) with emergency containment. |
| **📊 Diagnostics & Health** | 📈 Live Performance & Hardware Monitor (Real-Time) | 🟢 Emerald Green | Real-time CPU, RAM, Network, and Disk graphs with deep history view. |
| **📊 Diagnostics & Health** | 🚨 DFIR Incident Response & Live Forensic Triage... | 🔴 Crimson Red | Acquires live security forensic artifacts and provides 1-click host containment and CSV evidence export. |
| **📊 Diagnostics & Health** | 📋 Remote Windows Event Logs (System & App) | 🟡 Amber Gold | High-speed reverse streaming event log viewer with 35+ presets. |
| **📊 Diagnostics & Health** | 📜 Group Policy & GPUpdate Event Logs | 🌊 Dark Teal | Scopes event viewer directly to Group Policy processing events. |
| **📊 Diagnostics & Health** | 🔋 Laptop Battery & Power Health... | 🟢 Emerald Green | Battery charge level, health/wear percentage, cycle count, and AC state. |
| **📊 Diagnostics & Health** | 🔍 Check Inactivity Agent Status & Diagnostics... | 🟢 Emerald Green | Four-tier diagnostic verification of the activity monitoring agent. |
| **📊 Diagnostics & Health** | 🛠️ Repair Remote WMI Repository (mofcomp / resync)... | 🟡 Amber Gold | Recompiles MOF definitions and resynchronizes corrupt WMI performance counters. |
| **📊 Diagnostics & Health** | 📜 Open Activity Log for This Computer | 🟣 Royal Purple | Filters application activity audit log specifically to the targeted machine. |
| **📊 Diagnostics & Health** | 📊 Generate GPResult HTML Report... | 🔷 Sky Blue | Generates full Group Policy diagnostic report and opens it in browser. |
| **🌐 Network & Connectivity** | 📡 Ping Host & Query Info | 🔷 Sky Cyan | Real-time ICMP ping test with latency and packet loss metrics. |
| **🌐 Network & Connectivity** | 🌐 Remote Network & IP Configuration... | 🔷 Sky Blue | Inspect and configure IP addresses, DHCP vs. Static mode, and DNS servers. |
| **🌐 Network & Connectivity** | 🔍 DNS Name Resolution & Reverse Lookup (nslookup)... | 🟢 Emerald Green | Performs forward and reverse DNS queries for hostname/IP verification. |
| **🌐 Network & Connectivity** | 🌐 Flush Remote DNS (ipconfig /flushdns) | 🔷 Sky Cyan | Clears the remote endpoint's DNS resolver cache. |
| **🌐 Network & Connectivity** | ⚡ One-Click Network Repair & Reset... | 🟢 Emerald Green | Automated sequence: release, renew, flushdns, winsock reset, adapter reset. |
| **🌐 Network & Connectivity** | 🛡️ Network Profile Manager (Public / Private Switch)... | 🟡 Amber Gold | View and switch network categories (Public vs. Private) to resolve discovery and sharing issues remotely. |
| **🌐 Network & Connectivity** | 📶 Enable Remote ICMP Ping Echo (Windows Firewall)... | 🟡 Amber Gold | Unblocks inbound ICMPv4 echo requests in Windows Defender Firewall. |
| **🌐 Network & Connectivity** | 🔗 Open Website URL in Remote User's Browser... | 🔷 Sky Blue | Spawns web URLs or web applications in the remote user's browser session. |
| **🌐 Network & Connectivity** | ⚡ Wake-on-LAN (WOL Wakeup) | 🟡 Amber Gold | Sends magic packets to power on sleeping workstations. |
| **👤 Active Directory & User Session** | 👤 View AD User Profile Card | 🟣 Indigo | 360° inspector with 40+ directory attributes and group membership management. |
| **👤 Active Directory & User Session** | ✏️ Edit AD User Profile Attributes... | 🟡 Amber Gold | In-app editor for First Name, Last Name, Title, Dept, Phone, Email, Office. |
| **👤 Active Directory & User Session** | 🔓 Unlock User Account (Active Directory) | 🟢 Emerald Green | Clears locked-out account flags in Active Directory immediately. |
| **👤 Active Directory & User Session** | 🔑 Reset User Password (Active Directory) | 🟡 Amber Gold | Sets new temporary password with optional force-change-at-logon toggle. |
| **👤 Active Directory & User Session** | 🔑 Test User Credentials (AD Authentication)... | 🟢 Emerald Green | Non-interactively validates credentials and account lockout status against Active Directory. |
| **👤 Active Directory & User Session** | ⏰ Check User Password Expiration Date... | 🟡 Amber Gold | Displays exact password expiration timestamp and days remaining. |
| **👤 Active Directory & User Session** | 💬 Send Toast Notification to User | 🟣 Royal Purple | Sends Windows Action Center toast alert with chime sound. |
| **👤 Active Directory & User Session** | 🚪 Logoff Active User Session | 🟠 Deep Orange | Gracefully terminates the remote user's interactive session. |
| **📁 Files & Shared Folders** | 💾 Open C$ Root Drive Share | 🔵 Royal Blue | Opens Explorer directly into \\Host\C$. |
| **📁 Files & Shared Folders** | 🖥️ Open Desktop Folder | 🟢 Emerald Green | Opens active user's remote Desktop directory. |
| **📁 Files & Shared Folders** | 📥 Open Downloads Folder | 🔷 Sky Cyan | Opens active user's remote Downloads directory. |
| **📁 Files & Shared Folders** | 📄 Open Documents Folder | 🟣 Royal Purple | Opens active user's remote Documents directory. |
| **📁 Files & Shared Folders** | 🗄️ Remote Mapped Network Drives Manager | 🔵 Royal Blue | Inspect, map new drive letters, edit paths, or disconnect remote drives. |
| **📁 Files & Shared Folders** | 📁 Push File / Script to Remote PC (C$\Temp)... | 🔵 Royal Blue | Uploads local files or scripts directly to remote C$\Temp folder. |
| **📁 Files & Shared Folders** | 🛣️ Win32 Long Path Support (260+ Chars Check & Enable)... | 🟢 Emerald Green | Inspects and configures operating system and Group Policy long path support beyond 260 characters. |
| **🛠️ Customization, Automation & Deploy** | 📦 Silent Software / Script Deployer | 🟣 Royal Purple | Silent execution of MSI, EXE, BAT, or PS1 packages with exit codes. |
| **🛠️ Customization, Automation & Deploy** | 🔄 Force Remote GPUpdate (gpupdate /force) | 🟢 Emerald Green | Forces immediate Group Policy evaluation strictly on the remote target. |
| **🛠️ Customization, Automation & Deploy** | 📜 View GPUpdate & GPO Event Logs | 🌊 Dark Teal | Direct jump to Event Log Viewer scoped to Group Policy processing events. |
| **🛠️ Customization, Automation & Deploy** | 👑 Windows God Mode & Power Tweaks... | 🟡 Amber Gold | Remote access to Windows God Mode shortcuts and power plan tweaks. |
| **🛠️ Customization, Automation & Deploy** | 🖥️ Desktop Info HUD (BgInfo)... | 🔷 Sky Cyan | Composites live computer telemetry directly into the desktop wallpaper. |
| **🛠️ Customization, Automation & Deploy** | 🖼️ Change Desktop Wallpaper... | 🔷 Sky Blue | Remotely sets corporate branded wallpaper across single or multiple PCs. |
| **🛠️ Customization, Automation & Deploy** | 🖥️ Remote Screen Saver Configuration... | 🟣 Royal Purple | Enables/disables screen savers, timeout durations, and password lockout. |
| **🛠️ Customization, Automation & Deploy** | 🚀 Deploy / 🛑 Uninstall Inactivity Agent | 🟢 Emerald / 🔴 Red | Installs or removes the lightweight presence monitoring agent. |
| **⚡ Security & Power Control** | 🔐 BitLocker Recovery Keys & Drive Encryption... | 🟡 Amber Gold | Queries Active Directory for backed-up BitLocker recovery keys and status. |
| **⚡ Security & Power Control** | 🔑 LAPS Local Administrator Password... | 🟢 Emerald Green | Decrypts managed LAPS password, shows expiration countdown, rotate now. |
| **⚡ Security & Power Control** | 📜 GPO Baseline Studio (Importer & Exporter)... | 🔷 Sky Blue | Opens the security baseline studio to build, import, customize, and export DISA STIG / CIS Group Policy baselines or standalone PowerShell hardening scripts. |
| **⚡ Security & Power Control** | 🚨 DFIR Incident Response & Live Forensic Triage... | 🔴 Crimson Red | Collects Defender exclusions, threat detections, USB history, persistence events, and PowerShell command history with emergency quarantine controls. |
| **⚡ Security & Power Control** | 🧹 Deep Temp Clean (Temp, Recent, Prefetch) | 🟡 Amber Gold | 4-path automated disk cleanup with total freed megabytes reporting. |
| **⚡ Security & Power Control** | 🔒 Remote Workstation Lock & Unlock Controller | 🔴 Crimson Red | Interactively locks or unlocks workstation input controls and display. |
| **⚡ Security & Power Control** | 🔒 Instant Lock Workstation Screen | 🌹 Dark Rose | Immediately locks the physical screen without session termination. |
| **⚡ Security & Power Control** | 🔄 Restart Computer (Reboot) | 🌹 Dark Rose | Reboots the remote computer with a 5-second countdown. |
| **⚡ Security & Power Control** | 🛑 Shutdown Computer (Power Off) | 🔴 Crimson Red | Powers off the remote computer with a 5-second countdown. |
| **⚡ Security & Power Control** | ⏰ Schedule Power Action (Restart, Shutdown, Lock)... | 🟣 Royal Purple | Schedules future power actions with calendar picker and countdown notice. |

#### B. Bulk Computers Context Menu (Multi-Device Operations)

When selecting multiple computers in the inventory grid (via Shift + Click, Ctrl + Click, or Ctrl + A), right-clicking presents the dedicated **Bulk Operations Context Menu**:

| Bulk Category | Action Title | Visual Accent | Purpose & Multi-Host Execution |
| :--- | :--- | :--- | :--- |
| **Customization** | 🖼️ Change Desktop Wallpaper (Bulk)... | 🔷 Sky Blue | Pushes corporate wallpaper to all selected computers simultaneously. |
| **Customization** | 🖥️ Remote Screen Saver Configuration (Bulk)... | 🟣 Royal Purple | Configures timeout, screen saver type, and password lock across selected PCs. |
| **Customization** | 👑 Windows God Mode & Power Tweaks (Bulk)... | 🟡 Amber Gold | Applies performance power plans and master settings across all targets. |
| **Customization** | 🖥️ Desktop Info HUD Overlay (BgInfo Bulk)... | 🔷 Sky Cyan | Deploys desktop telemetry overlay watermarks across selected computers. |
| **Maintenance** | 🧹 Deep Temp Clean (Bulk) | 🟡 Amber Gold | Cleans Temp, Recent, and Prefetch files across all selected workstations. |
| **Maintenance** | 🔄 Force Remote GPUpdate (Bulk) | 🟢 Emerald Green | Triggers concurrent gpupdate /force on all selected machines. |
| **Maintenance** | 📦 Silent Software / Script Deployer (Bulk)... | 🟣 Royal Purple | Deploys software packages or setup scripts across multiple computers. |
| **Maintenance** | 📁 Push File / Script to Remote PCs (Bulk)... | 🔵 Royal Blue | Uploads files or scripts directly to C$\Temp on all selected targets. |
| **Maintenance** | 🛣️ Win32 Long Path Support (Bulk)... | 🟢 Emerald Green | Checks and enables Win32 long path support across all selected workstations simultaneously. |
| **Maintenance** | 🛡️ Configure UAC Shadow Compatibility (Bulk)... | 🟢 Emerald Green | Enables shadow compatibility settings across all selected machines. |
| **Maintenance** | 🔓 Enable Remote Desktop (RDP) (Bulk)... | 🔵 Royal Blue | Enables RDP, starts services, and unblocks port 3389 across all targets. |
| **Maintenance** | 🖥️ Turn Off Monitors (Bulk)... | 🌙 Dark Blue | Concurrently powers off physical displays across all selected endpoints. |
| **Maintenance** | 🚀 Deploy Inactivity & Idle Monitor Agent (Bulk)... | 🟢 Emerald Green | Deploys presence monitoring agent across selected machines concurrently. |
| **Maintenance** | 🛑 Uninstall Inactivity & Idle Monitor Agent (Bulk)... | 🔴 Crimson Red | Removes presence monitoring agent across selected machines. |
| **Network & Messaging** | 💬 Send Toast Notification to All Users (Bulk)... | 🟣 Royal Purple | Dispatches Action Center toast alerts or modal announcements to all targets. |
| **Network & Messaging** | 📡 Ping All Selected Hosts (Bulk) | 🔷 Sky Cyan | Concurrently pings all selected hosts and updates latency metrics. |
| **Network & Messaging** | 🌐 Flush Remote DNS Cache (Bulk) | 🔷 Sky Blue | Flushes client DNS resolver caches across all selected computers. |
| **Network & Messaging** | 📶 Enable Remote ICMP Firewall Rule (Bulk) | 🟡 Amber Gold | Unblocks inbound ping echo requests in firewalls across all targets. |
| **Network & Messaging** | ⚡ Wake-on-LAN Broadcast (Bulk) | 🟡 Amber Gold | Transmits magic packets to power on all selected sleeping machines. |
| **Security & Power** | 🔒 Lock Active Sessions (Bulk) | 🔴 Crimson Red | Instantly locks desktop screens across all selected workstations. |
| **Security & Power** | 🚪 Logoff Active Users (Bulk) | 🟠 Deep Orange | Gracefully logs off active user sessions across all selected targets. |
| **Security & Power** | 🔄 Restart Computers (Bulk) | 🌹 Dark Rose | Concurrently reboots all selected machines with countdown alerts. |
| **Security & Power** | 🛑 Shutdown Computers (Bulk) | 🔴 Crimson Red | Concurrently powers off all selected machines with countdown alerts. |
| **Security & Power** | ⏰ Schedule Power Action (Bulk)... | 🟣 Royal Purple | Schedules future restart, shutdown, or lock actions across selected PCs. |
| **🏛️ Multi-Server Administration** *(When DCs Selected)* | 📜 GPO Baseline Studio (STIG / CIS Engine)... | 🔷 Sky Blue | Opens the security baseline studio to build, import, and export GPMC Backup Bundles, Registry.pol, GptTmpl.inf, or PowerShell deployment scripts. |

---

### 5. Remote Desktop Access & Session Management

#### A. Remote Shadow Session (Screen Mirroring)
Remote Desktop Shadowing attaches directly to an active physical display session using native Windows terminal services without logging the user out or interrupting their work.

- **Auto-Attended (/noConsentPrompt)**:
  - **Checked** (default: enabled): Connects immediately without prompting the remote user (requires Domain Group Policy permission).
  - **Unchecked**: Prompts the user on their screen: *"Administrator is requesting remote control of your desktop. Do you allow this?"*.
- **Full Control (/control)**:
  - **Checked** (default: enabled): Enables remote mouse and keyboard interactivity.
  - **Unchecked**: View-only mode for observation or training.
- **Full Screen (/f)**: Launches the viewer in fullscreen mode.
- **Multi-Monitor (/multimon)**: Spans across multi-monitor setups.
- **Automatic Session Detection**:
  - Automatically identifies active console session IDs without requiring manual entry.
- **Intelligent Service Health & Self-Healing Engine**:
  - Automatically verifies that the remote endpoint's terminal services components are fully registered and active before initiating connection.
  - Automatically repairs missing or damaged service dependencies and activates idle services on demand, preventing misleading connection errors (such as "Shadow Error: This computer name is invalid").

#### B. Pre-Shadow Toast Alert Notification
- When **🔔 Alert User** is checked (default: enabled), the application automatically transmits a modern Windows Action Center Toast notification accompanied by a chime sound directly to the user's taskbar clock:
  ```text
  IT Support Alert
  An administrator is connecting to your desktop session to assist with your technical request.
  ```
- If WinRM is unavailable, it smoothly falls back to native messaging options.

#### C. Standard Remote Desktop (RDP) & Console Session
Connects via standard Remote Desktop.
- **Admin Session (/admin)**:
  - Connects directly to the physical console / administrative session.
  - On Windows Servers, it connects to dedicated administrative slots and bypasses RDS Client Access License (CAL) limits.
  - On Windows Workstations, it attaches to the console session, locking the physical screen.
- **Automated Pre-Flight Port Reachability & Smart Activation Prompt**:
  - When launching an RDP connection, the application automatically performs an instantaneous pre-flight check on TCP port 3389.
  - If the port is open and listening, Remote Desktop launches immediately with zero delay.
  - If Remote Desktop is disabled or blocked by firewall, a dedicated smart assistance prompt appears offering to automatically configure the service, open the firewall, and connect with a single click.
- **Remote Desktop Configuration & Diagnostic Center**:
  - Click the dropdown arrow (▼) next to **🖥️ Connect RDP Session** on the bottom connection bar or right-click any computer and select **🔓 Enable Remote Desktop (RDP) on Host...** to open the interactive configuration center.
  - **Live Diagnostics**: Automatically inspects whether Remote Desktop connections are enabled, checks Network Level Authentication (NLA) enforcement, and probes TCP port 3389 reachability.
  - **1-Click Enablement**: Remotely configures Terminal Services settings, ensures background services are started, and adds inbound firewall rules for TCP port 3389.
  - **Bulk Configuration**: Select multiple computers in the inventory grid, right-click, and choose **🔓 Enable Remote Desktop (RDP) (Bulk)...** to enable Remote Desktop across dozens of workstations simultaneously.

#### D. Quick Assist Remote Assistance
Located on the primary bottom connection toolbar directly between **⚡ Connect Shadow Session** and **🖥️ Connect RDP Session**, the **🚀 Quick Assist** button provides immediate, 1-click access to Microsoft Quick Assist (Ctrl + Win + Q).

- **When to Use Quick Assist**:
  - **Cross-Subnet & VPN Support**: Ideal when managing remote laptops connecting through restricted guest Wi-Fi, home VPN tunnels, or multi-tenant DMZs where inbound RDP or RPC/SMB ports may be blocked by firewalls.
  - **Co-Piloted Interactive Support**: Allows technicians to guide end-users interactively using Microsoft cloud session codes without requiring pre-configured Group Policy permissions.

#### E. UAC Shadow Session Compatibility & Black Screen Remediation
Right-click any computer -> **🛡️ Fix UAC Black Screen...** (or bulk configure multiple computers).
- Resolves the common issue where screen shadowing screens freeze or turn black when an User Account Control (UAC) administrative prompt appears.
- Configures client compatibility settings so administrators can interact with elevated UAC prompts seamlessly during remote assistance sessions.

#### F. Comparison Table of Connection Modes

| Mode Name | Visual Badge | Protocol / Port | Remote User Experience | Primary Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **Remote Shadow Session** | ⚡ Shadow | Terminal Services / TCP 3389 | Screen mirrored in real-time; user stays logged in and sees cursor | Helpdesk user support, co-piloting, training, troubleshooting |
| **Standard Remote Desktop** | 🖥️ RDP | MSTSC / TCP 3389 | Physical screen is locked; user session taken over exclusively | Administrative maintenance, server administration, off-hours work |
| **Quick Assist** | 🚀 Quick Assist | HTTPS / Cloud Tunnel | User grants control via 6-digit Microsoft assistance code | Remote workers over Internet, VPN users, laptops off-domain |
| **Remote Console** | 💻 Terminal | WMI / RPC / WinRM | Completely invisible; background execution with zero display impact | Quick scripts, silent commands, service diagnostics |

#### G. Remote Display Power & Screen Standby (Turn Off Monitor)
- **Instant Display Power-Down**:
  - Access via multiple intuitive entry points:
    - Click **🖥️ Monitor Off** on the bottom **Quick Tools** toolbar.
    - Right-click either the **⚡ Shadow Session** or **🖥️ Remote Desktop (mstsc)** top toolbar buttons and choose **Turn Off Remote Monitor (Power Saving)**.
    - Right-click any computer in the directory grid and select **🖥️ Turn Off Monitor (Power Saving)**, or select multiple computers and choose **🖥️ Turn Off Monitors (Bulk)...**.
  - Sends a native display power-off signal to the target computer's physical monitors, switching screens into power-saving standby mode immediately.
  - Unlike a screen lock or logoff, the user session remains completely active and untouched. The screen awakens as soon as physical movement or administrative activity resumes.
- **Key Operational Benefits**:
  - **Confidentiality & Privacy**: Darkens unattended conference room screens, reception displays, or executive workstations when sensitive maintenance or updates are running in the background.
  - **Energy Efficiency**: Reduces office power consumption across hundreds of machines during off-hours or after support sessions.

#### H. Session-Safe Physical Mouse & Keyboard Input Lock
- **Suppressing Local Physical Input During Remote Support**:
  - Right-click any computer and choose **🔒 Block Mouse & Keyboard Input**, or right-click the top **⚡ Shadow Session** button and select **Block / Unblock Mouse & Keyboard Input**. The menu dynamically toggles to **🔓 Restore Mouse & Keyboard Input**.
  - Temporarily suppresses hardware mouse and keyboard input on the target computer while administrative support or shadowing is in progress.
  - Prevents the end-user from accidentally clicking, closing active terminal windows, or interrupting critical troubleshooting procedures.
- **Dual-Layer Physical Suppression Engine**:
  - **Hardware Device Level**: Dynamically suppresses physical USB and PS/2 mouse and keyboard hardware at the device level while keeping virtual Remote Desktop input devices fully operational. The administrator enjoys smooth, uninterrupted remote control without any interference from the physical desk.
  - **Session Guard Watchdog**: Maintains active input suppression with continuous real-time monitoring.
- **Fail-Safe Protections & Automatic Recovery**:
  - **Instant 1-Click Restoration**: Selecting the option again immediately restores all physical input devices in less than a second.
  - **Automatic 30-Minute Safety Timeout**: If left unattended, the lock automatically expires and restores input after 30 minutes to ensure users are never permanently locked out.
  - **Auto-Restoration on Shadow Exit**: When closing a remote shadowing session, physical mouse and keyboard inputs are restored immediately.
  - **Auto-Restoration on Application Close**: If the administrative console closes or exits, all active input locks are automatically released across the network.

#### I. Live Remote Desktop Status Probing & Dynamic Visual Indicator
- **Continuous Discovery & Real-Time Status Verification**:
  - Endpoint discovery and status polling dynamically probe Terminal Services accessibility on each computer.
  - Workstations display distinct status indicators:
    - 🟢 **Remote Desktop Active**: Ready for immediate connection.
    - 🔴 **Remote Desktop Disabled**: Remote connections are currently denied on this host. Right-click and choose **🔓 Enable Remote Desktop (RDP) on Host...** to enable with one click.
    - ⚪ **Offline**: Computer is turned off or unreachable.
  - **Theme-Adaptive Vector Badge**: Active Remote Desktop endpoints display a crisp vector monitor badge beside the computer name, dynamically styled to harmonize with both Light and Dark themes, and transitioning into a crisp, high-contrast badge when rows are selected.
  - **Zero-Lag Asynchronous Discovery**: Initial endpoint discovery performs non-blocking background LAN probes, allowing hundreds of workstations to appear instantaneously on screen without waiting for port timeouts.
  - Probing updates in real time whenever Remote Desktop is enabled or disabled.

---

### 6. Interactive Remote Terminal Console (CMD & PowerShell)

Click **💻 Console (CMD/PS)** on the toolbar or right-click any computer and select **💻 Remote Terminal Console** (Ctrl + T).

- **Agentless Execution**:
  - Spawns commands invisibly on the remote workstation, capturing output and streaming it back into the styled terminal window.
- **Quick Preset Actions**:
  - **👤 whoami**: Shows execution context.
  - **🔄 gpupdate /force**: Forces immediate Group Policy refresh.
  - **🌐 ipconfig /all**: Dumps full network adapter and DNS configurations.
  - **🛡️ sfc /scannow**: Runs system file integrity checks.
  - **📡 ping 8.8.8.8**: Verifies remote internet connectivity.
  - **⚡ PowerShell**: Toggles PowerShell command execution mode.
- **Export & Copy**: Copy terminal output to clipboard or export execution logs.

---

### 7. Hardware Specs & Real-Time Performance Diagnostics Monitor

Click **📊 Live Perf** or **📈 Specs** on the toolbar (or press Ctrl + Shift + M / Ctrl + I) or right-click any computer and select **📈 Live Workstation Performance & Resource Monitor**.

- **Consolidated Unified Diagnostics Architecture**:
  - Integrates underlying hardware specifications, BIOS identity, operating system details, and storage volumes directly alongside real-time performance telemetry.
- **Real-Time Streaming Performance Graphs**:
  - Live sub-second sparkline charts for CPU utilization, RAM memory allocation, dual-channel network bandwidth (upload/download), and disk I/O activity.
- **Full-Screen Deep History Monitoring View**:
  - **Double-Click or Expand Button**: Double-clicking any of the 4 live charts maximizes that single metric into a full-window deep monitoring view with a rolling buffer of up to 10 minutes of historical telemetry.
  - **Timeline Axis Markings**: Visual time markers spanning deep rolling history.
  - **KPI Metric Cards**: Displays Current Reading, Peak/Max, Low/Min, and Rolling Average.
  - **Seamless Restoration**: Double-clicking anywhere on the expanded view, clicking **🗗 Restore View**, or pressing **Escape** returns to the 4-panel overview.
- **Comprehensive Hardware & Subsystems Inventory**:
  - **Hardware Identity & Service Tag**: Motherboard manufacturer, computer model, BIOS version, and Serial Number / Service Tag with a 1-click **📋 Copy Serial** button.
  - **Operating System & Continuous Uptime Tracker**: OS edition, build number, 64-bit architecture, system boot timestamp, and continuous uptime counter.
  - **Processor Architecture**: CPU model, physical core and logical thread counts, maximum clock speed, and L3 cache size.
  - **Physical Memory Modules**: Total installed RAM, technology (DDR4/DDR5), clock speed in MHz, and per-slot physical DIMM module breakdown.
  - **Logical Storage Volumes**: Drive letters, volume names, file systems, capacity progress bars, free space percentages, and health status badges.
  - **Network Adapters & Link Speeds**: Network interface description, link speed (e.g. 1.0 Gbps), IPv4 address, default gateway, MAC address, and DHCP status.
- **Real-Time Network Adapters Bandwidth & Interface IP Addresses**:
  - **Live Throughput**: Real-time download/upload rates, total throughput, cumulative session data usage, link speed, and connection status for each network adapter.
  - **Interface IP Address Resolution**: Displays interface-specific IP addresses for each individual network interface (supporting IPv4 and IPv6 dual-stack configurations, multiple assigned IP addresses, and unassigned status indicators) with real-time text search filtering.
- **One-Click System Specifications Export**:
  - Click **📋 Copy Specs** in the window footer to copy a complete, structured summary of the computer's identity, OS, CPU, RAM, disks, and network configuration to the Windows clipboard.

---

### 8. Systems Administration & Controllers

#### A. Remote Task Manager (Process Controller)
Click **📊 Task Mgr** on the toolbar or right-click any computer -> **⚙️ Administration & Management** -> **📊 Remote Task Manager / End Process**.
- Live process list with PID, Name, Working Set Memory (MB), and CPU time.
- Search filter box to find specific executables instantly.
- **⚡ New Task**: Prominently located in the Process toolbar; allows administrators to launch new programs, executables, or administrative commands on remote endpoints directly from Task Manager.
- **🔄 Restart Task**: Select any process and restart it with a single click.
- **🛑 End Process**: Remotely terminates hung or unresponsive applications with instant remote process termination.

#### B. Remote Windows Services Controller & Print Spooler Fix
Click **⚙️ Services** on the toolbar or right-click any computer -> **⚙️ Administration & Management** -> **⚙️ Remote Services Manager**.
- Inventory of all Windows services with Display Name, Service Name, Current State (Running/Stopped), and Start Mode (Auto/Manual/Disabled).
- Color-coded state indicators (🟢 Running, 🔴 Stopped).
- **Controls**: **Start Service**, **Stop Service**, **Restart Service**, and **Start Service by Name**.
- **1-Click Print Spooler Fix**: Toolbar button **🔄 Restart Print Spooler** restarts the spooler service in one click across selected computers.

#### C. Remote Startup Applications (Autorun Manager)
Right-click any computer -> **⚙️ Administration & Management** -> **🚀 Remote Startup Applications (Autorun Manager)**.
- Scans system and user registry run locations, startup folders, and scheduled autoruns.
- Identifies background applications configured to launch on system boot.
- Enables administrators to inspect, disable, or remove startup applications to improve boot performance and system responsiveness.

#### D. Remote System Restore Point Manager
Right-click any target computer -> **⚙️ Administration & Management** -> **⏮️ Remote System Restore Management**.
- **System Protection Status & Remote Toggle**: Queries whether System Restore protection is enabled on the system drive (C:\) and allows enabling/disabling protection remotely.
- **On-Demand Restore Point Creation**: Click **➕ Create Restore Point** to stage an immediate system checkpoint before performing software installations or updates.
- **Chronological Checkpoint History**: Lists all available restore points in a clear DataGrid with Sequence Number, Description, Creation Date & Time, and Event Type.
- **Remote Rollback & Recovery**: Select any restore point and click **⏪ Restore to Selected Point** to stage a system recovery.

#### E. Remote Computer Management & Task Scheduler MMC Snap-ins
Right-click any computer -> **⚙️ Administration & Management**:
- **💻 Remote Computer Management MMC (compmgmt.msc)**: Launches the native Microsoft Management Console Computer Management snap-in targeted at the remote workstation.
- **⏰ Remote Task Scheduler MMC (taskschd.msc)**: Launches the native Task Scheduler MMC snap-in connected directly to the remote computer's task scheduler daemon.

#### F. Enable Windows Server Task Manager Disk Performance Counters
Right-click any computer -> **⚙️ Administration & Management** -> **📈 Enable Windows Server Task Manager Disk Counters**.
- On Windows Server systems (2012/2016/2019/2022/2025), Task Manager hides disk performance metrics by default. This action remotely invokes diskperf -Y to enable disk throughput counters and refreshes performance counter libraries.

#### G. Rename Remote Computer
Right-click any computer -> **⚙️ Administration & Management** -> **🏷️ Rename Remote Computer (Domain / Workgroup)...**.
- Prompts for a new NetBIOS hostname and optional reboot toggle to rename domain-joined or workgroup endpoints remotely.

#### H. Edit / Set Computer Description in Active Directory
Right-click any computer -> **⚙️ Administration & Management** -> **📝 Edit / Set Computer Description (Active Directory)...**.
- Reads and updates the computer's Active Directory description attribute in real time, synchronizing immediately with the computer inventory table.

---

### 9. Installed Software Inventory & Silent Uninstaller

Click **📦 Software** on the toolbar or right-click any computer -> **⚙️ Administration & Management** -> **📦 Installed Software & Silent Uninstaller**.

- **Multi-Architecture 64-Bit & 32-Bit Deep Scan**:
  - Scans 64-bit and 32-bit uninstall registries.
  - Iterates across loaded user profile hives, discovering per-user applications (e.g. Microsoft Teams, Zoom, Slack, VS Code).
- **1-Click Silent Remote Uninstallation**:
  - Select any application and click **🗑️ Silent Uninstall**.
  - Automatically parses uninstall commands to execute silently without user disruption.

---

### 10. Remote Windows Event Log Viewer & Security Audit Hub

Click **📋 Events** on the toolbar or right-click any workstation -> **📊 Diagnostics & Health** -> **📋 Remote Windows Event Logs**.

- **High-Speed Reverse Streaming & Remote Server-Side Filtering**:
  - Communicates directly with the remote computer's native Event Log RPC subsystem, querying newest records first.
- **Categorized Quick Presets Dropdown (Over 35 Enterprise Presets)**:
  - Presets organized across 8 operational categories:
    - **Windows LAPS**: LAPS Events, Password Read/Retrieved, Password Rotated/Updated, and Password Rotation Failures.
    - **User Account Lifecycle**: Account Created, Deleted, Enabled, Disabled, Locked Out, Unlocked, Modified, Admin Password Reset, User Password Change.
    - **Security Groups & Membership**: Member Added, Member Removed, Group Created, Group Deleted, Group Modified, Group Membership Changes.
    - **Network File Shares & File Access**: Share Object Accessed, File Deleted, File Created, File Modified, Permissions Modified.
    - **Logon, Kerberos & Authentication**: Successful Logons, Failed Logons / Bad Password, Admin Logon, Alternate Credentials (RunAs), Kerberos Errors, RDP Sessions.
    - **Security, Threats & Tampering**: New Windows Service Installed, Audit Policy Tampering, Firewall Rules Changed, Windows Defender Alerts, PowerShell Executions, Process Creation.
    - **System Reliability & Hardware**: Reboots, Normal Shutdowns, Unexpected Power Loss, BSOD Crashes, Application Crashes, Service Crashes, Storage Bad Blocks, BitLocker Encryption / Backup.
    - **Group Policy & GPUpdate Diagnostics**: Group Policy Activity, Policy Errors & Failures, Software Installation CSE, Successful Policy Refreshes.
- **Instant Type-to-Find Preset Search with Continuous Typing**:
  - Type any keyword into the search box beside the preset dropdown (e.g. laps, lockout, share, reboot, or any event number) to filter presets in real-time without losing cursor focus.
- **Forensic Entity Filtering Toolbar & Authoritative Deep Search**:
  - **👤 User / Account Filter**: Search and isolate events generated by or targeting a specific user account.
  - **🖥️ Client / Source PC Filter**: Search events originating from a specific client workstation or caller machine.
  - **🌐 IP Address Filter**: Track down specific caller network IP addresses across authentication and network events.
  - **📁 File / Object Path Filter**: Search file operations by file name or directory path across audited network shares.
  - **Exact Match Checkbox**: Toggle exact matching mode for file operations to eliminate partial substring noise.
  - **Authoritative Date-Ranged Search Scope**: Filter criteria actively query through all events within the selected date range on the remote machine, returning matching records up to your selected display limit rather than only filtering previously fetched rows.
  - **🔍 Search Logs Action Button & Instant Enter Key**: Click **🔍 Search Logs** or press **Enter** in any filter box to immediately execute an authoritative search across the remote log stream.
  - **Strict Local & Company-Internal Privacy**: All file share and user activity auditing runs strictly on your local administrative console, ensuring company file operations remain confidential and within your enterprise network.
- **Severity Color Badges Reference**:

| Severity Badge | Audit Type / Level | Meaning & Application Focus |
| :--- | :--- | :--- |
| 🟢 Audit Success | Success Audit | Verified authentications, authorized access, clean GPO refresh, account creation. |
| 🔴 Audit Failure | Failure Audit | Rejected logons, bad password attempts, access denied, security policy blocks. |
| 🛑 Critical & Error | Error / Critical | System crashes, blue screens (BSOD), failed services, hardware faults. |
| 🟡 Warning | Warning | Disk space alerts, transient network disconnects, print spooler delays. |
| ℹ️ Information | Informational | Routine service status, software installs, clean user logons/logoffs. |

- **Date Range & Precision Custom Range Picker**:
  - Standard ranges: All Dates, Today Only, Last 24 Hours, Last 7 Days, Last 30 Days.
  - **Custom Range...**: Selecting Custom Range unveils dedicated date and time pickers for **From Date**, **From Time** (`HH:mm:ss`), **To Date**, and **To Time** (`HH:mm:ss`) with an **Apply** button, allowing forensic analysis of exact incident windows.
  - High-performance reverse-chronological traversal automatically skips events outside the upper boundary and terminates scanning immediately once events reach the lower boundary.
  - Display record limits: 50 to 10,000 events.
- **Rapid-Access Emergency Action Pills**:
  - Single-click action buttons for urgent investigations: 🔴 Errors, 🔒 Lockouts, 👤 Users, 👥 Groups, 📁 File Shares, 🔑 LAPS, 📜 GPUpdate, 💥 BSOD, 🔄 Reboots.
- **Export & Detail Inspection**:
  - Inspect structured entity metadata in the details panel and click **📊 Export CSV** to export audit records.

#### A. DFIR Incident Response & Live Forensic Triage Suite

**What It Does:**
The **DFIR Incident Response & Live Forensic Triage Suite** performs rapid, agentless live security triage on any Windows workstation or server without interrupting the user or requiring a Remote Desktop session. Within seconds, it collects key forensic artifacts needed to investigate suspected malware, unauthorized USB usage, defense evasion, or suspicious persistence.

- **How to Access:**
  - Right-click any computer -> **📊 Diagnostics & Health** -> **🚨 DFIR Incident Response & Live Forensic Triage...**
  - Right-click any computer -> **⚡ Security & Power Control** -> **🚨 DFIR Incident Response & Live Forensic Triage...**
  - Right-click a Domain Controller or server -> **🏛️ AD Server Management** -> **🛡️ Server Security & Compliance** -> **🚨 DFIR Incident Response & Live Forensic Triage...**
- **Toolbar Controls:**
  - **Target Host Box:** Displays the target hostname or IP address (editable to pivot immediately to another host).
  - **🔍 Collect Forensics:** Runs or refreshes live forensic artifact acquisition across all 5 security domains.
  - **🔒 Emergency Quarantine:** Prompts for confirmation and executes immediate session containment—terminating all active and disconnected user/Remote Desktop sessions and locking the interactive console screen (see details below).
  - **📄 Export CSV:** Exports all collected findings into a timestamped CSV report under `Documents\Windows AD RACC Reports\DFIR Triage\` and prompts to open it.
- **What Happens When You Click 🔒 Emergency Quarantine:**
  1. **Terminates All User & RDP Sessions:** Immediately disconnects and ends every active and disconnected user or Remote Desktop session on the target computer (while leaving background Windows system services untouched). Any unsaved open work inside those user sessions will be closed.
  2. **Locks the Console Screen:** Locks the local interactive workstation screen to prevent physical or unauthorized local access.
  3. **Important Limitation (Network Remains Connected):** Emergency Quarantine isolates **user sessions**, not the network interface—it does **not** disable Ethernet/Wi-Fi or add Windows Firewall rules. This allows you to keep collecting forensic evidence or run additional admin actions. If full network isolation is required for an active malware outbreak, export your CSV evidence first and then **disable the network adapter**, **block/unplug the switch port**, or **Shut Down** the machine.
- **Interactive 5-Domain KPI Filter Tiles:**
  - **🛡️ EXCLUSIONS (`CRITICAL`):** Lists Windows Defender folder and process exclusions (used by attackers to hide payloads from antivirus scanning).
  - **☣️ THREATS (`CRITICAL`):** Pulls the latest 25 active and quarantined Windows Defender malware detections with timestamps, threat names, and affected paths.
  - **💾 USB DRIVES (`HIGH`):** Reads historical USB storage device insertions (`USBSTOR`), showing friendly drive names, hardware IDs, and device serial numbers.
  - **⚡ PERSISTENCE (`HIGH` / `CRITICAL`):** Flags newly installed Windows services (System Event ID `7045` — `HIGH`) and Security Audit Log clearances (Security Event ID `1102` — `CRITICAL`). Authorized ADRC companion services (`ADRC_IdleAgent` and `ADRC_MonitorCoordinator` installed in protected ADRC folders) are automatically excluded so they do not create false `HIGH` persistence alerts.
  - **⌨️ COMMANDS (`INFO`):** Displays the most recent 20 interactive PowerShell console history commands (`ConsoleHost_history.txt`).
  - *Tip:* Click any KPI tile to filter the artifact table to that category; click the same tile again to show all findings.
- **Raw Evidence Inspector:** Selecting any row displays the full category, severity, timestamp, finding description, and raw evidence snippet in the bottom panel.
- **Practical Use Case:** When a helpdesk alert or antivirus warning points to a suspicious endpoint, open **DFIR Incident Response & Live Forensic Triage** to confirm in one view whether Defender exclusions were added, what malware triggered, whether an unauthorized USB flash drive was inserted, or whether an unknown service was installed—and click **🔒 Emergency Quarantine** to isolate the session if compromise is confirmed.

---

### 11. Remote Printers, Print Queue & Ink/Toner Level Telemetry

Click **🖨️ Printers** on the toolbar or right-click any workstation -> **⚙️ Administration & Management** -> **🖨️ Remote Printers & Print Queue Manager**.

- **Parallel Asynchronous Spooler Engine**:
  - Executes printer discovery and queue event enumeration in parallel background threads for fast loading.
- **Comprehensive Printer Inventory**:
  - Local physical printers, USB devices, virtual/PDF printers, and domain shared network printers.
  - Columns: Printer Name, Type, Print Server / IP, Default status (⭐), Queued Jobs, Status, Location, Comment, Driver Name, Port Name, Ink / Toner Level.
- **Direct Network Printer Supplies & Ink/Toner Level Telemetry**:
  - Automatically queries network-connected printers for consumable marker supply levels (Black, Cyan, Magenta, Yellow toners, drums, and maintenance units).
  - Renders individual color-coded cartridge chips using a standardized 6-tier percentage severity scale:

| Consumable Level Scale | Visual Chip Badge | Health Status | Recommended Operator Action |
| :--- | :--- | :--- | :--- |
| **100% – 50%** | 🟢 Good | Healthy / Optimal | Supplies plentiful; no action required. |
| **49% – 25%** | 🟡 Low | Low Supply | Schedule replacement cartridge order. |
| **24% – 10%** | 🟠 Very Low | Warning | Stage replacement toner cartridge at printer. |
| **9% – 1%** | 🔴 Critical | Critical Alert | Replace supply cartridge immediately. |
| **0%** | 🛑 Empty | Depleted / Empty | Printer halted; replace consumable now. |
| **Unknown / N/A** | ⚪ Unknown | Offline / Virtual | Powered off, unreachable, or PDF printer. |

- **Live Queued Jobs & Document Isolation**:
  - Selecting any printer instantly isolates its active queue and completed document log in the lower DataGrid pane.
- **Printer Controls & Operations**:
  - **➕ Add Printer...**: Connect a shared network printer (\\PrintServer\PrinterShare).
  - **🗑️ Remove Printer**: Safely uninstalls any printer queue.
  - **ℹ️ Properties...**: View detailed hardware/driver metrics and edit Location, Comment, or Default status.
  - **⭐ Set Default**: Set selected printer as default.
  - **⏸️ Pause / ▶️ Resume**: Pause or resume print queues remotely.
  - **🖨️ Test Print**: Dispatches a native Windows test page.
  - **🗑️ Cancel Job**: Cancels individual stalled print jobs.
  - **🧹 Purge All Jobs**: Flushes all pending print jobs.
  - **🔄 Spooler Service**: Restarts the remote Print Spooler service.

---

### 12. Per-User Printing Report & Fleet Consumption Analytics Studio

Click **📈 Reports...** on the Printer Manager toolbar or right-click **🖨️ Printers** -> **📊 Per-User Printing Report & Fleet Statistics**.

- **Centralized Print Server Audit Analytics**:
  - Automatically queries Windows Print Server operational event audit streams to parse successful print jobs, user identities, client workstations, spooler byte sizes, page counts, and printer queue destinations.
- **Print Server Auto-Detection & Guidance Banner**:
  - Automatically detects the primary domain Print Server name and IP address from Active Directory.
  - Displays an accuracy guidance banner: *"For the most accurate and complete report, please check directly on your Printer Server: [ServerName]"* with a 1-click **🖨️ Switch to [ServerName]** button.
- **Multi-Dimensional Dropdown Filtering**:
  - Scope queries by **Print Server / Host**, **User Account**, **Target Printer Queue**, **Date Range** (Today, Yesterday, This Week, This Month, Last 30/90 Days, This Year), **Minimum Page Threshold**, **Job Status** (Completed, Failed, Cancelled), and **Document Name Keyword Search**.
- **Executive Summary Dashboard & KPI Fleet Metrics**:
  - KPI Cards: Total Pages Printed, Total Print Jobs, Completed Jobs, Failed/Cancelled Jobs, Active Printing Users, Active Printers Utilized, Fleet Average Pages per Job, Top Printing User.
  - Top High-Volume Consumer tables for Users and Printers.
- **Categorized Analysis Tabs**:
  - **👤 User Summary**, **🖨️ Printer Summary**, **📅 Date-Wise Trends**, **💻 Workstations**, **📄 Detailed Print Jobs**.
- **Document Name Masking & Windows Privacy Policy Guide**:
  - Explains why document titles show as `"Print Document"` by default in Windows 10/11/Server log settings and provides step-by-step instructions for enabling full document titles via Group Policy (Allow job name in print event logs) or Windows Registry (ShowJobTitleInEventLogs = 1).
- **Event Log Buffer Capacity & Sizing**:
  - Provides PowerShell commands (wevtutil sl Microsoft-Windows-PrintService/Operational /ms:...) to expand print log buffer sizes (e.g. 100 MB or 500 MB) for multi-month or year-round audit retention.
- **Reporting & Export**:
  - Export CSV data, copy clean tables to clipboard, or click **🖨️ Print / Save HTML Report** to generate an executive-ready HTML/PDF print report.

---

### 13. Active Directory User Profile Inspector & Attribute Editor

#### Enterprise 360° AD User Profile Inspector (👤 View Profile)
Click **👤 User Profile** on the toolbar or right-click any computer -> **👤 Active Directory & User Session** -> **👤 View AD User Profile Card** (Ctrl + Shift + U).
- Inspects over 40+ directory attributes across categorized views:
  - **👤 Identity**: Display Name, Given Name, Surname, SamAccountName, UPN, SID, Object GUID, DN, Description.
  - **🏢 Organization**: Job Title, Department, Company, Division, Office Location, Employee ID, Manager Name.
  - **📞 Contact**: Telephone, Mobile, Email, Street Address, City, State, Postal Code.
  - **🔒 Security**: Account Status, Bad Password Count, Last Bad Attempt, Password Last Set, Password Expiration Date, Last Logon.
  - **👥 Member of Groups**: Complete list of security and distribution group memberships.
- **Interactive AD Group Membership Management**:
  - **➕ Add to Group**: Search and add the user to any domain group.
  - **➖ Remove from Group**: Remove the user from selected groups (protecting primary groups).
  - **🔄 Refresh Groups**: Re-queries Active Directory in real-time.
- Toolbar actions: **🔓 Unlock Account**, **🔑 Reset Password**, **📋 Copy Summary**, **📊 Export Report**, **✏️ Edit Profile**.

#### In-App Active Directory User Profile Editor (✏️ Edit Profile)
Right-click any computer -> **👤 Active Directory & User Session** -> **✏️ Edit AD User Profile Attributes...** (or click **✏️ Edit Profile** inside the User Profile Card).
- Update First Name, Last Name, Display Name, Job Title, Department, Company, Office Location, Telephone, Mobile, Email, Street Address, City, State, Postal Code directly in Active Directory Domain Services.

#### Bulk Active Directory User Profile Attributes Updater (📋 Bulk AD Update)
Click **📋 Bulk AD Update** on the bottom toolbar or right-click any computer -> **👤 Active Directory & User Session** -> **👥 Bulk Update AD User Attributes (CSV / Excel / TXT)...**.

- **Multi-Format File Support**: Upload CSV, Excel CSV export, or Notepad plain text files (auto-detects comma, semicolon, tab, and pipe delimiters).
- **Supported Active Directory Attributes**:
  - User Identifier: `Username` / `sAMAccountName` (required to identify user account)
  - `First Name`
  - `Initials`
  - `Last Name`
  - `Display Name`
  - `Description` (Job Description / Notes)
  - `Office` (Office Location)
  - `Telephone Number` (Phone)
  - `Email` (Email Address)
- **Built-In Sample Template**: Click **📄 Download Sample Template (.csv)** to generate and inspect a properly structured template with example records and header guidance.
- **Mandatory Read-Only Pre-Flight Dry Run**:
  - Runs a comprehensive validation pass against domain Active Directory before any changes can be written.
  - KPI Dashboard Cards: **Total Users Analyzed**, **Attributes Ready to Update**, **Validation Errors**, and **Preserved / Unchanged**.
  - Interactive Filter Tabs: View All Attributes, Ready to Update, Errors Only, or Skipped / Identical rows with instant search filtering.
  - Validation Rules: Flags non-existent domain users, duplicate user accounts in the file, string values exceeding directory schema limits, and malformed email addresses.
- **Strict Safety Preservation of Blank Fields**:
  - Blank or empty cells in the uploaded file are strictly preserved and will never overwrite or blank out existing directory attributes.
- **Audited Execution & CSV Report**:
  - The "Apply Updates" button remains locked until all blocking errors are resolved.
  - Prompts for explicit confirmation before writing changes.
  - Generates a complete post-update execution summary report with 1-click CSV export for change management records.

---

### 14. Active Directory Account Security & Password Management

#### A. Active Directory Account Unlocker (🔓 Unlock User)
- Inspects the logged-in user account in Active Directory (Ctrl + U).
- If the account is locked out, the toolbar button turns vibrant red: **⚠️ Account Locked (Unlock)**.
- Click the button to unlock the account immediately in Active Directory.

#### B. Active Directory Password Reset (🔑 Reset Pass)
- Opens a secure password reset dialog (Ctrl + Shift + P).
- Specify a new temporary password and optionally check **"User must change password at next logon"**.

#### C. Active Directory User Credentials Validation Tester (🔑 Test Login)
- **Direct Multi-Location Access**: Available via the top **Quick Action: 🔑 Test Login** button, or by right-clicking any workstation -> **👤 Active Directory & User Session** -> **🔑 Test User Credentials (AD Authentication)...**.
- **Non-Interactive Verification**: Safely tests whether a user's Active Directory username and password are valid without requiring the user to log in or initiate a remote session.
- **Pre-Filled User Account**: Automatically pre-populates with the currently selected workstation's logged-in user, while allowing administrators to enter any arbitrary domain user account (formats supported: `username`, `DOMAIN\username`, or `user@domain.com`).
- **Show/Hide Password & Quick Paste**: Features an interactive visibility eye toggle (**👁️ Show** / **🙈 Hide**) to inspect complex special characters and prevent typos, along with a 1-click **📋 Paste** button.
- **Definitive Visual Outcome Badges**:
  - **✅ Valid Credentials**: Displays a prominent emerald green confirmation: *"Valid Credentials — Authentication successful."* confirming that the Active Directory domain controller accepted the credentials.
  - **❌ Invalid Credentials**: Displays a clear crimson red notification: *"Invalid Credentials — Authentication failed. Invalid username or password."* with specific details if the account was not found or disabled.
- **Live Account Lockout Detection & 1-Click Unlock**:
  - If the user account is locked out in Active Directory due to repeated incorrect password attempts, a dedicated amber alert card is revealed.
  - An integrated **🔓 Unlock Account Now** button allows the administrator to immediately clear the account lockout without opening separate administrative tools, followed by instant credential re-testing.
- **Directory Identity & Password Lifecycle Diagnostics**:
  - Displays full account identity attributes: Display Name, SAM Account Name, User Principal Name (UPN), Account Status (Enabled or Disabled), Lockout Status, Password Last Set timestamp, Password Expiration policy, and the Authenticating Domain Controller.
- **Audit Logging**: Every test and lockout resolution is recorded to the local Activity Log for full administrative accountability.

#### D. Password Expiration Date Inspection
- Right-click any computer -> **👤 Active Directory & User Session** -> **⏰ Check User Password Expiration Date...**.
- Displays exact password expiration timestamps and remaining validity days for the logged-in user.

#### E. Windows LAPS Local Administrator Password Management
Right-click any computer -> **⚡ Security & Power Control** -> **🔑 LAPS Local Administrator Password...**.
- **Automatic Decryption**: Queries Active Directory for managed local administrator credentials across modern Windows LAPS (encrypted/plaintext) and legacy Microsoft LAPS deployments.
- **Account Identification**: Displays the managed local admin username (e.g. Administrator).
- **Show/Hide & Clipboard Actions**:
  - Passwords masked by default. Click **👁️ Show** / **🙈 Hide** to toggle visibility.
  - Click **📋 Copy Pass**, **📋 Copy .\User** (formats .\AccountName), or **📑 Copy All**.
- **Expiration Countdown & Scheduling**:
  - Displays expiration timestamp alongside a live countdown badge.
  - Select future expiration dates using the date picker or quick presets (**+7d**, **+30d**, **+60d**, **+90d**).
- **Instant Password Rotation ("Expire Now & Rotate")**:
  - Click **⚡ Expire Now & Rotate** to force immediate credential rotation in Active Directory.

#### F. BitLocker Drive Encryption & Recovery Keys
Right-click any computer -> **⚡ Security & Power Control** -> **🔐 BitLocker Recovery Keys & Drive Encryption...**.
- Queries Active Directory for backed-up BitLocker recovery passwords, volume GUIDs, key protectors, and drive encryption status.

---

### 15. Local Computer Users & Security Manager

Right-click any computer -> **⚙️ Administration & Management** -> **👥 Local Computer Users & Accounts Manager** (or click **👥 Local Users** on toolbar).

#### Local Account Inventory & Management
- Lists all local user accounts registered on the target computer with Full Name, Account Type, Enabled Status, and Group Memberships.

#### Creating Local Users (➕ Create Local User)
- **Show / Hide Password Toggle**: Click **👁️ Show** / **🙈 Hide** to toggle password field masking.
- **Copy Password**: Click **📋 Copy** to copy the entered password value to clipboard.
- **Live Password Policy Banner**: Displays detected workstation password complexity rules (minimum length, uppercase, lowercase, numbers, symbols).
- **Pre-Validation**: Automatically checks password length and complexity before submitting to prevent remote errors.

#### Resetting Local Passwords (🔑 Reset Password)
- Select any local account and click **🔑 Reset Password**. Includes password masking toggle and copy support.

#### Secure User Deletion (🗑️ Delete User)
- Opens a safeguard confirmation window displaying full account details.
- Requires administrative confirmation typing **DELETE** before account removal.
- Shields built-in system accounts (Administrator, Guest, active session) from accidental deletion.

---

### 16. Remote File Explorer Quick Links & Mapped Drives Manager

#### A. Administrative Share & User Folder Quick Links
Toolbar and context menu shortcuts open Windows Explorer directly into remote administrative shares:
- **📁 Open C:/**: Opens \\<ComputerName>\C$.
- **📁 Desktop**: Opens active user's Desktop folder.
- **📁 Downloads**: Opens active user's Downloads folder.
- **📁 Documents**: Opens active user's Documents folder.

#### B. Remote Mapped Network Drives Manager (Ctrl + D)
Click **🗄️ Mapped Drives** on toolbar, press **Ctrl + D**, or right-click any computer -> **📁 Files & Shared Folders** -> **🗄️ Remote Mapped Network Drives Manager**.

- **Dual-Engine Discovery**:
  - **Registry Profile Scanner**: Scans network registry hives across all user profiles to discover persistent drive mappings even when screen is locked.
  - **Storage Inspector**: Inspects active mounted network disks for free space, total capacity, volume labels, and connection status.
- **Adding a Drive Mapping (➕ Add Drive Mapping)**:
  - **Drive Letter Selector**: Selects first available letter (Z: down to D:), flagging used letters.
  - **UNC Path & Test Button**: Enter \\server\share and click **"🔍 Test Path"** to verify reachability.
  - **Target User Profile**: Target specific loaded user profiles or active interactive session.
  - **Persistence Toggle**: Toggle reconnect at sign-in.
- **Editing & Disconnecting**:
  - Click **✏️ Edit Mapping** to update UNC path or persistence.
  - Click **🗑️ Disconnect & Remove** to clean registry entries and unmount the share.
- **Local Explorer Integration & Export**:
  - Double-click any mapped drive or click **📂 Open Share Locally** to open the UNC path in local Windows Explorer.
  - Click **📊 Export CSV** to export drive inventory.

---

### 17. Customization, Automation & Software Deployment

#### A. Silent Software & Script Deployer
Right-click any computer (or bulk select) -> **🛠️ Customization, Automation & Deploy** -> **📦 Silent Software / Script Deployer**.
- Remotely deploys MSI installers, EXE setup packages, PowerShell scripts (.ps1), or batch files (.bat / .cmd).
- Supports silent install switches (/qn, /quiet, /s, etc.) and returns real-time execution exit codes.

#### B. Remote File & Script Transfer (Push to Remote PC)
Right-click any computer (or bulk select) -> **📁 Files & Shared Folders** -> **📁 Push File / Script to Remote PC (C$\Temp)...**.
- Copies local files, scripts, or installation binaries directly to \\<Host>\C$\Temp\ on single or multiple target computers simultaneously.

#### C. Remote Group Policy Refresh (GPUpdate /force)
Click **🔄 GPUpdate** on toolbar or right-click computer -> **🛠️ Customization, Automation & Deploy** -> **🔄 Force Remote GPUpdate**.
- Guarantees execution strictly on the remote target endpoint.
- Displays progress indicators and provides direct links to inspect the remote event log to verify policy enforcement.

#### D. Remote Group Policy Diagnostic Report Generator (GPResult HTML)
Access via multiple convenient shortcuts:
- Click **📊 GPResult** on the bottom **Quick Tools** toolbar.
- Right-click either the **⚡ Shadow Session** or **🖥️ Remote Desktop (mstsc)** top toolbar buttons and choose **Generate Group Policy (GPResult) HTML Report...**.
- Right-click any computer -> **📊 Diagnostics & Health** -> **📊 Generate GPResult HTML Report...**.
- **1-Click Policy Forensics**: Executes an authoritative Group Policy result diagnosis directly on the target machine and compiles the full diagnostic results into a formatted HTML document (`C:\report.html`).
- **Instant Browser Verification**: Upon generation, prompts the administrator with a confirmation dialog:
  ```text
  Group Policy HTML report generated successfully on [Host]!
  File Location: C:\report.html
  Network Path: \\[Host]\C$\report.html
  
  Would you like to open the interactive HTML report in your browser now?
  ```
- **Frictionless Inspection**: Selecting **Yes** automatically launches your local default browser connected across the administrative network share, giving technicians immediate visual insight into Applied GPOs, Denied GPOs, Security Group memberships, WMI filters, and registry preference extensions.

#### E. Windows God Mode & Power Tweaks
Right-click any computer (or bulk select) -> **🛠️ Customization, Automation & Deploy** -> **👑 Windows God Mode & Power Tweaks...**.
- Remotely configures Windows System settings, Control Panel master shortcuts, high-performance power plans, and system performance tweaks across single or multiple computers.

#### F. Desktop Info HUD (BgInfo & Floating Companion Widget)
Click **🖥️ HUD (BgInfo)** on toolbar or right-click computer -> **🛠️ Customization, Automation & Deploy** -> **🖥️ Desktop Info HUD (BgInfo)...**.
- **Classic Sysinternals BgInfo Mode**: Composites live system telemetry directly onto desktop wallpaper without intrusive frames, using high-contrast text and drop shadows.
- **Deployment Target Modes**:
  1. **Wallpaper Overlay Only**: Stamps wallpaper directly (no background process).
  2. **Floating HUD Widget Only**: Displays a sleek translucent on-screen companion widget.
  3. **Both (Wallpaper Overlay + Floating Widget)**: Applies wallpaper overlay and floating widget simultaneously.
- **Theme-Accurate Preview**: Dynamic preview matching Classic, Cyber Emerald, Midnight Violet, Solar Flare, and other color schemes.
- **1-Click Wallpaper Backup & Restore**: Automatically backs up original wallpaper before first application and allows restoring original desktop backgrounds in one click.

#### G. Remote Desktop Wallpaper Changer & Manager
Click **🖼️ Wallpaper** on toolbar or right-click computer (or bulk select) -> **🛠️ Customization, Automation & Deploy** -> **🖼️ Change Desktop Wallpaper...**.
- Remotely updates desktop wallpaper image backgrounds across single or multiple computers for corporate branding, security announcements, or policy updates.

#### H. Remote Screen Saver Configuration
Right-click any computer (or bulk select) -> **🛠️ Customization, Automation & Deploy** -> **🖥️ Remote Screen Saver Configuration...**.
- Enables or disables Windows screen savers remotely, customizes inactivity timeouts, and enforces password lockout upon resume across single or multiple workstations.
- When an active screen saver is running on a target workstation with an interactive user logged in, the application's real-time inventory presence dynamically reflects the state as **`💤 Idle (Screensaver)`** (when unlocked) or **`💤 Locked (Screensaver)`** (when locked).

#### I. Windows Win32 Long Path Support Manager
Right-click any computer (or bulk select) -> **📁 Files & Shared Folders** -> **🛣️ Win32 Long Path Support (260+ Chars Check & Enable)...** (or access via **Windows God Mode & Power Tweaks**).
- **Real-Time Path Limit Diagnostic**: Queries both operating system filesystem parameters and Windows Group Policy configurations to verify whether Win32 paths exceeding the classic 260-character limitation are supported.
- **1-Click Enablement & Policy Harmonization**: Sets both kernel and Group Policy filesystem settings to enabled (`LongPathsEnabled = 1`), removing path length restrictions for compatible applications, PowerShell, and file operations up to 32,767 characters.
- **Fleet-Wide Bulk Deployment**: Select multiple workstations to inspect and update long-path support fleet-wide with progress indicators and structured operation reporting.
- **PowerShell Script Generator & Clipboard Copy**: One-click copying of verification and enablement scripts for administrative record-keeping or manual scripting.
- **Testing & Safety Guidance**: Provides recommendations for safe automated script testing (such as keeping dry-run testing modes enabled) and outlines reboot requirements for background services.

#### J. GPO Baseline Studio (Automated Security Policy Importer & Exporter)

**What It Does:**
**GPO Baseline Studio** is a standalone security hardening and Group Policy builder integrated into your admin console. Instead of manually searching through hundreds of Group Policy settings or registry paths, it gives you curated, industry-standard security baselines mapped to **DISA STIG**, **CIS Level 1**, **NIST 800-53**, and **MITRE ATT&CK** controls that you can inspect, customize, import, and export as **GPMC-ready Group Policy packages** or **standalone PowerShell deployment scripts**.

> **Important Note on How It Works:** Opening GPO Baseline Studio does **not** automatically modify any workstation, server, or Domain Controller. It acts as an offline policy designer and package generator on your admin PC until you export and apply the generated GPO bundle or deployment script.

---

##### 1. How to Open & Which Devices Are Supported

You can launch **GPO Baseline Studio** from multiple places in the right-click menu:
- **From Any Computer (Workstation or Server):** Right-click any computer -> **⚡ Security & Power Control** -> **📜 GPO Baseline Studio (Importer & Exporter)...**
- **From a Domain Controller / Server:** Right-click a Domain Controller or server -> **🏛️ AD Server Management** -> **🛡️ Server Security & Compliance** -> **📜 GPO Baseline Studio (Importer & Exporter)...**
- **From Bulk Selection or Quick Search:** Type `gpo` or `baseline` in the right-click **Fast Action Search Box** on any single or multi-device selection.

**Why It Appears on All Devices & Which Devices Each Export Targets:**
Although Group Policy backups are imported on a **Domain Controller** (using Group Policy Management Console), the security controls inside GPO Baseline Studio apply to **both Windows workstations and Windows servers**:
- **Domain-Wide Deployment (Domain Controllers, Member Servers & All Domain Workstations):** Export a **GPMC Backup Bundle**, **`Registry.pol`**, or **`GptTmpl.inf`**, import it into **Group Policy Management (`gpmc.msc`)** on a Domain Controller (or RSAT admin workstation), and link the GPO to your **Workstations OU**, **Servers OU**, or **Domain Controllers OU**. Active Directory then enforces the policy across every computer in that OU.
- **Individual Workstation or Standalone Server Hardening:** Export a **Deployment Script** (`.ps1`) or run single PowerShell enforcement commands directly on an individual Windows 10/11 PC or Windows Server (domain-joined or standalone workgroup) with Administrator privileges.

---

##### 2. Complete Window Reference (Every Menu, Button & Panel Explained)

###### A. Top Toolbar Controls
| Control / Button | Purpose & Capability | When to Use |
| :--- | :--- | :--- |
| **Baseline Profile** *(Dropdown)* | Switches between 4 built-in baseline templates: **🛡️ DISA STIG & CIS Level 1 (All-in-One)** (22 core controls), **🏛️ Domain Controller Tier-0 Baseline** (22 core controls + LDAP Signing/Channel Binding, Kerberos AES128/256, and Kerberos Pre-Auth Auditing), **💻 Ransomware & Credential Dumping Defense** (13 high-impact anti-ransomware controls), and **🧪 Custom / Empty Scratchpad** (blank workspace). | Pick the profile matching your target tier (general fleet, Domain Controllers, or rapid ransomware defense). |
| **📂 Open / Import File...** | Opens an existing **`Registry.pol`**, **`GptTmpl.inf`**, or GPMC **`Backup.xml`** file from disk and parses its settings into the grid for inspection or editing. | Audit an existing GPO backup, inspect third-party security templates, or merge rules before re-exporting. |
| **💾 Export Registry.pol** | Packages all checked (**Enforce**) rules into a standard Microsoft binary **`Registry.pol`** Administrative Template file. | When updating an existing GPO's `Machine\Registry.pol` file directly or importing registry policy data. |
| **📜 Export GptTmpl.inf** | Exports all checked (**Enforce**) rules into a standard Microsoft Security Template (**`GptTmpl.inf`**) compatible with `secedit` and GPO Security Settings. | When deploying via `secedit /configure` or importing into a GPO's Security Settings node. |
| **📦 Export GPMC Backup Bundle** | Generates a complete, ready-to-import Group Policy Management Console backup folder (containing a unique GUID folder, **`Backup.xml`**, **`Registry.pol`**, and **`GptTmpl.inf`**) saved under `Documents\Windows AD RACC Reports\GPO Baselines\`. | **Recommended for Domain Admins:** Use this to import a complete GPO straight into `gpmc.msc` on your Domain Controller. |
| **⚡ Deployment Script** | Generates an automated, administrator-checked PowerShell deployment script containing all checked (**Enforce**) policies followed by `gpupdate /force`, with **📋 Copy to Clipboard** and **💾 Save to .ps1 File...** buttons. | When applying policies directly to individual PCs, test VMs, workgroup servers, or deploying via **Silent Software / Script Deployer**. |

###### B. KPI Summary Cards
- **📜 POLICIES:** Shows total rules loaded in the active profile and how many are currently checked (`Enforced`).
- **🚨 CRITICAL:** Count of checked **Critical** controls (protections against credential theft and legacy protocol exploits).
- **🛡️ HIGH:** Count of checked **High** severity recommended hardening controls.
- **➕ CUSTOM:** Count of custom organization rules you added during this session.
- **🏛️ STANDARDS:** Displays the regulatory and compliance frameworks mapped (**DISA STIG / CIS / NIST 800-53**).

###### C. Search, Category Filter & Batch Selection Bar
| Control / Button | Purpose & Capability |
| :--- | :--- |
| **Search Box** | Filters visible rules instantly as you type by policy name, registry path, value name, compliance standard, or description. |
| **Category Dropdown** | Filters policies by area: **All Categories**, **Credential Protection**, **Network & Protocol Security**, **Audit & Visibility**, **System Hardening**, **Domain Controller Tier-0**, or **Office & Endpoint Hardening**. |
| **Select All** | Checks the **Enforce** checkbox on every currently filtered policy. |
| **Deselect All** | Unchecks the **Enforce** checkbox on every currently filtered policy so you can hand-pick only specific settings. |
| **Select Critical Only** | Automatically checks only **CRITICAL** severity controls and unchecks High/Medium items for minimal-risk emergency hardening. |
| **➕ Add Custom Rule...** | Opens a dialog to append your own custom registry policy (**Policy Display Name**, **Registry Subkey Path** under `HKLM`, **Value Name**, **Type** `REG_DWORD` or `REG_SZ`, **Value Data**, and **Category**). |
| **🔄 Reset** | Reloads the currently selected Baseline Profile and restores default selections. |

###### D. Policy Grid & Bottom Inspector Panels
- **Policy Table Columns:** Displays **Enforce** (include in export), **Level** (`CRITICAL`, `HIGH`, `MEDIUM`), **Category**, **Policy Setting & Name**, **Compliance Standard** (DISA STIG / CIS / MITRE ID), **Registry Value**, **Enforced Value**, and **Registry Subkey Path**.
- **Bottom-Left Specification Panel:** Clicking any row displays its full technical summary—**Category**, **Registry Path**, **Type & Enforced Value**, **Severity**, **Operational Rationale** (how the setting protects systems), and **Vulnerability Mitigated** (such as EternalBlue/WannaCry for SMBv1 or LSASS memory dumping for `RunAsPPL`).
- **Bottom-Right `⚡ Instant SecEdit / PowerShell Line` Panel & `📋 Copy` Button:** Shows three distinct reference blocks for the highlighted rule:
  1. **`# SecEdit Security Template Line`** (`MACHINE\...=4,0` format) — Designed for pasting into `.inf` Security Templates. **Do not paste this line into PowerShell.**
  2. **`# PowerShell Enforcement Command`** (`Set-ItemProperty ...`) — Run only this command inside an **elevated (Run as Administrator) PowerShell** window to enforce that single rule locally.
  3. **`# Verification Query`** — Run this read-only PowerShell command to check whether the setting is already enabled or disabled on a machine.

---

##### 3. Step-by-Step Implementation Guide

###### Method 1: Domain-Wide Deployment via Domain Controller & GPMC *(Recommended for All Workstations & Servers)*
1. Open **GPO Baseline Studio** from any device or Domain Controller menu.
2. Choose a **Baseline Profile** (e.g., **DISA STIG & CIS Level 1** for general workstations/servers, or **Domain Controller Tier-0 Baseline** for DCs).
3. Review the rules, uncheck any settings that conflict with legacy applications, or click **Select Critical Only** for a conservative baseline.
4. Click **📦 Export GPMC Backup Bundle** and note the saved folder inside `Documents\Windows AD RACC Reports\GPO Baselines\`.
5. Copy that backup folder to your **Domain Controller** (or open **Group Policy Management (`gpmc.msc`)** from a management PC with RSAT).
6. In `gpmc.msc`, right-click **Group Policy Objects** -> **New** (e.g., `Enterprise Security Baseline - STIG CIS`).
7. Right-click the new GPO -> **Import Settings...** -> browse to your **GPMC Backup Bundle** folder and complete the wizard.
8. **Pilot First:** Link the new GPO to a **Test OU** containing 1–2 test computers, run **🔄 Force Remote GPUpdate** (Section 17.C) on those test hosts, and verify with **📊 GPResult HTML Report** (Section 17.D) that policies applied cleanly with no application breakage.
9. Once verified, link the GPO to your production **Workstations OU**, **Servers OU**, or **Domain Controllers OU**.

###### Method 2: Single / Standalone Workstation or Server Deployment *(Without Domain GPO)*
1. Open **GPO Baseline Studio**, select your desired profile, and check only the rules you want to enforce.
2. Click **⚡ Deployment Script** -> click **💾 Save to .ps1 File...** (e.g., `Apply_Security_Baseline.ps1`).
3. To run locally on a machine: open **PowerShell as Administrator** (`Run as Administrator`) and execute the saved `.ps1` script.
4. To deploy remotely from this tool: use **📦 Silent Software / Script Deployer** (Section 17.A) or **💻 Remote Console Terminal** (Section 6) against the target workstation or server.
5. Reboot if required by kernel-level settings (such as **LSA Protected Process (`RunAsPPL`)**).

---

##### 4. Practical Real-World Use Cases & Safety Tips
- **Rapid Ransomware Shielding:** Use **💻 Ransomware & Credential Dumping Defense** to quickly block SMBv1, enforce SMB signing, enable Process Creation/PowerShell logging, and restrict Office internet macros across workstations.
- **Domain Controller Tier-0 Hardening:** Switch to **🏛️ Domain Controller Tier-0 Baseline** when preparing a dedicated GPO for the **Domain Controllers OU** to enforce LDAP signing/channel binding and AES Kerberos encryption.
- **Existing GPO Compliance Audit:** Click **📂 Open / Import File...** and load a `Registry.pol` or `GptTmpl.inf` exported from an old GPO to review every configured registry control in plain English.
- **Testing Individual Commands Safely:** When using the bottom-right **Copy** box, always run PowerShell as **Administrator** (standard PowerShell cannot write to `HKLM`) and copy only the **`# PowerShell Enforcement Command`** or **`# Verification Query`** lines—never the `MACHINE\...` SecEdit line.
- **Legacy Compatibility Caution:** Always test in a **Pilot OU** before linking domain-wide. Strict controls such as **Disable SMBv1**, **Restrict NTLM (NTLMv2 Only)**, and **LDAP Channel Binding** can block older legacy network printers, scanners, or NAS devices that do not support modern protocols.

---

### 18. Inactivity & Idle Monitor Agent (Enterprise Feature)

Right-click any computer -> **🛠️ Customization, Automation & Deploy** -> **🚀 Deploy Inactivity & Idle Monitor Agent...** (or **🛑 Uninstall Inactivity Agent**).

- **Deployment & Lifecycle**:
  - Deploy or uninstall the lightweight monitoring module (ADRC_IdleAgent.exe) across single or bulk workstation selections in seconds.
  - **Fleet Status Bar & Interactive Quick-Filter Pills**: Positioned directly above the computer grid, the status bar displays live fleet telemetry counters across six operational states:
    - **`Monitored`**: Total workstations with monitoring module installed.
    - **`🟢 Up to Date`**: Endpoints running the latest version matching the local console package.
    - **`🟡 Need Update`**: Endpoints active on the domain running older agent versions.
    - **`🔴 Failed`**: Endpoints where deployment or update encountered an error.
    - **`⚪ Offline`**: Endpoints currently disconnected or powered off (deferred from updates until online).
    - **`⚫ Not Installed`**: Online endpoints without monitoring coverage.
  - **Interactive Filtering**: Clicking any status pill instantly filters the inventory grid to display only matching endpoints. Clicking the same pill again or clicking **`✕ Reset`** restores the full list.
  - **`⚡ Update All Outdated` Action**: When endpoints needing updates or with update errors are detected, a one-click button appears on the status bar to initiate batch updates for all eligible online computers simultaneously.
  - **Dedicated Inactivity Monitor Column**: Displays color-coded badges indicating current agent version and update status (`🟢 Up to Date (v1.1.2)`, `🟡 Update to v1.1.2`, `🔵 Updating...`, `🔴 Update Failed`, `⚪ Offline / Unchecked`, `⚫ Not Monitored`). Includes intelligent multi-tier sorting to group machines needing attention to the top.
  - **Interactive Failure Diagnostics & Quick Retry**: When an update or deployment fails, right-clicking the host reveals **`🔴 View Inactivity Monitor Update Failure Reason...`** with diagnostic error details and a 1-click **`🔄 Retry Update Now`** action.
  - **Smart "Update" Workflow**: In the **Customization, Automation & Deploy** menu, endpoints running older agent versions display **`🔄 Update Inactivity Monitor Agent (v{installed} ➔ v{latest})...`**. Executing an update (for single or bulk selections) selectively upgrades endpoints requiring an update while automatically skipping machines already on the latest version to prevent redundant installations. Statuses for **`✅ Installed (Active)`** and **`🟡 Installed (Inactive)`** remain clearly displayed.
  - **Tools Version Notification Banner**: Automatically detects new companion executable updates upon launch, displaying a top banner with the new version and quick access to release highlights and changelog notes.
  - **Release Notes & Documentation Viewer**: Access detailed companion release notes and feature summaries anytime via the menu item **`📋 Tools Companion Release Notes & Updates...`** or directly from the update banner.
- **Real-Time Presence Tracking**:
  - Tracks user input activity (mouse and keyboard) and active system processes to compute continuous active (`🟢 Active`), screen saver engagement (`💤 Idle (Screensaver)` / `💤 Locked (Screensaver)`), idle duration (`💤 Idle (...)`), workstation lock (`🔒 Locked (...)`), and logoff presence with high accuracy.
- **Four-Tier Health & Diagnostics Inspector**:
  - Right-click any computer -> **📊 Diagnostics & Health** -> **🔍 Check Inactivity Agent Status & Diagnostics...**.
  - Evaluates monitoring agent health using a four-state diagnostic model: Installed & Active, Installed but Not Active / Not Reporting, Not Installed, Unknown / Unable to Detect.
  - Inspects background service registration, live process execution, binary filesystem integrity, and telemetry heartbeat freshness, with 1-click repair actions.

---

### 19. Network Diagnostics & Connectivity Tools

#### A. Ping Host & Latency Query (Ctrl + P)
Click **📡 Ping** on toolbar or press **Ctrl + P**.
- **Continuous Real-Time Telemetry Stream**: Initiates an active diagnostic ping loop running every 1 second. The toolbar button dynamically shifts to **`⏹ Stop Ping`** while active. Clicking **Stop Ping** halts execution cleanly and restores the idle button.
- **Dynamic Inline Status Pill**: Displays real-time round-trip latency (ms), IP address, and connection status, updating every second alongside embedded quick-action badges to reset probing (`🔄 Re-Ping`) or launch a route trace (`🧭 Trace`).
- **Target Selection Synchronization**: Selecting a different computer in the inventory grid automatically transfers active real-time monitoring to the newly selected host.
- **Strictly On-Demand Invocation**: The Ping Telemetry HUD is completely decoupled from agent administration tasks. Deploying, updating, or removing Inactivity Monitor agents runs in the background without opening the Ping HUD; the HUD opens strictly when an administrator explicitly invokes ping commands.
- **Sliding Telemetry HUD & Clean Dismissal**:
  - Clicking the status pill expands a diagnostic HUD strip above the bottom toolbar with four dedicated diagnostic tabs:
    1. **Quick Metrics**: Real-time summary of round-trip latency, TTL, resolved IP and DNS status, management ports, and active user session.
    2. **Hop Traceroute**: Visual step-by-step route hops up to 30 intermediate waypoints from your console to the remote target with individual hop latencies, fast reverse hostname lookups, live stop and re-trace controls, min/avg/max latency telemetry, a 1-click `📋 Copy Route` button for incident reporting, and an internal scrollable viewport with mouse-wheel support that keeps window height stable.
    3. **Layer 2 (MAC & NIC)**: Hardware MAC address, network vendor identification, link speed and duplex status, VLAN tag, and connectivity verification across key management ports (RPC, SMB, RDP, WinRM).
    4. **Live Pulse Graph**: A continuous real-time latency monitor rendering a live sparkline waveform graph, tracking packet jitter, min/avg/max latency, and packet loss in real time with pause and resume controls.
  - **Clean Dismissal (`✕` Close HUD)**: Closing the Telemetry HUD automatically terminates the real-time ping stream, cancels any running traceroute, and clears all live status badges from the bottom action bar.

#### B. Remote Network & IP Configuration Manager
Click **🌐 Net Config** on toolbar or right-click computer -> **🌐 Network & Connectivity** -> **🌐 Remote Network & IP Configuration...**.
- Inspects network adapters, IPv4 addresses, subnet masks, default gateways, DNS servers, and DHCP configurations.
- Allows remotely toggling adapters between DHCP and Static IP configurations.

#### C. DNS Name Resolution & Reverse Lookup (nslookup)
Right-click any computer -> **🌐 Network & Connectivity** -> **🔍 DNS Name Resolution & Reverse Lookup (nslookup)...**.
- Executes forward and reverse DNS resolution lookups to verify hostname-to-IP and IP-to-hostname mappings across domain DNS servers.

#### D. Flush Remote DNS Resolver Cache
Right-click any computer -> **🌐 Network & Connectivity** -> **🌐 Flush Remote DNS (ipconfig /flushdns)**.
- Clears the client DNS resolver cache on the remote workstation to resolve stale IP routing issues.

#### E. One-Click Network Repair & Reset
Right-click any computer -> **🌐 Network & Connectivity** -> **⚡ One-Click Network Repair & Reset...**.
- **Pre-Run Option Review (`Start Repair`)**: Opening the window prepares the 8-step checklist without immediately launching changes, allowing operators to review or enable optional steps before clicking **Start Repair** (subsequent runs show **Re-run Repair**).
- **Safe Remote Repair Sequence**: Automatically flushes and re-registers DNS names, clears ARP and NetBIOS caches, resets the Winsock catalog, and refreshes IP, gateway, and DNS settings via DHCP lease release/renewal when DHCP is active.
- **Static IP & Connectivity Protection**: Automatically checks the primary network adapter and skips DHCP release/renewal on statically addressed machines, protecting existing static IP, gateway, and DNS settings during repair.
- **Optional Adapter Restart & Deep TCP/IP Stack Reset**: Both **Include Adapter Restart** and **Include Deep TCP/IP Stack Reset** are disabled by default in safe remote mode to avoid unnecessary connection drops; operators can enable either option before clicking **Start Repair** (or **Re-run Repair**) when deeper driver cycling or a full transport stack reset (with automatic static IP backup/restore) is needed.

#### F. Enable Remote ICMP Ping Echo (Windows Firewall)
Right-click any computer -> **🌐 Network & Connectivity** -> **📶 Enable Remote ICMP Ping Echo (Windows Firewall)...**.
- Enables inbound ICMPv4 echo request rules in Windows Defender Firewall so unreachable workstations respond to network pings.

#### G. Remote Browser URL & Application Launcher
Right-click any computer -> **🌐 Network & Connectivity** -> **🔗 Open Website URL in Remote User's Browser...**.
- Launches specified web URLs or application paths directly in the active remote user's web browser session.

#### H. Remote Network Profile Manager (Public / Private Network Switch)
Right-click any computer (or bulk select) -> **🌐 Network & Connectivity** -> **🛡️ Network Profile Manager (Public / Private Switch)...** or via the toolbar **Ping** button context menu.
- **Real-Time Network Profile Category Diagnostic**: Inspects active network adapters (Ethernet, Wi-Fi, virtual connections) and displays their current classification:
  - 🟢 **Private Network**: Enables Windows Network Discovery and File & Printer Sharing (SMB). Best suited for corporate office networks and trusted LAN environments.
  - 🟡 **Public Network**: Conceals the workstation from network scans and blocks unsolicited inbound connections through Windows Defender Firewall. Intended for untrusted public Wi-Fi hotspots and guest networks.
  - 🔵 **Domain Network**: Authenticated against an Active Directory Domain Controller and centrally managed via Group Policy.
- **1-Click Remote Category Switching**:
  - Support technicians can switch individual adapters between Public and Private with a single click.
  - Click **"🟢 Switch All to Private Network"** to instantly resolve end-user complaints regarding unreachable network printers, shared folders, or corporate intranet services without taking over the user's screen or requiring administrative elevation.
  - Click **"🟡 Switch All to Public Network"** to quickly shield portable devices connected to untrusted networks.
- **Fleet-Wide Bulk Operations**: Review and switch network profile categories across dozens of selected workstations simultaneously, complete with live progress bars and summary reporting.
- **Automatic Domain Protection**: Safely protects Active Directory Domain-Authenticated profiles from accidental reclassification to maintain domain security compliance.

---

### 20. Domain Controller & DNS Server Troubleshooting Suite

When selecting an Active Directory Domain Controller or DNS Server, a specialized context menu automatically appears under **🌐 Active Directory & DNS Server Troubleshooting**:

- **🔄 Restart DNS Server Service (DNS)**: Restarts the DNS Server service (DNS) on the Domain Controller.
- **🔄 Restart DNS Client Cache Service (Dnscache)**: Restarts the local DNS resolver cache service (Dnscache).
- **🧹 Clear DNS Client Resolver Cache**: Flushes the local DNS client resolver cache.
- **🔍 Resolve DNS Name (Custom Query Host)...**: Executes custom DNS name resolution queries against the server.
- **📡 Ping 8.8.8.8 (External DNS Reachability Test)**: Verifies external WAN internet gateway reachability from the server.
- **📜 Server Security & Compliance ▸ GPO Baseline Studio (Importer & Exporter)...**: Opens **GPO Baseline Studio** with Domain Controller Tier-0 and DISA STIG / CIS baselines ready for GPMC export (see [Section 17.J](#j-gpo-baseline-studio-automated-security-policy-importer--exporter)).

---

### 21. Remote Power Actions & Scheduled Task Operations

#### A. Immediate Remote Power Actions

Located on the main bottom toolbar and right-click menus:

| Power Action | Toolbar Button | Context Menu Path | User Impact & Behavior |
| :--- | :--- | :--- | :--- |
| **Wake-on-LAN** | ⚡ WOL | 🌐 Network & Connectivity ▸ ⚡ Wake-on-LAN | Transmits UDP magic packets to wake sleeping machines. |
| **Instant Lock** | 🔒 Lock Screen | ⚡ Security & Power Control ▸ 🔒 Instant Lock | Prompts confirmation reason and immediately locks display session. |
| **Logoff User** | 🚪 Logoff | 👤 Active Directory & User Session ▸ 🚪 Logoff Active User Session | Gracefully closes user applications and ends session. |
| **Reboot / Restart** | 🔄 Restart | ⚡ Security & Power Control ▸ 🔄 Restart Computer | Prompts operational reason confirmation and reboots with countdown grace period. |
| **Shutdown** | 🛑 Shutdown | ⚡ Security & Power Control ▸ 🛑 Shutdown Computer | Prompts operational reason confirmation and powers off with countdown grace period. |

#### B. Enterprise Power Confirmation & Change-Management Reason Selection
When initiating **Restart**, **Shutdown**, or **Lock Screen** on one or multiple computers:
- **Reason Logging**: Select from pre-classified operational reasons (System Updates, Hardware Maintenance, Troubleshooting, Off-Hours Power Conservation, Security Incident Response, Scheduled Maintenance, or Custom Note).
- **Grace Period Timer**: Configure an optional countdown warning from 0 seconds (immediate) up to 300 seconds (5 minutes) with user notifications.
- **Forced Application Closure**: Option to cleanly terminate hung applications to ensure reliable power cycling.
- **Audit Logging**: Every action is recorded with administrator identity, selected reason, and timestamps in the local Activity Log.

#### C. Dynamic Multi-Selection Badges & Bulk Action Counts
When multi-selecting computers in the inventory grid:
- **Tally Indicator**: The status badge below the table displays live selection counts: `Total (Workstations, Servers) • 🎯 N Selected`.
- **Button Badges**: Action buttons dynamically update their labels to reflect target counts (e.g. `🔄 Restart (3)`, `🛑 Shutdown (3)`, `🔒 Lock Screen (3)`, `🖼️ Wallpaper (3)`), ensuring clear operational awareness before executing bulk tasks.

#### D. Interactive Domain Selector & Custom Forest Discovery
Located in the top header domain bar:
- Automatically discovers all available Active Directory domains and forests.
- Allows typing custom domain names or fully qualified domain names and clicking **🔄 Refresh AD** to synchronize computers from any target domain.

#### E. Remote Workstation Lock & Unlock Controller & Direct Credential Session Unlock
Right-click any computer -> **⚡ Security & Power Control** -> **🔒 Remote Workstation Lock & Unlock Controller**.
- **Real-Time Workstation Lock Detection**: Inspects whether the screen is actively locked, unlocked, or disconnected.
- **Direct Credential Session Unlock**:
  - Unlocks locked workstations directly with the user password silently on the target physical console.
  - Transmits session credentials securely to the session manager to transition the locked session directly to the console desktop without third-party connection prompts or manual approvals.
- **Fast Console Reconnect**: Instantly reconnects disconnected or separated user sessions back to the physical screen.

#### F. Scheduled Remote Power Operations (Reboot, Shutdown, Logoff, Lock)
Right-click any computer (or bulk select) -> **⚡ Security & Power Control** -> **⏰ Schedule Power Action...**.
- Allows scheduling future power actions (Restart, Shutdown, Logoff, Lock) for single or multiple computers.
- Select exact date and time using visual calendar pickers, configure optional on-screen countdown warnings for logged-in users, view scheduled tasks, or cancel pending jobs in one click.

---

### 22. Deep Temporary Files Cleaner (4-Path Cleanup)

Click **🧹 Temp Clean** on the toolbar or right-click any computer (or bulk select) -> **⚡ Security & Power Control** -> **🧹 Deep Temp Clean**.

Executes automated cleanup across 4 system paths:
1. C:\Windows\Temp
2. C:\Users\<User>\AppData\Local\Temp (cleaned across all user profiles)
3. C:\Users\<User>\AppData\Roaming\Microsoft\Windows\Recent (cleaned across all user profiles)
4. C:\Windows\Prefetch

Calculates exact file counts removed, megabytes freed, and records results in the Activity Log.

---

### 23. Reverse-Chronological Activity Audit Log & Notification Broadcasts

#### A. Endpoint Activity Audit Log
Click **📜 Activity Log** on the top header or right-click any computer -> **📊 Diagnostics & Health** -> **📜 Open Activity Log for This Computer**.
- Displays administrative actions in reverse-chronological order (newest first).
- Tracks action type, timestamp, target host, administrator identity, and outcome (SUCCESS, FAILED, CANCELLED).
- Isolates administrative actions from background routine checks for clean auditing.

#### B. Toast Notifications & In-App Broadcast Studio with Read Receipts
Click **💬 Message** on toolbar (Ctrl + M) or right-click computer (or bulk select) -> **👤 Active Directory** -> **💬 Send Toast Notification to User**.

- **Delivery Modes**:
  - **Standard Action Center Toast**: Transmits Windows Action Center alerts accompanied by a notification chime.
  - **Modal Broadcast Notice**: Displays prominent on-screen announcement dialogs.
- **Mandatory Read Receipts & Acknowledgement Tracker**:
  - Tracks broadcast notifications through full lifecycle: Sent, Received, Read, Acknowledged.
  - Launches real-time delivery dashboard displaying recipient usernames, delivery status, and exact timestamps when recipients click **✓ Acknowledge**.
  - Displays completion banner when all targeted recipients acknowledge the broadcast.

---

### 24. Seamless In-App GitHub Auto-Updater

Click **🚀 Updates** on the top header bar.

- **Automatic Version Check**: Compares local version against latest GitHub Release tag.
- **Changelog Preview**: Displays formatted release notes and update details.
- **Zero-Browser In-Place Multi-Component Update**:
  - Clicking **⚡ Update & Restart Now** downloads the complete distribution archive package (`.zip`) in the background.
  - Automatically extracts and synchronizes all files directly into the application directory:
    - Main application executable (`Windows AD-Admin Control Center vX.X.X.exe`)
    - One-click launcher batch file (`Run_AD_Remote_Control.bat`)
    - Auxiliary companion tools (`Tools/ADRC_IdleAgent.exe` and release notes)
    - Active Directory & GPO automation scripts (`PS Scripts/Configure_Endpoint_GPO.ps1`)
  - Cleans up temporary staging files and older version executables.
  - Restarts the application seamlessly in ~1.5 seconds without browser downloads or installer wizards.
  - **Dual-Mode Compatibility**: Also supports single-binary updates if a hotfix or standalone executable release is distributed.

---

### 25. Universal Keyboard Shortcuts

The application provides universal keyboard shortcuts for high-frequency operations:

| Keyboard Shortcut | Action Description | Operational Scope |
| :--- | :--- | :--- |
| Ctrl + S / Ctrl + F | Focus Quick Search Bar & Select All Text | Main Inventory Window |
| F5 / Ctrl + R | Refresh Computer Inventory from Active Directory | Main Inventory Window |
| Enter | Connect Remote Shadow Session (Screen Mirror) | Main Inventory DataGrid |
| Ctrl + Enter | Connect Remote Desktop (Standard RDP Login) | Main Inventory Window |
| Ctrl + Win + Q | Launch Microsoft Quick Assist | Main Inventory Window |
| Ctrl + P | Ping Selected Host with live ICMP latency | Main Inventory Window |
| Ctrl + T | Open Remote Console (Interactive CMD / PowerShell) | Main Inventory Window |
| Ctrl + I | Open System Specs & Hardware Diagnostics | Main Inventory Window |
| Ctrl + D | Open Remote Mapped Drives Manager | Main Inventory Window |
| Ctrl + M | Open Send Toast Notification Message Dialog | Main Inventory Window |
| Ctrl + U | Unlock User Account in Active Directory | Main Inventory Window |
| Ctrl + Shift + P | Reset User Password Modal Dialog | Main Inventory Window |
| Ctrl + Shift + U | View 360° AD User Profile Inspector Card | Main Inventory Window |
| Ctrl + Shift + M | Open Live Performance & Hardware Diagnostics Monitor | Main Inventory Window |
| ESC | Dismiss/Close any popup modal, or Clear Search Box | Universal across all windows |

---

### 26. Group Policy, Firewall & Endpoint Setup Guide

#### Required Inbound Network Protocols & Ports

| Protocol / Feature | Port / Rule Name | Direction | Purpose in Windows AD Remote Control |
| :--- | :--- | :--- | :--- |
| **Remote Desktop** | TCP 3389 | Inbound | Remote Shadowing screen mirror and RDP sessions. |
| **WMI & DCOM** | TCP 135 + Dynamic RPC Ports | Inbound | Hardware specs, Task Manager, Services, software discovery, remote terminal, drive mapping. |
| **File and Printer Sharing** | TCP 445, TCP 139 | Inbound | SMB administrative shares (C$), 4-path deep temp cleaning, file browsing. |
| **Windows Remote Management** | TCP 5985 (WinRM HTTP) | Inbound | Action Center Toast notifications transmitted to user clock. |
| **Remote Registry Service** | RPC Dynamic Ports | Inbound | Software discovery and user profile registry inspection. |
| **ICMPv4 Echo Request** | ICMPv4 Type 8 | Inbound | Real-time ping latency and online/offline status detection. |

#### Automated 1-Click Endpoint Setup Script (PowerShell)

Run in elevated PowerShell or deploy via Group Policy Startup Script:

```powershell
# =========================================================================
# Windows AD Remote Control - Automated Endpoint Configuration Script
# Enables: RDP Shadowing (Full Control without consent), Firewall Ports, Services
# =========================================================================

Write-Host "[*] Configuring Remote Desktop and Shadowing..." -ForegroundColor Cyan
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name "fDenyTSConnections" -Value 0
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp' -Name "UserAuthentication" -Value 0

# Configure Shadow GPO Policy: Full Control without User Permission (Value = 2)
$shadowKey = "HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services"
if (!(Test-Path $shadowKey)) { New-Item -Path $shadowKey -Force | Out-Null }
Set-ItemProperty -Path $shadowKey -Name "Shadow" -Value 2

Write-Host "[*] Enabling Windows Defender Firewall Rules..." -ForegroundColor Cyan
Enable-NetFirewallRule -DisplayGroup "Remote Desktop" -ErrorAction SilentlyContinue
Enable-NetFirewallRule -DisplayGroup "Windows Management Instrumentation (WMI)" -ErrorAction SilentlyContinue
Enable-NetFirewallRule -DisplayGroup "File and Printer Sharing" -ErrorAction SilentlyContinue
Enable-NetFirewallRule -DisplayGroup "Windows Remote Management" -ErrorAction SilentlyContinue
Enable-NetFirewallRule -Name "FPS-ICMP4-ERQ-In" -ErrorAction SilentlyContinue

Write-Host "[*] Configuring Remote Services..." -ForegroundColor Cyan
Set-Service -Name "RemoteRegistry" -StartupType Automatic -ErrorAction SilentlyContinue
Start-Service -Name "RemoteRegistry" -ErrorAction SilentlyContinue
winrm quickconfig -q -force 2>$null

Write-Host "[SUCCESS] Workstation is fully configured for Windows AD Remote Control!" -ForegroundColor Green
```

---

### 27. Enterprise Security & Role-Based Access Governance

- **Domain-Joined Computer Enforcement**:
  - The application strictly requires a domain-joined computer to run. Standalone or workgroup devices cannot launch the application or enroll into administrative directories. The application uses authoritative Windows system checks to verify domain membership before initializing.
- **Separated Domain Administrator Permission Verification**:
  - Device domain membership is evaluated separately from operator permissions. A computer being joined to a domain does not grant access unless the logged-in operator also possesses authorized Active Directory Domain Administrator permissions (such as Domain Admins or Enterprise Admins). Standard workstation users and local administrators are strictly blocked.
- **Clear Access Restriction Guidance**:
  - If access is blocked, a user-friendly, professional restriction window explains why access was restricted, highlights whether the computer or user account requires remediation, displays the detected environment details, and provides a direct verification retry action.
- **Binary Integrity & Hardening**:
  - The compiled executable is a native PE binary hardened with code compilation and Authenticode signatures to prevent reverse engineering or tampering.
- **Separately Provisioned Enterprise Fleet Governance**:
  - Advanced fleet governance features are managed through a separately provisioned enterprise service. Contact your system administrator for access information.

---

### 28. Community, Support & Feedback

#### 💬 Submitting In-App Feedback & Star Ratings
Administrators and technical operators can share immediate workflow feedback, submit star ratings, report technical issues, or request new features directly inside the application:
1. Click the **💬 Feedback** button located on the top header navigation bar.
2. Select an overall satisfaction rating from **1 to 5 Stars**.
3. Choose an appropriate category (General Experience, Feature Request, Bug Report, Performance / Speed).
4. Enter detailed comments and click **🚀 Submit Feedback**.

#### 👥 Official Support & Community Channels
- **Official GitHub Releases**: [SuperUser-exe/Windows-Active-Directory-Remote-Administration-Control-Center](https://github.com/SuperUser-exe/Windows-Active-Directory-Remote-Administration-Control-Center/releases)
- **Telegram Community Group**: Join [t.me/WADRACC](https://t.me/WADRACC) for real-time chat, instant support, updates, and feature suggestions.
- **GitHub Discussions**: [Community Discussions & Feature Ideas](https://github.com/SuperUser-exe/Windows-Active-Directory-Remote-Administration-Control-Center/discussions)
- **Developer Attribution**: Askarali Mattummal
