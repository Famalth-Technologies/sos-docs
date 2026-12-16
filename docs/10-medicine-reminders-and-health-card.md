---
title: "Medicine Reminders, Inventory, Caregiver Alerts, and Emergency Health QR"
slug: "medicine-reminders-and-health-card"
category: "Health and Wellness"
order: 10
summary: "How Medicine Tracker works: notifications, inventory/stock updates, Take/Skip/Snooze meanings, Caregiver Alerts, Health Info benefits, and Emergency QR fields."
---

# Medicine Reminders, Inventory, Caregiver Alerts, and Emergency Health QR

Famalth ONE makes sure you take every dose on time, warns you before pills run out, alerts caregivers if a dose is missed, and gives first responders an instant **Emergency Health QR Card**.

---

## Visual Guide: Take, Skip, Snooze & Inventory Update

```mermaid
flowchart TD
    A["Medicine Alarm Rings"] --> B{"Choose Action"}
    B -->|"Take"| C["Marked Taken + Pill Stock Counts Down Automatically"]
    B -->|"Snooze"| D["Reminds You Again After Few Minutes"]
    B -->|"Skip"| E["Marked Skipped (No Stock Deducted)"]
    C --> F{"Stock Running Low?"}
    F -->|"Yes"| G["Low-Stock Refill Alert"]
    B -->|"No Response / Missed"| H["Caregiver / Parent Alert Sent"]
```

---

## 1. How Medicine Tracking & Inventory Work

1. Open **My Medications** and tap **Add medicine**.
2. Tap **Scan** to read a medicine strip with your camera, or type the **Name**, **Form** (Pill, Syrup, etc.), **Dose**, **Reminder Times**, and **Current Stock**.
3. **What Each Button Means (Works Offline & Dismisses Immediately)**:
   - **Take**: Confirms you took the medicine, automatically subtracts that dose from your remaining stock (**Inventory Update**), and works reliably even offline.
   - **Snooze**: Delays the alarm briefly so it rings again in a few minutes if you are busy.
   - **Skip**: Marks this dose as skipped for today without subtracting from your pill stock.
   - Each medicine alarm has its own separate notification so multiple reminders never overwrite each other, and tapping any button closes the notification right away.
4. **Low-Stock Refill Alerts**: Before your pills finish, Famalth ONE reminds you to buy a refill and keeps a **Refill History**.
5. **Caregiver Alerts**: If an important dose is missed or ignored, your linked Parent or caregiver receives an alert so they can check on you.
6. **PDF Report**: Export your medicine schedule and history as a PDF for your doctor.

---

## 2. Health Info & Emergency QR Card (Benefits & Setup)

### Why Set Up Health Info?
In an accident or fainting emergency, doctors and helpers need your medical facts immediately—even if you cannot speak.

### Fields to Fill In
1. Open **Self Safety** -> **Health Info**.
2. Fill in these important fields:
   - **Full Name & Age / Date of Birth**
   - **Blood Group** (e.g., O+, A-, AB+)
   - **Allergies** (food or medicine allergies, e.g., Penicillin)
   - **Medical Conditions** (e.g., Diabetes, Asthma, Heart condition)
   - **Current Medications**
   - **Emergency Contact Name & Number**
3. Tap **Emergency QR** to generate your scannable QR card. Save or print it so anyone can scan it with a normal phone camera in an emergency.
