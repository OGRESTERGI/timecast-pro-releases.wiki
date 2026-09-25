# 💡 Yeelight Integration

Turn Yeelight smart bulbs into a room-sized timer light: the speaker sees at a glance whether
time is fine, running out, or up — without looking at a screen.

---

## 📖 What the bulbs show

The colours follow the timer automatically:

| Timer state | Bulb colour |
|---|---|
| Running | 🟢 **Green** |
| Warning — below the warning threshold | 🟠 **Orange** |
| Time is up / overtime | 🔴 **Red** |
| Paused, stopped or reset | 🔵 **Blue** |

- The warning threshold is the timer's **Warning (sec)** setting on the main screen (default
  **60 seconds**) — there is no separate Yeelight setting for it.
- The colours are fixed; they cannot be changed from the app.
- The bulbs change only when the timer **state** changes, not every second.

**Flash:** the **Flash** button in TimeCast Pro — or the **Flash** button of the Companion module —
also makes the selected bulbs flash **3 times**. Only the brightness changes (between your
brightness and almost off); the colour stays the same.

---

## ✅ Requirements

- A Yeelight **colour** device that supports **LAN Control** (colour bulbs, light strips).
  White-only models cannot show the colours.
- The bulbs and the TimeCast Pro computer on the **same network** (same Wi-Fi / LAN).
- **LAN Control enabled** on every bulb — see Step 2.

---

## 🚀 Setup

### Step 1 — Set up the bulb in the Yeelight app

1. Install the **Yeelight** app (iOS / Android)
2. Add the bulb and connect it to the **same network** as the TimeCast Pro computer

### Step 2 — Enable LAN Control (required)

TimeCast Pro controls the bulbs over the local network, which Yeelight allows only with LAN
Control switched on:

1. Yeelight app → tap the bulb → settings (⚙️)
2. Turn **LAN Control** **ON**

⚠️ If a bulb is reset, LAN Control is switched off again — turn it back on.

### Step 3 — Select the bulbs in TimeCast Pro

1. **⚙️ Settings → Yeelight** tab
2. TimeCast Pro **searches for bulbs automatically** — you do **not** need to type any IP address.
   Press **♻️ Manual Search** to search again (for example after switching a bulb on).
3. In the list, **tick the bulbs** that should follow the timer.
   The list shows how many bulbs are selected.
4. Use the **ON/OFF** switch to turn the selected bulbs on or off, and the **🔆 Brightness**
   slider to set their brightness.

That's it — start the timer and the bulbs follow it.

---

## 💡 Tips

- Place the bulbs where the **speaker** can see them (e.g. on the stage floor, facing the
  speaker, or behind the audience).
- Several bulbs can be selected at once — they all show the same colour.
- Test before the event: start a short timer and watch the colours change.

---

## ❌ Troubleshooting

### No bulbs found

- **LAN Control** must be ON for each bulb (Step 2).
- Bulbs and computer must be on the **same network**. Guest Wi-Fi networks and "client
  isolation" usually block the search.
- Windows Firewall may block the search: allow TimeCast Pro on **private networks**. The search
  uses multicast on UDP port **1982**; the bulbs are then controlled on TCP port **55443**.
- Switch the bulb off and on at the wall, wait a few seconds, then press **♻️ Manual Search**.

### A bulb is found but does not change colour

- Check that it is **ticked** in the list.
- Check that the **ON/OFF** switch is ON.
- Re-enable **LAN Control** in the Yeelight app (it is lost after a reset).

### The colour changes late

- A bulb on a weak Wi-Fi signal responds slowly — move it closer to the router or access point.

---

## 📞 Need Help?

- **[Troubleshooting Guide](Troubleshooting)**
- **[FAQ](FAQ)**
- **Email:** support@timecast.eu
