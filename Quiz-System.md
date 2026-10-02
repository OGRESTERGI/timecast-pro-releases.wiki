# 🗳️ Quiz / Poll System Guide

Complete guide to running live audience quizzes and polls with TimeCast Pro.

---

## 📖 Overview

The audience votes from their phones by scanning a QR code; you run everything from the
**Quiz & Poll Manager** (Quiz Admin), and the results are shown live on screen.

### Key Features

✅ **Four types** - Quiz (with correct answer), Poll (opinion), Rating (1-5 stars), Word Cloud (free text)
✅ **QR Code Voting** - From any smartphone: on the same network (local) or over the internet (remote)
✅ **Live Results** - Update in real time while votes come in
✅ **Timer per question** - Default 2 minutes, or an individual time per question; +1 / −1 minute while voting
✅ **Leaderboard** - Points for correct answers (100-500 per question)
✅ **Google Sheets Import** - Load the questions from a spreadsheet
✅ **Reports** - Statistics per question, Excel and PDF export

---

## 🚀 Quick Setup

### Step 1: Open Quiz Admin

**⚙️ Settings → Connection → Quiz QRs** → open the **Quiz Admin** link (it can also be opened on a
tablet or another PC by scanning its QR code).

**🌐 Language (v12.14.16+):** the Quiz & Poll Manager has its **own** selector, under its title —
**English / Ελληνικά**. It is remembered on each device and does not change the language of the
main admin or of the Q&A Admin. Switching it never interrupts a running vote. The quiz
**PDF / Excel reports stay in English**.

### Step 2: Create the Questions

**Option A: Manual Entry**
1. Click **➕ Add Manual**
2. Choose the **Type**, write the **Question** and the **Options**
   (for a Quiz, click the circle next to the correct answer)
3. Optional: **Time Limit** (minutes, 0 = use the default), **Points**, **Image URL**
4. Click **Save**

**Option B: Import from Google Sheets**
1. Start from the quiz template (**⬇️ Template**, inside the Google Sheets import box; make a copy of it) — the labels are in **column A**
   (Question, Type, Option A–G, Correct, Time Limit, Points, Image URL) and **each column
   is one quiz**
2. Google Sheets → **Share** → **Anyone with the link** → **Viewer**, and copy the sheet's
   **normal link** (`.../spreadsheets/d/<long ID>/edit...`) — a "Publish to web" link does
   **not** work
3. Quiz Admin → **📊 Quiz Import** → paste the link → **🔗 Connect & Import**

While connected, changes in the sheet are picked up automatically (every 30 seconds, or
**🔄 Refresh**). Edit / Delete of single questions is done in the sheet, not in Quiz Admin.

### Step 3: Choose Voting Mode

In the **🌐 Remote Voting QR** box of Quiz Admin:

- **🌐 Remote** (during the trial or with a license, needs internet): the audience votes at
  `https://timecast.eu/vote/<session code>` from any network, including mobile data
- **📍 Local**: the audience must be on the same Wi-Fi / LAN as TimeCast Pro
  (`http://<your IP>:3000/quiz-vote.html`)

Show the QR code on screen (**⚙️ Settings → Connection → Quiz QRs**, or the Public Display).

### Step 4: Run a Question

1. In the main TimeCast window, press **Quizzes Accepted** (the acceptance button next to
   *Questions Accepted*)
2. In Quiz Admin, press **▶️ Start Voting** on the question
3. The timer runs; the audience votes; results update live
4. Voting stops when the time ends, or with **⏹️ Stop Voting**
5. When you have finished with the quiz, press **Quizzes Denied** in the main window

⚠️ **Start Voting** works only while **Quizzes Accepted** is on — otherwise a message says that
quizzes are not being accepted.

---

## 🖥️ Results Display

- **📺 View Results** in Quiz Admin, or
- **Public Display Source → Quiz** in the main window, or
- open `http://localhost:3000/quiz-results.html` (from another device: `http://<your IP>:3000/quiz-results.html`)

**In vMix / OBS:** add it as a Browser Source, e.g. `http://localhost:3000/quiz-results.html`
at 1920×1080.

---

## ⏱️ Voting Time

| Setting / button | What it does |
|---|---|
| **⏱️ Default Voting Time** (Quiz Actions) | Time per question — default **2 minutes** |
| **Individual times** | Use the **Time Limit** of each question instead |
| **+1 / −1** (next to the TIMER) | Add or remove a minute while voting runs |

The changes are shown on the results page and in Bitfocus Companion.

---

## 🌐 Remote Voting via QR Code

1. Remote mode creates a **session**; its QR code leads to `timecast.eu/vote/<code>`
2. The votes reach your TimeCast Pro in real time
3. The session is valid for **7 days**, or until you create a new one

