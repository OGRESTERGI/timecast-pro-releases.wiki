# ❓ Questions System Guide

Complete guide to setting up and managing the real-time questions system in TimeCast Pro.

---

## 📖 Overview

The **Questions System** allows audience members to submit questions in real-time during your event, which moderators can approve, deny, and manage with automatic timers.

### Key Features

✅ **Real-time Submission** - Audience submits via web form (local network) or QR code (internet)
✅ **Auto-Timer** - Configurable countdown per question
✅ **Approve/Deny Controls** - Moderator approval workflow
✅ **Priority Queue** - Reorder questions by importance
✅ **Archive System** - Keep history of all questions
✅ **Multi-Client Sync** - Multiple moderators can manage questions
✅ **Remote QR Voting** - Audience worldwide submits questions via QR (available during 30-day trial and with Pro license)
✅ **Mode Isolation** - Questions mode cleanly separates from conference timer (Mode B)

---

## 🚀 Quick Setup

### Step 1: Enable Questions API

1. **Open TimeCast Pro**
2. **Menu** → **Settings** → **Questions**
3. **Enable API:**
   - ✅ Check **"Enable Questions API"**
   - **Port:** 3000 (default)
   - Click **"Save"**

**Status Indicator:**
- 🟢 Green: API running
- 🔴 Red: API stopped

### Step 2: Enable Question Acceptance

1. Look for **Questions Panel** (bottom of main window)
2. Find **"Accept Questions"** toggle button
3. Click to enable (turns green)

**Status:**
- 🟢 **Green (Accepting)**: New questions are being collected and shown to moderators
- 🔴 **Red (Denied)**: Questions still arrive but are not displayed to moderators

**Note:** Audience submissions always reach the server regardless of the acceptance toggle — the toggle controls the moderator's view only. Core Mode (post-trial restricted mode) cannot accept questions. Activate a license to enable this feature.

### Step 3: Share Submission Form

**Get the URL:**
```
http://[YOUR-IP]:3000/submit
```

**Examples:**
- Same computer: `http://localhost:3000/submit`
- Same network: `http://192.168.1.100:3000/submit`
- Public IP: `http://[your-public-ip]:3000/submit`

**Share with audience:**
- Display QR code on screen
- Include in event materials
- Post in chat/social media

---

## 🌐 Submission Form Details

### What Audience Sees

```
┌─────────────────────────────────────┐
│  📝 Submit Your Question            │
│                                     │
│  Name: [___________]                │
│  Email: [___________] (optional)    │
│                                     │
│  Question:                          │
│  [________________________]         │
│  [________________________]         │
│  [________________________]         │
│                                     │
│  [Submit Question]                  │
└─────────────────────────────────────┘
```

### Form Fields

**Name:** (Required)
- Person's name
- Displayed to moderator
- Example: "John Smith"

**Email:** (Optional)
- Contact information
- Not displayed publicly
- For follow-up if needed

**Question:** (Required)
- The actual question text
- Max length: 500 characters
- Plain text only

### After Submission

**Success:**
```
✅ Question submitted successfully!
Your question is now in the queue.
A moderator will review it shortly.
```

**Error:**
```
❌ Failed to submit question.
Please check your connection and try again.
```

---

## 🎛️ Moderator Controls

### Questions Panel Layout

```
┌─────────────────────────────────────┐
│  ❓ Questions (3)         [Accept] │
├─────────────────────────────────────┤
│  📋 Pending (2)                     │
│  ┌───────────────────────────────┐ │
│  │ 👤 John Smith                 │ │
│  │ ❓ What is the pricing model? │ │
│  │ [✅ Approve] [❌ Deny] [⏱️ 3:00]│ │
│  └───────────────────────────────┘ │
│  ┌───────────────────────────────┐ │
│  │ 👤 Jane Doe                   │ │
│  │ ❓ Do you offer discounts?    │ │
│  │ [✅ Approve] [❌ Deny]         │ │
│  └───────────────────────────────┘ │
├─────────────────────────────────────┤
│  ✅ Approved (1)                    │
│  ┌───────────────────────────────┐ │
│  │ 👤 Mike Johnson               │ │
│  │ ❓ Can I get a demo?          │ │
│  │ ⏱️ Timer: 02:15 remaining     │ │
│  │ [Archive]                     │ │
│  └───────────────────────────────┘ │
└─────────────────────────────────────┘
```

