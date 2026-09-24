# 💡 Yeelight Integration Guide

Complete guide to using Yeelight smart bulbs as visual timer alerts with TimeCast Pro.

---

## 📖 Overview

**Yeelight Integration** turns your smart bulbs into visual countdown indicators:
- 🟢 **Green** - Normal time remaining
- 🟡 **Yellow** - Warning — the warning threshold (default: last **1 minute** — set in the **Warning (sec)** field)
- 🔴 **Red** - Time expired
- ⚫ **Off** - Timer stopped

### Use Cases

✅ **Conference Rooms** - Visual time alerts for speakers
✅ **Live Streams** - On-camera time indicators
✅ **Recording Studios** - Non-intrusive time warnings
✅ **Theaters** - Backstage cue lights
✅ **Meeting Rooms** - Time management without screens

---

## 🛒 Compatible Devices

### Supported Yeelight Models

**Color Bulbs (Recommended):**
- ✅ Yeelight Smart LED Bulb (Color)
- ✅ Yeelight LED Smart Bulb W3 (Color)
- ✅ Yeelight LED Bulb 1S (Color)
- ✅ Yeelight Smart Bulb W4 Lite (Color)

**White Bulbs (Limited):**
- ⚠️ Yeelight Smart LED Bulb (White)
- ⚠️ Yeelight LED Bulb 1S (Dimmable)

**Note:** White-only bulbs can only dim (no color), limiting visual feedback.

**Light Strips:**
- ✅ Yeelight LED Lightstrip Plus
- ✅ Yeelight Lightstrip 1S

**Other Devices:**
- ✅ Yeelight Smart LED Ceiling Light
- ✅ Yeelight Bedside Lamp
- ⚠️ Yeelight GU10 Spotlight (limited API)

**Where to Buy:**
- Amazon: ~$15-30 per bulb
- AliExpress: ~$10-20 per bulb
- Official Yeelight store

---

## 🚀 Quick Setup

### Step 1: Install Yeelight Bulb

**Physical Installation:**
1. Screw Yeelight bulb into standard E26/E27 socket
2. Turn on power switch
3. Bulb blinks → Ready for setup

**Yeelight App Setup:**
1. Download **"Yeelight"** app (iOS/Android)
2. Create account or login
3. Tap **"+"** → **Add Device**
4. Follow in-app instructions to connect bulb to WiFi
5. Name the bulb (e.g., "Speaker Timer Light")

**Important:** Bulb must be on **same WiFi network** as TimeCast Pro computer.

---

### Step 2: Enable LAN Control

**This is REQUIRED for TimeCast Pro to control the bulb:**

1. **Open Yeelight app**
2. **Tap on your bulb**
3. **Tap settings icon (⚙️)** in top-right
4. **Scroll down** to **"LAN Control"**
5. **Toggle ON** ✅

**Status:**
- 🟢 **ON** - TimeCast Pro can control bulb
- 🔴 **OFF** - Bulb only controlled by app

**Note:** LAN Control must remain ON. If you reset the bulb, you must re-enable this setting.

---

### Step 3: Find Bulb IP Address

**Method 1: Yeelight App**
1. Tap on bulb
2. Tap settings (⚙️)
3. Tap **"Device Info"**
4. Look for **"IP Address"**: `192.168.1.150`
5. Note this IP address

**Method 2: Router Admin Panel**
1. Login to your router (e.g., `192.168.1.1`)
2. Look for **Connected Devices** or **DHCP Clients**
3. Find device named **"yeelink-..."**
4. Note the IP address

**Method 3: Network Scanner (Advanced)**
1. Download **"Advanced IP Scanner"** (Windows)
2. Scan your network
3. Look for manufacturer **"Yeelink"**
4. Note the IP address

---

### Step 4: Configure TimeCast Pro

**Enable Yeelight:**
1. **TimeCast Pro** → **Menu** → **Settings** → **Yeelight**
2. **Enable Yeelight Integration:** ✅ Check the box
3. **Bulb IP Address:** Enter IP (e.g., `192.168.1.150`)
4. **Click "Test Connection"**

