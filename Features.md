# TimeCast Pro Features

## Core Timer Features

### Professional Display
- **Custom background colour and timer font** - The state colours are fixed: normal, 🟠 orange at the warning threshold, 🔴 red when time is up
- **Multiple fonts** - Choose from system fonts or custom typography
- **Scalable size** - Adjust font size with + / - buttons
- **Countdown with overtime** - Counts down, then keeps running past zero in a
  pulsing overtime state (there is no count-up / stopwatch mode)
- **Warning thresholds** - Visual alerts when time is running out
- **Full-screen HDMI output** - Dedicated timer window for presentation displays

### Clock Mode
- Real-time clock display
- Perfect for conference room displays
- Automatic sync with system time

---

## Integration Features

### vMix Integration
- **Full title (CSV URL)** - vMix reads time, status, event title and message to the speaker from a URL, with a ready-made title (`TimeCast Timer.gtzip`) — no Title Designer needed
- **Time only (Text URL)** - Just the time, for a title of your own
- **Works across the network** - vMix can run on another computer
- **Video timer** - Remaining time of a video playing in vMix, shown as an overlay in TimeCast
- **Tally** - Shows whether the timer title is on Program or Preview (information only)
- **Auto-discovery** - Find vMix instances on your network

### Google Sheets Integration
- **Import timeline** - Load your event schedule from spreadsheets
- **Columns**: Time | Speaker | Title | Note | Duration | Section
- **Auto-calculate durations** - TimeCast computes time differences
- **Real-time monitoring** - Detect changes in your spreadsheet
- **One-click connection** - Paste the sheet's normal link (shared as "Anyone with the link") and press Connect — checked for changes every 30 seconds

### Bitfocus Companion Module
- **Stream Deck integration** - Physical button control
- **Custom feedbacks** - Visual status on your Stream Deck
- **Remote control** - Start, pause, reset, add/remove time, next event, saved messages, flash, HDMI, questions/quiz acceptance
- **Variable support** - Display timer values on buttons
- **Easy installation** - Download from TimeCast Pro (Settings → Companion), import in Companion with **Import module package**

### Yeelight RGB Bulbs
- **Auto-discovery** - Find bulbs on your network
- **Color control** - Change bulb colors based on timer status
- **Brightness adjustment** - Control light intensity
- **Timer colours** - Green running · orange at the warning threshold · red when time is up · blue when paused
- **Flash** - The Flash button (in TimeCast or Companion) makes the bulbs flash 3 times
- **Multiple bulb support** - Control several bulbs simultaneously

---

## Event Management

### Marker System
- **Create time markers** - Mark important moments in your event
- **Speaker field** - Dedicated speaker name per marker (displayed before title everywhere)
- **Source tracking** - See if markers came from Excel, Google Sheets, or manual entry
- **Timeline visualization** - Visual representation of your event flow
- **Active marker highlighting** - See current position in timeline; red highlight suppressed during Questions/Quiz mode
- **Armed marker preview** - Yellow PREVIEW row in Live Event Timeline shows next armed marker
- **Export markers** - Save your timeline for future use
- **Recall (Επαναφορά)** - Restore timeline from auto-backup with full speaker/duration data

### Questions Management
- **Auto-timer** - Automatically track Q&A session duration
- **Moderation** - Approve, reject, display, hide, mark answered, edit, delete; filters and sorting
- **Real-time sync** - All clients see the same queue
- **Accept/Deny toggle** - Open or close the audience form; when closed, the moderator sees a "Request" notification if someone tries to send
- **Remote voting via QR** - Audience submits from any device via QR code (available during trial & with Pro license)
- **Remote sessions** - Valid for 7 days; "Generate New QR" starts a new session and deletes all questions
- **Mode isolation** - Questions mode locks conference timer controls for clean separation

### Quiz / Poll System
- **Live audience polls** - Create and run multiple-choice quizzes in real-time
- **QR code voting** - Audience votes from any device via QR code (available during trial & with Pro license)
- **Results overlay** - Live results display (quiz-results page) for projection or streaming
- **Timer with +/- controls** - Adjust quiz time while poll is running
- **Google Sheets import** - Load quiz questions directly from a Google Sheet
- **Accept/Deny toggle** - Control when voting is open
- **Mode isolation** - Quiz mode locks conference timer controls for clean separation

### Session Auto-Save
- **Automatic state preservation** - Like vMix's session continuity
- **Auto-save every 30 seconds** - Restore the last state with **⏮️ Recall** (Settings → Configuration)
- **Settings persistence** - Remember your preferences
- **No data loss** - Your configuration is always saved

---

## Data & Export

### Excel Integration
- **Import timeline** - Load schedules from .xlsx files
- **Export Timeline** - Save the current timeline as an Excel file
- **Template download** - Get the correct format instantly
- **Live monitoring** - Edit and save the Excel file; TimeCast picks up the changes (📂 Open file opens it)

### PDF Reports
- **Questions report** - Statistics per speaker and company, with the conference timeline (from the Q&A Admin)
- **Quiz report** - Results of the quizzes (from the Quiz Admin)
- **Pagination support** - Properly formatted multi-page reports