### Approving Questions

**Method 1: Click Approve Button**
1. Click **✅ Approve** next to question
2. Question moves to **"Approved"** section
3. Auto-timer starts (if enabled)
4. Question highlighted in green

**Method 2: Keyboard Shortcut**
1. Select question (click on it)
2. Press **Ctrl+A**
3. Question approved

**What Happens:**
- Question moved to approved queue
- Timer starts (configurable duration)
- Sound notification (optional)
- Synced to all connected clients

### Denying Questions

**Method 1: Click Deny Button**
1. Click **❌ Deny** next to question
2. Question removed from queue
3. Confirmation dialog (optional)

**Method 2: Keyboard Shortcut**
1. Select question
2. Press **Ctrl+D**
3. Question denied

**What Happens:**
- Question removed from panel
- Sent to archive (if enabled)
- Submitter not notified

### Reordering Questions

**Drag and Drop:**
1. Click and hold question
2. Drag up/down in list
3. Release to drop in new position

**Priority Markers:**
- 🔴 High priority (answered first)
- 🟡 Medium priority
- 🟢 Low priority

**Set Priority:**
- Right-click question
- Select **"Set Priority"** → High/Medium/Low

---

## ⏱️ Auto-Timer System

### How Auto-Timer Works

When a question is **approved**, an automatic countdown timer starts:

**Purpose:**
- Allocate specific time per question
- Keep Q&A session on schedule
- Visual reminder for speakers/moderators

**Timer Display:**
```
⏱️ Timer: 03:00 remaining
⏱️ Timer: 02:45 remaining
⏱️ Timer: 00:30 remaining ⚠️
⏱️ Timer: 00:00 EXPIRED 🔴
```

### Configuring Auto-Timer

**Settings:**
1. **Menu** → **Settings** → **Questions**
2. **Auto-Timer Duration:**
   - 30 seconds
   - 1 minute
   - 2 minutes (default)
   - 3 minutes
   - 5 minutes
   - 10 minutes
   - Custom (enter manually)

3. **Timer Behavior:**
   - ✅ **Auto-start on approve** (default)
   - ⏸️ **Manual start** (click to start)
   - ⏱️ **After 0:00 it keeps counting overtime** until you hide the question, cancel it or show the next one
   - 📁 **Auto-archive after expiry**

4. **Warnings:**
   - ⚠️ Warning at: **60 seconds** remaining (fixed for the questions timer)
   - 🔴 Red warning at: 0 seconds (expired)
   - 🔔 Sound alert (optional)

### Manual Timer Control

**Pause Timer:**
- Click **⏸️ Pause** button on question
- Timer freezes at current time

**Resume Timer:**
- Click **▶️ Resume** button
- Timer continues countdown

**Reset Timer:**
- Click **🔄 Reset** button
- Timer resets to configured duration

**Skip Timer:**
- Click **⏭️ Skip** button
- Timer immediately expires
- Question auto-archived (if enabled)

---

## 📁 Archive System

### What is the Archive?

The **Archive** stores all handled questions:
- ✅ Approved and answered questions
- ❌ Denied questions (optional)
- ⏱️ Expired timer questions

### Viewing Archive

**Open Archive:**
1. Questions Panel → Click **"Show Archive"** button
2. Or **Menu** → **View** → **Questions Archive**

**Archive Display:**
```
┌─────────────────────────────────────┐
│  📁 Questions Archive (15 total)    │
├─────────────────────────────────────┤
│  ✅ Approved (10)                    │
│  ❌ Denied (3)                       │
│  ⏱️ Expired (2)                      │
├─────────────────────────────────────┤
│  Filter: [All ▼] Search: [____]    │
├─────────────────────────────────────┤
│  2025-11-15 10:30 - John Smith      │
│  "What is the pricing model?"       │
│  Status: ✅ Approved, ⏱️ 3:00       │
│  ─────────────────────────────────  │
│  2025-11-15 10:28 - Jane Doe        │
│  "Do you offer discounts?"          │
│  Status: ❌ Denied                  │
└─────────────────────────────────────┘
```

### Archive Actions

**Search:**
- Type in search box
- Filters by name or question text

**Filter by Status:**
- All questions
- Approved only
- Denied only
- Expired only

