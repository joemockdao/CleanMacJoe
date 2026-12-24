# CleanMacJoe

<p align="center">
  <img src="screenshots/icon.png" alt="CleanMacJoe Logo" width="128" height="128" style="border-radius: 28px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);"/>
</p>

<h3 align="center">CleanMacJoe</h3>

<p align="center">
  <b>The free Mac cleaner your AI agent can use. It proposes, you approve, and you can undo it.</b>
</p>

<p align="center">
  <a href="https://github.com/joemockdao/CleanMacJoe/releases/latest">
    <img src="https://img.shields.io/github/v/release/joemockdao/CleanMacJoe?style=flat-square&color=0066cc&label=Version" alt="Latest Version">
  </a>
  <img src="https://img.shields.io/badge/macOS-15.0%2B-brightgreen?style=flat-square&logo=apple" alt="macOS Support">
  <img src="https://img.shields.io/badge/SwiftUI-Native-orange?style=flat-square&logo=swift" alt="Built with SwiftUI">
  <img src="https://img.shields.io/badge/Apple-Notarized-success?style=flat-square&logo=apple" alt="Apple Notarized">
  <img src="https://img.shields.io/badge/License-Free-blue?style=flat-square" alt="100% Free">
  <a href="https://github.com/joemockdao/CleanMacJoe/releases">
    <img src="https://img.shields.io/github/downloads/joemockdao/CleanMacJoe/total?style=flat-square&color=brightgreen&label=Downloads" alt="Total Downloads">
  </a>
  <a href="https://github.com/joemockdao/CleanMacJoe/stargazers">
    <img src="https://img.shields.io/github/stars/joemockdao/CleanMacJoe?style=flat-square&color=yellow&label=Stars" alt="GitHub Stars">
  </a>
</p>

<p align="center">
  <a href="https://github.com/joemockdao/CleanMacJoe/releases/latest">
    <img src="https://img.shields.io/badge/Download-Latest_Release-0066cc?style=for-the-badge&logo=apple&logoColor=white" alt="Download CleanMacJoe">
  </a>
</p>

---

Ask Claude, Codex or another agent to *"free up 20 GB without touching my projects"*. It scans your Mac through CleanMacJoe and proposes a cleanup; you check every item in the app, and what you approve goes to the Trash.

<p align="center">
  <img src="screenshots/agent-approval.png" alt="Approval window: Claude Code proposes a cleanup and a personal video is left unticked" width="520">
</p>

No agent? **Smart Scan** checks junk, developer caches, large files, startup items and app updates with one button.

![CleanMacJoe Dashboard with Smart Scan results](screenshots/dashboard.png)

<sub>App windows shown with sample data.</sub>

