# Installation Guide

## Quick Start

TimeCast Pro is a **portable application** - no installation required!

### Step 1: Download
1. Go to [timecast.eu](https://timecast.eu)
2. Click **Download** button
3. Save the `.exe` file to your preferred location

### Step 2: Run
1. Double-click the downloaded `.exe` file
2. TimeCast Pro starts immediately
3. Trial period begins automatically (30 days)

That's it! No installation wizard, no registry changes, no admin rights needed.

---

## Recommended Setup

### Folder Location
Create a dedicated folder:
```
C:\TimeCast Pro\
  ├── TimeCast Pro ConferenceTimer.exe
  ├── TimeCast-Template.xlsx (auto-created)
  └── settings.json (auto-created)
```

### Desktop Shortcut
Right-click the `.exe` → Send to → Desktop (create shortcut)

### Taskbar Pin
Run TimeCast Pro → Right-click taskbar icon → Pin to taskbar

---

## First Launch

### What Happens
1. **Splash screen** appears (loading indicator)
2. **Trial activation** - 30-day trial starts automatically
3. **Main window** opens
4. **Settings** load from defaults or previous session

### Trial Period
- **Duration**: 30 days
- **Features**: All Pro features unlocked
- **No credit card** required
- **No registration** needed

### After Trial
When your 30-day trial expires, a grace period dialog appears with two options:
- **Activate License** - Enter your license key to continue with all features
- **Continue with Core Mode** - Free but restricted (basic timer only, no markers, no settings, English only)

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

### Firewall Configuration
Allow TimeCast Pro through firewall:

**Windows Defender Firewall:**
1. Open Windows Security
2. Firewall & network protection
3. Allow an app through firewall
4. Add TimeCast Pro

**Required Ports:**
- **3000** - Web server (admin interface)
- **8088** - vMix API (optional)
- **55443** - Yeelight discovery (optional)

### Local Network Access
To access TimeCast from other devices:
1. Open Settings (gear icon)
2. Go to **Connection** tab
3. Note your IP address
4. Other devices connect via browser to `http://YOUR_IP:3000`

---

## Multi-Monitor Setup

### Optimal Configuration
- **Monitor 1**: Admin panel (your control interface)
- **Monitor 2**: Timer display (HDMI to projector/screen)

### Setup Steps
1. Connect second monitor
2. In TimeCast: **View → Toggle HDMI Timer**
3. Drag timer window to second monitor
4. Click **Fullscreen** button or press F11

### Window Memory
TimeCast remembers:
- Window positions
- Monitor assignments
- Fullscreen states

---

## License Activation

### During Trial
No activation needed - all features available for 30 days.

### After Purchase
1. You receive license key via email
2. Open TimeCast Pro
3. Click **Settings** → **License** tab
4. Enter license key
5. Click **Activate**

### License Details
- **Duration**: 1 year subscription
- **Devices**: Install on unlimited PCs
- **Restriction**: Only ONE active at a time
- **Transfer**: Easy - deactivate old PC, activate new

---

## Updating TimeCast Pro

### Automatic Notification
- TimeCast checks for updates on startup
- Notification appears if new version available

### Manual Update
1. Download new `.exe` from timecast.eu
2. Close current TimeCast Pro
3. Replace old `.exe` with new one
4. Run new version
5. Settings are preserved

### Settings Preservation
Your settings survive updates:
- Timer configurations
- Color schemes
- Connection settings
- License remains active

---

## Uninstallation

Since TimeCast Pro is portable:
1. Close the application
2. Delete the `.exe` file
3. Delete the folder (if you created one)
4. Optional: Delete settings from AppData

### Complete Removal
To remove all traces:
```
Delete: %APPDATA%\TimeCast Pro\
```
This removes cached settings and preferences.

---

## Troubleshooting Installation

### App Won't Start
- **Check RAM**: Need 8 GB minimum
- **Check Windows**: Need Windows 11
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

### Community
- GitHub Wiki: Documentation and guides
- Regular updates with new features

---

## Next Steps

After installation:
1. **Explore interface** - Click around, discover features
2. **Watch tutorials** - Check timecast.eu for guides
3. **Try integrations** - Connect to vMix or Google Sheets
4. **Customize** - Adjust colors, fonts, settings
5. **Test everything** - Use full trial period to evaluate

Enjoy your 30-day trial! 🎉