**Export Archive:**
1. Click **"Export"** button
2. Choose format:
   - 📄 Excel (.xlsx)
   - 📋 CSV (.csv)
   - 📑 PDF (.pdf)

**Upvotes in exports:** the *Upvotes* column counts **every** vote a question received — both
from people on your local WiFi and from those who scanned the QR code. It matches the number
shown on screen in Questions Admin.

> ℹ️ **Before v12.14.1** the exported reports counted only votes cast from the local network.
> Votes from QR participants were missing, so a question voted entirely from phones could be
> exported as `0`. The figure on screen was always correct — only the reports were affected.
> If you kept reports from an earlier version, re-export them from this version to get the
> real numbers.

**Clear Archive:**
1. Click **"Clear Archive"** button
2. Confirm deletion
3. All archived questions removed

---

## 🌐 Remote Voting via QR Code

### Overview

During the **30-day trial** or with a **Pro license**, you can enable **Remote Voting** — audience members worldwide can submit questions by scanning a QR code, without needing to be on the same WiFi network.

**How it works:**
- Questions are relayed through the **timecast.eu** relay server
- A unique **Session Code** (8 uppercase characters, e.g. `ZCYAHREW`) is generated
- The QR code links to a hosted submission form at `timecast.eu/vote/ZCYAHREW`
- Sessions remain active for **7 days** or until a new QR is generated

### Setup

1. Open **Questions Admin** panel
2. Select **"🌐 Remote Voting QR"** mode
3. Click **"Generate New QR"**
4. Display the QR code on screen for your audience
5. Enable acceptance toggle (green) so moderators can see incoming questions

> ⚠️ **"Generate New QR" starts a completely fresh session.** It **deletes all existing
> questions** and invalidates the previous QR code — anyone still holding the old code can
> no longer submit. The app asks you to confirm before doing this.
>
> Use it between sessions or events, not to "refresh" a QR that is already working. A working
> QR needs no refreshing: it stays valid for 7 days and survives app restarts.

**Session persistence:**
- The QR session survives app restarts and window closes
- Only expires after 7 days or when you generate a new QR
- Expiry countdown shown: "Expires 3d 8h 12m"

### Requirements

- ✅ Active 30-day trial **or** Pro license (remote voting disabled only in Core Mode)
- ✅ Internet connection on the TimeCast Pro computer
- ❌ No firewall configuration needed (outbound relay)

### Auto-fallback to Local Mode

If neither trial nor license is present (Core Mode), or the relay is unavailable:
- System automatically falls back to **Local mode**
- Audience uses the local network URL instead
- No manual intervention required

---

## 🔧 Advanced Settings

### Network Configuration

**Local Network Access:**

If audience is on same WiFi/LAN:

1. Find your local IP:
   - Windows: `ipconfig` in Command Prompt
   - Look for **"IPv4 Address"**: `192.168.1.100`

2. Share URL:
   ```
   http://192.168.1.100:3000/submit
   ```

3. **Firewall:**
   - Allow TimeCast Pro through Windows Firewall
   - Allow port 3000 inbound

**Public Internet Access:**

⚠️ **Not recommended for security reasons**, but possible:

1. **Port Forwarding:**
   - Router settings → Port Forwarding
   - Forward port 3000 to your PC's local IP

2. **Find Public IP:**
   - Visit: whatismyip.com
   - Note your public IP: `203.0.113.42`

3. **Share URL:**
   ```
   http://203.0.113.42:3000/submit
   ```

**Better Alternative: Use Cloudflare Tunnel or ngrok for secure public access.**

### Custom Submission Form

**Advanced:** Create custom HTML form:

```html
<!DOCTYPE html>
<html>
<body>
  <form action="http://localhost:3000/api/questions" method="POST">
    <input type="text" name="name" placeholder="Your Name" required>
    <input type="email" name="email" placeholder="Email (optional)">
    <textarea name="question" placeholder="Your Question" required></textarea>
    <button type="submit">Submit</button>
  </form>
</body>
</html>
```

**API Endpoint:**
```
POST http://localhost:3000/api/questions
Content-Type: application/json

{
  "name": "John Smith",
  "email": "john@example.com",
  "question": "What is the pricing model?"
}
```

### Multi-Moderator Setup

**Multiple TimeCast Pro instances** can manage questions simultaneously:

