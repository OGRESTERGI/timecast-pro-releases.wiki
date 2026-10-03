# Installation Guide

## Quick Start

TimeCast Pro is a **portable application** - no installation required!

### Step 1: Download
1. Go to [timecast.eu](https://timecast.eu) or the
   [Releases page](https://github.com/OGRESTERGI/timecast-pro-releases/releases/latest)
2. Download **TimeCast Pro ConferenceTimer-vX.X.X.exe**
3. Save the `.exe` file to your preferred location

### Step 2: Run
1. Double-click the downloaded `.exe` file
2. TimeCast Pro starts immediately
3. Trial period begins automatically (30 days)

That's it! No installation wizard, no registry changes, no admin rights needed.

---

## Recommended Setup

### Folder Location
Put the `.exe` wherever you like (e.g. `C:\TimeCast Pro\`). Nothing is written next to it —
TimeCast Pro keeps its data here:

| Where | What |
|---|---|
| `%APPDATA%\sovereign-event-timer\` | Settings, auto-save, trial / license status, session logs |
| `Documents\TimeCast Pro\` | Files you may need: vMix display file, Questions / Quiz exports |
| `Documents\TimeCast Exports\` | Timeline exported to Excel |

### Desktop Shortcut
Right-click the `.exe` → Send to → Desktop (create shortcut)

### Taskbar Pin
Run TimeCast Pro → Right-click taskbar icon → Pin to taskbar

---

## First Launch

### What Happens
1. A **"Please wait…"** picture appears within about 1–2 seconds while the app unpacks
2. The **splash screen** appears (loading indicator)
3. **Trial activation** - 30-day trial starts automatically
4. The **main window** opens
5. Your previous session can be restored with **⏮️ Recall** (⚙️ Settings → Configuration)

### Trial Period
- **Duration**: 30 days
- **Features**: All Pro features unlocked
- **No credit card** required
- **No registration** needed

### After Trial
When your 30-day trial expires, a **"Trial Period Expired"** dialog appears at every startup, with a
5-minute countdown:
- **🔑 Enter License Key** - Continue with all features
- **🛒 Buy License**
- **⚙️ Go with Core** - Free but restricted (basic timer only, no markers, no settings, English only)
- **🚪 Exit**

---

## Windows Security

### SmartScreen Warning
You may see "Windows protected your PC" message:
1. Click **More info**
2. Click **Run anyway**
3. This happens because app is new, not because it's unsafe

### Antivirus
Some antivirus may flag the app:
- Add exception for TimeCast Pro folder
- App is safe - it's a false positive
- Contact support@timecast.eu if issues persist

---

## Network Setup

### Firewall
When TimeCast Pro starts, Windows asks whether to allow it on the network — leave the network type that
Windows pre-selects and click **Allow**. It asks at **every** start, because the portable app runs from a new
temporary folder each time (so "Allow an app through firewall" in Windows Security does not help).
If phones cannot connect, see [Troubleshooting → Phones or other computers cannot connect](Troubleshooting#problem-phones-or-other-computers-cannot-connect).

**Ports:**
- **3000** (TCP, incoming) - TimeCast web server: phones, tablets, other PCs, vMix Data Source URLs.
  If another program already uses 3000, TimeCast Pro takes the next free port (up to 3009), tells you at
  startup, and shows it in **Help → System Status**
- **8088** (TCP, outgoing) - vMix's own API on the vMix computer (optional)
- **1982** (UDP) and **55443** (TCP) - Yeelight discovery and control (optional)

### Local Network Access
To access TimeCast from other devices:
1. Open **⚙️ Settings → Connection**
2. Scan a QR code or copy a link (timer, admin panel, timetable…)
3. Other devices on the same network open it in their browser (`http://YOUR_IP:3000/...`)

---

## Multi-Monitor Setup

### Optimal Configuration
- **Monitor 1**: Admin panel (your control interface)
- **Monitor 2**: Timer display (HDMI to projector/screen)

### Setup Steps
1. Connect the second monitor (the list of screens updates by itself)
2. In TimeCast: **View → Toggle HDMI Timer** (**Ctrl+H**), or **📺 Open HDMI Timer** in
   ⚙️ Settings → Connection, where you can also pick the screen
3. Two separate windows can be used: the **Timer** (for the speaker) and the **Public Display**
   (for the audience), each on the monitor you choose

The chosen screens are kept in the saved session and come back with **⏮️ Recall** / JSON import.

---

## License Activation

### During Trial
No activation needed - all features available for 30 days.

### After Purchase
1. You receive license key via email
2. Open TimeCast Pro
3. **⚙️ Settings → License** tab
4. Enter license key
5. Click **🚀 Activate License**

### License Details
- **Duration**: 1 year subscription
- **Devices**: Install on unlimited PCs
- **Restriction**: Only ONE active at a time
- **Transfer**: Easy - deactivate old PC, activate new

---

## Updating TimeCast Pro

### Automatic Notification
- TimeCast checks for updates 30 seconds after startup, then every 6 hours
- When a new version exists, the menu item **Check for Updates** becomes
  **🔴 New Version Available vX.X.X**

### Manual Update
1. Download the new `.exe` from timecast.eu or the Releases page
2. Close current TimeCast Pro
3. Replace old `.exe` with new one
4. Run new version
5. Settings are preserved

### Settings Preservation
Settings live in `%APPDATA%\sovereign-event-timer\`, not in the `.exe`, so they survive updates:
- Display settings, language
- The last auto-saved session (**⏮️ Recall**)
- License remains active

---

## Uninstallation

Since TimeCast Pro is portable:
1. Close the application
2. Delete the `.exe` file
3. Delete the folder (if you created one)
4. Optional: Delete the data folders

### Complete Removal
To remove all traces, delete:
```
%APPDATA%\sovereign-event-timer\
Documents\TimeCast Pro\
Documents\TimeCast Exports\
```
⚠️ If you have an active license, **deactivate** it first (⚙️ Settings → License →
**🔓 Deactivate Machine**) so that you can activate it on another computer.

---

## Troubleshooting Installation

### App Won't Start
- **Check RAM**: Need 8 GB minimum
- **Check Windows**: Windows 11 (64-bit); Windows 10 may work but is not officially supported
- **Try Admin**: Right-click → Run as Administrator
- **Check Antivirus**: Add exception

### Missing Features
- **Core Mode?**: Check if trial expired
- **License issue?**: Verify activation in Settings
- **Check internet**: Some features need connection

### Performance Issues
- Close other applications
- Ensure SSD has space
- Update Windows
- Restart computer

---

## Getting Help

### Documentation
- [User Guide](User-Guide)
- [FAQ](FAQ)
- [Troubleshooting](Troubleshooting)

### Support
- Email: support@timecast.eu
- Response: Within 24-48 hours
- Include: Error messages, screenshots


---

## Next Steps

After installation:
1. **[Getting Started](Getting-Started)** - Your first timer in a few minutes
2. **[User Guide](User-Guide)** - Everything in detail
3. **Try integrations** - [vMix](vMix-Integration), [Google Sheets](Google-Sheets-Integration)
4. **Customize** - Background colour, font, logo, sound
5. **Test everything** - Use the full trial period to evaluate

Enjoy your 30-day trial! 🎉