**Status:**
- ✅ **"Connected successfully!"** - Bulb should flash
- ❌ **"Connection failed"** - Check IP and LAN Control

5. **Click "Save"**

---

## 🎨 Color Configuration

### Default Color Scheme

**TimeCast Pro uses automatic colors based on timer state:**

| Timer State | Color | Brightness | When |
|-------------|-------|------------|------|
| **Normal** | 🟢 Green | 100% | Timer running normally |
| **Warning** | 🟡 Yellow | 100% | Warning threshold reached (default: last minute) |
| **Expired** | 🔴 Red | 100% | Time's up |
| **Stopped** | ⚫ Off | 0% | Timer stopped |

### Custom Colors

**Change warning threshold and colors:**

**Settings:**
1. **Settings** → **Yeelight** → **Color Settings**

2. **Normal Color:**
   - Default: Green (`#00FF00`)
   - Custom: Click color picker → Choose any color
   - Brightness: 0-100% (default: 100%)

3. **Warning Color:**
   - Default: Yellow (`#FFFF00`)
   - Warning Time: follows the timer's **Warning (sec)** setting (default 60 seconds) — there is no separate Yeelight setting

4. **Expired Color:**
   - Default: Red (`#FF0000`)
   - Flash effect: ✅ Enable for pulsing red

5. **Stopped State:**
   - Turn off bulb (default)
   - Dim to 10% white
   - Keep last color

**Example Custom Scheme:**
```
Normal: Blue (#0000FF) - 80%
Warning: Orange (#FFA500) - 100% at 3 min
Expired: Red (#FF0000) - 100% flashing
Stopped: Off
```

---

## 🎬 Behavior Modes

### Mode 1: Automatic (Default)

**How it works:**
- Timer starts → Green
- Warning threshold reached (default: last minute) → Yellow
- Time expires → Red (flashing)
- Timer stops → Off

**Best for:** Conferences, live streams, standard presentations

---

### Mode 2: Manual Control

**How it works:**
- Bulb stays fixed color
- You manually trigger color changes via Companion/hotkeys

**Setup:**
1. Settings → Yeelight
2. ⚠️ Uncheck **"Automatic color changes"**
3. Use Companion buttons to change colors manually

**Best for:** Theater productions, custom cue systems

---

### Mode 3: Pulse/Flash Effects

**How it works:**
- Normal: Solid green
- Warning: Slow pulse yellow
- Expired: Fast flash red

**Setup:**
1. Settings → Yeelight → **Effects**
2. ✅ Enable **"Pulse on warning"**
3. ✅ Enable **"Flash on expired"**
4. **Flash speed:** Slow / Medium / Fast

**Best for:** High-visibility scenarios, outdoor events

---

## 🔧 Advanced Configuration

### Multiple Bulbs

**Control multiple bulbs simultaneously:**

**Setup:**
1. Install multiple Yeelight bulbs
2. Enable LAN Control on each
3. Note all IP addresses

**TimeCast Pro:**
1. **Settings** → **Yeelight** → **Multiple Bulbs**
2. **Add Bulb:**
   - Bulb 1: `192.168.1.150` (Front light)
   - Bulb 2: `192.168.1.151` (Back light)
   - Bulb 3: `192.168.1.152` (Side light)
3. **Sync Mode:**
   - ✅ All bulbs same color (default)
   - ⚠️ Different colors per bulb

**All bulbs will change color simultaneously.**

---

### Different Colors Per Bulb

**Example: Stage left/right indicators**

**Setup:**
1. **Settings** → **Yeelight** → **Multiple Bulbs**
2. **Bulb 1 (Stage Left):**
   - Normal: Blue
   - Warning: Yellow
   - Expired: Red

3. **Bulb 2 (Stage Right):**
   - Normal: Green
   - Warning: Orange
   - Expired: Red

**Use case:** Stage performers see different colors from different angles.

---

### Brightness Automation

**Dim during presentations, bright during breaks:**

**Setup:**
1. **Settings** → **Yeelight** → **Brightness**
2. **During Timer:**
   - Brightness: 50% (less distracting)
3. **During Breaks:**
   - Brightness: 100% (room lighting)

**Automation:**
- Timer running → 50%
- Timer stopped → 100%
- Break event detected → 100%