**Setup:**
1. All instances connect to same API server
2. First instance: Enable API (port 3000)
3. Other instances: Connect to first instance's IP
4. All moderators see same questions in real-time

**Sync:**
- ✅ Questions synced across all clients
- ✅ Approve/deny actions synced
- ✅ Timer status synced
- ✅ Archive synced

---

## 📊 Best Practices

### Before Your Event

✅ **Test the system:**
- Enable API
- Submit test questions
- Practice approve/deny workflow
- Test timer functionality

✅ **Configure settings:**
- Set auto-timer duration (recommend 2-3 minutes)
- Enable auto-archive
- Configure sound alerts

✅ **Prepare submission method:**
- Create QR code for submission URL
- Test on mobile devices
- Verify firewall allows connections

### During Your Event

✅ **Monitor incoming questions:**
- Keep Questions Panel visible
- Assign dedicated moderator
- Approve relevant questions quickly

✅ **Use auto-timer:**
- Keep Q&A session on schedule
- Visual reminder for speakers
- Auto-archive after answering

✅ **Communicate with audience:**
- Display submission URL on screen
- Announce "Questions open" / "Questions closed"
- Thank participants for questions

### After Your Event

✅ **Export questions:**
- Save archive to Excel/PDF
- Keep for records
- Share with speakers if needed

✅ **Disable acceptance:**
- Turn off "Accept Questions" toggle
- Prevents new submissions

---

## ❌ Troubleshooting

### Problem: Questions not appearing

**Causes:**
- API not enabled
- Network connection issue
- Acceptance toggle is red (questions arrive but are hidden from moderator view)

**Solutions:**
1. **Check API status:**
   - Settings → Questions → Verify API enabled
   - Status should be 🟢 Green

2. **Check acceptance toggle:**
   - Questions Panel → Toggle should be green (to show incoming questions to moderators)
   - Core Mode: Feature disabled (upgrade needed)
   - Note: Questions are always received by the server — the toggle only controls moderator visibility

3. **Test submission:**
   - Open browser
   - Visit: `http://localhost:3000/submit`
   - Submit test question
   - Should appear in panel (if acceptance toggle is green)

---

### Problem: Submission form not loading

**Causes:**
- Wrong URL
- API not running
- Firewall blocking port

**Solutions:**
1. **Verify URL:**
   - Correct: `http://localhost:3000/submit`
   - Check IP address if on network

2. **Check API:**
   - Settings → Questions → API should be enabled
   - Click "Restart API"

3. **Test locally first:**
   - Open on same computer: `http://localhost:3000/submit`
   - If works → network/firewall issue
   - If doesn't work → API issue

---

### Problem: Auto-timer not starting

**Causes:**
- Auto-timer disabled
- Manual start mode enabled

**Solutions:**
1. **Check settings:**
   - Settings → Questions → Auto-Timer
   - ✅ Enable "Auto-start on approve"

2. **Manual start:**
   - Click **▶️ Start** button on question
   - Timer begins countdown

---

## 🎓 Example Workflows

### Workflow 1: Conference Q&A Session

**Setup:**
- Auto-timer: 3 minutes per question
- Auto-archive: Enabled
- Sound alerts: Enabled

**During Event:**
1. Speaker presents (30 minutes)
2. Q&A session starts (15 minutes)
3. Moderator approves 5 questions (3 min each)
4. Timers ensure all 5 questions answered
5. Auto-archive keeps record

---

### Workflow 2: Live Stream Q&A

**Setup:**
- Display submission URL on stream overlay
- Moderator filters inappropriate questions
- High priority for best questions

**During Event:**
1. Audience submits questions via URL
2. Moderator approves/denies in real-time
3. Streamer answers approved questions
4. Questions archived automatically

---

### Workflow 3: Panel Discussion

**Setup:**
- Multiple moderators
- No auto-timer (organic flow)
- Manual archive after discussion

**During Event:**
1. Audience submits throughout panel
2. Moderators select best questions
3. Panel addresses approved questions
4. Moderators manually archive when done

---

## 📞 Support

**Questions System Issues?**

📧 **Email:** support@timecast.eu
📖 **Docs:** [User Guide](User-Guide) | [Troubleshooting](Troubleshooting)
🐛 **Report Bug:** [GitHub Issues](https://github.com/OGRESTERGI/timecast-pro-releases/issues)

---

**Next:** [Companion Module →](Companion-Module)