**When the session expires** (v12.14.16+), the QR code is replaced by **⏰ Session expired, create new** —
in the Quiz Admin and on the results screen (projector) — so nobody scans a code that no longer
works. Press **🔄 Generate New QR**. A new session is **never created automatically**, because it
clears the statistics and the leaderboard.

**🔄 Generate New QR** creates a new session. Before that, a dialog warns that it will
**clear all statistics** (votes and participant data), **reset the leaderboard** and require the
remote audience to **scan again**. Your questions are kept. Export Excel / PDF first if you need
the results.

**Without trial or license (Core Mode):** remote voting is not available; quiz acceptance is
disabled in Core Mode.

### 📶 If the internet drops during the event (v13.2+)

The online session is **never** lost because of a connection problem. It ends only after
**7 days** or when you press **🔄 Generate New QR**. **Do not press Generate New QR** to "fix" a
connection problem — wait, and the **same** QR comes back by itself.

- **The venue Wi-Fi / network works but there is no internet:** the projector automatically shows
  the **📍 Local QR** (within ~20 seconds), so people in the room can keep voting over the venue
  network. The Quiz Admin shows **⚠️ No connection to timecast.eu**.
- **The TimeCast computer is completely off the network** (cable unplugged, Wi-Fi off — v13.3+): the
  projector **keeps the online QR**, because no phone could reach a Local QR but people with
  **mobile data** can still use the online one. The Quiz Admin shows
  **⚠️ No network — possibly Wi-Fi and/or network cable disconnected**.
- **The connection comes back:** the projector shows the **same online QR** again, automatically,
  and the Quiz Admin shows **(internet OK)**.

A question that is started **while TimeCast Pro has no internet** cannot be sent to timecast.eu —
it is answered on the local voting page only.

**Online votes are not lost (v13.4+).** Phones keep voting on timecast.eu until the question's time
runs out, even while TimeCast Pro is offline. If the question ends while TimeCast Pro has no internet,
its online votes — with the participants' details and the leaderboard points — are collected
**automatically** as soon as the connection returns, even if TimeCast Pro was closed and reopened in
between. Results, Statistics, PDF and Excel then include them. Nothing needs to be pressed.

---

## 🎛️ While Quizzes Are Accepted

- ⛔ **Start / Pause** and **Reset** of the conference timer are locked — press **Quizzes Denied** first
- ⛔ **Questions** acceptance is switched off automatically (only one of the two at a time);
  a question that is on screen is hidden
- **Quizzes Denied** stops any running vote and unlocks the timer controls
- When the conference timer runs a marker normally, acceptance is switched off automatically

---

## 👤 Participants

- **👤 Required Fields** (Quiz Actions): Name, Company, Dept, Email — or none
- **🏆 Leaderboard (Top 5)**, and **View All** for the full list
- Counters for **📍 Local voters** and **🌐 Online voters**

---

## 📊 Best Practices

**Before the event:**
- ✅ Test the full flow with a phone (Quizzes Accepted → Start Voting → vote → results)
- ✅ Prepare all questions in advance
- ✅ Set up the results page as a Browser Source in vMix / OBS if needed
- ✅ Check the QR code on a phone that is **not** on your Wi-Fi (mobile data) if you use Remote mode

**During the event:**
- ✅ Show the QR code a little before you start voting
- ✅ Use **+1** if the audience needs more time
- ✅ Watch the voter counters in Quiz Admin

**After the quiz:**
- ✅ **Quizzes Denied** to return to the conference timer
- ✅ **📤 Export Excel** / **📄 Export PDF** for the results

---

## ❌ Troubleshooting

### "Start Voting" shows "Quizzes are currently not being accepted"

Press **Quizzes Accepted** in the main TimeCast window first.

### Votes not appearing

1. Check that voting is running for that question (**▶️ Start Voting**, timer counting)
2. Local mode: the phones must be on the **same network** as TimeCast Pro
3. Remote mode: TimeCast Pro needs internet

### No remote QR code

1. Check that you are in the trial period or have an active license (⚙️ Settings → License)
2. Check the internet connection of the TimeCast computer
3. If the Quiz Admin shows **⚠️ Cannot reach timecast.eu** or **⚠️ No network**, do **not** press
   Generate New QR — the session is still there and the same QR returns with the connection
   (see [If the internet drops](#-if-the-internet-drops-during-the-event-v132))
4. Only if there is no session at all: press **🔄 Generate New QR** (this clears the statistics — see above)

### Results page not updating

1. Refresh the results page
2. Check that TimeCast Pro is running (the page is served on port 3000)

---

## 📞 Support

📧 **Email:** support@timecast.eu
📖 **Docs:** [Questions System](Questions-System) | [User Guide](User-Guide)
🐛 **Report Bug:** [GitHub Issues](https://github.com/OGRESTERGI/timecast-pro-releases/issues)

---

**Next:** [Questions System →](Questions-System)

**Last Updated:** September 2026