---

### Scene Integration

**Combine with Yeelight scenes:**

**Example: "Conference Mode" Scene**
1. **Yeelight App:** Create scene:
   - Ceiling light: White 80%
   - Accent bulb: Controlled by TimeCast Pro
   - Desk lamp: Off

2. **TimeCast Pro:**
   - Controls only accent bulb
   - Doesn't affect other bulbs in scene

**Result:** TimeCast controls timer indicator, other lights stay as configured.

---

## 🌐 Network Configuration

### Same WiFi Network (Standard)

**TimeCast Pro computer and Yeelight on same WiFi:**

**Config:**
- Bulb IP: `192.168.1.150` (example)
- No special setup needed
- Direct LAN communication

**This is the recommended setup.**

---

### Different Subnets (Advanced)

**TimeCast Pro on wired network, Yeelight on WiFi:**

**Problem:**
- Wired: `192.168.0.x`
- WiFi: `192.168.1.x`
- Can't communicate across subnets

**Solutions:**

1. **Bridge networks** (router settings)
2. **Move computer to WiFi**
3. **Use WiFi adapter** for Yeelight control only

**Not recommended for beginners.**

---

### Static IP Assignment

**Prevent bulb IP from changing:**

**Router Method (Recommended):**
1. Login to router admin panel
2. **DHCP Settings** → **Address Reservation**
3. Find Yeelight MAC address
4. Assign static IP: `192.168.1.150`
5. Save settings

**Now bulb always has same IP, even after restart.**

**Yeelight App Method:**
- Not supported - Yeelight uses DHCP only
- Must configure on router side

---

## ❌ Troubleshooting

### Connection Failed

**Problem:** TimeCast Pro can't connect to bulb

**Causes:**
- LAN Control disabled
- Wrong IP address
- Different WiFi network
- Firewall blocking

**Solutions:**

1. **Check LAN Control:**
   - Yeelight App → Bulb Settings → LAN Control → ON ✅

2. **Verify IP:**
   - Yeelight App → Device Info → Note IP
   - TimeCast Pro → Settings → Update IP
   - Test connection

3. **Test manually:**
   - Open browser
   - Visit: `http://192.168.1.150:55443` (replace with your IP)
   - Should show Yeelight API page or error

4. **Check network:**
   - Computer and bulb on same WiFi?
   - Firewall allowing outbound port 55443?

5. **Restart bulb:**
   - Turn off power switch
   - Wait 10 seconds
   - Turn on
   - Wait for bulb to connect to WiFi (1-2 minutes)
   - Test again

---

### Bulb Not Responding

**Problem:** Connection OK but bulb doesn't change color

**Causes:**
- Bulb offline
- WiFi disconnected
- API rate limiting

**Solutions:**

1. **Check bulb status:**
   - Yeelight App → Is bulb online?
   - Green indicator = Online
   - Gray indicator = Offline

2. **Restart bulb:**
   - Power cycle (off/on)
   - Wait for WiFi reconnection

3. **Reset bulb (last resort):**
   - Turn off/on 5 times quickly
   - Bulb enters pairing mode
   - Reconfigure in Yeelight App
   - Re-enable LAN Control

---

### Delayed Color Changes

**Problem:** Bulb changes color 2-3 seconds late

**Causes:**
- WiFi congestion
- Router distance
- Bulb firmware outdated

**Solutions:**

1. **Improve WiFi:**
   - Move router closer
   - Use 5GHz WiFi (if bulb supports)
   - Reduce WiFi interference

2. **Update firmware:**
   - Yeelight App → Bulb Settings → Firmware Update
   - Install latest version

3. **Reduce commands:**
   - Settings → Yeelight → Disable "Smooth transitions"
   - Instant color changes (no fade effect)

---

### Random Color Changes

**Problem:** Bulb changes color unexpectedly

**Causes:**
- Yeelight App automation
- Multiple control sources
- Voice assistant commands

**Solutions:**

1. **Disable Yeelight automations:**
   - Yeelight App → Automations → Disable all

2. **Disable voice control:**
   - Alexa/Google Home → Unlink Yeelight
   - Or rename bulb to avoid accidental triggers

