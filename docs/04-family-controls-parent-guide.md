---
title: "Parent Mode Complete Guide (Android, Windows, Kill Switch, Bedtime)"
slug: "family-controls-parent-guide"
category: "Family Protection"
order: 4
summary: "Complete 0-to-100 guide for Parents: linking multiple Android & Windows devices, Kill Switch, Bedtime, App Limits, 15-min extension, Authenticator temp code, Essential Apps, and Child Health/DNS."
---

# Parent Mode Complete Guide

As a **Parent**, your Android phone is the command center for your entire family. From one screen, you can link **multiple Android child phones** and **multiple Windows PCs**, check their locations and health, and control screen time, apps, bedtime, and websites.

---

## Visual Guide: Parent Control Center

```mermaid
flowchart TD
    P["Parent Phone (Owner)"] --> M["Switch Between Any Linked Device"]
    M --> A1["Child Android Phone 1"]
    M --> A2["Child Android Phone 2"]
    M --> W1["Child Windows PC 1"]
    M --> W2["Child Windows PC 2"]

    P --> C1["Lock Phone / Pause Apps"]
    P --> C2["Daily Screen Time & Bedtime"]
    P --> C3["App Limits & Kill Switch"]
    P --> C4["Safe Zones, Health, Medicine & DNS"]
```

---

## 1. Linking Multiple Child Phones & Windows PCs

1. On your **Parent Phone**, open **Home** -> tap **Add Device** (or **Link Child Device**). You can also view and share **Famalth ONE download links** for Android and Windows directly from the linking screen.
2. Scan the QR code shown on:
   - An **Android Child Phone** (*Profile -> Link to Parent*), **or**
   - A **Windows PC** (*Pair with Parent*).
3. Repeat this for as many Android phones and Windows PCs as you have in your family. Each device keeps its own separate rules, charts, and device-specific reports.
4. **Parent PIN Required & Device Unlink**: Linking or unlinking devices (via **Unlink** / **Remove saved link** options) and changing security locks always require your **Parent PIN (4–20 characters)**. All parent-child relay commands use **end-to-end encryption**.
5. **Sync Parent PIN to Child**: When a child links (or if you change your Parent PIN), tap **Push / Sync Parent PIN** so the child's phone accepts your PIN even offline.

---

## 2. Quick Device Actions (Lock, Pause, +15m / +5m, Location)

Select any child device on your **Parent Home** tab:

- **Lock Child Phone**: Immediately locks the entire phone screen until you unlock it or enter your Parent PIN.
- **Pause Apps**: Blocks distracting apps (games, social media, YouTube) immediately for study or dinner time.
  - **User-Configurable Essential Apps**: During Pause Mode and Bedtime, essential apps stay accessible so your child can always reach you or use must-have tools. By default, **Phone Calls, Messages, Contacts** (and WhatsApp on Windows) are Essential—and you can **mark or unmark any eligible app as Essential** right from App Controls / Category Control on both Android and Windows. **Settings, File Manager (off by default), and Camera** also stay accessible.
- **Temporary Unlock (+15 min / +5 min)**: Need to give your child a short break? Grant a **15-minute** or **5-minute** unlock window without changing their permanent daily limit.
- **Request Child Location on Demand**: Tap **Locate / Request Location** to fetch the child's fresh GPS position right away.

---

## 3. Whole-Device Screen Time, Bedtime, App Limits, and Blocked App Matrix

