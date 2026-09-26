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
- Dialog appears: "Trial Expired"
- Two options:
  - ✅ **Activate License** - Enter license key → full Pro features restored
  - 🟣 **Continue with Core Mode** - Restricted fallback mode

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

**License Types:**
- **Standard (1 Year)** - Annual subscription
- **Lifetime** - One-time payment, never expires

Both license types:
- ✅ Full features unlocked
- ✅ One machine at a time
- ✅ Can deactivate and transfer to another PC
- ✅ Free updates during license period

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
- License validated every 24 hours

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
| **Storage** | 500MB free space |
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

**A:** Yes! Full integration via vMix Web Controller API.

**Features:**
- ✅ Real-time timer sync
- ✅ Speaker name sync
- ✅ Company name sync
- ✅ Event title sync
- ✅ Tally Light detection
- ✅ Automatic input selection

**See:** [vMix Integration Guide](vMix-Integration)

---

### Q: Which vMix versions are supported?

**A:** vMix 24 and newer.

**Requirements:**
- vMix Web Controller must be enabled
- Default port: 8088
- Works with all vMix editions (Basic, HD, 4K, Pro)

---

### Q: Can TimeCast Pro and vMix run on different computers?

**A:** Yes!

**Setup:**
- TimeCast Pro on Computer A
- vMix on Computer B
- Same local network required
- Use vMix computer's IP address (e.g., `192.168.1.100`)
- Port: 8088 (default)

**See:** [vMix Integration Guide](vMix-Integration) για network setup.

---

## 📊 Google Sheets Integration

### Q: How do I import events from Google Sheets?

**A:** Publish your sheet to web, then import the CSV URL.

**Quick Steps:**
1. Google Sheets → **File** → **Share** → **Publish to web**
2. Format: **CSV**
3. Copy URL
4. TimeCast Pro → **File** → **Import from Google Sheets**
5. Paste URL → **Import**

**See:** [Google Sheets Integration Guide](Google-Sheets-Integration)

---

### Q: Can TimeCast Pro auto-update from Google Sheets?

**A:** Yes! Enable **Auto-monitor** feature.

**How it works:**
- Checks Google Sheet every 60 seconds (default)
- Automatically imports changes
- No manual refresh needed
- Perfect for live events with changing schedules

**Enable:**
- File → Import from Google Sheets
- ✅ Check "Monitor for changes"
- Set interval (30-300 seconds)

---

### Q: Is my Google Sheet data private?

**A:** No, "Publish to web" makes it **public**.

**Important:**
- Anyone with the URL can view it
- Don't include sensitive data (emails, phone numbers, etc.)
- Only include event schedule information
- Consider using a private sheet for internal notes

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
- ✅ Remote QR voting (Pro license)

**Setup:**
- Open the **Questions Admin** panel
- Enable acceptance toggle (green)
- Share local URL or QR code with audience
- Approve/deny questions in real-time

**See:** [Questions System Guide](Questions-System)

---

### Q: What is "Remote QR Voting" for Questions?

**A:** With a Pro license, audience anywhere in the world can submit questions by scanning a QR code — no need to be on the same WiFi.

**How it works:**
- Questions are relayed through **timecast.eu** servers
- A unique 8-character session code is created (e.g. `ZCYAHREW`)
- Session is valid for **7 days**; generating a new QR invalidates the old one
- The session survives app restarts automatically

**Requirements:** Active Pro license.

---

### Q: Can I customize the question submission form?

**A:** The hosted submission form (both local and remote) includes:
- Name field
- Organization field (optional)
- Question text area

The form is mobile-friendly and works on any smartphone browser.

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
- Remote voting relay via timecast.eu (Pro license)

**See:** [Quiz / Poll System Guide](Quiz-System)

---

### Q: How is the Quiz mode different from the Questions mode?

**A:**

| | Questions Mode (B) | Quiz Mode (C) |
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

**A:** Yes! Multiple export options.

**Export to Excel:**
- File → Export → Export to Excel
- Includes full event timeline
- Speaker names, companies, times
- Visual timeline representation

**Export to PDF:**
- File → Export → Export to PDF
- Print-ready format
- Professional layout

**Export to Google Sheets:**
- File → Export → Export to Google Sheets
- Creates new sheet with event data

---

### Q: Does TimeCast Pro auto-save?

**A:** Yes! Auto-save every 10 seconds.

**What is saved:**
- Event timeline
- Markers
- Settings
- Window positions
- vMix configuration

**Manual save:**
- File → Save Session (or Ctrl+S)

---

## 🎨 Customization

### Q: Can I change the interface language?

**A:** Yes, Greek and English supported.

**Change language:**
- Menu → Settings → Language
- Select: **Ελληνικά** or **English**
- Restart application

**Note:** Core Mode (post-trial fallback) is English only.

---

### Q: Can I customize the timer colors?

**A:** Not currently in the UI, but planned for future release.

**Current color scheme:**
- Green: Event start
- Blue: Custom markers
- Yellow: Warning time
- Red: Event end

---

## 🔧 Technical Questions

### Q: What happens to my data when I uninstall?

**A:** Settings and license data remain.

**Preserved:**
- License activation
- Trial status
- Application settings
- Saved sessions

**Location:**
```
C:\Users\YourName\AppData\Roaming\sovereign-event-timer\
```

**Complete removal:**
- Uninstall application
- Manually delete AppData folder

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

**A:** Not directly, but workarounds exist.

**Option 1: Window Capture**
- OBS → Add Source → Window Capture
- Select TimeCast Pro HDMI Timer window

**Option 2: Display Capture**
- OBS → Add Source → Display Capture
- Select external display with HDMI Timer

**Option 3: Browser Source** (requires custom development)
- Create web-based timer overlay
- Use TimeCast Pro API

**Note:** Direct OBS integration not available (vMix only).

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
- Download latest version from [Releases Page](https://github.com/OGRESTERGI/timecast-pro-releases/releases/latest)
- Install over existing version
- License transfers automatically

---

### Q: Is my license valid after updates?

**A:** Yes! License remains valid.

**After update:**
- ✅ License automatically recognized
- ✅ No reactivation required
- ✅ All settings preserved
- ✅ Sessions restored

**Exception:** Major version changes (e.g., v6 → v7) may require reactivation (rarely happens).

---

## 💡 Best Practices

### Q: What are the best practices for live events?

**A:**

**Before Event:**
1. ✅ Test setup 1-2 days before
2. ✅ Import event schedule
3. ✅ Test vMix integration
4. ✅ Backup event data (Export to Excel)
5. ✅ Check internet connection
6. ✅ Verify license is active

**During Event:**
1. ✅ Enable Google Sheets Auto-monitor (if using)
2. ✅ Keep HDMI Timer on separate display
3. ✅ Monitor questions in real-time
4. ✅ Use Ctrl+Up/Down to manage windows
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
- ✅ Disable Windows updates during event
- ✅ Keep TimeCast Pro on SSD (faster loading)

**Application Settings:**
- ✅ Restart app before major events
- ✅ Clear cache periodically
- ✅ Use 60-second interval for Google Sheets (not 30)
- ✅ Disable animations if experiencing lag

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

**Version:** 12.14.3 | **Last Updated:** September 2026
**© 2026 Sovereign Event Systems**
