# 🗳️ Quiz / Poll System Guide

Complete guide to running live audience polls with TimeCast Pro.

---

## 📖 Overview

The **Quiz / Poll System** lets you run real-time multiple-choice polls during your event. Audience members vote by scanning a QR code or visiting a URL, and results are displayed live on screen.

### Key Features

✅ **Live Multiple-Choice Polls** - Create questions with up to 4+ answer options
✅ **QR Code Voting** - Audience votes from any smartphone (local or remote)
✅ **Live Results Display** - Animated bar charts update in real-time
✅ **Auto-Timer with +/- Controls** - Adjust poll duration on the fly
✅ **Google Sheets Import** - Load quiz questions from a spreadsheet
✅ **Accept/Deny Toggle** - Control when voting is open
✅ **Mode Isolation** - Quiz mode cleanly separates from conference timer (Mode C)
✅ **Remote QR Voting** - Internet-based voting relay via timecast.eu (available during trial & with Pro license)

---

## 🚀 Quick Setup

### Step 1: Open Quiz Admin

1. Open **TimeCast Pro**
2. From the main menu, open the **Quiz Admin** panel

### Step 2: Create a Quiz Question

**Option A: Manual Entry**
1. Type your question in the question field
2. Add answer options (A, B, C, D...)
3. Click **"Add Question"**

**Option B: Import from Google Sheets**
1. Start from the quiz template (make a copy of it) — the labels are in **column A**
   (Question, Type, Option A–G, Correct, Time Limit, Points, Image URL) and **each column
   is one quiz**
2. Google Sheets → **Share** → **Anyone with the link** → **Viewer**, and copy the sheet's
   **normal link** (`.../spreadsheets/d/<long ID>/edit...`) — a "Publish to web" link does
   **not** work
3. Quiz Admin → **"Import from Google Sheets"** → paste the link

### Step 3: Choose Voting Mode

**Local Mode (no license required):**
```
http://[YOUR-IP]:3000/quiz
```
- Audience must be on the same WiFi/LAN

**Remote QR Mode (available during trial or with Pro license):**
- Click **"🌐 Remote Voting QR"**
- Click **"Generate New QR"**
- Display the QR on screen

### Step 4: Start the Poll

1. Select the question you want to run
2. Set the timer duration (e.g., 60 seconds)
3. Click **"Quizzes Accepted"** toggle (turns green)
4. Timer starts → audience can vote
5. Results appear live in **quiz-results** overlay

---

## 🖥️ Results Display

Open the **Quiz Results** page to show live results:

```
http://localhost:3000/quiz-results
```

**Features:**
- Animated bar chart showing vote percentages
- Live updates as votes come in
- Countdown timer visible to audience
- Clean, projection-ready design

**In vMix / OBS:**
- Add as Browser Source: `http://localhost:3000/quiz-results`
- Recommended resolution: 1920×1080

---

## ⏱️ Timer Controls

During an active quiz, the timer can be adjusted without stopping the poll:

| Button | Action |
|--------|--------|
| **▶️ Start** | Begin countdown |
| **⏸️ Pause** | Freeze timer (voting continues) |
| **🔄 Reset** | Restart timer to original duration |
| **➕ (+1 min)** | Add 1 minute to remaining time |
| **➖ (-1 min)** | Remove 1 minute from remaining time |

**Note:** The +/- adjustments are reflected in real-time on the quiz-results page and in Bitfocus Companion.

---

## 🌐 Remote Voting via QR Code

### How it Works

During the **30-day trial** or with a **Pro license**, voting is relayed through **timecast.eu** so anyone with internet access can participate:

1. Click **"Generate New QR"** in Quiz Admin
2. A unique **Session Code** is created (e.g., `ZCYAHREW`)
3. Audience visits: `timecast.eu/vote/ZCYAHREW`
4. Votes are relayed to your TimeCast Pro in real-time

### Session Rules

- Sessions are valid for **7 days**
- Generating a new QR **invalidates** the previous one
- Sessions survive app restarts — no need to regenerate
- Expiry countdown shown in admin: "Expires 3d 8h 12m"

### Without Trial or License (Core Mode)

If the app is in Core Mode (post-trial, no license):
- Remote QR mode is automatically disabled
- System falls back to **local network mode**
- Local URL is shown instead of QR code

---

## 🎛️ Mode Isolation (Mode C)

When **Quizzes Accepted** is active, TimeCast Pro enters **Quiz Mode (Mode C)**:

- ⛔ **Timer controls locked** (Play/Pause, Reset, Next Event grayed out)
- ⛔ **No active marker** shown on the conference timeline
- ✅ **Markers can be freely edited** — won't affect the admin preview during the poll
- ✅ **Questions mode (Mode B) is automatically disabled** — only one mode at a time

When the poll ends (Quizzes Denied):
- Conference timer controls are restored
- Previously active marker is restored
- Application returns to Mode A (normal operation)

---

## 📊 Best Practices

**Before the event:**
- ✅ Test full voting flow (submit test vote, verify results appear)
- ✅ Pre-load all quiz questions
- ✅ Set up quiz-results as a browser source in vMix/OBS
- ✅ Verify QR code works on a mobile device

**During the event:**
- ✅ Display QR code on screen 30 seconds before opening voting
- ✅ Use +/- buttons to extend time if audience needs more time
- ✅ Keep an eye on incoming vote count in the admin panel

**After the poll:**
- ✅ Click "Quizzes Denied" to close voting and return to conference timer
- ✅ Screenshot or export results if needed

---

## ❌ Troubleshooting

### Votes not appearing

1. Check that **"Quizzes Accepted"** toggle is green
2. Verify the audience is using the correct URL or QR code
3. Check internet connection (for remote voting mode)

### QR code not working

1. Generate a new QR (click "Generate New QR")
2. Verify you are in trial period or have an active license (Settings → License)
3. Check that the session hasn't expired (7-day limit)

### Results page not updating

1. Refresh the quiz-results page
2. Verify TimeCast Pro is running on port 3000
3. Check browser console for errors

---

## 📞 Support

📧 **Email:** support@timecast.eu
📖 **Docs:** [Questions System](Questions-System) | [User Guide](User-Guide)
🐛 **Report Bug:** [GitHub Issues](https://github.com/OGRESTERGI/timecast-pro-releases/issues)

---

**Next:** [Questions System →](Questions-System)

**Version:** 12.14.3 | **Last Updated:** September 2026
