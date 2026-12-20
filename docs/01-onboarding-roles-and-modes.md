---
title: "Getting Started, Owner Setup, Profile, and Themes"
slug: "getting-started-owner-setup"
category: "Getting Started"
order: 1
summary: "Complete 0-to-100 setup for Android and Windows, handling Windows Unverified Publisher, choosing your mode, Owner App setup, Profile, Themes, and Updates."
---

# Getting Started, Owner Setup, Profile, and Themes

Welcome to **Famalth ONE**. This guide takes you from zero to a fully working setup on Android and Windows—even if you have never used a safety or parental control app before.

---

## Visual Guide: Choosing Your Mode

```mermaid
flowchart TD
    A["Open Famalth ONE"] --> B{"Who is using this device?"}
    B -->|"Parent or Family Owner"| C["Parent Mode (Owner)"]
    B -->|"Child or Dependent"| D["Child Mode"]
    B -->|"Individual Adult (Solo)"| E["Self Mode"]

    C --> C1["Manage multiple Android phones and Windows PCs"]
    D --> D1["Protected by Parent rules, limits, and SOS"]
    E --> E1["Personal SOS, Health, Medicine, Privacy, and AI"]
```

---

## Supported Devices

| Device / Platform | Minimum Requirement | Supported Modes |
| :--- | :--- | :--- |
| **Android Phones** | Android 7.0 or newer (64-bit) | Parent, Child, Self |
| **Android Tablets** | Android 7.0 or newer (64-bit) | Parent, Child, Self (Adaptive Tablet layout) |
| **Chromebooks (ChromeOS)** | ChromeOS with Android app support | Parent, Child, Self (Adaptive ChromeOS layout) |
| **Android XR** | Android XR devices | Parent, Child, Self (Adaptive XR layout) |
| **Android Auto** | Compatible car display + Android phone | In-car SOS Companion |
| **Windows PCs & Laptops** | Windows 10 / 11 (64-bit) | Linked Child PC or Standalone Local Controls |

---

## 1. Installing on Android vs Windows

### On Android (Phones, Tablets, ChromeOS & XR)
1. Install **Famalth ONE** on your Android phone, **Tablet, ChromeOS, or XR** device (the layout adapts automatically to your screen size).
2. Open the app and read the short welcome cards.
3. Choose **Parent Device**, **Child Device**, or **Self Mode**.

### On Windows (Handling "Windows Protected Your PC / Unverified Publisher")
When you run the Famalth ONE installer on Windows for the first time, Windows Defender SmartScreen may show a blue popup saying **"Windows protected your PC"** or **"Unknown / Unverified Publisher"**. This happens for newly published desktop installers before Microsoft builds reputation history.

To install safely:
1. On the blue **"Windows protected your PC"** popup, click **More info** (underlined text on the left).
2. Review the app name (**Famalth ONE**) and click **Run anyway**.
3. If Windows User Account Control (UAC) asks *"Do you want to allow this app to make changes to your device?"*, click **Yes**.
4. Follow the installer steps until **Famalth ONE** opens.

---

## 2. Setting Up the Owner (Parent) App From Scratch

Follow these 5 steps on the main Owner/Parent Android phone:

```mermaid
flowchart LR
    S1["1. Pick Parent Mode"] --> S2["2. Grant Permissions"] --> S3["3. Set Owner PIN (4-20 chars)"] --> S4["4. Add Emergency Contacts"] --> S5["5. Link Child Devices"]
```

1. **Choose Parent Mode**: On first launch, tap **Parent Device** and set your **Parent PIN (4–20 characters)** right away when prompted.
2. **Grant Core Permissions**: Allow Notifications, Always Location, Phone, SMS, Body Sensors, and Physical Activity when prompted.
3. **Manage Your Owner PIN & Biometrics**:
   - Open **Profile** -> **App Lock / Security** anytime to update your **4–20 character PIN**.
   - Optionally turn on **Fingerprint / Face Unlock**.
4. **Add Emergency Contacts**:
   - Open **Self Safety** -> **Manage Contacts** and add trusted family members or friends.
5. **Link Child Phones or Windows PCs**:
   - On **Home**, tap **Add Device** / **Link Child Device** (you can also share the **Famalth ONE download link** right from the linking screen) and scan the QR code (or type the short device code) from each child's Android phone or Windows PC.
   - Once a child device is linked, your **built-in Authenticator** card automatically appears on the **Profile** tab (no external authenticator app or key saving is needed; it only shows when a child is linked).

---

## 3. Profile, Appearance, Mode Switching, and Updates

### Profile Info and Profile Picture
1. Open the **Profile** tab.
2. Tap your profile card to update your **Name**, **Phone**, or **Details**.
3. Tap the **Profile Photo** circle to pick or take a photo. Parents can also set or update a linked child's profile photo so it shows clearly on the family map.

### Theme: Dark, Light, and Custom Colors
1. Open **Profile** -> **Settings** -> **Theme / Appearance**.
2. Choose **Light Mode**, **Dark Mode**, or **System Default**.
3. Pick **Default Theme Color** or choose a **Custom Theme Color** to personalize the app look.

### Switching Modes Later (Parent, Child, Self)
1. Open **Profile** -> **Switch app mode**.
2. If a PIN is set, enter your **Parent PIN (4–20 characters)** first (this stops children from switching out of Child Mode).
3. Select **Parent Mode**, **Child Mode**, or **Self Mode**.

### App Updates
- Open **Profile** -> **App Update / What's New** to check for the latest version and see new features added to Famalth ONE.
