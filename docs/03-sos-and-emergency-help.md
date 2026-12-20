---
title: "SOS, Emergency Settings, Voice Alert, Recording, and Safety Check"
slug: "sos-and-emergency-help"
category: "Safety and SOS"
order: 3
summary: "Complete 0-to-100 guide to every SOS toggle, Emergency Contacts, Local Emergency numbers, Voice Alert keywords, Flashlight, Siren, Recording, BLE SOS, Fake Call, and Safety Check."
---

# SOS, Emergency Settings, Voice Alert, Recording, and Safety Check

This guide explains every single button, toggle, and safety tool in the **SOS & Emergency** system so you know exactly how to set it up and use it in a crisis.

---

## Visual Guide: How Every SOS Trigger Works

```mermaid
flowchart TD
    T1["SOS Button or Home Widget"] --> C["SOS Countdown Screen"]
    T2["Voice Alert Keyword"] --> C
    T3["Fall Detection (No Reply)"] --> C
    T4["Safety Check Timer Expired"] --> C
    T5["Offline BLE SOS"] --> C

    C -->|"Tap Cancel"| X["Cancelled Safely"]
    C -->|"Timer Ends"| A["SOS Core Services Fire"]

    A --> A1["Emergency Calls & SMS (up to Max Contacts)"]
    A --> A2["Live Location Sharing"]
    A --> A3["Siren & Flashlight Auto-Blink"]
    A --> A4["Foreground / Background Audio & Video Recording"]
    A --> A5["BLE SOS Broadcast to Nearby Devices"]
```

---

## 1. Emergency Contacts & Local Emergency Services

### Adding Direct Emergency Contacts (and Why It Matters)
1. Open **Self Safety** -> **Manage Contacts**.
2. Tap **Add Contact**, pick from your phonebook or type the number, and save.
3. **Benefits**: During an emergency, Famalth ONE automatically texts your exact GPS map link and calls your contacts—even if you cannot speak or unlock your phone.
4. **Direct Emergency Contacts Action**: From the dashboard, you can tap a contact card to call or send a direct alert immediately.

### Adding Local Emergency Services Contact
1. Open **Local Emergency** (or **Emergency Contacts**).
2. Add the local emergency numbers you want to keep handy (such as local Police, Ambulance, Fire, society security, or family doctor)—they are **not** loaded automatically, so you can save the exact numbers for your area.

### Set Max Contacts to Alert
- In **Emergency Settings**, choose the **Maximum Contacts to Alert** (for example, top 3 or top 5 contacts) so SMS and call alerts go out cleanly without carrier delays.

---

## 2. Every Toggle in Emergency Settings Explained

Open **Self Safety** -> **Emergency Settings** (or **Manage Features**) to control each switch:

| Setting / Toggle | What It Does | When to Use It |
| :--- | :--- | :--- |
| **Allow Calls in Emergency** | Automatically dials your primary emergency contact when SOS triggers. | Keep **ON** for fastest voice contact. |
| **Allow SMS in Emergency** | Sends an automated SOS SMS with your live location link. *(Cannot be turned off while Live Location is active; at least one of Call or SMS must stay ON).* | Keep **ON**—works even with weak internet. |
| **Share Live Location in Emergency** | Continuously streams your moving GPS location to contacts during an SOS. | Keep **ON** so rescuers can follow you if you are moving. |
| **Allow One-Way Location Sharing** | Lets linked parents or trusted receivers view your location without needing to share theirs back. | Automatically **ON** in Child Mode. |
| **Silent Mode Alert** | Sends all SOS calls, SMS, and location silently **without** playing the loud siren or flashing lights. | Turn **ON** if making noise would put you in more danger. |
| **Enable Siren in Emergency** | Plays a loud piercing alarm sound from your phone speaker. | Great for scaring off attackers or helping rescuers find you. |
| **Enable Flashlight in Emergency (Auto Blink)** | Automatically blinks your phone's rear flashlight in an SOS pattern. | Essential at night or in dark places. |
| **Recording in Emergency (Audio & Video)** | Automatically records **Audio** and **Video** (both **Foreground** and **Background** camera recording). *Note: Background SOS video/audio recording is designed to work reliably when triggered via SOS / SOS Widget.* | Keep **ON** to capture evidence automatically. |
| **Safe Zone Alert** | Sends alerts when you or a family member enter/leave saved Safe Zones. *(Requires at least one linked member token).* | Keep **ON** for family arrival/departure updates. |
| **Send SOS Alert by BLE** | Broadcasts an offline SOS signal via Bluetooth Low Energy to nearby Famalth devices. | Helpful in basements, crowds, or areas with no mobile signal. |
| **Receive SOS Alert by BLE** | Listens for nearby offline Bluetooth SOS broadcasts from other Famalth users. | Keep **ON** to help nearby family or community members. |
| **Block Tracking Temporarily (1 Hour)** | Pauses sharing your location for 1 hour when you need temporary privacy. | Use when you want a 1-hour privacy break (in Self/Parent mode). |

---

## 3. SOS Security, SOS Widget & Core Services

- **What is SOS Security?**
  It is the always-ready protection layer (**SOS Core Services**) running quietly in the background so SOS triggers, Fall Detection, and Safety Check work even if you swipe the app closed.
- **How to Activate the SOS Widget**:
  1. Long-press an empty space on your Android home screen.
  2. Tap **Widgets** -> find **Famalth ONE / Famalth SOS**.
  3. Drag the **SOS Widget** onto your home screen.
  4. Now, tapping that widget launches SOS immediately—even without opening the full app first.

---

## 4. Voice Alert, Fake Call, and Safety Check Timer

### Voice Alert (Trigger SOS by Speaking Keywords)
1. Open **Tools** -> **Voice Activated SOS**.
2. Turn it **ON** and set or review your emergency **trigger keywords** (for example, *"Help me"*).
3. When listening is active, saying your keyword triggers the SOS countdown hands-free.

### Safety Check Timer (Dead-Man's Switch)
1. Open **Safety Check**.
2. Pick a timer (e.g., 15, 30, or 60 minutes) and tap **Start**.
3. When time runs out, the phone rings and asks **"Are you safe?"**.
4. Tap **I'm Safe** to cancel. If you do not respond, an automatic SOS alert goes out.

### Power-Button Screen Toggle SOS
- Press your power button to turn your phone screen on/off **3 times within 2 seconds** to trigger SOS discreetly without unlocking your phone.

### Android Auto (Car Display)
- When connected to **Android Auto**, open the **Famalth ONE** companion on your car display for safe, quick SOS access while driving.

### Fake Call
- Open **Fake Call**, pick a caller name and delay, and your phone will ring like a real incoming call so you can safely leave an uncomfortable situation.
