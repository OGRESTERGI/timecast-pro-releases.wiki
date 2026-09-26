# 🔧 Troubleshooting Guide

Common issues and solutions for TimeCast Pro.

---

## 🚨 License & Activation Issues

### Problem: "License key not found"

**Symptoms:**
- Error message: "License key not found in database"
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
   - Paste into TimeCast Pro activation dialog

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

### Problem: "Maximum machines reached"

**Symptoms:**
- Error message: "This license is already activated on another machine"
- Can't activate on new computer

**Causes:**
- License already active on another PC
- Old installation not deactivated

**Solutions:**

**Option A: Deactivate from old machine**
1. Open TimeCast Pro on old PC
2. Menu → **Help** → **About TimeCast Pro**
3. Click **"Deactivate License"**
4. Return to new PC and activate

**Option B: Use Customer Portal**
1. Login at [timecast.eu/account](https://timecast.eu/account)
2. Find your license
3. Click **"View Machines"**
4. Click **"Deactivate"** next to old machine
5. Return to new PC and activate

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

2. **Check firewall**:
   - **Windows Firewall:**
     - Settings → Privacy & Security → Windows Security
     - Firewall & network protection
     - Allow an app through firewall
     - Add **TimeCast Pro ConferenceTimer.exe**

   - **Antivirus:**
     - Add TimeCast Pro to whitelist
     - Check if antivirus blocked connection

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
   - Allow vMix through Windows Firewall
   - Allow TimeCast Pro through Windows Firewall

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
- Sheet not published to web
- Wrong URL format
- Private/restricted sheet

**Solutions:**

1. **Verify URL format**:
   - Correct: `https://docs.google.com/spreadsheets/d/e/2PACX-.../pub?output=csv`
   - Must end with `/pub?output=csv`

2. **Publish to web**:
   - Google Sheets → **File** → **Share** → **Publish to web**
   - Format: **Comma-separated values (.csv)**
   - Click **"Publish"**
   - Copy the URL

3. **Test URL in browser**:
   - Paste URL in browser address bar
   - Should download a .csv file
   - If 404 error → sheet not published

**See:** [Google Sheets Integration Guide](Google-Sheets-Integration) για step-by-step setup.

---

### Problem: "Invalid CSV format"

**Symptoms:**
- Import fails with format error
- "Missing required columns"

**Causes:**
- Wrong column headers
- Missing columns
- Empty rows

**Solutions:**

1. **Check column headers** (first row):
   ```
   Time | Duration | Speaker | Title | Company
   ```
   - Must be exact (case-insensitive)
   - All 5 columns required

2. **Check data format**:
   - **Time**: `HH:MM` format (e.g., `09:00`, `14:30`)
   - **Duration**: Number only (e.g., `30`, `45`)
   - **Speaker**: Text
   - **Title**: Text
   - **Company**: Text (can be empty)

3. **Remove empty rows**:
   - Delete any blank rows between events
   - First row = headers
   - Data starts from row 2

**See:** [Google Sheets Integration Guide](Google-Sheets-Integration) για examples.

---

### Problem: Auto-monitor not updating

**Symptoms:**
- Changed Google Sheet but TimeCast Pro not updating
- Old data still showing

**Causes:**
- Auto-monitor disabled
- Long interval (slow updates)
- Google Sheets cache

**Solutions:**

1. **Check Auto-monitor enabled**:
   - Look for status: **"📡 Monitoring: ..."** in bottom bar
   - If missing → not enabled

2. **Enable Auto-monitor**:
   - Menu → **File** → **Import from Google Sheets**
   - ✅ Check **"Monitor for changes"**
   - Interval: 60 seconds
   - Click **"Import"**

3. **Manual refresh**:
   - Menu → **File** → **Import from Google Sheets**
   - Click **"Refresh Now"**

4. **Wait for interval**:
   - Default: 60 seconds
   - Changes appear after next check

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
   - **Local QR**: the phone must be on the same network as the TimeCast computer
   - **Remote QR**: the TimeCast computer needs internet and a trial or licence
   - **Help → System Status** shows internet, licence and relay status in one place

3. **Open the Q&A Admin** (🎛️ Open Q&A Admin) — new questions appear there under *Pending approval*

4. **Restart application**:
   - Close TimeCast Pro
   - Reopen
   - Check Questions panel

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

### If the app freezes rather than closes

A frozen window ("Not Responding") is recorded too. Wait about 30 seconds first — a large Google Sheets import or a slow network call can block the window temporarily and then recover on its own. If it does not recover, close it from Task Manager and send an error report on the next start: the freeze will be in the log.

---

## 🆘 Get More Help

**Still having issues?**

📧 **Email Support:** support@timecast.eu

**Fastest route: use Help → 📧 Send Error Report inside the app.** It sends your version, system details and the session logs automatically, so you do not have to collect anything by hand.

**If you email us instead, include:**
- TimeCast Pro version (Help → About)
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