3. **Single control source:**
   - Use ONLY TimeCast Pro to control bulb during events
   - Don't use Yeelight App simultaneously

---

## 💡 Best Practices

### Before Your Event

✅ **Test connection:**
- Settings → Yeelight → Test Connection
- Verify bulb flashes

✅ **Test color sequence:**
- Start timer
- Verify green → yellow → red sequence
- Adjust warning time if needed

✅ **Assign static IP:**
- Prevents IP changes during event
- Configure on router

✅ **Check WiFi:**
- Bulb has strong WiFi signal
- Router won't reset during event

### During Your Event

✅ **Don't touch Yeelight App:**
- Can cause conflicts
- Let TimeCast Pro control bulb

✅ **Keep bulb powered:**
- Don't turn off light switch
- Bulb needs power to receive commands

✅ **Monitor connectivity:**
- TimeCast Pro shows connection status
- Reconnects automatically if dropped

### After Your Event

✅ **Leave bulb on:**
- Can be controlled remotely via app
- Or turn off at power switch

✅ **Review logs:**
- Settings → Yeelight → Connection Log
- Check for disconnections

---

## 🎓 Example Setups

### Setup 1: Small Conference Room

**Hardware:**
- 1x Yeelight Color Bulb (desk lamp)
- Positioned behind speaker, visible to audience

**Config:**
- Normal: Green (80% brightness)
- Warning: Yellow at 3 minutes
- Expired: Red flashing

**Use:** Speaker sees color in peripheral vision, knows time remaining.

---

### Setup 2: Live Stream Studio

**Hardware:**
- 2x Yeelight LED Strips (behind camera)
- Visible on camera as background accent

**Config:**
- Normal: Blue (matches branding)
- Warning: Orange at 5 minutes
- Expired: Red solid (no flash - less distracting on camera)

**Use:** Viewers see color-coded time indicator in background.

---

### Setup 3: Multi-Room Event

**Hardware:**
- Room A: 1x Yeelight Bulb (`192.168.1.150`)
- Room B: 1x Yeelight Bulb (`192.168.1.151`)

**Config:**
- Both rooms synchronized
- Same color scheme
- Controlled by single TimeCast Pro instance

**Use:** Consistent timing across multiple rooms.

---

### Setup 4: Theater Production

**Hardware:**
- 3x Yeelight Bulbs (backstage cue lights)

**Config:**
- Manual mode (not automatic)
- Companion module controls
- Preset colors for different cues:
  - Green: Standby
  - Blue: Get ready
  - Red: Go

**Use:** Stage manager triggers cues via Stream Deck buttons.

---

## 📊 Comparison: Yeelight vs Other Systems

| Feature | Yeelight | Phillips Hue | LIFX | Generic RGB |
|---------|----------|--------------|------|-------------|
| **Price** | $ ($15-30) | $$$ ($50+) | $$ ($30-50) | $ ($5-15) |
| **TimeCast Support** | ✅ Native | ❌ No | ❌ No | ❌ No |
| **Setup Difficulty** | Easy | Medium | Easy | Hard |
| **LAN Control** | ✅ Yes | ⚠️ Limited | ✅ Yes | ⚠️ Varies |
| **Response Time** | Fast (~200ms) | Medium (~500ms) | Fast (~300ms) | Varies |
| **Reliability** | High | Very High | High | Low |

**Recommendation:** Yeelight is best value for TimeCast Pro integration.

---

## 📞 Support

**Yeelight Integration Issues?**

📧 **Email:** support@timecast.eu
📖 **Docs:** [User Guide](User-Guide) | [Troubleshooting](Troubleshooting)
🔗 **Yeelight Support:** [Yeelight FAQ](https://www.yeelight.com/en_US/support/faq)
🐛 **Report Bug:** [GitHub Issues](https://github.com/OGRESTERGI/timecast-pro-releases/issues)

**Include in support request:**
- TimeCast Pro version
- Yeelight bulb model
- Bulb IP address
- Connection error messages
- Screenshots

---

**Previous:** [Companion Module ←](Companion-Module)
**Home:** [Knowledge Base →](Home)
