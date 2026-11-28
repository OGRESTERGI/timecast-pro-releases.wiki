# ❓ Frequently Asked Questions (FAQ)

Quick answers to common questions about TimeCast Pro.

---

## 💳 Licensing & Trial

### Q: How long is the trial period?

**A:** 30 days with full features unlocked.

- Start counting from first launch
- All features available during trial
- No credit card required
- One trial per computer (tracked by hardware fingerprint)

---

### Q: What happens after trial expires?

**A:** You get a **5-minute grace period**, then you must choose how to continue.

**Grace Period (5 minutes):**
- All features still work
- Dialog appears at startup: "Trial Period Expired", with a 5:00 countdown
- Options:
  - 🔑 **Enter License Key** → full Pro features restored
  - 🛒 **Buy License**
  - ⚙️ **Go with Core** - Restricted fallback mode (Core Mode)
  - 🚪 **Exit**

**Core Mode (available only after trial expires):**
- This is NOT a separate product — it's a restricted mode within the same application
- ⚠️ Limited functionality:
  - ❌ No marker creation
  - ❌ No settings changes
  - ❌ No questions acceptance
  - ❌ No next event button
  - ❌ No LCD strip display
  - ❌ English only
  - ✅ Basic timer functionality
- You can activate a license key at any time to restore full Pro features

---

### Q: Can I extend the trial?

**A:** No, trial period is fixed at 30 days and cannot be extended.

- One trial per machine
- Trial status tracked by hardware fingerprint
- Reinstalling won't reset trial
- Purchase license to continue using full features

---

### Q: How much does a license cost?

