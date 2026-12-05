# BRICC: Bunker to Rig Control Console

**WWBOTA bunker spots straight to your Yaesu FTDX1200 or Icom rig.**

BRICC is a single web page that retrieves active WWBOTA bunker spots, shows them in a table and can tune your radio to a new spot automatically. It talks to the radio from the browser through the Web Serial API.

## What's new

- Everything is combined in one `index.html`, including both radio versions and the styling
- Code lock at start-up, followed by a choice between **Yaesu** and **Icom**
- Five languages (EN, DE, FR, NL, ES) for both radios
- **TUNE-LOCK**: jump to a bunker not heard yet and stay there
- Repeated bunkers are marked orange
- Double-click a callsign to look it up on QRZ.com
- Adjustable alarm volume
- **RTH** button: return the radio to your home frequency and mode with one click (both set under Settings)
- When a spot needs both a new band and a new mode, the mode is now set first and the frequency second

## Requirements

- A desktop or laptop computer running Google Chrome or Microsoft Edge
- One of these radio setups:
  - **Yaesu:** an FTDX1200 with a working CAT/USB serial connection
  - **Icom:** a CI-V capable Icom radio, connected through the virtual COM port of RS-BA1 (Remote Utility)
- Browser permission to access the serial port
- An internet connection for retrieving spots
- Sound enabled if you want to use the audible alarm

No software needs to be installed for BRICC itself. The Icom route does require RS-BA1.

## Installation

Place the files on your web server like this:

```
index.html
assets/BRICC.jpg
assets/Yaesu.jpg
assets/ICOM.jpg
```

- File names are case-sensitive on most web servers.
- Serve the page over HTTPS (or from `localhost`), because Web Serial requires a secure context.
- `assets/favicon-32x32.png` is optional and only used as the home-screen icon.

## Safety

Always verify the frequency, band, mode, antenna and transmit settings before transmitting.

BRICC can change the radio frequency and, optionally, the operating mode. It does not control transmit power, antenna selection or operating authorization, and it never initiates a transmission.

- Use **“I’m calling now: pause auto-tune”** when you are calling, working a QSO, or want the radio to stay where it is.
- If you see unexpected behaviour or an error, disconnect the radio first and check the cable and CAT/CI-V settings.
- Do not leave the radio unattended while transmitting.

## Start screen

1. Enter the 4-digit access code. Type it on the keyboard, or tap the lock on a phone or tablet to open the number pad. A wrong code resets the lock.
2. The lock turns over and shows the BRICC logo.
3. Click **Yaesu** or **ICOM**. The radio page opens in the same browser window.

- The browser's back button returns you to the brand choice.
- Refreshing a radio page keeps you on that page.
- The unlocked state is remembered for the browser tab only.

The code lock is a friendly threshold, not real security: the code can be read in the page source.

Phones and tablets can be used to open the lock, but controlling a radio requires desktop Chrome or Edge.

## Getting started

### Yaesu FTDX1200

1. Connect the radio to the computer with its USB/CAT cable.
2. Choose **Yaesu** on the start screen.
3. Under **Settings**, set the CAT baud rate (radio menu 039) and stop bits.
4. Click **Connect radio** and select the serial port.
5. Select the bands on which auto-tune is allowed.

### Icom

1. Connect RS-BA1 (Remote Utility) to the radio. Make sure no other program is using the virtual COM port.
2. Choose **ICOM** on the start screen.
3. Under **Settings**, check the radio model, baud rate and stop bits.
4. Click **Connect radio** and select the virtual COM port (probably COM9).
5. Select the bands on which auto-tune is allowed.

The serial connection always uses 8 data bits, no parity and no flow control.

## Languages

Use the **EN, DE, FR, NL** and **ES** buttons at the top of either radio page. The page, messages and new log lines switch at once; older log lines keep their original language. The choice is saved and shared by both radio pages. Dutch is the default.

On the Yaesu page, the tooltips on callsigns and bunker numbers are currently in Dutch only.

## Status bar

