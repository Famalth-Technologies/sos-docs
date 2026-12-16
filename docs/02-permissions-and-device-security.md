---
title: "Permissions, Accessibility, Device Admin, and Device Owner Guide"
slug: "permissions-and-device-security"
category: "Getting Started"
order: 2
summary: "Every permission in Famalth ONE explained in simple terms: why it is needed, required vs optional, Battery Optimization, Accessibility, Device Admin, and Device Owner."
---

# Permissions, Accessibility, Device Admin, and Device Owner Guide

Famalth ONE asks for several phone permissions so emergency alerts, location tracking, fall detection, and child protection work reliably even when your phone screen is locked.

---

## Visual Guide: Required vs Optional Permissions

```mermaid
flowchart TD
    P["App Permissions"] --> R["Required for Core Safety & Family Rules"]
    P --> O["Optional (Turn on only if you use these features)"]

    R --> R1["Notifications, Always Location, Phone, SMS"]
    R --> R2["Body Sensors, Physical Activity, Battery Optimization"]
    R --> R3["Camera, Microphone, Display Over Apps, Usage Access"]

    O --> O1["Nearby Devices (for BLE / Famalth Band)"]
    O --> O2["Accessibility Service (for Power-Off Lock & Volume SOS)"]
    O --> O3["Device Admin / Device Owner (for Child Anti-Uninstall)"]
```

---

## 1. Every Permission Explained (Why It Is Needed)

| Permission | Required or Optional | Why Famalth ONE Needs It |
| :--- | :--- | :--- |
| **Notifications** | **Required** | Rings and shows urgent SOS alerts, Safe Zone entry/exit alerts, medicine alarms, and family messages. |
| **Location (Allow All the Time)** | **Required** | Shares live location during SOS emergencies and checks Safe Zones even when the app is closed. |
| **Body Sensors** | **Required** (Phones) | Detects sudden falls and monitors body movement for Fall Detection. |
| **Phone** | **Required** | Places automatic emergency calls to your SOS contacts or local police/ambulance. |
| **Physical Activity** | **Required** | Counts daily steps and detects walking, running, or stillness after a fall. |
| **SMS** | **Required** | Sends emergency SOS text messages with your map location even when mobile internet is slow or off. |
| **Camera** | **Required** | Captures emergency photo/video evidence, scans QR codes to link devices, and scans medicine labels. |
| **Microphone** | **Required** | Records emergency audio clips and powers Live Voice AI and Voice-Activated SOS. |
| **Nearby Devices** | **Optional** | Connects your phone to nearby SOS devices and the **Famalth Band** via Bluetooth. |
| **Battery Optimization (Unrestricted)** | **Required** | Stops Android from putting Famalth ONE to sleep in the background so SOS, Fall Detection, and Child rules never stop working. |
| **Display Over Other Apps** | **Required** | Allows Famalth ONE to show the SOS overlay or the lock screen immediately when a blocked app is opened on a Child phone. |
| **App Usage Access** | **Required** (Family/Child) | Counts daily screen time per app and detects which app is open so daily limits and blocks work accurately. |
| **Accessibility Service** | **Optional** (Recommended in Child Mode) | Enables **Power-Off Lock** (stops turning off the phone without Parent PIN) and **Volume-Button SOS**. *Note: Some banking or payment apps ask you to turn Accessibility off while paying.* |

### How to Manage Permissions Anytime
- Open **Profile / Settings** -> **Manage Permissions** (or tap any setup banner on the Home screen).
- Tap any **Not Granted** item to open Android Settings and turn it on.

---

## 2. Why App Lock, Device Admin, and Device Owner Are Needed

### App Lock (4-Digit PIN + Biometrics)
- **Why needed**: Locks Famalth ONE so no one else can read your health records, delete emergency contacts, or turn off tracking.
- **Benefit**: Gives you peace of mind if someone picks up your phone.

### Device Admin (Required for Child Uninstall & Install Protection)
- **Why needed**: On Android, normal apps can be uninstalled in 2 taps. Turning on **Device Admin** tells Android that Famalth ONE is a protected supervision app.
- **Benefits**:
  1. Stops a child from uninstalling Famalth ONE without the Parent PIN.
  2. Enables **App Installation Block / Install Approval** so newly installed apps cannot be used until approved by a parent.

### Device Owner (Optional OS-Level Setup for Dedicated Child Phones)
- **What it is**: Android's highest OS-level lock. While **Device Admin** gives app-level protection, **Device Owner** adds system-wide install and uninstall locking.
- **How it works**: Device Owner cannot be turned on from a normal in-app switch on an already-set-up phone—it must be provisioned by an admin on a fresh or factory-reset Android phone before adding personal Google accounts. Once provisioned, Famalth ONE detects it automatically and enables system-wide protection.
