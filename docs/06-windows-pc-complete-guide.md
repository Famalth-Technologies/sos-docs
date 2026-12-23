---
title: "Windows PC Complete Guide (Install, Pairing, Controls, and Uninstall Protection)"
slug: "windows-pc-complete-guide"
category: "Windows PC"
order: 6
summary: "Complete guide for Famalth ONE on Windows: handling Unverified Publisher, pairing with Android Parent, linking multiple PCs, screen time, app blocking, and uninstall password."
---

# Windows PC Complete Guide

**Famalth ONE for Windows** brings screen-time limits, app blocking, bedtime schedules, website rules, and uninstall protection to Windows computers.

---

## Visual Guide: How Android and Windows Work Together

```mermaid
flowchart TD
    AP["Android Parent Phone"] -->|"Controls"| AC1["Child Android Phone(s)"]
    AP -->|"Controls"| WC1["Child Windows PC 1"]
    AP -->|"Controls"| WC2["Child Windows PC 2"]

    WC1 -->|"Syncs Usage & Alerts"| AP
    WS["Windows Standalone (Local PIN)"] -->|"Self-Control / Local Rules"| WC1
```

*Note on Platform Roles: Your **Android Parent Phone** is the main controller that can manage multiple Android phones and multiple Windows PCs. On Windows, you can link the PC as a monitored device to an Android Parent—or use it standalone with a local Parent PIN for personal self-discipline.*

---

## 1. Installing on Windows (Handling "Unverified Publisher")

When you open the Windows installer:
1. If Windows shows a blue box saying **"Windows protected your PC"** (*Unknown / Unverified Publisher*):
   - Click **More info**.
   - Click **Run anyway**.
2. Click **Yes** if Windows asks for permission to install.
3. The installer automatically checks and installs required Windows components (including Visual C++ runtime fallback if needed) and launches **Famalth ONE**.

---

## 2. Pairing Your Windows PC to Your Android Parent Phone

1. Open **Famalth ONE** on the Windows PC.
2. Click **Pair with Parent** to show the QR code and pairing code.
3. On your **Android Parent Phone**, tap **Add Device** and either **scan the QR code** on the computer screen or use **Manual Pairing** by typing the pairing code.
4. Your Windows PC immediately confirms the link and appears in your Android Parent Home dashboard!
5. You can repeat this on **multiple Windows PCs** in your home—each PC tracks its own usage and rules separately.

---

## 3. What You Can Control on Windows

From your **Android Parent Phone** (selecting the Windows PC) or locally with the **Parent PIN**:
- **Top Daily Screen Time Banner, Interactive Key Metrics & Top 5 Categories**: Shows a live progress bar at the top of the Windows app, **interactive Key Metrics cards**, and **Top 5 Category Usage** (**Games**, **Social**, **Media**, **Communication**, and **Other**) in a **2-column Windows layout** with **category/Windows filter chips**, a single action icon on PC app cards, realtime Essential updates, and live **Online/Offline status**.
- **Windows Child View & AppBar Report Icon**: Children on Windows see their screen time, active rules, and a **Report** button in the top bar for device-specific reports.
- **Screen Time (Last 30 Days) & Daily App Activity**: View daily and 30-day PC usage charts in hours.
- **App Activity, Limits & Essential Toggle**: Search any Windows app, set it to **Allow**, **Block**, **Daily time limit**, or **Allowed schedule**, and **toggle Essential ON/OFF** so chosen must-have programs stay accessible during downtime or pauses.
- **Windows Scheduled Downtime (Bedtime) & App Kill Switch**: Turn on **Enable daily downtime** with a **Start time** and **End time**, and attach an **App Kill Switch** to lock selected PC apps during downtime or when limits are reached (works in both Parent–Child and Self modes).
- **Lock Windows Device**: Lock the Windows PC remotely from your Android Parent phone.
- **+15 Min / +5 Min Extension & Offline 6-Digit Authenticator Code**: Grant 15 or 5 extra minutes remotely, or unlock temporarily using the **6-digit Authenticator code**—which works **even when the Windows PC is offline** (Authenticator cards are shown across both Windows and Android).
- **Website Rules (Chrome, Edge, Firefox, Brave & Opera) & Install Audit**: Block unsafe websites on Windows browsers using the **Famalth ONE browser extension** (supports **Chrome, Edge, Firefox, Brave, and Opera**). Famalth ONE automatically detects which browsers are installed, checks if the extension is already active, and opens the official extension store right inside your detected browser for easy one-click installation. Also audits newly installed PC programs.
- **Windows Event Logs & Cold-Start Update Check**: View clean Windows event logs, and get alerted automatically on cold startup when a newer version is available with a direct download link (you can turn update checks ON/OFF in settings).
- **Remote Location**: Request the Windows PC's location from the Android Parent phone *(requires **Location services** and **Allow desktop apps to access location** turned ON in Windows Settings)*.
- **Manage Linked Windows Devices**: Set a PC as **Primary Child**, **Unlink from Windows PC**, or **Remove saved link**.

---

## 4. Windows Uninstall Password / PIN Protection (Works Offline Too)

- If someone tries to uninstall or close **Famalth ONE** on Windows without permission, a **Windows Uninstall PIN Dialog** pops up.
- Only someone who knows the **Parent PIN (4–20 characters)** (or temporary 6-digit Authenticator code) can approve the uninstall—and the PIN check works **even when the Windows PC is offline**.

---

## 5. Troubleshooting: "Parent dashboard locked — The Windows service is unavailable"

If you see **"Parent dashboard locked — The Windows service is unavailable"** when opening Famalth ONE on Windows:
1. Wait a few seconds after Windows startup for the background service to start, then click the **Refresh** icon at the top right.
2. If it still appears, restart your Windows PC or re-run the **Famalth ONE** installer as **Administrator** so the background service is registered and running properly.
