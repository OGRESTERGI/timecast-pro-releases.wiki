# 📖 User Guide - TimeCast Pro

Complete guide to using TimeCast Pro features.

---

## Table of Contents

1. [Interface Overview](#interface-overview)
2. [Timeline & Events](#timeline--events)
3. [Timer Controls](#timer-controls)
4. [Markers & Time Points](#markers--time-points)
5. [Questions System](#questions-system)
6. [vMix Integration](#vmix-integration)
7. [Google Sheets Import](#google-sheets-import)
8. [Display Options](#display-options)
9. [Settings & Preferences](#settings--preferences)
10. [Keyboard Shortcuts](#keyboard-shortcuts)

---

## Interface Overview

### Main Window Layout

```
┌─────────────────────────────────────────┐
│  📋 Menu Bar (File/Edit/View/Help)     │
├─────────────────────────────────────────┤
│  🎯 Event Info Panel                   │
│  Speaker: John Doe                      │
│  Title: Keynote Presentation            │
│  Company: Tech Corp                     │
├─────────────────────────────────────────┤
│  ⏱️ Timer Display                      │
│  [Large countdown: 00:30:00]            │
├─────────────────────────────────────────┤
│  📍 Timeline Bar                        │
│  [Visual timeline with markers]         │
├─────────────────────────────────────────┤
│  ▶️ Playback Controls                  │
│  [Play] [Pause] [Stop] [Reset]         │
├─────────────────────────────────────────┤
│  ❓ Questions Panel (collapsible)      │
│  [Live question submissions]            │
└─────────────────────────────────────────┘
```

### Key UI Elements

**Event Info Panel:**
- Shows current event details
- Speaker name, title, company
- Click to edit inline

**Timer Display:**
- Large digital countdown
- Color changes based on time remaining:
  - 🟢 Green: Normal time
  - 🟡 Yellow: Warning — the warning threshold (default: last **1 minute** — set in the **Warning (sec)** field)
  - 🔴 Red: Time expired

**Timeline Bar:**
- Visual representation of the event's schedule
- Each marker is one agenda item (a talk, a break, a session…)
- **Press and hold** on the timeline for about 1 second to add a marker (a quick click does nothing)
- Drag markers to change their time

**Questions Panel:**
- Toggle on/off with button
- Real-time question submissions
- Approve/deny controls
- Auto-timer feature

---

## Timeline & Events

### Creating Events

**Method 1: On the timeline**
1. **Press and hold** on the timeline bar for about **1 second** at the time you want
   (a quick click does nothing — this prevents markers being created by accident)
2. The **Create Marker** dialog opens, with the time already filled in
3. Fill in the details:
   - **Time** (`HH:MM`) and **Duration** (minutes)
   - **Speaker**
   - **Title**
   - **Notes**
   - **Section** (optional — groups talks into sessions)
4. Save

**Method 2: Import from Google Sheets or Excel**
- **⚙️ Settings → Data** tab → **External Data**
- See **[Google Sheets Integration](Google-Sheets-Integration)** for the template and steps

### Editing Events

- **Double-click** a marker → the **Edit Marker** dialog opens → change any field → Save
- Or **drag** the marker left/right to change its time
- While the timer is running, the current and the next marker cannot be dragged, so the running
  schedule is not changed by accident

ℹ️ Right-click on a marker does nothing — use double-click.

### Deleting Events

- **Double-click** the marker → **🗑️ Delete** in the Edit Marker dialog → confirm

---

## Timer Controls

### Buttons on the main screen

| Button | What it does |
|---|---|
| **▶️ / ⏸️ Start / Pause** | One button: starts the countdown, press again to pause, again to continue |
| **🔄 Reset** | **Stops** the timer and puts it back to the full time of the current marker |
| **−10 / −5 / −1** and **+1 / +5 / +10** | Take away or add minutes, also while the timer runs |
| **⏭️ Next Event** | Moves to the next marker of the timeline |
| **⚡ Flash Alert** | Flashes the timer screen (and the Yeelight bulbs, if used) to get the speaker's attention |

⚠️ There are **no keyboard shortcuts** for these buttons (see [Keyboard Shortcuts](#keyboard-shortcuts)).
Reset **stops** a running timer — it is not a "restart while running".

### When you are looking at a different marker

If you select another marker on the timeline while one is active, the Reset button changes role:
- **Set as active event** — makes the selected marker the active one. Available only when the
  timer is **stopped** (Pause or Reset first); while it runs the button is greyed out.
- **Go to the running marker** — brings the view back to the marker that is running.

Start / Pause is also greyed out while you look at a different marker, so the wrong speaker's
time cannot be started by mistake.

### Countdown and overtime

- The timer counts down the **duration of the active marker** (e.g. 30:00 → 29:59 → …).
- At the warning threshold (**Warning (sec)**, default 60 s) it changes to the warning colour.
- At 0:00 it turns red and keeps counting the **overtime**.

### Clock Display

Tick **Clock Display** on the main screen to show the current time of day instead of the countdown.

---

## Markers & Time Points

### What a marker is

Every marker is **one agenda item** — it has a time, a duration, a speaker, a title, notes and an
optional section. There are no separate "start", "warning" or "end" marker kinds:
- The **start** of the timeline is a setting (**🕘 Start:** next to the timeline).
- The **end** is calculated automatically from the markers.
- The **warning colour** of the timer comes from the **Warning (sec)** setting (default 60 seconds),
  not from a marker — see [Timer Settings](#timer-settings).

### Automatic marker icons

TimeCast Pro picks an **icon** for each marker from words in its **title or notes** (English or
Greek). You do not choose it — just write a normal title:

| Icon | Words in the title/notes (examples) |
|---|---|
| 🚀 | opening, welcome, kick-off |
| 🎤 | speech, keynote, talk |
| 📈 | presentation, demo, showcase |
| ❓ | questions, Q&A, discussion |
| ☕ | break, coffee |
| 🍽️ | lunch |
| 🍷 | dinner, cocktail, reception |
| 📊 | workshop, hands-on, training |
| 🗳️ | voting, poll, decision |
| 🧠 | quiz, game, competition |
| 🎵 | music, entertainment, show |
| 👥 | networking, mixer, socializing |
| 🏆 | awards, ceremony |
| 🎯 | closing, wrap-up, conclusion |
| ⚠️ | important, urgent |
| ⌛ | anything else |

ℹ️ The icon is only a visual label — it does not change how the timer behaves. When a speaker
photo is set, the photo is shown instead of the icon.

### Adding, editing and deleting markers

- **Add:** press and hold on the timeline for about 1 second → Create Marker dialog
- **Edit:** double-click the marker, or drag it to a new time
- **Delete:** double-click the marker → **🗑️ Delete**

Details: [Timeline & Events](#timeline--events).

---

## Questions System

### Enabling Questions

**Activate API:**
1. **Menu** → **Settings** → **Questions API**
2. Click **"Enable API"**
3. Port: 3000 (default)
4. Click **"Save"**

**Enable Acceptance:**
- Toggle button in Questions panel
- Green = Accepting questions
- Red = Not accepting

**Note:** Core Mode (post-trial restricted mode) cannot accept questions.

### Receiving Questions

**Automatic:**
- Questions appear in real-time
- No manual refresh needed
- Sound notification (optional)

**Question Display:**
```
┌─────────────────────────────────┐
│ 👤 John Smith (john@email.com) │
│ ❓ What is the pricing model?  │
│                                 │
│ [✅ Approve] [❌ Deny]          │
│ ⏱️ Auto-timer: 2:30            │
└─────────────────────────────────┘
```

### Managing Questions

**Approve Question:**
- Click **✅ Approve** button
- Question highlighted in green
- Auto-timer starts (if enabled)

**Deny Question:**
- Click **❌ Deny** button
- Question removed from queue

**Auto-Timer:**
- Configurable duration (30s - 10min)
- Countdown starts when approved
- Visual indicator shows time remaining
- Settings → Questions → Auto-timer duration

### Archiving Questions

**Manual Archive:**
- Right-click question
- Select **"Archive"**

**Auto-Archive:**
- After auto-timer expires
- After event ends (optional)

**View Archive:**
- Click **"Show Archive"** button
- View all archived questions
- Export to Excel/PDF

---

## vMix Integration

### Setup Connection

**Requirements:**
- vMix 24 or newer
- Web Controller enabled in vMix
- Same network (or same computer)

**TimeCast Pro Settings:**
1. **Menu** → **Settings** → **vMix**
2. **IP Address:**
   - Same computer: `127.0.0.1` or `localhost`
   - Different computer: vMix machine IP (e.g., `192.168.1.100`)
3. **Port:** 8088 (default)
4. **Timer Input Number:** vMix input number (e.g., 5)
5. Click **"Test Connection"**
6. Should show **"✅ Connected"**

**See:** [vMix Integration Guide](vMix-Integration) για detailed setup.

### Synced Data

**Automatically synced to vMix:**
- ⏱️ Timer countdown
- 👤 Speaker name
- 🏢 Company name
- 📋 Event title
- 🎯 Next event info

**vMix Title Input Setup:**
1. Add Title input in vMix
2. Configure Data Sources
3. Map TimeCast variables:
   - `Timer` → Headline
   - `CurrentSpeaker` → Message
   - `CurrentCompany` → Footer
   - etc.

### Tally Light Detection

**What is Tally Light?**
- Detects when vMix input is in Preview/Program
- TimeCast Pro responds to input status
- Automatic sync when input goes live

**Tally (information only):**
- TimeCast shows in the LCD strip whether the timer title is on **Program** (red) or **Preview** (green)
- It does **not** start, pause or stop the timer
- Details: [vMix Integration](vMix-Integration)

---

## Google Sheets Import

### Quick Import

**One-Time Import:**
1. **File** → **Import from Google Sheets**
2. Paste public CSV URL
3. Click **"Import"**
4. Events loaded to timeline

**Auto-Monitor (Live Updates):**
1. **File** → **Import from Google Sheets**
2. Paste public CSV URL
3. ✅ Check **"Monitor for changes"**
4. Interval: 60 seconds (recommended)
5. Click **"Import"**
6. Changes sync automatically every 60 seconds

**See:** [Google Sheets Integration Guide](Google-Sheets-Integration) για detailed setup.

### Required Sheet Format

**Column Headers (Row 1):**
```
Time | Title | Note
```
or
```
Time | Speaker | Note
```

**Example Data:**
```
09:00 | John Doe     | Keynote - Tech Corp
09:30 | Jane Smith   | Workshop - Innovate
10:15 | BREAK        | Coffee Break
```

**Data Format:**
- **Time:** `HH:MM` (24-hour, e.g., `09:00`, `14:30`) - use `:` not `.`
- **Title/Speaker:** Text (speaker name or title)
- **Note:** Text (additional info, company, etc.)
- **Duration:** Auto-calculated by TimeCast Pro (NO column needed!)

---

## Display Options

### HDMI Timer Window

**Purpose:**
- External display for audience/speakers
- Large countdown timer
- Clean, minimal design
- No controls visible

**Enable:**
- **View** → **Toggle HDMI Timer**
- Or press **Ctrl+H**

**Move to Display:**
- Windows key + Shift + Left/Right arrows
- Moves window between displays

**Customize:**
- **Settings** → **HDMI Timer**
- Font size, color, background
- Show/hide speaker name
- Show/hide company

### LCD Strip Display

**Purpose:**
- Small external display (e.g., 20x2 character LCD)
- Shows timer and speaker
- Physical hardware integration

**Enable:**
- **Settings** → **LCD Display**
- ✅ Enable LCD Strip
- Configure COM port, baud rate
- Test connection

**Note:** Requires compatible hardware. Core Mode (post-trial) does not support LCD.

### Full Screen Mode

**Enable:**
- Press **F11**
- Or **View** → **Full Screen**

**Exit:**
- Press **F11** or **Esc**

---

## Settings & Preferences

### General Settings

**Language:**
- English / Ελληνικά (Greek)
- Restart required after change

**Theme:**
- Dark theme (default)
- Light theme (future feature)

**Startup:**
- ✅ Auto-restore last session
- ✅ Start maximized
- ✅ Start with HDMI Timer

### Timer Settings

**Warning Times:**
- Yellow warning: **60 seconds** before the end (default)
- Red: 0 (event end) and overtime
- Change it in the **Warning (sec)** field on the **main admin screen**, right next to the timer duration (hours / minutes / seconds) — it is **not** inside ⚙️ Settings (e.g. `300` for a 5-minute warning), then press the **💾** button next to it — it blinks until the change is saved. Pressing Enter does not save it.

**Auto-Reset:**
- ✅ Auto-reset after timer expires
- ⏱️ Delay: 5 seconds (default)

**Sound Alerts:**
- ✅ Play sound at warning times
- ✅ Play sound at timer end
- Choose custom sound files

### vMix Settings

- IP Address
- Port (default: 8088)
- Timer Input Number
- Tally Light behavior
- Auto-reconnect on disconnect

### Questions Settings

- API Port (default: 3000)
- Auto-timer duration (30s - 10min)
- Auto-archive after expiry
- Sound notifications

### Google Sheets Settings

- Auto-monitor interval (30-300 seconds)
- Auto-import on startup
- Conflict resolution (overwrite/merge)

---

## Keyboard Shortcuts

These are the shortcuts of the TimeCast Pro menus (the same key combinations are shown next to
each menu item).

⚠️ **There are no keyboard shortcuts for Play / Pause / Reset of the timer** — use the buttons on
the main screen, or a Stream Deck via the [Companion Module](Companion-Module).

### TimeCast™ Pro menu

| Shortcut | Action |
|----------|--------|
| **Ctrl+I** | About TimeCast™ Pro |
| **Ctrl+Q** | **Exit** — closes the application |

### Files menu

| Shortcut | Action |
|----------|--------|
| **Ctrl+O** | Full Conference Import (JSON) |
| **Ctrl+S** | Full Conference Export (JSON) |
| **Ctrl+Shift+O** | Import Timeline Only |
| **Ctrl+Shift+Delete** | Clear All (asks for confirmation) |

### View menu

| Shortcut | Action |
|----------|--------|
| **F11** | Full screen |
| **Ctrl+Up** | Maximize the window |
| **Ctrl+Down** | Minimize the window |
| **Ctrl+H** | Toggle the HDMI Timer (second screen) |
| **Ctrl+T** | Always on Top |
| **Ctrl+R** | **Reload** the admin page |

### Help menu

| Shortcut | Action |
|----------|--------|
| **Ctrl+P** | Data Protection (GDPR) |

### Other

| Shortcut | Action |
|----------|--------|
| **Esc** | Close the open dialog |
| **F12** | Developer tools — password protected, for support use only |

⚠️ **Careful during a live event:** **Ctrl+Q** exits the application and **Ctrl+R** reloads the
page. Neither of them controls the timer.

ℹ️ In Core Mode (after the trial, without a licence) the import/export shortcuts and Reload are
not available.

---

## Advanced Features

### Session Auto-Save

**How it works:**
- Auto-saves every 30 seconds
- Saves to: `%AppData%\sovereign-event-timer\timer-auto-save.json`
- Restored on next launch

**What is saved:**
- Timeline events
- Markers
- Timer state
- Window positions
- vMix settings

### Manual Session Save

**Save Session:**
- **File** → **Save Session**
- Or press **Ctrl+S**
- Choose location and filename
- Format: `.tcp` (TimeCast Pro session)

**Load Session:**
- **File** → **Open Session**
- Or press **Ctrl+O**
- Select `.tcp` file
- All data restored

### Export Options

**Export to Excel:**
- **File** → **Export** → **Export to Excel**
- Includes full event timeline
- Visual timeline chart
- Speaker list with times

**Export to PDF:**
- **File** → **Export** → **Export to PDF**
- Print-ready format
- Professional layout
- Includes timeline visualization

---

## Tips & Best Practices

### Before Your Event

✅ **Test everything 1-2 days before:**
- Import schedule
- Test vMix connection
- Test HDMI Timer display
- Verify internet connection

✅ **Create backup:**
- Export to Excel
- Save session file
- Keep offline copy

✅ **Check license:**
- Menu → Help → About
- Verify license is active
- Check expiration date

### During Your Event

✅ **Use Auto-monitor** (if Google Sheets):
- Enable monitoring
- 60-second interval
- Real-time schedule updates

✅ **Keep HDMI Timer visible:**
- Separate display for speakers
- Large, easy-to-read font

✅ **Monitor questions:**
- Enable acceptance
- Use auto-timer feature
- Archive after answering

### After Your Event

✅ **Export data:**
- Save session file
- Export to Excel for records
- Archive questions

✅ **Disable Auto-monitor:**
- Stop Google Sheets monitoring
- Saves bandwidth

---

## Common Workflows

### Workflow 1: Conference with Google Sheets

1. **Preparation:**
   - Create Google Sheet with speaker schedule
   - Publish to web (CSV format)
   - Copy URL

2. **Day of Event:**
   - Open TimeCast Pro
   - Import from Google Sheets
   - Enable Auto-monitor (60s interval)
   - Connect to vMix

3. **During Event:**
   - Monitor timeline
   - Approve questions
   - Let Auto-monitor sync changes

4. **After Event:**
   - Export to Excel
   - Save session
   - Disable Auto-monitor

### Workflow 2: Small Event (Manual Setup)

1. **Preparation:**
   - Create events manually on timeline
   - Add a marker for each talk (press and hold on the timeline)
   - Save session

2. **Day of Event:**
   - Open TimeCast Pro
   - Load saved session
   - Connect HDMI Timer display

3. **During Event:**
   - Play/Pause timer as needed
   - Monitor countdown

4. **After Event:**
   - Export to PDF for records

### Workflow 3: Live Stream with vMix

1. **Preparation:**
   - Setup vMix Title input
   - Configure Data Sources
   - Map TimeCast variables

2. **Day of Event:**
   - Connect TimeCast Pro to vMix
   - Enable Tally Light detection
   - Import schedule

3. **During Event:**
   - Timer syncs to vMix automatically
   - Tally detection auto-starts timer
   - Speaker info shown in overlay

4. **After Event:**
   - Export event data
   - Save session for future reference

---

## Need More Help?

**📖 Documentation:**
- [Getting Started](Getting-Started) - First-time setup
- [License Activation](License-Activation) - Licensing guide
- [vMix Integration](vMix-Integration) - vMix setup
- [Google Sheets Integration](Google-Sheets-Integration) - Import schedules
- [Troubleshooting](Troubleshooting) - Common issues
- [FAQ](FAQ) - Frequently asked questions

**📧 Support:**
- Email: support@timecast.eu
- Response time: 24-48 hours

**🐛 Report Bugs:**
- [GitHub Issues](https://github.com/OGRESTERGI/timecast-pro-releases/issues)

---

**© 2025 Sovereign Event Systems**
