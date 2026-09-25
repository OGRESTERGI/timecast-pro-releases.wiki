# 🎛️ Companion Module Guide

Complete guide to using TimeCast Pro with Bitfocus Companion and Stream Deck.

---

## 📖 Overview

The **TimeCast Pro Companion Module** allows you to control TimeCast Pro using:
- 🎚️ **Elgato Stream Deck** - Physical button controller
- 🖥️ **Bitfocus Companion** - Control software for production
- 📱 **Companion Web Interface** - Browser-based control
- 🎛️ **Any MIDI/OSC Controller** - Custom hardware

### Key Features

✅ **Playback Control** - Play, Pause, Stop, Reset timer
✅ **Event Navigation** - Next/Previous event
✅ **Questions Management** - Approve/Deny questions
✅ **Status Monitoring** - Timer values, event info
✅ **Visual Feedback** - Button colors change with state
✅ **Custom Triggers** - Automate complex workflows

---

## 🚀 Quick Setup

### Step 1: Install Bitfocus Companion

**Download:**
1. Visit: [Bitfocus Companion](https://bitfocus.io/companion)
2. Download latest version for Windows
3. Install (default settings)

**Supported Version:**
- Companion v3.0 or newer required
- TimeCast Pro module: the version that comes with your TimeCast Pro — shown next to the
  **Download Module** button (for example `timecast-pro-companion-1.3.103.tgz`)

### Step 2: Download and install the TimeCast Pro module

⚠️ The TimeCast Pro module is **not** in Bitfocus Companion's built-in module list — searching
for "TimeCast Pro" inside Companion will not find it. It is downloaded **from TimeCast Pro itself**.

**Download (in TimeCast Pro):**
1. **⚙️ Settings → Companion** tab
2. Click **Download Module** — you get a `.tgz` file (e.g. `timecast-pro-companion-1.3.103.tgz`)
3. The **Installation Guide** button next to it shows the same steps inside the app

**Companion on another computer?** Open this address in a browser on that computer to download
the module there: `http://<TimeCast-IP>:3000/api/companion/download-module`

**Install (in Companion):**
1. Open **Bitfocus Companion**
2. Go to the **Modules** tab → **Install from file**
3. Select the `.tgz` file
4. The module installs automatically
5. Add buttons from **TimeCast Pro**

💡 When you update TimeCast Pro, download the module again from the same place — each TimeCast
Pro version ships with the matching module.

### Step 3: Configure Connection

**In Companion:**
1. **Connections** tab → Click **TimeCast Pro** connection
2. **Configure:**
   - **IP Address:** `127.0.0.1` (same computer)
   - **Port:** `3000` (default)
   - Click **"Save"**

**Status:**
- 🟢 **Green:** Connected to TimeCast Pro
- 🔴 **Red:** Connection failed

**Troubleshooting:**
- Ensure TimeCast Pro is running
- Check IP address is correct
- Verify port 3000 is not blocked

---

## 🎮 Available Actions

### Playback Controls

**▶️ Play Timer**
- Starts countdown timer
- Same as clicking Play in TimeCast Pro

**⏸️ Pause Timer**
- Pauses timer at current time
- Press again to resume

**⏹️ Stop Timer**
- Stops timer
- Resets to event start time

**🔄 Reset Timer**
- Resets timer to current event start
- Doesn't stop if running

**⏩ Next Event**
- Jumps to next event on timeline
- Timer resets to new event

**⏪ Previous Event**
- Jumps to previous event
- Timer resets to previous event

---

### Questions Actions

**✅ Approve Question**
- Approves first pending question
- Moves to approved queue
- Starts auto-timer (if enabled)

**❌ Deny Question**
- Denies first pending question
- Removes from queue

**📋 Approve Specific Question**
- Specify question ID or index
- Example: Approve question #3

**🔄 Toggle Acceptance**
- Toggles "Accept Questions" on/off
- Same as clicking toggle in TimeCast Pro

---

### Display Actions

**🖥️ Toggle HDMI Timer**
- Shows/hides HDMI Timer window
- Same as Ctrl+H in TimeCast Pro

**📺 Toggle LCD Display**
- Enables/disables LCD strip display

**🌓 Toggle Clock Mode**
- Switches between countdown and clock mode

---

## 📊 Available Feedbacks

**Feedbacks** change button appearance based on TimeCast Pro state:

### Timer State Feedback

**Timer Running:**
- Button turns **green** when timer is running
- Button turns **red** when timer is stopped

**Timer Warning:**
- Button turns **yellow** at the warning threshold (default: last **1 minute** — set in the **Warning (sec)** field)
- Button turns **red** when timer expired

### Event Feedback

**Current Event:**
- Shows event name on button
- Updates when event changes

**Events Remaining:**
- Shows count of remaining events
- Example: "3 events left"

### Questions Feedback

**Pending Questions:**
- Shows count of pending questions
- Button turns **blue** when questions waiting
- Example: "5 questions"

**Questions Accepted:**
- Button shows **green PNG icon** when accepting questions
- Button shows **red PNG icon** when not accepting
- Button shows **yellow "Request!" icon** when someone tries to submit while closed (3-second flash)

### Quiz Feedback

**Quizzes Accepted:**
- Button shows **green PNG icon** when quiz voting is open
- Button shows **red PNG icon** when voting is closed
- Button shows **yellow "Request!" icon** when someone tries to vote while closed (3-second flash)

### Timer Mode Feedbacks (v8.7.0+)

**Reset Button Mode:**
- `reset_is_reset` — Normal reset mode (blue)
- `reset_is_set_active` — Armed marker can be set as active (green)
- `reset_is_set_active_disabled` — SET ACTIVE locked while timer is running (gray)

**Start/Pause Button:**
- `start_pause_disabled` — Button disabled when viewing a different marker than the active one

---

## 📈 Available Variables

**Variables** display real-time data from TimeCast Pro:

### Timer Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `$(timecast:timer)` | Current timer value | `00:25:30` |
| `$(timecast:timer_seconds)` | Timer in seconds | `1530` |
| `$(timecast:timer_running)` | Is timer running? | `true` / `false` |
| `$(timecast:timer_color)` | Current timer color | `green` / `yellow` / `red` |

### Event Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `$(timecast:current_speaker)` | Current speaker name | `John Doe` |
| `$(timecast:current_title)` | Current event title | `Keynote Presentation` |
| `$(timecast:current_company)` | Current company | `Tech Corp` |
| `$(timecast:next_speaker)` | Next speaker name | `Jane Smith` |
| `$(timecast:events_remaining)` | Events left | `3` |

### Questions Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `$(timecast:questions_pending)` | Pending questions count | `5` |
| `$(timecast:questions_approved)` | Approved questions count | `2` |
| `$(timecast:questions_total)` | Total questions | `7` |
| `$(timecast:questions_accepting)` | Accepting questions? | `yes` / `no` |

---

## 🎨 Example Button Configurations

### Example 1: Play/Pause Button

**Button Setup:**
1. **Action:** TimeCast Pro → Play/Pause Timer
2. **Feedback:**
   - Timer Running → Green background
   - Timer Stopped → Red background
3. **Text:** `▶️ PLAY\nPAUSE ⏸️`

**Behavior:**
- Shows green when timer running
- Shows red when timer stopped
- Toggles between play/pause

---

### Example 2: Timer Display Button

**Button Setup:**
1. **Text:** `⏱️\n$(timecast:timer)`
2. **Feedback:**
   - Normal → Green background
   - Warning threshold reached (default: last minute) → Yellow background
   - Expired → Red background

**Behavior:**
- Displays current timer value
- Changes color based on time remaining
- No action (display only)

---

### Example 3: Current Speaker Button

**Button Setup:**
1. **Text:**
   ```
   👤 $(timecast:current_speaker)
   🏢 $(timecast:current_company)
   ```
2. **Style:** Blue background
3. **Action:** None (display only)

**Behavior:**
- Shows current speaker and company
- Updates automatically when event changes

---

### Example 4: Next Event Button

**Button Setup:**
1. **Action:** TimeCast Pro → Next Event
2. **Text:**
   ```
   ⏩ NEXT
   $(timecast:next_speaker)
   ```
3. **Style:** Purple background

**Behavior:**
- Shows next speaker name
- Click to jump to next event

---

### Example 5: Questions Counter Button

**Button Setup:**
1. **Text:** `❓ Questions\n$(timecast:questions_pending)`
2. **Feedback:**
   - 0 questions → Gray background
   - 1+ questions → Blue background
3. **Action:** None (display only)

**Behavior:**
- Shows pending questions count
- Turns blue when questions waiting
- Visual reminder for moderator

---

### Example 6: Approve Question Button

**Button Setup:**
1. **Action:** TimeCast Pro → Approve First Question
2. **Text:** `✅\nAPPROVE`
3. **Feedback:**
   - Questions pending → Green (enabled)
   - No questions → Gray (disabled)

**Behavior:**
- Approves first pending question
- Grayed out when no questions
- Provides visual feedback

---

## 🎛️ Stream Deck Page Layout Example

### Page 1: Main Controls

```
┌────┬────┬────┬────┬────┬────┐
│ ⏱️ │ 👤 │ 📊 │▶️ │⏸️ │⏹️ │
│TIME│SPK │EVTS│PLAY│PAUS│STOP│
├────┼────┼────┼────┼────┼────┤
│ 🔄 │⏩ │⏪ │🖥️ │❓ │✅ │
│RSET│NEXT│PREV│HDMI│ Q's│APPR│
└────┴────┴────┴────┴────┴────┘
```

**Row 1:**
- Timer display
- Current speaker
- Events remaining
- Play/Pause/Stop controls

**Row 2:**
- Reset timer
- Next/Previous event
- Toggle HDMI Timer
- Questions count
- Approve question

---

## 🔧 Advanced Configuration

### Custom Presets

**TimeCast Pro module includes presets:**

1. **Companion** → **Buttons** tab
2. Click empty button slot
3. **Presets** panel → **TimeCast Pro**
4. Drag preset to button

**Available Presets:**
- ▶️ Play/Pause (with feedback)
- ⏹️ Stop Timer
- ⏩ Next Event
- ⏪ Previous Event
- ⏱️ Timer Display
- 👤 Current Speaker
- ❓ Questions Counter
- ✅ Approve Question

---

### Triggers (Automation)

**Example: Auto-start timer when event changes**

**Setup:**
1. **Triggers** tab → **Add Trigger**
2. **Condition:**
   - When: `$(timecast:current_speaker)` changes
3. **Action:**
   - TimeCast Pro → Play Timer

**Result:**
- Timer automatically starts when switching events

---

**Example: Alert when timer expires**

**Setup:**
1. **Triggers** tab → **Add Trigger**
2. **Condition:**
   - When: `$(timecast:timer_seconds)` = `0`
3. **Actions:**
   - Play sound alert
   - Flash Stream Deck button red
   - Send OSC message to other system

**Result:**
- Automated alert when time's up

---

### Multiple TimeCast Pro Instances

**Control multiple rooms/timers:**

**Setup:**
1. **Connections** → Add multiple TimeCast Pro connections
2. **Name them:**
   - "TimeCast Room A" (port 3000)
   - "TimeCast Room B" (port 3001)
3. **Create separate pages:**
   - Page 1: Room A controls
   - Page 2: Room B controls

---

## 🌐 Network Configuration

### Same Computer Setup

**TimeCast Pro and Companion on same PC:**

**Config:**
- IP: `127.0.0.1` or `localhost`
- Port: `3000`

**No special configuration needed.**

---

### Different Computers Setup

**TimeCast Pro on Computer A, Companion on Computer B:**

**TimeCast Pro (Computer A):**
1. Note your local IP:
   - Windows: `ipconfig` → IPv4: `192.168.1.100`

**Companion (Computer B):**
1. **Connections** → TimeCast Pro
2. **IP Address:** `192.168.1.100` (Computer A's IP)
3. **Port:** `3000`
4. **Save**

**Firewall:**
- Allow TimeCast Pro through Windows Firewall on Computer A
- Allow port 3000 inbound

---

## ❌ Troubleshooting

### Connection Failed

**Problem:** Companion shows red "Connection Failed"

**Causes:**
- TimeCast Pro not running
- Wrong IP address
- Firewall blocking port

**Solutions:**
1. **Check TimeCast Pro:**
   - Verify app is running
   - Check API is enabled (Settings → Questions → Enable API)

2. **Verify IP/Port:**
   - Same computer: `127.0.0.1` port `3000`
   - Different computer: Check actual IP with `ipconfig`

3. **Test connection:**
   - Open browser
   - Visit: `http://127.0.0.1:3000`
   - Should show TimeCast Pro API page

4. **Firewall:**
   - Windows Firewall → Allow TimeCast Pro
   - Allow port 3000 inbound

---

### Actions Not Working

**Problem:** Button press doesn't control TimeCast Pro

**Causes:**
- Connection lost
- Outdated module version
- API disabled

**Solutions:**
1. **Check connection status:**
   - Companion → Connections → Should be green

2. **Update module:**
   - Connections → TimeCast Pro → Check for updates
   - Rebuild module if needed

3. **Restart both apps:**
   - Close Companion
   - Close TimeCast Pro
   - Reopen TimeCast Pro first
   - Reopen Companion

---

### Variables Not Updating

**Problem:** `$(timecast:timer)` shows old value

**Causes:**
- Connection issue
- The installed module is older than your TimeCast Pro

**Solutions:**
1. **Reconnect:**
   - Companion → Connections → TimeCast Pro
   - Click "Reconnect"

2. **Reinstall the module that matches your TimeCast Pro:**
   - TimeCast Pro → **⚙️ Settings → Companion** → **Download Module**
   - Companion → **Modules** tab → **Install from file** → select the new `.tgz`
   - Restart Companion

---

## 📋 Module Version History

ℹ️ The module ships with TimeCast Pro. The exact version you have is shown in
**⚙️ Settings → Companion**, next to the Download Module button.

### v1.3.45
- ✅ PNG icon feedbacks for Questions/Quizzes (Accepted/Denied/Request!)
- ✅ Quiz mode feedbacks (`quizzes_accepted`, `quizzes_denied`, `quiz_notification`)
- ✅ Timer mode feedbacks (`reset_is_set_active`, `reset_is_disabled`, `start_pause_disabled`)
- ✅ New variables: `reset_button_mode`, `start_pause_enabled`
- ✅ Warning/End colors for quiz and questions timers (not just conference timer)
- ✅ Armed marker title shows speaker name via `armed_marker_title` variable

### v1.3.0
- ✅ Added questions management actions
- ✅ Added auto-timer variables
- ✅ Improved connection stability
- ✅ Added custom presets

### v1.2.0
- ✅ Added event navigation (Next/Previous)
- ✅ Added HDMI Timer toggle
- ✅ Added timer color feedback

### v1.1.0
- ✅ Initial release
- ✅ Basic playback controls
- ✅ Timer variables
- ✅ Connection management

---

## 🎓 Best Practices

### Button Organization

✅ **Group related controls:**
- Playback controls together (Play/Pause/Stop)
- Event navigation together (Next/Previous)
- Questions management together (Approve/Deny)

✅ **Use consistent colors:**
- Green: Positive actions (Play, Approve)
- Red: Negative actions (Stop, Deny)
- Blue: Information (Display variables)
- Purple: Navigation (Next/Previous)

✅ **Add visual feedback:**
- Use feedbacks to show state
- Button changes color = immediate confirmation

### Performance Tips

✅ **Limit variable polling:**
- Don't use 100+ variable buttons
- Impacts Companion performance
- Use variables only where needed

✅ **Use triggers wisely:**
- Too many triggers = slow system
- Combine conditions when possible

### Multi-Room Setup

✅ **Separate pages per room:**
- Page 1: Room A
- Page 2: Room B
- Page 3: Master control (both rooms)

✅ **Clear naming:**
- "Room A: Play Timer"
- "Room B: Next Event"
- Avoids confusion

---

## 📞 Support

**Companion Module Issues?**

📧 **Email:** support@timecast.eu
📖 **Companion Docs:** [Bitfocus Documentation](https://bitfocus.io/companion/docs)
🐛 **Report Bug:** [GitHub Issues](https://github.com/OGRESTERGI/timecast-pro-releases/issues)

**Include in support request:**
- TimeCast Pro version
- Companion version
- Module version
- Connection error messages
- Screenshots

---

**Next:** [Yeelight Integration →](Yeelight-Integration)
