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

### Menus

**TimeCast™ Pro** (About, Exit) · **Files** (import / export) · **View** (full screen, HDMI timer,
always on top, reload) · **Help** (System Status, session logs, check for updates, GDPR).
See [Keyboard Shortcuts](#keyboard-shortcuts).

### Main screen

- **Timer preview and controls** — Start / Pause, Reset, −10/−5/−1 and +1/+5/+10 minutes,
  Next Event, Flash Alert. Next to them: the duration fields, **Warning (sec)** and the **💾** button.
- **Live event feed** — four lines: **PREVIEW** (the armed marker), **CURRENT EVENT**,
  **NEXT EVENT** and **AFTER NEXT**.
- **Timeline** — the day's agenda as markers (see [Timeline & Events](#timeline--events)).
- **Messages** — the message to the speaker and the saved messages.
- **QR codes and links** — open the timer on another device, the HDMI timer, the timetable and
  the **🎛️ Q&A Admin** (where audience questions are managed).
- **Connected devices** — every screen, phone or tablet connected to TimeCast.
- **⚙️ Settings** — tabs: Display · Data · Connection · vMix · Yeelight · Companion · License ·
  Language · Configuration.

### Timer colours

- Normal colour while there is time left
- 🟠 **Orange** below the warning threshold (**Warning (sec)**, default **60 seconds**)
- 🔴 **Red** when time is up, and while counting the overtime

---

## Timeline & Events

### Creating Events

**Method 1: On the timeline**
1. **Press and hold** on the timeline bar for about **1 second** at the time you want
   (a quick click does nothing — this prevents markers being created by accident)
2. The **Create Marker** dialog opens, with the time already filled in
3. Fill in the details:
   - **Time** (`HH:MM`) and **Duration** (minutes). Since v13.5 you can also type `13.30`, `13,30`
     or just `1330` / `930` — it becomes `13:30` / `09:30`. The same works in **Edit Marker**.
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

The audience sends questions from their phones (by scanning a QR code); you moderate them in the
**🎛️ Q&A Admin** page. Full guide: **[Questions System](Questions-System)**.

- **Open / close acceptance** with the questions button on the main screen
  (green = accepting, red = closed). Nothing has to be "enabled" first.
- **Moderate** in the Q&A Admin (open it from the QR codes and links area):
  **Approve** · **Reject** · **Display** (show it on the timer screen) · **Hide** ·
  **Answered** · **Edit** · **Delete**.
- **Export** the questions to **Excel** or **PDF** from the same page.

ℹ️ In Core Mode (after the trial, without a licence) questions cannot be accepted.

---

## vMix Integration

Full guide with screenshots: **[vMix Integration](vMix-Integration)**.

- **TimeCast → vMix:** vMix reads the timer from a URL as a Data Source — TimeCast does not push
  anything into vMix and needs no vMix API for this.
  - **📊 Full title (CSV URL)** — time, status, event title and message at once, with the
    ready-made title `TimeCast Timer.gtzip` (v12.14.14+)
  - **📡 Time only (Text URL)** — just the time, for a title of your own

  Both URLs are shown in **⚙️ Settings → vMix → "App → vMix"** and work from any computer on the network.
- **vMix → TimeCast** (needs the vMix Web Controller): the **Video Timer** overlay while a video
  plays, and **Tally** — the LCD strip shows whether the timer title is on Program or Preview.
  Tally is information only: it does not start, pause or stop the timer.

---

## Google Sheets Import

Full guide: **[Google Sheets Integration](Google-Sheets-Integration)**.

- Where: **⚙️ Settings → Data** tab → **External Data** (Google Sheets or Excel).
- Once connected, TimeCast **checks the sheet for changes automatically every 30 seconds** —
  there is nothing to switch on. Edit the sheet and the timeline follows.
- Columns: **Time | Speaker | Title | Note | Duration | Section**
  - **Time** as `HH:MM` (24-hour, e.g. `09:00`, `14:30`)
  - **Duration** is calculated automatically from the times
  - **Section** is optional (groups talks into sessions)
- Start from the template (**⬇️ Download Template** in the Data tab), so the columns are in the right order.

---

## Display Options

### HDMI timer (second screen)

- **View → Toggle HDMI Timer** or **Ctrl+H**
- Two separate windows can be used: the **Timer** (for the speaker) and the **Public Display**
  (for the audience), each on the monitor you choose.

### LCD strip

A small status strip on the admin screen (styled like a Stream Deck+ display). It shows, among
other things, the vMix status (Program / Preview / Offline) and the vMix video timer. It is part
of the screen — no extra hardware is needed. Not shown in Core Mode.

### Full screen

**F11** or **View → Full Screen**.

---

## Settings & Preferences

**⚙️ Settings** has these tabs:

| Tab | What you set there |
|---|---|
| **Display** | Title, logo (position and size), background colour, timer font, show the marker title on the timer; **sound** (sound, volume, play on Timer / Admin / both) |
| **Data** | External data: Google Sheets or Excel timeline |
| **Connection** | QR codes and links for other devices |
| **vMix** | vMix connection, Video Timer, the CSV / Text URLs, Timer Input — see [vMix Integration](vMix-Integration) |
| **Yeelight** | Bulbs, ON/OFF, brightness — see [Yeelight Integration](Yeelight-Integration) |
| **Companion** | Download the Stream Deck module — see [Companion Module](Companion-Module) |
| **License** | Activate / view your licence |
| **Language** | English / Ελληνικά — changes apply immediately |
| **Configuration** | Import / export the whole configuration, Recall (auto-backup), Clear All |

### Timer Settings

The warning threshold and the duration are **not** in ⚙️ Settings — they are on the **main
screen**, next to the timer:

- **Warning (sec)** — default **60 seconds**; e.g. `300` for a 5-minute warning
- Press the **💾** button next to it to save (it blinks until you do — Enter does not save)
- When time is up the timer turns red and keeps counting the **overtime**; it does not reset by
  itself.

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

### Session auto-save and Recall

- TimeCast Pro **auto-saves every 30 seconds** to
  `%AppData%\sovereign-event-timer\timer-auto-save.json`.
- To bring the last saved state back (for example after a crash), use **⏮️ Recall** in
  **⚙️ Settings → Configuration**.

### Save / load the whole conference

- **Files → Full Conference Export (JSON)** — **Ctrl+S** — saves everything to a `.json` file
- **Files → Full Conference Import (JSON)** — **Ctrl+O** — loads it back. ⚠️ It **replaces** the current
  timeline, messages and quizzes. **Success** appears only if everything was imported; otherwise
  **⚠️ Import incomplete** lists exactly what was not imported (and stays on screen until you press OK).
  Configurations with many quiz images or speaker photos (well over 10 MB) are supported (v13.1+).
- **Files → Import Timeline Only** — **Ctrl+Shift+O** — loads only the timeline

### Export the timeline

- **⚙️ Settings → Data → 📤 Export Timeline** creates an **Excel** file of the current timeline and
  opens the folder.
- Questions are exported to Excel / PDF from the **Q&A Admin** page.

---

## Tips & Best Practices

### Before your event

- ✅ Test everything a day before: timeline, HDMI timer, vMix, the phones of a couple of colleagues
  (QR codes), Yeelight bulbs if used.
- ✅ Keep a backup: **Files → Full Conference Export (JSON)**.
- ✅ Check your licence: **TimeCast™ Pro → About** (Ctrl+I).
- ✅ Help → **System Status** shows internet, licence and relay status in one place.

### During your event

- ⚠️ Do not press **Ctrl+Q** (exits) or **Ctrl+R** (reloads) while live.
- With Google Sheets, just edit the sheet — TimeCast picks up the changes within 30 seconds.
- Keep the HDMI timer on its own screen, facing the speaker.

### After your event

- **Files → Full Conference Export (JSON)** to keep the whole event.
- **📤 Export Timeline** for an Excel copy of the schedule; export the questions from the Q&A Admin.

---

## Common Workflows

### Conference with Google Sheets

1. **Preparation:** build the schedule from the template (**⬇️ Download Template**) in a Google
   Sheet; connect it in **⚙️ Settings → Data**.
2. **During the event:** edit the sheet whenever the schedule changes — the timeline follows
   within 30 seconds. Start each talk with **Start**, move on with **Next Event**.
3. **After:** **Files → Full Conference Export (JSON)**.

### Small event (manual setup)

1. **Preparation:** add a marker for each talk (press and hold on the timeline), then
   **Files → Full Conference Export (JSON)**.
2. **Day of the event:** **Files → Full Conference Import (JSON)**, open the HDMI timer (**Ctrl+H**).
3. **During:** Start / Pause, ±minutes, Next Event.

### Live production with vMix

1. **Preparation:** add the ready-made title and the CSV URL in vMix — see
   [vMix Integration](vMix-Integration).
2. **During:** the title in vMix follows the timer by itself (time, status, message). Start and
   stop the timer from TimeCast or from a Stream Deck ([Companion Module](Companion-Module)).
   Tally only shows whether the title is on air — it does not start the timer.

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