### AI-Powered Features
- **Company name normalization** - Intelligent name formatting
- **Smart suggestions** - Learn from your data patterns

---

## Professional Tools

### Multi-Client Architecture
- **Socket.IO based** - Real-time communication
- **10+ concurrent connections** - Support for large teams
- **Synchronized state** - All clients see the same data
- **Ghost client cleanup** - Automatic disconnection management

### Language Support
- **English** - Full interface translation
- **Greek** - Native Greek language support
- **Dynamic switching** - Change language without restart

### Developer Tools
- **F12 DevTools** - Password protected access
- **Console logging** - Detailed operation logs
- **Error handling** - Enterprise-grade error management

---

## 3-Mode Operation System

TimeCast Pro operates in three mutually exclusive modes:

| Mode | Description | Timer Controls |
|------|-------------|----------------|
| **Mode A – Conference Timer** | Normal operation with markers timeline | ✅ Full control |
| **Mode B – Questions Mode** | Questions Accepted; audience Q&A session active | 🔒 Locked (unless "Managed by Administrator") |
| **Mode C – Quiz Mode** | Quizzes Accepted; live poll active | 🔒 Locked |

**Key behaviors:**
- Entering Mode B or C clears the active (red) marker highlight — markers can be freely edited
- Returning to Mode A restores the previously active marker

### Why a button is greyed out

Nothing is disabled arbitrarily — each lock prevents a specific mistake during a live event.

**In Questions Mode**, the behaviour depends on the *Managed by Administrator* setting:

| Button | Questions Mode (auto-timer) | Questions Mode (Managed by Administrator) |
|--------|------------------------------|--------------------------------------------|
| **Start / Pause** | 🔒 Locked — the question's own timer is driving | ✅ You control the timer |
| **Reset (⏮)** | 🔒 Locked | ✅ Available |
| **± time buttons** | 🔒 Locked | ✅ Available |
| **Next Event** | 🔒 Locked | 🔒 **Still locked** — the timeline must not advance mid-question |

In **Quiz Mode**, and while a quiz results overlay is on screen, the timer controls
keep whatever state they had — the quiz drives the display until it is closed.

**In normal operation:**

| Situation | What you see | Why |
|-----------|--------------|-----|
| Viewing the marker that is running | **⏮ Reset** | Restart this speaker's time |
| A marker is armed, timer stopped | **🟡 SET ACTIVE** (gold) | Make that marker the running one |
| Timer running, no locked marker | **SET ACTIVE** greyed | You cannot switch marker mid-run — pause or reset first |
| Timer running, viewing a *different* marker | **🔴 GO TO ACTIVE** (red) | Jump back to the marker actually running |
| Viewing a different marker than the running one | **Start/Pause** greyed | Stops you starting the wrong speaker's timer |

That last pair is the important one: while the timer runs, browsing the timeline is
safe, but you cannot start a different marker by accident. Press **GO TO ACTIVE** to
return to the running one.

---

## Editions Comparison

> **Note:** Core Mode is not a separate product. It is a restricted fallback mode that becomes available only after the 30-day trial expires without license activation. There is only ONE application to download.

| Feature | Core Mode (post-trial) | TimeCast Pro |
|---------|---------------------|--------------|
| Basic Timer | ✅ | ✅ |
| Custom Colors | ❌ | ✅ |
| Markers | ❌ | ✅ |
| Speaker Field | ❌ | ✅ |
| Google Sheets | ❌ | ✅ |
| vMix Integration | ❌ | ✅ |
| Companion Module | ❌ | ✅ |
| Yeelight Control | ❌ | ✅ |
| Settings Panel | ❌ | ✅ |
| Language Selection | English only | ✅ |
| PDF Export | ❌ | ✅ |
| Questions Manager | ❌ | ✅ |
| Quiz / Poll System | ❌ | ✅ |
| Remote QR Voting | ❌ | ✅ (+ during trial) |

---

## SpeakerTabs

SpeakerTabs is an integrated module that provides **live electronic speaker name plates** for conference tables, synced in real-time with the TimeCast Pro timeline.

