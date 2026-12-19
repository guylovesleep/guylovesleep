# Hi, I'm guylovesleep 👋

New to programming, and nice to meet you. I like building small, practical projects — Windows utilities, interactive web experiments, and tools for the games I play.

## 📌 Projects

| Project | What it is | Built with |
| --- | --- | --- |
| [**8BitDo Ultimate 2 Wireless: Bluetooth mode to input 2.4G**](https://github.com/guylovesleep/8bitdo-ultimate-2-bluetooth-to-2-4g) | Windows bridge that makes the Bluetooth controller appear as a standard XInput / Xbox 360 pad, matching its 2.4 GHz dongle. Includes the XOutput profile, re-hide guard, and full setup guide. | Windows · XOutput · ViGEmBus · HidHide · PowerShell |
| [**Star Rail Ties**](https://github.com/guylovesleep/starrail-ties) · [live site](https://guylovesleep.github.io/starrail-ties/) | Interactive relationship map for *Honkai: Star Rail*, built from the in-game "About..." voice lines. Pick one or two characters to see their threads and hear their lines played as a conversation. | JavaScript |
| [**Brightness Scroll**](https://github.com/guylovesleep/brightnessscroll) | Always-on-top Windows widget that changes your monitor's brightness as you scroll the mouse wheel over it, using real DDC/CI hardware control. | Python · Win32 |
| [**Solar System Sim**](https://github.com/guylovesleep/solar-system-sim) | Interactive 3D solar system with orbiting planets, clickable bodies, camera controls, and adjustable time speed. | JavaScript · Three.js |
| [**Privacy Screen Protector**](https://github.com/guylovesleep/privacy-screen-protector) | Browser-based privacy filter simulator for the Redmi Note 14 Pro 4G, with adjustable intensity and filter patterns. | HTML · CSS · JavaScript |
| [**Odin Recipes**](https://github.com/guylovesleep/odin-recipes) | A simple recipe website built while learning HTML with The Odin Project. | HTML |

## 🎮 8BitDo Ultimate 2 Wireless: Bluetooth mode to input 2.4G

**Repository:** [guylovesleep/8bitdo-ultimate-2-bluetooth-to-2-4g](https://github.com/guylovesleep/8bitdo-ultimate-2-bluetooth-to-2-4g) — full setup guide, [`xoutput-settings.json`](https://github.com/guylovesleep/8bitdo-ultimate-2-bluetooth-to-2-4g/blob/main/xoutput-settings.json), and [`hidesync.ps1`](https://github.com/guylovesleep/8bitdo-ultimate-2-bluetooth-to-2-4g/blob/main/hidesync.ps1).

Over Bluetooth, the **8BitDo Ultimate 2 Wireless** shows up in Windows as a **DirectInput** controller, while its 2.4 GHz dongle presents it as a native **XInput (Xbox 360)** pad. Games like *Honkai: Star Rail* and *Genshin Impact* therefore treat the same controller differently depending on how it's connected.

I set up a small Windows bridge so Bluetooth mode behaves like the dongle: standard XInput with Xbox glyphs and all 21 inputs mapped — both sticks, D-pad directions, A/B/X/Y, bumpers, triggers, Back, Start, L3, R3, and Home.

```mermaid
flowchart LR
    PAD["8BitDo Ultimate 2<br/>Bluetooth · DirectInput"] --> XO["XOutput<br/>maps all 21 inputs"]
    XO --> VG["ViGEmBus<br/>virtual Xbox 360 pad"] --> GAME["Games<br/>see standard XInput"]
    HH["HidHide<br/>hides the physical pad<br/>lets XOutput through"] -.-> PAD
```

### How the bridge works

| Piece | Job |
| --- | --- |
| **XOutput** | Reads the Bluetooth pad and maps every control to the virtual Xbox 360 pad. |
| **ViGEmBus** | Driver that provides the virtual Xbox 360 controller. |
| **HidHide** | Cloaks the physical pad from other apps and lets XOutput through, so games don't get double input. |
| **PowerShell guard** | Re-hides the controller automatically after Bluetooth reconnects, since Windows gives it a new HID instance path each time. |
| **Startup shortcuts** | Launch XOutput and the guard at logon. |

A few details:

- **Standard stick polarity** — the right stick's Y axis is mapped with `Min=1` / `Max=0`, so the virtual pad reports standard XInput values (up = positive), with a 4% stick deadzone.
- **USB mode** — plugged in over USB, the controller already appears as a native Xbox 360 XInput pad, so XOutput isn't needed; its profile targets the Bluetooth DirectInput device.

**Stack:** XOutput · ViGEmBus · HidHide · PowerShell · [Full setup guide & files](https://github.com/guylovesleep/8bitdo-ultimate-2-bluetooth-to-2-4g)