### Set Whole-Device Screen Time, Top 5 Category Usage & Status
- Tap **Set Screen Time** or **Update screen time** to set a **whole-device daily screen-time limit**.
- View **Top 5 Category Usage** (**Games**, **Social**, **Media**, **Communication**, and **Other**) with progress bars across both Android and Windows—use **Category and Windows filter chips** to narrow down apps, tap any category to open **Category Control**, and use the action button on app cards to toggle rules, Kill Switch, or Essential status with **realtime refresh** alongside live **Online/Offline status**.
- View **Top App Uses**, **Hourly Screen-Time Charts**, **30-Day Usage History**, and tap the **Report** icon in the top bar for **device-specific reports**.
- Open **Blocked App Matrix / App Rules** to see every installed app and set:
  - **Always Block**
  - **Daily Time Limit** (e.g., 30 minutes per day)
  - **Allowed Time Zone / Hours** (e.g., only between 4:00 PM and 6:00 PM)

### How Bedtime Works (and Its Benefits)
1. Open **Bedtime** for the selected child (Android or Windows).
2. Turn Bedtime **ON** and pick **Start Time** and **End Time** (for example, 9:30 PM to 6:30 AM).
3. **Benefits**: Automatically locks non-essential apps during sleep and study hours so children rest well without late-night scrolling, while still allowing emergency calls and SOS.

---

## 4. How the App Kill Switch Works (For App Blocking)

The **Kill Switch** is strictly for **blocking selected apps** on Android and Windows child devices. Unlike normal app limits, a Kill Switch cannot be bypassed on the child device even with the PIN while active.

You can configure it in two ways:
- **Activate now (Lock until midnight)**: Immediately locks the selected app until local midnight.
- **Activate automatically** based on the rules already set on the device:

| Kill Switch Trigger | What Happens |
| :--- | :--- |
| **1. Outside the app's allowed hours** | Selected apps lock while outside their allowed window, and auto-unlock when the window starts again. |
| **2. During device bedtime** | Selected apps lock during Bedtime, and auto-unlock when Bedtime ends. |
| **3. When the app's daily limit is reached** | Once the app's daily minutes run out, it locks until local midnight. |
| **4. When the device's daily screen-time limit is reached** | Once the whole device's daily limit is reached, selected apps lock until local midnight. |

*Safety Guard: Apps marked as **Essential** (which you can customize per app), Famalth ONE itself, and system launchers cannot be added to a Kill Switch so emergency and must-have communication stays open.*

---

## 5. Built-In Authenticator Temporary Code & Forgot PIN Recovery

- **Built-In 6-Digit Temporary Code (Shown Only When a Child Is Linked)**:
  Famalth ONE includes a **built-in Authenticator**—you do **not** need any external authenticator app or to save any key. The **Authenticator Code** card automatically appears in your **Parent Profile** once at least one Child device (Android or Windows) is linked (it stays hidden when no child is linked).
  If you are away from your child and they need temporary access without you giving away your permanent Parent PIN, open **Authenticator Code** in your Parent Profile and read them the **6-digit temporary code** (it refreshes every 30 seconds). They can enter it on their **Android phone or Windows PC—even offline**—and it expires right after.
- **Forgot Parent PIN Recovery (With Automatic Child Sync)**:
  If you forget your Parent PIN in **Parent Mode**, tap **Forgot PIN** on the PIN screen to recover and set a new PIN. Your newly reset Parent PIN **automatically syncs to your linked child devices**.

---

## 6. Security Locks, Child Health, Medicine, Travel Alerts, and DNS Reports

- **Security Locks**: Turn on **Uninstall Protection** (protects Famalth ONE and Play Store across OEM installers without false prompts on other apps), **Power-Off Lock**, **Location Lock**, and **Install Approval** (with a toggle for Settings/File Manager protection).
- **Draw, Rename & Delete Safe Zones for Child**: Create Home/School zones, rename or delete them anytime, and get instant entry/exit alerts (synced both ways between Parent and Child).
- **Child Alerts, Event Logs & Unified Notifications Feed**: Linked parents automatically receive **SOS**, **Medicine**, **Safe Zone**, and **Travel Info** alerts from their child inside a **unified notifications feed** with clean Parent and Windows event logs.
- **Check DNS Summary & Reports**: See which websites your child visited or tried to open when blocked, and manage **Website Rules**.