### Display Features
- **Speaker name & title** - Large, readable display for each table position
- **Speaker photos** - Full-screen headshot display per seat
- **Logo display** - Conference logo shown in standby (fit-to-screen)
- **Photo lightbox** - Click any photo to enlarge (drag-aware: drag doesn't trigger lightbox)

### Roster & Seat Management
- **Speaker roster** - Manage all speakers with name, title, and photo
- **Seat assignment** - Assign speakers to physical seat positions
- **Color customization** - Per-seat color picker for name plate backgrounds
- **Meeting load** - Import a meeting configuration; seats auto-link to roster speakers by name

### Photo Management
- **Photo upload** - Per-speaker headshot upload (JPG)
- **Live sync** - Photos update instantly across all connected displays via WebSocket
- **Timeline integration** - Speaker photos appear inside timeline markers on admin panel
- **Export/Import** - Photos included in configuration JSON backup (base64)
- **Migration** - Automatic photo re-linking on meeting load

### Timeline Synchronization
- **Auto-advance** - SpeakerTabs display updates automatically when markers change
- **Stable marker IDs** - Permanent IDs ensure correct photo ↔ marker mapping after restart
- **Recall support** - Full photo restore after timeline Recall (⏮️)

### Access URLs (shared port 3000)
- **Control panel**: `http://localhost:3000/speakertabs-admin.html`
- **Display**: `http://localhost:3000/speakertabs.html`
- **Single name plate (SpeakerCard)**: `http://localhost:3000/speakertabs-display.html`

---


## Spin Wheel

A **numbered** prize wheel for raffles and giveaways. You enter how many participants
there are and the wheel builds itself from the numbers **1 to N** - each attendee holds
a matching number (badge, ticket or seat). It runs on its own display page and is driven
from the settings panel on that page.

### Features
- **Participants** - Set the count (2-500); the wheel fills with 1..N
- **Remove #** - Take a specific number out before spinning (someone left the room)
- **Center image** - One image in the middle of the wheel, e.g. your event or sponsor logo
- **Spin duration** - Adjustable from 3 to 15 seconds
- **Winners list** - Every drawn number is kept in a side panel
- **Celebration** - Confetti and applause on each win
- **Standby mode** - Animated emoji rain between draws, with a searchable emoji picker
- **Realistic spin** - The pointer bounces off each peg as the wheel slows down
- **Synced** - All open displays show the same wheel and the same result
- **Reset** - Clears the winners and puts every number back on the wheel

### Access URL (shared port 3000)
- **Display**: `http://localhost:3000/spin-wheel-display.html`

---

## Sponsor Wall

A **continuously scrolling strip of sponsor logos**, useful during breaks and before the
event starts. It can run full-screen or as an overlay inside vMix.

### Features
- **Scrolling strip** - Horizontal or vertical, with adjustable speed, gap and faded edges
- **Logo management** - Upload logos and drag them to reorder
- **Sizing** - Set a common logo height, or normalise all logos to the same width/height
- **Watch folder** - Point it at a folder and new logos are picked up automatically
- **Text items** - Mix text messages in with the logos, with their own font, size and colour
- **Placement** - Position the strip at the top, centre or bottom, over a custom background
- **Separate control and overlay pages** - Operate from one screen, project the other
- **QR access** - Both pages reachable by QR code from the admin panel
- **Import/Export** - Save and reload a full sponsor set between events

### Access URLs (shared port 3000)
- **Control panel**: `http://localhost:3000/sponsor-control.html`
- **Display overlay**: `http://localhost:3000/sponsor-overlay.html`

---

## Connected Devices

A live list of **every screen, phone and tablet** currently connected to TimeCast Pro,
grouped by role - timer displays, public displays, quiz voters and question authors.
Useful for confirming before a session that every screen in the room is actually online.

## HDMI Split (Dual Window)

TimeCast Pro supports a **dual-window display** architecture for conference and broadcast environments:

| Window | Purpose | Controls |
|--------|---------|---------|
| **Admin Monitor** | Timer controls, operator view | Full admin UI |
| **Public Display** | Clean timer output for projection/screen | Header only, no controls |

- **Monitor selector** - Choose which physical monitor each window appears on
- **Session persistence** - Monitor selections saved and restored on restart
- **Clean shutdown** - Both windows close properly on app exit
- **Recall/Import** - Window layout restored along with timeline data

---

## Diagnostics & Crash Reporting

TimeCast Pro records a **separate, detailed log for every session**, so a problem can be
investigated even when the app closed without showing an error.

- **One log per session** - Written continuously, so it survives an unexpected shutdown
- **Automatic crash detection** - A session that did not close cleanly is marked `-CRASHED` on the next start
- **Freeze detection** - "Not Responding" states and failed internal processes are recorded
- **Memory tracking** - A reading every 30 seconds, which distinguishes a gradual leak from a one-off crash
- **Network and QR events (v13.5+)** - When the local network or the internet is lost or comes back, what the projectors showed, which online sessions existed, when online questions stopped and resumed, and how many Quiz votes were recovered after an outage — written only when something changes
- **Self-recovering main window (v14.4+)** - If the window turns white, it reloads by itself; the computer's memory at that moment is logged and included in the error report
- **Stays awake (v14.4+)** - No sleep, no screen off, no screen saver while TimeCast Pro is open; a warning at startup when Windows is waiting to restart for updates
- **One-click reporting** - Help → 📧 Send Error Report attaches the relevant logs automatically, including an older crash rather than only the most recent one
- **Separate retention** - Crashed and normal sessions are kept independently, so ordinary use never overwrites a crash report

Menu → Help → 🗂️ **Open Session Logs** opens the folder
(`%AppData%\sovereign-event-timer\logs\`). See [Troubleshooting](Troubleshooting) for details.

---

## Performance

- **v8CacheOptions** - 15-20% faster startup
- **Optimized memory usage** - Efficient resource management
- **Reduced logging** - Production-optimized output
- **Auto-cleanup** - Automatic removal of unused resources

---

For detailed setup instructions, see [Installation](Installation) and [User Guide](User-Guide).

---

**Last Updated:** September 2026
