# 🎛️ Companion Module Guide

Complete guide to using TimeCast Pro with Bitfocus Companion and Stream Deck.

---

## 📖 Overview

The **TimeCast Pro Companion Module** allows you to control TimeCast Pro using:
- 🎚️ **Elgato Stream Deck** - Physical button controller
- 🖥️ **Bitfocus Companion** - Control software for production
- 📱 **Companion Web Interface** - Browser-based control

### Key Features

✅ **Timer control** - Start, Pause, Reset, ±1/5/10 minutes, Next Event
✅ **Messages** - Load one of 6 saved messages and show/hide it
✅ **Questions & Quiz** - Open/close acceptance
✅ **Status on the buttons** - time, markers, messages, speaker photos
✅ **Visual feedback** - button colours change with the timer state
✅ **Ready-made presets** - drag and drop onto the Stream Deck

---

## 🚀 Quick Setup

### Step 1: Install Bitfocus Companion

**Download:**
1. Visit: [Bitfocus Companion](https://bitfocus.io/companion)
2. Download latest version for Windows
3. Install (default settings)

**Supported Version:**
- Companion v3.0 or newer required
- TimeCast Pro module: the version that comes with your TimeCast Pro — shown next to the
  **Download Module** button (for example `timecast-pro-companion-1.3.103.tgz`)

### Step 2: Download and install the TimeCast Pro module

⚠️ The TimeCast Pro module is **not** in Bitfocus Companion's built-in module list — searching
for "TimeCast Pro" inside Companion will not find it. It is downloaded **from TimeCast Pro itself**.

**Download (in TimeCast Pro):**
1. **⚙️ Settings → Companion** tab
2. Click **Download Module** — you get a `.tgz` file (e.g. `timecast-pro-companion-1.3.103.tgz`)
3. The **Installation Guide** button next to it shows the same steps inside the app

**Companion on another computer?** Open this address in a browser on that computer to download
the module there: `http://<TimeCast-IP>:3000/api/companion/download-module`

**Install (in Companion):**
1. Open **Bitfocus Companion**
2. Go to the **Modules** tab → **Import module package** (the yellow button — not "Import offline module bundle", which is for Bitfocus' own module bundles)
3. Select the `.tgz` file
4. The module installs automatically
5. Add buttons from **TimeCast Pro**

💡 When you update TimeCast Pro, download the module again from the same place — each TimeCast
Pro version ships with the matching module.

### Step 3: Configure Connection

**In Companion:**
1. **Connections** tab → Click **TimeCast Pro** connection
2. **Configure:**
   - **TimeCast Pro Host:** `127.0.0.1` (same computer) or the TimeCast computer's IP
   - **Port:** `3000` (default — if another program uses it, TimeCast Pro takes the next free port up to `3009`, tells you at startup, and shows it in **Help → System Status**)
   - Click **"Save"**

**Status:**
- 🟢 **Green:** Connected to TimeCast Pro
- 🔴 **Red:** Connection failed

**Troubleshooting:**
- Ensure TimeCast Pro is running
- Check IP address is correct
- On another computer: Windows Firewall on the TimeCast computer must allow TimeCast Pro: click **Allow** in the Windows prompt when it starts ([details](Troubleshooting#problem-phones-or-other-computers-cannot-connect))

---

## 🎮 Actions

Everything below comes from the module itself (Companion → Buttons → add action → TimeCast Pro).

### Timer

| Action | What it does |
|---|---|
| **Start Timer** | Starts the countdown |
| **Pause Timer** | Pauses the countdown |
| **Toggle Play/Pause** | One button for start and pause |
| **Reset Timer** | **Stops** the timer and puts it back to the full time of the current marker |
| **Add 1 / 5 / 10 Minutes** | Adds time |
| **Remove 1 / 5 / 10 Minutes** | Takes time away |
| **Next Event (Jump to Next Marker)** | Moves to the next marker of the timeline |

ℹ️ There is **no "Stop"** and **no "Previous Event"** action.

### Messages to the speaker

| Action | What it does |
|---|---|
| **Load Saved Message 1 … 6** | Loads one of the 6 saved messages |
| **Toggle Message** | Shows / hides the loaded message on the timer screen |

### Markers, display and alerts

| Action | What it does |
|---|---|
| **Flash Screen** | Flashes the timer screen — and the Yeelight bulbs, if used (3 times, brightness only) |
| **HDMI Toggle** | Opens / closes the HDMI timer on the second screen |

### Questions and quiz

| Action | What it does |
|---|---|
| **Toggle Questions Acceptance** | Opens / closes the audience questions |
| **Toggle Quiz Acceptance** | Opens / closes quiz voting |

ℹ️ Individual questions are approved or denied in the TimeCast Pro questions screen — there are
no per-question actions in Companion.

---

## 📊 Feedbacks

Feedbacks change a button's look depending on the state of TimeCast Pro.

| Group | Feedbacks |
|---|---|
| **Timer** | Timer Running · Timer Paused (Not Running) · Timer in Warning Period (Orange) · Timer in Overtime (Negative) |
| **Connection** | TimeCast Connected (Online) |
| **Messages** | Message 1…6 Loaded (Preview) · Message 1…6 On Air (Program) · Message Visible (On Air) |
| **Markers** | Marker 1…6 Armed (Yellow – Next Event) · Any Marker Armed · Marker Locked (Green – Start pressed) |
| **Reset / Start button state** | Reset is SET ACTIVE · Reset is SET ACTIVE (grayed) · Reset Disabled · Reset is GO TO ACTIVE · Pause Disabled · Start Disabled · Start Button Waiting (pulse after SET ACTIVE) |
| **Locks** | Time Plus / Time Minus Disabled (Quiz Active) · Question on Screen (controls locked) · Restart Grayed (question/quiz in auto mode) |
| **Questions** | Questions Accepted (Green) · Questions Denied (Red) · Questions Request Notification (Yellow) · Questions Denial Pending (Orange) |
| **Quiz** | Quiz Accepted (Green) · Quiz Denied (Red) · Quiz Request Notification (Yellow) · Quiz Denial Pending (Orange) |
| **Speaker photos** | Armed Speaker Photo · Active Speaker Photo (the speaker's photo on the button) |

The "Request!" notification appears when someone in the audience tries to send a question or a
vote while acceptance is closed.

---

## 📈 Variables

Use them in button text as `$(timecast:variable_name)` — `timecast` is the connection's label;
if you renamed the connection, use your label instead.

| Group | Variables |
|---|---|
| **Timer** | `timer_hours` · `timer_minutes` · `timer_seconds` · `timer_status` · `timer_bg_color` |
| **Connection** | `connected` · `connection_icon` |
| **Messages** | `saved_message_1` … `saved_message_6` · `current_message` · `message_visible` |
| **Markers** | `event_marker_1` … `event_marker_6` (titles) · `marker_1_display` … `marker_6_display` |
| **Armed / active marker** | `armed_marker_title` · `armed_marker_time` · `active_marker_title` · `active_marker_time` · `marker_armed` · `marker_locked` · `armed_different` |
| **Button state** | `reset_button_mode` (reset / set_active / set_active_disabled / go_to_active) · `start_pause_enabled` · `question_display_active` |
| **Questions** | `questions_total` · `questions_answered` · `questions_remaining` · `questions_acceptance_status` · `questions_denial_pending` |
| **Quiz** | `quiz_total` · `quiz_pending` · `quiz_completed` · `quiz_remaining` · `quiz_acceptance_status` · `quiz_denial_pending` · `quiz_is_active` |

Example — a button showing the remaining time:
`$(timecast:timer_minutes):$(timecast:timer_seconds)`

---

## 🎨 Ready-made presets

The quickest way to build a page: **Companion → Buttons → Presets → TimeCast Pro**, then drag a
preset onto a button. It comes with icon, colours and feedbacks already set.

Presets include: Toggle Start/Pause · Pause Timer · Reset Timer · Full Timer (HH:MM:SS) · Timer
Hours / Minutes / Seconds · Add / Remove 1, 5, 10 Minutes · Load Message 1–6 · Toggle Message
Visibility · Flash Screen · HDMI Toggle · Marker 1–6 titles (display) · Armed Marker · Active Marker ·
Armed / Active Speaker Photo · TimeCast Connection Status · Total Questions · Got Answer · Total
Remain · Toggle Questions Acceptance · Toggle Quiz Acceptance · Total Quizzes · Quizzes Remaining ·
Next Event.

---

## 🌐 Companion on another computer

In the connection settings, set **TimeCast Pro Host** to the IP of the TimeCast computer (for
example `192.168.1.50`) and **Port** to `3000`. Both computers must be on the same network, and
Windows Firewall on the TimeCast computer must allow TimeCast Pro: click **Allow** in the Windows prompt when it starts ([details](Troubleshooting#problem-phones-or-other-computers-cannot-connect)).

---

## ❌ Troubleshooting

### Connection shows red / Offline

- TimeCast Pro must be running.
- Check **Host** and **Port** in the connection settings (`127.0.0.1` / `3000` on the same computer).
- On another computer: same network, and Windows Firewall on the TimeCast computer must allow TimeCast Pro: click **Allow** in the Windows prompt when it starts ([details](Troubleshooting#problem-phones-or-other-computers-cannot-connect)).
  Test it by opening `http://<TimeCast-IP>:3000` in a browser on the Companion computer; if it does not
  open, check **Help → System Status** on the TimeCast computer.

### Buttons or variables do not update, or an action is missing

The installed module is probably older than your TimeCast Pro:
1. TimeCast Pro → **⚙️ Settings → Companion** → **Download Module**
2. Companion → **Modules** tab → **Import module package** → select the new `.tgz`
3. Restart Companion

---

## 📞 Support

- **[Troubleshooting Guide](Troubleshooting)**
- **[FAQ](FAQ)**
- **Email:** support@timecast.eu