**Website:** [English](https://giovannitrenta.it/CleanMacJoe/?lang=en) · [Italiano](https://giovannitrenta.it/CleanMacJoe/?lang=it)

> [!NOTE]
> **Safety First:** Everything CleanMacJoe removes goes to the macOS **Trash**, never permanently deleted. You can always restore files from there if you change your mind.

---

## 🔒 Trust & Security (Apple Notarized)

Because CleanMacJoe is a utility that performs system cleanups and requires **Full Disk Access**, security and transparency are our highest priorities:

* **Signed & Notarized**: Every release is signed with a valid Apple **Developer ID** and notarized by Apple's automated notary service. This ensures the app is recognized as safe and opens without security warnings on macOS.
* **Private by Default**: Scans and cleanups run entirely on your Mac. Usage statistics and crash reports (Google Firebase) are **off** unless you turn them on in **Settings › Privacy**, and never include file or app names. CleanMacJoe goes online only to check for updates, for itself and for your apps. If you connect an AI agent, what it reads goes to its provider. Zero ads.
* **Verifiable Downloads**: The SHA-256 checksum of the DMG is in each [release's notes](https://github.com/joemockdao/CleanMacJoe/releases).
* **Closed-Source Notice**: To prevent clone apps from charging users on the Mac App Store, the source code is private. However, we are fully committed to safety — you can monitor file operations in real time, and independent security audits are always welcome.

---

## ⚡ How CleanMacJoe Compares

| Feature | CleanMacJoe | Paid Commercial Cleaners | Legacy Utilities |
| :--- | :--- | :--- | :--- |
| **Cost** | 🟢 **100% Free** | 🔴 Expensive Subscriptions | 🟡 Free but complex / ad-supported |
| **Interface** | 🟢 SwiftUI Native & Modern | 🔴 Heavy, customized, non-standard UI | 🔴 Outdated, non-native layout |
| **Leftovers Finder** | 🟢 Automatic trash monitoring | 🟢 Yes | 🔴 Manual only |
| **RAM Reclaimer** | 🟢 Yes (with CPU monitor) | 🟢 Yes | 🔴 No |
| **Telemetry & Ads** | 🟢 No ads, statistics off by default | 🔴 Heavy tracking and upsell ads | 🟢 None |

---

## 🚀 Key Features

### 🤖 AI Agents (MCP)
Let the AI agent you already use work with CleanMacJoe: ask *"Free up 20 GB without touching my projects"*, *"Why is my Mac slow today?"* or *"Which big apps haven't I opened in months?"* and the agent uses CleanMacJoe's scanners to answer.

* **Off by default**: turn it on in **AI Agents** in the sidebar and follow the 3-step setup. Claude Desktop is set up with one click; for Claude Code, Codex, OpenCode and Antigravity the app gives you a ready-to-paste command.
* **Agents propose, you decide**: agents can read scans, explain what a file is and whether it is safe to remove, and *propose* a cleanup or an uninstall. Nothing is moved to the Trash until you confirm it in CleanMacJoe (**Move to Trash**), and an approved cleanup can be undone.
* **"Free up 20 GB" in one step**: `smart_scan` measures everything in one call and returns a plan that reaches your target using only caches, logs and build data that apps rebuild by themselves.
* **Your files stay yours**: agents can also propose large files and extra copies of duplicates. Your own files start unticked in the approval window, and a duplicate is only offered while its original is still there and identical.
* **Always in view**: a banner shows on every screen while an agent works, with a **Stop** button. The activity log lists which agent ran what, when and for how long.
* **Local only**: the server listens only on this Mac (`127.0.0.1`), never on the network. Every request needs a secret token kept in your Keychain, and requests from web pages are refused.
* **Privacy**: what the agent reads (sizes, app names, file and folder names) is sent to the agent's AI provider, as with anything you share with it. Your personal folders' contents are listed only when you ask the agent to find a file.

### 💻 Dashboard
A live overview of your disk: total space, used space, and a storage ring that shows at a glance how full your drive is. Quick Actions let you start a clean or manage apps in one tap.

* **Smart Scan**: one button checks junk, developer caches, large files, startup items and app updates, with live progress. Nothing is removed until you open a result and choose.

### 🧹 Disk Cleaner
Scans for reclaimable junk across several categories:

| Category | What it finds |
| :--- | :--- |
| **User Cache** | App caches stored in `~/Library/Caches` |
| **Logs** | Log files from `~/Library/Logs` |
| **Trash** | Files waiting in your Trash |
| **Derived Data** | Xcode build artifacts in `~/Library/Developer/Xcode/DerivedData` |
| **Browser Cache** | Cached data from Safari, Chrome, Firefox, and other browsers |
| **App Leftovers** | Orphaned support files left behind by uninstalled apps |

Select what to remove, review the list, and clean with one click.

### 📦 App Uninstaller & Trash Monitor
* **Uninstaller**: Browse all installed apps and uninstall them completely. CleanMacJoe finds and removes associated support files, preferences, and caches that a simple drag-to-Trash misses.
* **Real-Time Trash Monitor**: Watches the Trash in the background. Dragging an app to the Trash prompts an automatic search for associated leftover folders, allowing you to clean them with one tap.

### 🔄 App Updates
Finds newer versions of your third-party apps from the App Store, their developers (Sparkle) and Homebrew.

### 🛠️ Developer Cleanup
Finds build and package caches (Xcode, npm, Gradle, CocoaPods, Homebrew and more) and the build output of projects you haven't touched in months.

### 🕘 History & Sharing
Every cleanup is logged with the space it freed. Put a session's files back from the Trash, or share a picture of your total: it never shows file or app names.

### 🔋 Mac Health & Battery Diagnostics
Monitor your MacBook's real-time battery status, health, and system hardware:
* **Battery Health & Cycles**: View actual maximum capacity in mAh vs original factory design, precise cycle count tracking, cell temperature in °C, and charger wattage.
* **Storage & SSD S.M.A.R.T. Health**: Internal drive model verification, S.M.A.R.T. health status, and APFS partition visual breakdown (Used, Purgeable, and Free space).
* **System Specs & Thermal**: Processor architecture details (Apple Silicon / Intel performance & efficiency cores), unified memory, system uptime, and thermal pressure state.
* **Battery Longevity Best Practices**: Built-in guide with practical tips (20-80% charge rule, thermal care, optimized charging).

### 🐏 RAM Reclaimer & System Monitor
Monitor your Mac's memory and CPU in real time. See active, inactive, wired, and compressed RAM. View the top resource hogs and terminate them directly, or reclaim inactive memory with a single click.

### 📂 Space Analyzer
Visual breakdown of disk usage across your home folder. See at a glance which folders and subfolders are consuming the most space.

### 👥 Duplicate & Large Files Finder
* **Duplicates**: Finds duplicate files on your Mac and lets you review and remove copies, keeping the originals safe.
* **Large Files**: Scans your home folder for the biggest files so you can quickly decide what's worth keeping.

### ⚙️ Startup Items Manager
View and remove login items and launch agents that start automatically and slow down your Mac's boot time.

---

## 🛠️ Requirements & Installation

### Requirements
* **macOS 15.0** or later (macOS Sequoia and newer)
* **Full Disk Access**: Required so the app can scan caches and app leftovers. macOS will prompt you to grant this on first launch (*System Settings → Privacy & Security → Full Disk Access*).

### Installation
1. Download the DMG from the [Latest Releases](https://github.com/joemockdao/CleanMacJoe/releases/latest).
2. Open the DMG file and drag **CleanMacJoe** into your **Applications** folder.
3. Launch the app **from the Applications folder** and grant Full Disk Access when prompted. (AI agent setup and Open at Login need the app in Applications: opened straight from the DMG, macOS runs a temporary copy.)

### Updating
CleanMacJoe checks for new versions at launch and in **Settings › Version**. After an update, it shows what's new.

---

## 🔄 Version History

### 2.6
* **Smart Scan for agents** — One call measures everything and returns a cleanup plan for the space you want.
* **Large files and duplicates** — Agents can propose them too. Your own files start unticked, and the original of a duplicate always stays.
* **Your data, your choice** — Usage statistics and crash reports are now off unless you turn them on in Settings.
* **Simpler sidebar** — Tools grouped by what you want to do.
* **Share what you freed** — Export a picture of the total from History.
* **Undo from History** — Cleanups approved for an agent can now be restored from History too, and undone cleanups no longer count as freed space.
* **Smoother scans** — The window no longer freezes while macOS asks for permission to read a folder.

### 2.5
* **Smart Scan** — One click on the Dashboard checks junk, large files, startup items and app updates in a single pass, with live progress and cancel.
* **App Updates** — Finds newer versions of your third-party apps (App Store, Sparkle, Homebrew). AI agents can list them with the new `list_outdated_apps` tool.
* **In-app updates** — CleanMacJoe installs its own updates (Sparkle). Updating to 2.5 from 2.4 is a one-time manual download.
* **Smoother scans** — Heavy disk scans no longer freeze the interface.

### 2.4
* **AI Agents (MCP)** — Use CleanMacJoe from Claude Desktop, Claude Code, Codex, OpenCode or Antigravity. 23 tools cover storage, junk and developer caches, stale projects, apps and leftovers, startup items, performance, hardware health and history. Agents only *propose* cleanups and uninstalls: you approve each one in the app, and it can be undone.
* **One-click Claude Desktop setup** — CleanMacJoe adds itself to Claude Desktop and opens in the background when the agent needs it. Optional **Open at Login** keeps it available.
* **Agent activity log** — See which agent ran what, when, for how long, and whether it worked. Stop all agents at any time from any screen.
* **Version & updates in Settings** — Installed version and build, a **Check for Updates** button, and a **What's New** sheet after each update.

### 2.3.1
* **Support Screen Update** — Added a link to Klipzen, a new macOS video editing app, in the "Other Apps by the Developer" section.

### 2.3
* **Mac Health & Battery Diagnostics** — Real-time battery diagnostics with circular progress gauge, actual maximum battery capacity vs original factory design in mAh, accurate cycle count tracking, cell temperature in °C, live charger wattage & adapter info, and smart battery care tips.
* **Storage & SSD S.M.A.R.T. Health** — Internal drive inspection (Apple SSD model and media type), S.M.A.R.T. status verification, and APFS partition visual breakdown (Used, Purgeable, and Free space).
* **Hardware & Thermal Pressure Monitoring** — Live Mac specs inspection with Apple Silicon / Intel architecture details, core breakdown (Performance vs Efficiency cores), unified memory, system uptime, and thermal pressure diagnostics.
* **Desktop Mac Power Fallback** — Automatic recognition and clean display for desktop Macs (Mac mini, Mac Studio, iMac, Mac Pro) with continuous AC power.

### 2.2
* **More Reliable Duplicate Finder** — Fixed an issue where scanning large Photos/Movies/Music libraries for duplicates could make the app unresponsive. Cancel and navigation now stay responsive throughout the whole scan, even on very large libraries.
* **More Reliable Cancel on Every Scan** — Cancel now works reliably on every scan screen (Cleaner, Duplicates, Developer Tools, Snapshots, iOS Backups, Space Analyzer, Startup Items), even if you switch to another screen mid-scan and come back later.
* **Time Machine Snapshot Deletion Feedback** — The app now correctly reports when a local snapshot fails to delete instead of silently showing success.
* **RAM Reclaimer Feedback** — Clearer feedback when there's no memory left to reclaim, when reclaiming fails, or when an app can't be quit.
* **General reliability improvements** — A number of smaller edge-case fixes across the app.

### 2.1
* **Persistent Navigation State** — Switching between sections (Cleaner, Uninstaller, Dashboard, etc.) no longer resets your view. Scan results and scroll position are preserved as you navigate the sidebar.
* **Cancel Scan** — Every scan screen now has a Cancel button. Stop a running scan at any point without waiting for it to finish; the app remains fully responsive.
* **Dashboard Auto-Refresh** — Storage stats update automatically each time you return to the Dashboard, so the numbers always reflect the latest cleanup you just ran.
* **Unified Design System** — Layout dimensions are now driven by named constants (`summaryBarButton`, `menuBarPanel`, `popover`) and shared across all views, eliminating visual inconsistencies. Shared components like `ItemInfoPopover` replace duplicated code.
* **Linktree in Support** — The Support screen now includes a link to the developer's Linktree page to discover other projects.

### 2.0
* **RAM Reclaimer & System Monitor** — Real-time memory and CPU monitoring with a process list to terminate resource-hungry processes.
* **Menu Bar Widget** — A persistent icon for instant access to disk usage statistics and junk alerts.
* **Settings Screen** — Dedicated settings panel with language picker and Smart Notification thresholds.
* **CPU Monitor** — Track high CPU usage apps alongside memory consumption in a tabbed view.

### 1.9
* **Real-Time Trash Monitor** — Automatically detects dragged apps in Trash, scans for associated leftovers (caches, support files), and alerts you.
* **New Display Languages** — Full localization support for Czech (Čeština) and Hungarian (Magyar).

### 1.8
* **Startup Items Manager** — Remove launch items to speed up Mac startup times.
* **Cleanup History** — Detailed log of every cleaning session with bytes reclaimed.
* **Excluded Paths** — Add directories to skip during scanning.
* **Space Analyzer** — Detailed visual folder explorer.

---

## 🌍 Languages

Fully supports automatic interface translation based on your macOS system language:
* 🇺🇸 English
* 🇮🇹 Italian
* 🇩🇪 German
* 🇪🇸 Spanish
* 🇫🇷 French
* 🇰🇷 Korean
* 🇳🇱 Dutch
* 🇷🇺 Russian
* 🇨🇳 Chinese (Simplified)
* 🇨🇿 Czech
* 🇭🇺 Hungarian

---

## 📬 Feedback & Support

Your feedback directly shapes CleanMacJoe. If you find a bug, have a feature idea, or want to contribute:
* **Open an issue**: [github.com/joemockdao/CleanMacJoe/issues](https://github.com/joemockdao/CleanMacJoe/issues)
* **Start a discussion**: [github.com/joemockdao/CleanMacJoe/discussions](https://github.com/joemockdao/CleanMacJoe/discussions)

### Other Apps by the Developer
Check out my other projects on the App Store and beyond:
* 🛌 [SleepRec](https://apps.apple.com/it/app/sleeprec/id1528754113) — Advanced sleep analysis and rest tracker.
* 📝 [JoeNote](https://apps.apple.com/it/app/joenote/id6738133424) — Sleek notes and reminders organizer.
* 🎬 [Klipzen](https://github.com/joemockdao/Klipzen) — macOS video editing app.
* 🔗 [Linktree](https://linktr.ee/joemockdevmobile) — All my projects in one place.

---

## 🧩 Other apps by Joe

<table>
  <tr>
    <td align="center" width="33%">
      <a href="https://github.com/joemockdao/ScreenShotJoe"><img src="https://raw.githubusercontent.com/joemockdao/ScreenShotJoe/main/icon.png" width="64" height="64" alt="ScreenShotJoe"><br><b>ScreenShotJoe</b></a><br>
      <sub>App Store &amp; Google Play screenshot maker for Mac</sub>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/joemockdao/Klipzen"><img src="https://raw.githubusercontent.com/joemockdao/Klipzen/main/screenshots/icon.png" width="64" height="64" alt="Klipzen"><br><b>Klipzen</b></a><br>
      <sub>Native video editor for Mac</sub>
    </td>
    <td align="center" width="33%">
      <a href="https://apps.apple.com/app/sleeprec/id1528754113"><img src="https://raw.githubusercontent.com/joemockdao/ScreenShotJoe/main/screenshots/sleeprec-icon.png" width="64" height="64" alt="SleepRec"><br><b>SleepRec</b></a><br>
      <sub>Record and understand your sleep sounds — free for iPhone</sub>
    </td>
  </tr>
</table>

---

## 📄 License

CleanMacJoe is free to download and use, for personal and commercial purposes.

You may not redistribute, sell or modify the app, or reverse engineer it. The source code is private; this repository hosts precompiled releases only.

CleanMacJoe is provided "as is", without warranty of any kind. Always review what you are about to remove: the author is not liable for any data loss or other damage arising from its use.

© 2026 Giovanni Trenta
