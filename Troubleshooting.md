# 🔧 Troubleshooting Guide

Common issues and solutions for TimeCast Pro.

---

## 🚨 License & Activation Issues

### Problem: "Invalid license"

**Symptoms:**
- Error message: "Invalid license"
- Activation fails immediately

**Causes:**
- Typo in license key
- Invalid or revoked license
- Wrong format

**Solutions:**

1. **Copy-paste the license key** (don't type manually):
   - Open your purchase email
   - Select the license key: `TC-2025-XXXXXXXX`
   - Right-click → Copy
   - Paste into **⚙️ Settings → License → License Key**

2. **Check for spaces**:
   - License format: `TC-2025-XXXXXXXX` (no spaces)
   - Remove any spaces before/after the key

3. **Verify in customer portal**:
   - Login at [timecast.eu/account](https://timecast.eu/account)
   - Check if license exists
   - Verify status is "Active"

4. **Contact support**:
   - Email: support@timecast.eu
   - Include your purchase email
   - Include license key (if visible in portal)

---

### Problem: "License already active on another machine"

**Symptoms:**
- Error message: "This license key is already active on another machine…"
- Can't activate on new computer

**Causes:**
- License already active on another PC
- Old installation not deactivated

**Solutions:**

**Option A: Deactivate from old machine**
1. Open TimeCast Pro on old PC
2. **⚙️ Settings → License**
3. Click **🔓 Deactivate Machine**
4. Return to new PC and activate

**Option B: Use Customer Portal**
1. Sign in at [timecast.eu/account](https://timecast.eu/account)
2. Under your license, find the old PC in **🖥️ Activated Machines**
3. Click **🔒 Deactivate** next to it
4. Return to new PC and activate

**Option C: Contact support**
- If you lost access to old machine
- Email: support@timecast.eu
- Include license key and reason

---

### Problem: "Network connection failed"

**Symptoms:**
- Error during activation
- "Cannot connect to licensing server"

**Causes:**
- No internet connection
- Firewall blocking TimeCast Pro
- Licensing server temporarily down

**Solutions:**

1. **Check internet connection**:
   - Open browser
   - Visit [timecast.eu](https://timecast.eu)
   - If site loads → internet OK

2. **Check company firewall / proxy / antivirus**:
   - Windows Firewall does not block TimeCast Pro's outgoing connections to the licence server; a company
     firewall, proxy or antivirus may.
   - **Help → System Status** → **Internet** shows whether timecast.eu can be reached, and how fast.

3. **Retry activation**:
   - Wait 5 minutes
   - Try activating again

4. **Use grace period** (if already activated once):
   - TimeCast Pro has 7-day offline grace period
   - You can use it offline for 7 days after last successful validation

---

### Problem: "License expired"

**Symptoms:**
- Error: "Your license has expired"
- App enters Core Mode

**Causes:**
- License expiration date passed
- Trial period ended

**Solutions:**

1. **Check expiration date**:
   - Menu → **Help** → **About TimeCast Pro**
   - Look for **"Expires: DD MMM YYYY"**

2. **Renew license**:
   - Visit [timecast.eu](https://timecast.eu)
   - Purchase renewal
   - New license key sent via email
   - Activate with new key

3. **Contact support** (if expired recently):
   - Email: support@timecast.eu
   - Ask for extension or renewal discount

---

## ⏱️ Timer & Display Issues

### Problem: Timer not starting

**Symptoms:**
- Click Play ▶️ button → nothing happens
- Timer frozen at 00:00:00

**Causes:**
- No events/markers on timeline
- Core Mode restrictions
- Software bug

**Solutions:**

1. **Add an event/marker**:
   - Click anywhere on timeline bar
   - Marker should appear
   - Try Play ▶️ again

2. **Check license status**:
   - Menu → **Help** → **About TimeCast Pro**
   - If "Core Mode" → trial has expired, activate license to restore features
   - Core Mode is a post-trial restricted fallback

3. **Reload the app**:
   - Menu → **View** → **Reload** (or Ctrl+R)
   - Try again

4. **Restart application**:
   - Close TimeCast Pro completely
   - Reopen and try again

---

### Problem: Timer showing wrong time

**Symptoms:**
- Timer displays incorrect countdown
- Time jumps unexpectedly

**Causes:**
- Multiple markers on timeline
- Wrong event selected
- Clock mode enabled

**Solutions:**

1. **Check selected event**:
   - Look at **Event Info** panel (top)
   - Verify correct event is selected
   - Click different event if needed

2. **Check markers**:
   - Timeline shows all markers
   - Timer counts to **next marker**
   - Remove unwanted markers (double-click the marker → 🗑️ Delete)

3. **Disable Clock Mode** (if enabled):
   - Untick **"Clock Display"** on the main screen
   - Returns to countdown timer mode

---

### Problem: HDMI Timer not showing

**Symptoms:**
- HDMI Timer window not visible
- Black screen on external display

**Causes:**
- HDMI Timer not enabled
- Wrong display selected
- Display disconnected

**Solutions:**

1. **Enable HDMI Timer**:
   - Menu → **View** → **Toggle HDMI Timer**
   - Or press **Ctrl+H**

2. **Move window to correct display**:
   - Windows key + Shift + Arrow keys
   - Moves window between displays

3. **Check display connection**:
   - Verify HDMI cable connected
   - Windows → Display Settings → Detect displays

4. **Restart HDMI Timer**:
   - Menu → **View** → **Toggle HDMI Timer** (off)
   - Wait 2 seconds
   - Menu → **View** → **Toggle HDMI Timer** (on)

---

## 🔗 vMix Integration Issues

### Problem: vMix not connecting

**Symptoms:**
- TimeCast Pro shows "vMix: Disconnected"
- Red indicator in status bar

**Causes:**
- vMix not running
- Wrong IP address
- Wrong port number
- Firewall blocking connection

**Solutions:**

1. **Check vMix is running**:
   - Open vMix application
   - Check status bar (should be green/running)

2. **Verify IP address**:
   - Same computer: Use `127.0.0.1` or `localhost`
   - Different computer: Use vMix machine's local IP
   - Find IP: vMix → Settings → Web Controller → IP shown

3. **Verify port number**:
   - Default: `8088`
   - vMix → Settings → Web Controller → Port
   - Use same port in TimeCast Pro

4. **Check Web Controller enabled**:
   - vMix → Settings → **Web Controller**
   - ✅ Enable "Web Controller"
   - Port: 8088 (default)

5. **Test connection**:
   - Open browser
   - Visit: `http://127.0.0.1:8088`
   - Should show vMix Web Controller page
   - If not loading → vMix Web Controller not enabled

6. **Firewall settings**:
   - On the **vMix** computer: allow vMix through Windows Firewall (TimeCast Pro connects *to* vMix)

**See:** [vMix Integration Guide](vMix-Integration) για detailed setup.

---

### Problem: Timer not updating in vMix

**Symptoms:**
- vMix shows "Connected" but timer not updating
- Old time showing in vMix overlay

**Causes:**
- Wrong input selected
- Data source not configured
- Tally Light not detected

**Solutions:**

1. **Check TimeCast Pro → vMix settings**:
   - Menu → **Settings** → **vMix**
   - **Timer Input Number**: Check correct number (e.g., Input 5)
   - Click **"Test Connection"**

2. **Check vMix input configuration**:
   - vMix → Input 5 (or your timer input)
   - Title → **Add Input** → **Title**
   - Select a title template
   - **Data Sources** → Map TimeCast Pro fields

3. **Verify data source mapping**:
   - vMix Title input → **Data Sources**
   - **Headline** → TimeCast variable (e.g., `Timer`)
   - **Message** → Speaker name (e.g., `CurrentSpeaker`)

4. **Check Tally Light**:
   - If using Tally detection → vMix input must be **in Preview or Program**
   - TimeCast Pro detects when input is active
   - Try putting timer input in Program

**See:** [vMix Integration Guide](vMix-Integration) για advanced settings.

---

## 📊 Google Sheets Import Issues

### Problem: "Failed to fetch Google Sheet"

**Symptoms:**
- Error when importing from Google Sheets
- "Cannot download CSV file"

**Causes:**
- A "Publish to web" link was used (TimeCast Pro cannot read it)
- The sheet is not shared
- The data is not on the first tab

**Solutions:**

1. **Use the sheet's normal link**: `https://docs.google.com/spreadsheets/d/<long ID>/edit...`
   - ❌ Not a "Publish to web" link (`.../d/e/2PACX-.../pub?output=csv`)
2. **Share it**: Google Sheets → **Share** → **Anyone with the link** → **Viewer**
3. **First tab**: TimeCast reads the first tab of the sheet

**See:** [Google Sheets Integration Guide](Google-Sheets-Integration) for step-by-step setup.

---

### Problem: Some rows are not imported

**Solutions:**

1. **Column order** (first row = headers):
   ```
   Time | Speaker | Title | Note | Duration | Section
   ```
   - **Duration** is calculated automatically — leave it empty
   - Speaker, Note and Section can be empty
2. **Each row needs a Time and a Title** (column C) — rows without a Title are skipped
3. **Time format**: `HH:MM` with a colon (`13:30`, not `13.30`)

Tip: start from the template — **⚙️ Settings → Data → ⬇️ Download Template**.

---

### Problem: Changes in the sheet do not appear

**Solutions:**

1. **Wait up to 30 seconds** — TimeCast checks the sheet automatically every 30 seconds
2. **Press 🔄 Refresh** in **⚙️ Settings → Data** to check now
3. **Check you are still connected** — after **🔌 Disconnect** there are no more updates;
   press **🔗 Connect** again

---

## ❓ Questions System Issues

### Problem: Questions not appearing

**Symptoms:**
- Submitted questions don't show in Questions panel
- Panel empty

**Causes:**
- Questions acceptance disabled
- Wrong API endpoint
- Network connection issue

**Solutions:**

1. **Enable questions acceptance**:
   - Look for toggle button in Questions panel
   - Click to enable (should turn green)
   - Core Mode (post-trial): Feature disabled — activate license to enable

2. **Check the QR / network**:
   - **Local QR**: the phone must be on the same network as the TimeCast computer, and Windows Firewall
     must allow TimeCast Pro — see [Phones or other computers cannot connect](Troubleshooting#problem-phones-or-other-computers-cannot-connect)
   - **Remote QR**: the TimeCast computer needs internet and a trial or licence
   - **Help → System Status** shows internet, licence and relay status in one place. Since v13.5 it also
     shows what the projector shows right now for Quiz and Questions (online QR, 📍 Local QR during an
     internet outage, online QR kept when the computer is off the network), an **expired** session (red),
     📍 Local chosen in the Q&A Admin, and Quiz votes still waiting to be collected after an outage.
     The local network address it shows is exactly the one in the 📍 Local QR codes.
   - **⚠️ No connection to timecast.eu** (Q&A Admin / Quiz Admin): TimeCast Pro has no internet. The
     projector shows the **📍 Local QR** automatically and the same online QR returns with the connection.
   - **⚠️ No internet — Local QR for now** (Q&A Admin, v13.4+): the page switched to Local only because of
     the connection; it returns to the same online QR by itself. Do not press Generate New QR.
   - **⚠️ No network — possibly Wi-Fi and/or network cable disconnected**: the TimeCast computer is off
     the network. Reconnect the cable / Wi-Fi; the projector keeps the online QR meanwhile.
   - Do **not** press **🔄 Generate New QR** for a connection problem — it deletes the questions and
     replaces a QR that is still valid.

3. **Open the Q&A Admin** (🎛️ Open Q&A Admin) — new questions appear there under *Pending approval*

4. **Restart application**:
   - Close TimeCast Pro
   - Reopen
   - Check Questions panel

---

## 📶 Network Access Issues

### Problem: Phones or other computers cannot connect

**Symptoms:**
- The 📍 Local QR code does not open on phones — while the TimeCast computer itself opens it fine
- vMix, Companion or a tablet on another computer cannot reach TimeCast Pro

**Why:** TimeCast Pro is a portable app: it runs from a new temporary folder at every start, so
**Windows Firewall asks every time** whether to allow it on the network. Windows pre-selects the type of
the network you are on — leave it as it is and click **Allow**.

Phones are blocked when:
- **Cancel** was clicked in that Windows prompt, or a different network type was ticked
- The computer joined another network **after** TimeCast Pro started — e.g. started at the office, then
  connected to the venue Wi‑Fi, which Windows usually treats as **Public**

**Solutions:**
1. **Close and reopen TimeCast Pro**, and click **Allow** in the Windows prompt.
2. Since v13.6, TimeCast Pro **warns you** when Windows Firewall blocks phones, and **Help → System Status**
   shows it in the **Phones → this PC** row, together with the network type.
3. Phone and computer must be on the **same network** (same router / Wi‑Fi). Guest Wi‑Fi networks often
   keep devices apart from each other — use the main network.
4. **Venue Wi‑Fi without internet:** iPhones and iPads open the 📍 Local QR normally, but some Android phones
   (e.g. Samsung) stop connecting to the local network as soon as the Wi‑Fi has no internet — the page says
   "refused to connect", although TimeCast Pro is fine. Nothing in TimeCast Pro can change this; prefer a venue
   Wi‑Fi **with** internet, where the online QR also works with mobile data.
5. "Allow an app through firewall" in Windows Security does **not** help: the app's path changes at every start.
6. Company computers: an IT policy or another firewall / antivirus may block it (System Status lists another
   installed firewall). Ask IT to allow incoming TCP 3000–3009 from the local network.

**Port:** TimeCast Pro uses port **3000**. If another program already uses it, TimeCast Pro starts on the
next free port (up to 3009), tells you at startup, and System Status shows the port in use — update Companion,
vMix URLs and bookmarks for that session, or close the other program and restart TimeCast Pro.

---

## 🖥️ Performance Issues

### Problem: App running slow

**Symptoms:**
- Laggy interface
- Slow animations
- High CPU usage

**Causes:**
- Low RAM (< 8GB)
- Multiple timers open
- Background processes

**Solutions:**

1. **Check system requirements**:
   - **Minimum:** 8GB RAM
   - **Recommended:** 16GB RAM
   - Windows 10/11 64-bit

2. **Close other apps**:
   - Close unnecessary programs
   - Free up RAM
   - Check Task Manager (Ctrl+Shift+Esc)

3. **Disable animations**:
   - Menu → **Settings** → **Appearance**
   - Reduce animation effects

4. **Restart application**:
   - Close TimeCast Pro
   - Clear cache (optional)
   - Reopen

---

### Problem: High RAM usage

**Symptoms:**
- TimeCast Pro using >1GB RAM
- System slowing down

**Causes:**
- Memory leak
- Long session without restart
- Multiple HDMI Timer windows

**Solutions:**

1. **Restart application**:
   - Close TimeCast Pro completely
   - Reopen
   - RAM usage should normalize

2. **Close extra windows**:
   - Close HDMI Timer if not needed
   - Close LCD Display if not needed

3. **Clear cache**:
   - Close application
   - Delete `Code Cache` folder (auto-regenerates)
   - Location: `%AppData%\sovereign-event-timer\`

---

## 💾 File & Data Issues

### Problem: Settings not saving

**Symptoms:**
- Changed settings → restart app → settings reset
- Preferences not persistent

**Causes:**
- Permission issue
- Corrupted config file
- Read-only folder

**Solutions:**

1. **Check file permissions**:
   - AppData folder must be writable
   - Location: `C:\Users\YourName\AppData\Roaming\sovereign-event-timer\`
   - Shortcut: press `Win + R`, paste `%AppData%\sovereign-event-timer` and press Enter

2. **Reset the saved session state**:
   - Close TimeCast Pro
   - Press `Win + R`, paste `%AppData%\sovereign-event-timer` and press Enter
   - Delete `timer-auto-save.json`
   - Reopen app (starts from a clean session)
   - Leave the other files in the folder untouched

3. **Run as Administrator** (temporary test):
   - Right-click TimeCast Pro
   - Run as Administrator
   - Change settings
   - If saves → permission issue

---

### Problem: Can't import/export files

**Symptoms:**
- Import/Export menu options disabled
- File dialogs not opening

**Causes:**
- Core Mode restrictions
- File system permissions
- Corrupted installation

**Solutions:**

1. **Check license status**:
   - Menu → **Help** → **About TimeCast Pro**
   - Core Mode (post-trial): Import/Export disabled
   - Activate license to restore full functionality

2. **Check file permissions**:
   - Try saving to Documents folder
   - Try different location

3. **Reinstall application**:
   - Uninstall TimeCast Pro
   - Download latest version
   - Reinstall

---

## 💥 App Crashed, Froze, or Closed Unexpectedly

TimeCast Pro keeps a **detailed log of every session**, so a crash is never lost — even if the app disappeared without showing any error message.

### The one-click way to report it

1. Reopen TimeCast Pro
2. Menu → **Help** → **📧 Send Error Report**

The report automatically includes the log of the session that crashed, along with your version and system details. You do not need to find or attach any files yourself.

> **Tip:** It also attaches an **older** crash, not only the most recent one. So if the app crashed yesterday and you only think to report it today, the useful log is still sent.

**No internet when you send it? (v13.5+)** Nothing is lost:

- A blue **📤 Sending error report…** appears at once. Pressing the menu again while it is sending shows **Already sending** — it does not send twice.
- Without internet the report is **saved on the computer** as `error-report-<date-time>.json` in the logs folder (**Help → 🗂️ Open Session Logs**). Send it again when the connection is back, or email that file to support.
- The message says why it failed: no internet connection; a secure-connection problem (usually a wrong date/time on the computer, or an antivirus / company firewall that inspects secure connections — the internet itself may be working); or a connection that broke while sending (the report may or may not have arrived).
- The report also includes the network and QR status at that moment.

### Finding the log files yourself

Menu → **Help** → **🗂️ Open Session Logs** opens the folder directly.

If a crash was detected when the app started, that same menu entry instead reads **⚠️ Previous Session Crashed — Open Log** and takes you straight to the file that matters.

**Folder location:**
```
C:\Users\YourName\AppData\Roaming\sovereign-event-timer\logs\
```
Shortcut: press `Win + R`, paste `%AppData%\sovereign-event-timer\logs` and press Enter.

**What the file names mean:**

| File name | Meaning |
|---|---|
| `session-2026-08-31T15-19-21.log` | A session that closed normally |
| `session-2026-08-31T15-19-21-CRASHED.log` | A session that ended unexpectedly — **this is the one to send** |

⚠️ **The timestamp in the file name is UTC**, not your local time. In Greece that is 3 hours behind local time in summer (2 hours in winter), so a session you started at 18:19 appears as `T15-19`.

**How many are kept:** the last 3 normal sessions and the last 3 crashed sessions, counted separately. A run of ordinary sessions will never push out your crash report.

### What is recorded

- Every action and error from the session, with timestamps
- Application freezes ("Not Responding") and unexpected shutdowns of internal processes
- A memory reading every 30 seconds, which is what lets support tell a gradual memory leak apart from a one-off crash

Repeated identical messages are collapsed to keep the file small, and are marked with a count of how many were suppressed. **Errors are never filtered out.**

### If the main window turns white or blank (v14.4+)

TimeCast Pro **reloads the window by itself** about a second later — your markers, timer and settings are kept,
because they live in the app, not in the window. This happens automatically up to 3 times in 5 minutes; if it
keeps happening, the window stays as it is and you can reload it yourself with **View → Reload** (Ctrl+R).

The most common cause is **not** TimeCast Pro itself but the computer running out of memory (another program, or
Windows itself, using too much). The session log then records the computer's memory at that moment and the
programs using the most, and **📧 Send Error Report** includes it — so support can see the cause straight away.
If it happens often: restart the computer before the event and close programs you do not need.

### If the app freezes rather than closes

A frozen window ("Not Responding") is recorded too. Wait about 30 seconds first — a large Google Sheets import or a slow network call can block the window temporarily and then recover on its own. If it does not recover, close it from Task Manager and send an error report on the next start: the freeze will be in the log.

---

## 🆘 Get More Help

**Still having issues?**

📧 **Email Support:** support@timecast.eu

**Fastest route: use Help → 📧 Send Error Report inside the app.** It sends your version, system details and the session logs automatically, so you do not have to collect anything by hand.

**If you email us instead, include:**
- TimeCast Pro version (**TimeCast™ Pro → About**, Ctrl+I)
- Operating System version
- Description of problem
- Screenshots (if applicable)
- Error messages (exact text)
- The session log file (see the crash section above)

📖 **Check other guides:**
- [Getting Started](Getting-Started)
- [License Activation](License-Activation)
- [vMix Integration](vMix-Integration)
- [Google Sheets Integration](Google-Sheets-Integration)
- [FAQ](FAQ)

🐛 **Report Bugs:**
- [GitHub Issues](https://github.com/OGRESTERGI/timecast-pro-releases/issues)

---

**Next:** [FAQ →](FAQ)