| Element | Meaning |
|---|---|
| RTH button | Orange button left of the frequency display. Sets the radio to the RTH mode and RTH QRG (see [RTH: Return To Home](#rth-return-to-home)). |
| Frequency | Current radio frequency in kHz. `14200.0 kHz` is 14.200 MHz. |
| Radio status | Not connected, connected, or port open but the radio does not respond. |
| Spots | Number of spots currently loaded. |
| Tune-lock: on / off | Whether TUNE-LOCK is active. |
| Auto-tune: on / off | Whether automatic tuning is enabled. |
| Alarm: on / off | Whether the audible alarm is enabled. |
| Clock | Local time of the computer. |

“Radio connected” means that the port is open **and** the radio answers.

## Controls

### Connect radio / Disconnect

Opens or closes the serial connection. After disconnecting, the radio stays on its current frequency.

### I’m calling now: pause auto-tune

While paused:

- New spots are still retrieved and shown.
- The radio stays on its current frequency.
- The controls panel turns orange.
- Manual tuning by double-clicking a frequency still works.

Click **Done: resume auto-tune** to continue. This button is only available while a radio is connected.

### RTH: Return To Home

The orange **RTH** button, left of the frequency display, sends the radio back to your home frequency, the **RTH QRG** from the settings (default 7000 kHz), in the **RTH mode** from the settings (default LSB). It is the same size as the Spots chip.

- The mode is set first and the frequency second.
- The mode is always set, whether or not **Also set the mode on the radio** is enabled.
- It works at any time, also while auto-tune is paused or switched off.
- Nothing happens if the radio is not connected or is transmitting; the log tells you why.
- Auto-tune stays as it is. If it is on and not paused, a new eligible spot can move the radio away from the RTH QRG again. Use **I’m calling now: pause auto-tune** first if you want to stay there.

### TUNE-LOCK

TUNE-LOCK is for collecting bunkers you have not heard yet. The button is yellow when active. It is off every time the page is opened.

**When on:**

- A new spot with a bunker that is **not orange** tunes the radio to that frequency and activates the pause.
- The pause stays active until you click **Done: resume auto-tune**.
- TUNE-LOCK itself stays on and waits for the next unheard bunker.
- Spots with only orange bunkers, or without a bunker reference, are ignored.
- A spot with several bunkers counts if at least one of them is not orange.
- If the radio is already on that frequency, only the pause is activated.

**When off**, auto-tune follows every new eligible spot, without pausing.

TUNE-LOCK obeys the same conditions as auto-tune (see [Auto-tune behaviour](#auto-tune-behaviour)). It does nothing while auto-tune is off.

**Keep in mind:** if a new bunker appears while you are paused or transmitting, it is counted as heard. Its next spot will be orange, so TUNE-LOCK will not go back to it. Double-click its frequency to visit it manually.

### Turn auto-tune off / on

Disables automatic tuning until you turn it on again. The pause is meant for a short break, such as one QSO.

### Alarm and volume

The alarm is a tone sequence of about two seconds, played when a new spot triggers automatic tuning. It does not sound for manual tuning, or when every bunker in the spot is orange (already heard); the radio still tunes in that case unless TUNE-LOCK is on.

The speaker button opens the volume slider. Releasing the slider plays a test alarm. Alarm on/off and volume are saved.

## Band selection

The buttons under **Auto-tune on:** select the bands for automatic tuning. Yellow means enabled. Only 40 m is enabled on first use. The selection is saved and shared by both radio pages.

| Band | Frequency range |
|---|---:|
| 80 m | 3500–3800 kHz |
| 60 m | 5351–5367 kHz |
| 40 m | 7000–7200 kHz |
| 20 m | 14000–14350 kHz |
| 15 m | 21000–21450 kHz |
| 10 m | 28000–29700 kHz |
| 6 m | 50000–52000 kHz |

## Settings

### Both radios

| Setting | Description |
|---|---|
| Auto-tune only on mode | All, SSB, CW, FT8 or FT4. This also filters the table. |
| Fetch spots every (seconds) | Refresh interval. Default 60. Minimum 4 (Yaesu) or 10 (Icom). |
| Spots API address | Default `https://api.wwbota.net/spots/?age=1`. The `age` number is the number of hours back. |
| Ignore QRT spots | Do not auto-tune to stopped activations. On by default. |
| Table only with spots on the enabled bands | Limits the table to the selected bands. Off by default. |
| Also set the mode on the radio | Changes the radio mode when tuning. Off by default. |
| RTH mode | The mode the **RTH** button sets: LSB (default), USB, AM, CW, FM or DATA-USB. On Icom, DATA-USB is USB with data mode. |
| RTH QRG (kHz) | The frequency the **RTH** button tunes to, in kHz. Default 7000. Allowed range 0–52000 kHz (0–52 MHz), decimals such as `7074.5` are accepted. An empty or out-of-range value is corrected to 7000 or to the nearest limit. |

### Serial settings

| Setting | Yaesu | Icom |
|---|---|---|
| Baud rate | 4800 (default), 9600, 19200, 38400 | 4800, 9600, 19200 (default), 38400, 57600, 115200 |
| Stop bits | 2 (default) or 1 | 1 (default) or 2 |
| Radio model (CI-V address) | – | Detect automatically (default) or choose a model |
| Address of this PC | – | Hex, usually `E0` |

Icom models in the list: IC-705, IC-7000, IC-7100, IC-7200, IC-7300, IC-7410, IC-7600, IC-7610, IC-7700, IC-7800, IC-7850/7851, IC-9100 and IC-9700.

Settings are saved in the browser. Another browser or computer, or clearing browser data, starts with the defaults.

## Mode handling

With **Also set the mode on the radio** enabled:

| Spot mode | Yaesu | Icom |
|---|---|---|
| SSB below 10 MHz | LSB | LSB |
| SSB at or above 10 MHz | USB | USB |
| CW | CW | CW |
| FM | FM | FM |
| FT8, FT4, MFSK, RTTY, PSK, DIGI, DATA | DATA-USB | USB with data mode |

With the option disabled, only the frequency changes.

When the option is enabled, BRICC sends the **mode first and the frequency second**. This also applies when the spot is on a different band than the one the radio is on. The **RTH** button is separate: it always sets the **RTH mode**, whatever this option says.

## Spot table

Newest spots are shown first.

| Column | Meaning |
|---|---|
| Status | `Live` or `QRT`. |
| Callsign | Callsign of the activating station. |
| Mode | Operating mode. |
| Frequency (kHz) | Spot frequency. |
| Bunker | WWBOTA reference or references. |
| Info | Extra information, if any. |
| UTC | Spot time. |
| By | Station that posted the spot. |

### Visual indicators

| Display | Meaning |
|---|---|
| Green `Live` | The activation is active. |
| Grey `QRT`, dimmed row | The activation has stopped. |
| Yellow marker on the left | Spot is on a band enabled for auto-tune. |
| Yellow highlighted row | The radio is within 500 Hz of this spot. |
| Short green flash | The spot has just arrived. |
| Orange bunker number | This bunker was already in an earlier spot. |

### Repeated bunkers (orange)

- The oldest spot of a bunker keeps the normal colour; later spots of it are orange.
- “Earlier” means since this page was opened, on any band or mode, including QRT spots.
- Double-click a bunker number to clear the orange marking for that bunker. It will then not turn orange again until the page is reloaded, so TUNE-LOCK treats it as unheard again.
- This also applies if you double-click a bunker number that is not orange yet.
- Reloading the page resets the history.

### Double-click actions

| Double-click on | Result |
|---|---|
| Frequency | Tunes the radio to the spot, even when paused or with auto-tune off. |
| Callsign | Opens QRZ.com in a new tab. |
| Bunker number | Clears the orange marking. |

For the QRZ.com lookup, a country prefix and anything after the callsign are removed: `EA8/PA3EFR/P` is looked up as `PA3EFR`. If nothing opens, check whether the browser blocks pop-ups.

## Auto-tune behaviour

Automatic tuning happens only when all of these are true:

- The radio is connected.
- Auto-tune is on and not paused.
- The spot is new.
- Its band is enabled.
- Its mode matches the mode filter.
- It is not QRT, if QRT spots are ignored.
- The radio is not transmitting.
- The radio is not already within 100 Hz of the spot.
- With TUNE-LOCK on: at least one bunker in the spot is not orange.

The first load after opening the page never tunes. When several new spots arrive at once, the newest eligible one is used.

## Log

The log below the table shows events, warnings and errors with UTC timestamps, and keeps about the last 80 lines. Use **Show actions** to hide or show it.

## Troubleshooting

| Problem | Possible cause | Solution |
|---|---|---|
| Logos are missing on the start screen | Wrong file name or folder. | Check the `assets` folder and the capitals in the file names. |
| **Connect radio** is unavailable | Browser has no Web Serial support. | Use desktop Chrome or Edge, over HTTPS or localhost. |
| Radio will not connect | Wrong port, port in use, loose cable or radio off. | Select the right port and close other programs using it. |
| Yaesu does not respond | Baud rate or stop bits do not match. | Compare with menu 039 on the radio. |
| Icom does not respond | RS-BA1 not connected, or wrong address or baud rate. | Check Remote Utility and the settings. |
| Radio does not auto-tune | Off, paused, band disabled, mode filter, or TUNE-LOCK ignoring a heard bunker. | Check the status bar, band buttons and log. |
| Radio rejects the frequency (`?;` on Yaesu, `NG` on Icom) | Frequency outside the radio's limits or wrong settings. | Check the settings and the radio state. |
| **RTH** does nothing, or the radio leaves the RTH QRG again | Radio not connected or transmitting; or auto-tune followed a new spot. | Check the log, and pause auto-tune if you want to stay on the RTH QRG. |
| No spots appear | No internet, wrong API address, or no current spots. | Check them and wait for the next refresh. |
| Table is empty | Band or mode filtering. | Disable the table option or set the mode filter to All. |
| No alarm sound | Alarm off, volume at 0 or audio blocked. | Check the alarm button and volume, and click the page once. |

## Quick summary

Unlock, choose your radio brand, connect, and select your bands. Press **RTH** to jump back to your home frequency. Switch on **TUNE-LOCK** to chase unheard bunkers, use **“I’m calling now”** while operating, and turn auto-tune off to stay fully manual.

---

Based on an idea by Erwin PA3EFR.