**A:** Check current pricing at [timecast.eu](https://timecast.eu)

**License:** a **1-year subscription** (annual licences only).

- ✅ Full features unlocked
- ✅ Unlimited computers, but **one active at a time**
- ✅ Deactivate on one PC and activate on another
- ✅ Free updates during the licence period

---

### Q: Can I use TimeCast Pro on multiple computers?

**A:** One license = one computer **at a time**.

**How it works:**
- Activate license on Computer A
- To use on Computer B:
  1. Deactivate from Computer A
  2. Activate on Computer B
- Or use Customer Portal to deactivate remotely

**Need multiple computers simultaneously?**
- Purchase separate license for each computer
- Contact sales for multi-seat discounts: support@timecast.eu

---

### Q: Can I use TimeCast Pro offline?

**A:** Yes, but with limitations.

**Online (Normal):**
- All features available
- License checked with the server when online

**Offline (Grace Period):**
- ✅ All features work
- ✅ 7-day grace period
- ⏰ Countdown timer shows time remaining
- Must reconnect before grace period expires

**After 7 days offline:**
- License validation required
- Connect to internet to continue

---

### Q: What if the licensing server is down?

**A:** Grace period protects you.

- If server unreachable → grace period activates
- 7 days to continue working offline
- License cached locally
- When server back online → automatic re-validation

---

## 🖥️ System Requirements

### Q: What are the minimum system requirements?

**A:**

| Component | Requirement |
|-----------|-------------|
| **OS** | Windows 10/11 (64-bit) |
| **RAM** | 8GB minimum (16GB recommended) |
| **CPU** | Intel i5 or equivalent |
| **Storage** | ~1 GB free (the portable app unpacks ~750 MB to the TEMP folder at every start) |
| **Internet** | Required for license activation |

**Important:** TimeCast Pro will crash on systems with less than 8GB RAM.

---

### Q: Does TimeCast Pro work on Mac or Linux?

**A:** No, Windows only.

- Windows 10 (64-bit) minimum
- Windows 11 recommended
- Mac/Linux not supported

---

### Q: Can I run TimeCast Pro on a virtual machine?

**A:** Yes, but not recommended.

**Considerations:**
- VM must have at least 8GB RAM allocated
- May experience performance issues
- Hardware fingerprint may change if VM settings change
- License may need reactivation after VM changes

---

## 🔗 vMix Integration

### Q: Does TimeCast Pro work with vMix?

**A:** Yes. vMix reads the timer from TimeCast through a **Data Source** (a URL) — TimeCast does not push anything into vMix.

- **📊 Full title (CSV URL)** — time, status, event title and message to the speaker at once, with the ready-made title (v12.14.14+)
- **📡 Time only (Text URL)** — just the time
- Optional **vMix → TimeCast**: video timer overlay and Tally (on-air light) — these use the vMix Web Controller

**See:** [vMix Integration Guide](vMix-Integration)

---

### Q: Which vMix versions are supported?

**A:** Any vMix edition whose titles have **Data Source** (Title Editor → Data Source). The vMix Web Controller (port 8088) is needed **only** for the optional video timer and Tally.

---

### Q: Can TimeCast Pro and vMix run on different computers?

**A:** Yes. Both URLs (CSV and Text) work over the network:

- Use the URLs shown in **⚙️ Settings → vMix → "App → vMix"** — they already contain the TimeCast computer's IP
- Same local network; Windows Firewall on the TimeCast computer must allow TimeCast Pro: click **Allow** in the Windows prompt when it starts ([details](Troubleshooting#problem-phones-or-other-computers-cannot-connect))
- The ready-made title can be downloaded on the vMix computer from `http://<TimeCast-IP>:3000/vmix/TimeCast%20Timer.gtzip`

**See:** [vMix Integration Guide](vMix-Integration)

---

## 📊 Google Sheets Integration

### Q: How do I import events from Google Sheets?

**A:**
1. In Google Sheets: **Share → Anyone with the link can view**
2. Copy the sheet's normal link (`https://docs.google.com/spreadsheets/d/...`)
3. TimeCast Pro → **⚙️ Settings → Data** → External Data → paste it and connect

Start from the template (**⬇️ Download Template** in the Data tab).

**See:** [Google Sheets Integration Guide](Google-Sheets-Integration)

---

### Q: Can TimeCast Pro auto-update from Google Sheets?

**A:** Yes — automatically. Once connected, TimeCast checks the sheet for changes **every 30 seconds**; there is nothing to switch on. Edit the sheet and the timeline follows.

---

### Q: Is my Google Sheet data private?

**A:** Only partly. With **"Anyone with the link can view"**, anyone who has the link can open the sheet.

- Don't put sensitive data in it (emails, phone numbers, etc.)
- Keep only the event schedule there

---

## ❓ Questions System

### Q: How does the Questions system work?

**A:** Audience submits questions via web form, moderator approves in TimeCast Pro.

**Features:**
- ✅ Real-time submission
- ✅ Auto-timer (configurable)
- ✅ Approve/deny controls
- ✅ Filters & sorting (pending / approved / rejected / answered)
- ✅ Export to Excel / PDF
- ✅ Remote QR (trial or Pro license)

**Setup:**
- Open the **Questions Admin** panel
- Enable acceptance toggle (green)
- Share local URL or QR code with audience
- Approve/deny questions in real-time

**See:** [Questions System Guide](Questions-System)

---

### Q: What is the "Remote QR" for Questions?

**A:** During the trial or with a Pro license, the audience can send questions from anywhere — no need to be on the same WiFi — by scanning the Remote QR.

- Questions are relayed through **timecast.eu**
- The QR opens `timecast.eu/questions/<session code>`
- A session is valid for **7 days**; **Generate New QR** starts a new session and **deletes all existing questions**
- The session survives app restarts
- After 7 days the QR is replaced by **⏰ Session expired, create new** (same for the Quiz voting QR)

**Requirements:** active trial or Pro license, and internet on the TimeCast computer.

---

### Q: What happens to the QR codes if the internet goes down during the event?

**A:** Nothing is lost (v13.2+). The online Questions and Quiz sessions stay valid — they end only
after 7 days or with **🔄 Generate New QR** (do not press it to fix a connection problem).

- **Venue network works, no internet:** the projector switches automatically to the **📍 Local QR**
  (within ~20 seconds) so people in the room can continue, and returns to the **same** online QR
  when the internet is back.
- **The TimeCast computer is off the network** (cable unplugged / Wi-Fi off, v13.3+): the projector
  **keeps the online QR**, because people with mobile data can still use it. The admin pages show
  **⚠️ No network — possibly Wi-Fi and/or network cable disconnected**.
- Questions sent online while TimeCast was offline arrive in the Q&A Admin when it reconnects.
- Quiz votes sent online while TimeCast was offline are collected automatically when it reconnects
  (v13.4+) — even if the question already ended, and even if TimeCast Pro was restarted in between.
- If TimeCast Pro is started **without internet**, the Q&A Admin and the projector switch to the
  online QR by themselves as soon as the internet appears (v13.4+).

---

### Q: Can I customize the question submission form?

**A:** You choose **which fields are required**. The form has: Name, Company, Department, E-Mail, **Question to** (a speaker or "General question"), Subject and the question text. In the Q&A Admin tick the required ones under *Required participant info*.

The form is mobile-friendly and works in any smartphone browser.

---

## 🗳️ Quiz / Poll System

### Q: What is the Quiz / Poll System?

**A:** A built-in live polling feature that lets you run real-time multiple-choice quizzes during your event.

**Key features:**
- Multiple-choice questions (up to 4+ options)
- Live results display (animated bar chart)
- Audience votes via QR code or URL
- Countdown timer with +/- adjustment
- Google Sheets import for questions
- Remote voting relay via timecast.eu (trial or Pro license)

**See:** [Quiz / Poll System Guide](Quiz-System)

---

### Q: How is the Quiz mode different from the Questions mode?

**A:**

| | Questions | Quiz |
|---|---|---|
| **Purpose** | Audience Q&A management | Live multiple-choice polls |
| **Admin panel** | Questions Admin | Quiz Admin |
| **Audience interaction** | Submit free-text questions | Vote on predefined options |
| **Results** | Shown to moderator only | Live results overlay for projection |
| **Timer control** | Optional auto-timer | Built-in countdown with +/- |

Both modes lock the conference timer controls and suppress the active marker highlight. They are mutually exclusive — enabling one automatically disables the other.

---

### Q: Does the quiz timer sync with Bitfocus Companion?

**A:** Yes. The quiz countdown is reflected in the Companion timer variable and triggers the same warning/end colors (orange at warning threshold, red when expired) just like the conference timer.

---

## 💾 Data & Files

### Q: Where are my settings saved?

**A:** AppData folder.

**Location:**
```
C:\Users\YourName\AppData\Roaming\sovereign-event-timer\
```
Shortcut: press `Win + R`, paste `%AppData%\sovereign-event-timer` and press Enter.

**Files:**
- `timer-auto-save.json` - Your current session (events, timer state)
- `trial.json` - Trial status
- `grace-period.json` - Grace period state (session)
- `core-mode.json` - Core mode state (session)
- `.license_cache.json` - Cached license data
- `speakertabs-state.json` / `sponsor-state.json` - SpeakerTabs and Sponsor Wall setup
- `logs\` - One log file per session

**Backup:**
- Copy entire folder to backup settings
- Restore by copying folder back

---

### Q: The app crashed — how do I report it?

**A:** Reopen TimeCast Pro and use Menu → **Help** → **📧 Send Error Report**.
If there is no internet at that moment, the report is saved on the computer (v13.5+) — send it again later,
or email the `error-report-….json` file from **Help → 🗂️ Open Session Logs** to support.

TimeCast Pro writes a detailed log for every session. If a session ends unexpectedly, its log is marked as crashed and the error report attaches it automatically — including an **older** crash, not only the most recent one. You do not need to find or attach any files yourself.

To look at the logs yourself, use Menu → **Help** → **🗂️ Open Session Logs**. When a crash was detected at startup, that entry instead reads **⚠️ Previous Session Crashed — Open Log**.

**Location:**
```
C:\Users\YourName\AppData\Roaming\sovereign-event-timer\logs\
```

Files named `session-....log` closed normally. Files ending in `-CRASHED.log` are the ones support needs. The timestamp in the file name is **UTC**, not local time — in Greece that is 3 hours behind in summer, 2 in winter.

The last 3 normal and the last 3 crashed sessions are kept, counted separately, so ordinary use never overwrites a crash report.

See the [Troubleshooting guide](Troubleshooting) for the full explanation.

---

### Q: Can I export my event data?

**A:** Yes:

- **Whole conference:** **Files → Full Conference Export (JSON)** — **Ctrl+S** (load it back with **Ctrl+O**)
- **Timeline as Excel:** **⚙️ Settings → Data → 📤 Export Timeline**
- **Questions:** Excel / PDF from the **Q&A Admin**

---

### Q: Does TimeCast Pro auto-save?

**A:** Yes — **every 30 seconds** to `timer-auto-save.json` (in `%AppData%\sovereign-event-timer`).

To bring the last saved state back (e.g. after a crash): **⏮️ Recall** in **⚙️ Settings → Configuration**.

---

## 🎨 Customization

### Q: Can I change the interface language?

**A:** Yes — **⚙️ Settings → Language**: **Ελληνικά** or **English**. The change applies immediately.

The **Quiz & Poll Manager** has its own selector (🌐, under its title), remembered on each device.
Quiz PDF / Excel reports are in English.

**Note:** Core Mode (post-trial fallback) is English only.

---

### Q: Can I customize the timer colors?

**A:** You can set the **background colour** and the **timer font** in **⚙️ Settings → Display**. The state colours are fixed:

- Normal colour while there is time left
- 🟠 Orange below the warning threshold (**Warning (sec)**, default 60 s)
- 🔴 Red when time is up and during overtime

---

## 🔧 Technical Questions

### Q: What happens to my data if I delete the program?

**A:** TimeCast Pro is a **portable** exe — there is nothing to uninstall. Deleting the exe does **not** delete your data:

- Trial / licence status, settings and the auto-saved session stay in `%AppData%\sovereign-event-timer\`
- Files you exported stay where you saved them

---

### Q: How do I reset TimeCast Pro to defaults?

**A:** Delete config files.

**Steps:**
1. Close TimeCast Pro
2. Press `Win + R`, paste `%AppData%\sovereign-event-timer` and press Enter
3. Delete `timer-auto-save.json`
4. Restart application

**Warning:** This clears the saved session but preserves license activation. Delete only `timer-auto-save.json` — the other files in the folder are not settings.

---

### Q: Can I use TimeCast Pro with OBS?

**A:** Yes:

- **Browser Source (recommended):** OBS → Add Source → **Browser** → the URL of the timer page — the one opened by **🌐 Open Timer** in the QR codes and links area (e.g. `http://<TimeCast-IP>:3000/timer.html`)
- **Window Capture:** capture the HDMI timer window
- **Display Capture:** capture the external display that shows the HDMI timer

---

## 🆘 Support

### Q: How do I get support?

**A:** Multiple support channels available.

**📧 Email Support:**
- support@timecast.eu
- Response time: 24-48 hours
- Include version number and screenshots

**📖 Documentation:**
- [Getting Started](Getting-Started)
- [Troubleshooting Guide](Troubleshooting)
- [vMix Integration](vMix-Integration)
- [Google Sheets Integration](Google-Sheets-Integration)

**🐛 Bug Reports:**
- [GitHub Issues](https://github.com/OGRESTERGI/timecast-pro-releases/issues)
- Include detailed steps to reproduce
- Attach screenshots/logs

**💬 Customer Portal:**
- [timecast.eu/account](https://timecast.eu/account)
- Manage licenses
- View purchase history
- Deactivate machines

---

### Q: How often is TimeCast Pro updated?

**A:** Regular updates every 2-4 weeks.

**Update types:**
- 🐛 Bug fixes
- ✨ New features
- 🔧 Performance improvements
- 📚 Documentation updates

**How to update:**
- **Help → Check for Updates**, or download the latest exe from the [Releases Page](https://github.com/OGRESTERGI/timecast-pro-releases/releases/latest)
- It is a portable exe: just use the new file instead of the old one
- Licence and settings are kept (they are stored in AppData, not in the exe)

---

### Q: Is my license valid after updates?

**A:** Yes! License remains valid.

**After update:**
- ✅ License automatically recognized
- ✅ No reactivation required
- ✅ All settings preserved
- ✅ Sessions restored


---

## 💡 Best Practices

### Q: What are the best practices for live events?

**A:**

**Before Event:**
1. ✅ Test setup 1-2 days before
2. ✅ Import event schedule
3. ✅ Test vMix integration
4. ✅ Backup: Files → Full Conference Export (Ctrl+S)
5. ✅ Check internet connection
6. ✅ Verify license is active
7. ✅ Restart the computer, then **Pause updates** in Windows Update for the days of the event

**During Event:**
1. ✅ With Google Sheets: just edit the sheet — changes arrive within 30 seconds
2. ✅ Keep HDMI Timer on separate display
3. ✅ Monitor questions in real-time
4. ⚠️ Do not press Ctrl+Q (exits) or Ctrl+R (reloads) while live
5. ✅ Keep vMix connection active

**After Event:**
1. ✅ Export event data
2. ✅ Files → Full Conference Export (Ctrl+S)
3. ✅ Export the questions (Excel / PDF) from the Q&A Admin

**See:** [Getting Started Guide](Getting-Started) για detailed workflow.

---

### Q: How can I avoid performance issues?

**A:**

**System Optimization:**
- ✅ Close unnecessary apps during event
- ✅ Use wired internet (not WiFi)
- ✅ Pause Windows updates for the days of the event — see the next question
- ✅ Keep TimeCast Pro on SSD (faster loading)

**Application:**
- ✅ Restart the app before major events
- ✅ At least 8 GB RAM (the app can crash on 4 GB systems)

---

### Q: Will the computer sleep, turn the screen off or restart during the event?

**A (v14.4+):** **Screen off and screen saver — no.** While TimeCast Pro is open, Windows does not turn the screens
off (laptop screen, projector, HDMI timer) and does not start the screen saver, even during a long break with
nobody touching the computer. Everything returns to your normal Windows settings as soon as you close TimeCast Pro.

> For a long event, keep the laptop plugged in and check **Settings → System → Power & battery** so that sleep is
> not set to a short time.

> On company computers, the IT department can lock the screen after a period of inactivity with its own policy.
> TimeCast Pro cannot override that — ask IT to exclude the event computer.

**Restart for Windows updates — TimeCast Pro cannot prevent it, but it warns you.** If Windows is waiting to
restart to finish installing updates, TimeCast Pro shows this at startup:

> *Windows is waiting to restart to finish installing updates*

Windows may then restart on its own outside your "active hours" — for example during an event that runs late,
or on a computer left on since the night before. **Before the event:**

1. Restart the computer (so the pending update finishes)
2. **Settings → Windows Update → Pause updates** for the days of the event

Pausing alone is not enough: it does not finish an update that is already waiting for a restart.

**Check it any time:** **Help → System Status** → **Windows** shows *Sleep / screen off* (blocked while TimeCast
Pro runs) and *Windows Update* (restart pending or not, and whether updates are paused).

---

## 🎓 Learning Resources

### Q: Where can I learn more about TimeCast Pro?

**A:**

**📖 Documentation:**
- [Getting Started](Getting-Started) - First-time setup
- [License Activation](License-Activation) - Licensing guide
- [vMix Integration](vMix-Integration) - vMix setup
- [Google Sheets Integration](Google-Sheets-Integration) - Import schedules
- [Troubleshooting](Troubleshooting) - Common issues

**🎬 Video Tutorials:** (Coming soon)

**💬 Community:** (Coming soon)

---

## 📝 Didn't find your answer?

**Contact us:**
- 📧 Email: support@timecast.eu
- 🌐 Website: [timecast.eu](https://timecast.eu)
- 🐛 GitHub: [Report Issue](https://github.com/OGRESTERGI/timecast-pro-releases/issues)

**Include in your message:**
- Your question
- TimeCast Pro version
- Operating system
- Screenshots (if applicable)

---

**Last Updated:** September 2026
**© 2026 Sovereign Event Systems**
