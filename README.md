# WWBOTA → FTDX1200 or ICOM rig

A browser-based tool that retrieves active WWBOTA bunker spots and can automatically tune a connected Yaesu FTDX1200 to a new spot.

The web page connects to the FTDX1200 through a USB serial connection using the Web Serial API. It periodically fetches WWBOTA spots, displays them in a table, and can automatically set the radio frequency—and optionally the operating mode—when a new eligible spot appears.

## Requirements

- A desktop or laptop computer running Google Chrome or Microsoft Edge
- A Yaesu FTDX1200 with a working CAT/USB serial connection
- A suitable USB cable between the radio and computer
- Browser permission to access the serial port
- An internet connection for retrieving spots
- Sound enabled if you want to use the audible alarm

No software needs to be installed; the radio is controlled directly from the browser.

## Safety

Always verify the frequency, band, mode, antenna, and transmit settings before transmitting.

The application can change the radio frequency and, optionally, the operating mode. It does not control transmit power, antenna selection, or operating authorization.

- Use **“I’m calling now: pause auto-tune”** when you are calling, operating a QSO, or want the radio to remain on its current frequency.
- Auto-tune only changes the frequency; it does not initiate transmission.
- If you encounter unexpected behavior or an error, disconnect the radio first and check the cable and CAT settings.
- Do not leave the radio unattended while transmitting.

## Supported bands

| Band | Frequency range |
|---|---:|
| 80 m | 3500–3800 kHz |
| 60 m | 5351–5367 kHz |
| 40 m | 7000–7200 kHz |
| 20 m | 14000–14350 kHz |
| 15 m | 21000–21450 kHz |
| 10 m | 28000–29700 kHz |
| 6 m | 50000–52000 kHz |

## Getting started

1. Connect the FTDX1200 to the computer using its USB/CAT cable.
2. Open the web page in Chrome or Edge.
3. Click **Connect radio** and select the correct serial port.
4. Set the CAT baud rate and stop bits to match the radio’s settings.
5. Select the bands on which auto-tune is allowed.
6. Optionally configure the mode filter and other preferences.
7. Enable auto-tune when you want new eligible spots to tune the radio automatically.

The page opens the serial connection using 8 data bits, no parity, and no flow control. These settings are fixed by the application.

## Status bar

The status bar shows the radio frequency and the main operating states.

| Element | Meaning |
|---|---|
| Frequency display | The current radio frequency in kHz. For example, `14200.0 kHz` means 14,200.0 kHz, or 14.200 MHz. |
| Radio not connected | The radio is not connected or is not responding. |
| Spots | The number of spots currently loaded in the table. |
| Auto-tune: on / off | Indicates whether automatic tuning for new spots is enabled. |
| Alarm: on / off | Indicates whether the audible alarm is enabled. |

“Radio connected” means that the serial port is open **and** the radio responds to a CAT command. If the page reports “port open, radio not responding (baud/stop bits?),” the cable may be selected correctly, but the baud rate or stop-bit setting is likely incorrect.

## Main controls

### Connect radio

Click **Connect radio** to select the FTDX1200 serial port. After connecting, the page sends the CAT command `FA;` to request the current frequency.

When connected, the button changes to **Disconnect**. Disconnecting closes the serial port; the radio remains on its current frequency.

### Pause auto-tune

Click **I’m calling now: pause auto-tune** before calling or operating a QSO.

While paused:

- New spots are still retrieved and displayed.
- The radio remains on its current frequency.
- New spots are not automatically tuned.
- The controls area turns orange to make the paused state visible.
- Manual tuning by double-clicking a spot frequency remains available.

Click **Done: resume auto-tune** to resume automatic tuning.

### Turn auto-tune off or on

Use **Turn auto-tune off** to disable automatic tuning until you turn it back on. This differs from the pause function: pause is intended for a temporary break, such as one calling sequence or QSO.

### Alarm

When enabled, the alarm plays a short, clearly audible tone sequence for approximately two seconds after a new eligible automatic tuning event.

The alarm setting is saved in the browser and is normally restored in the next session. The alarm is not played for a manual double-click tune.

## Band selection

Use the band buttons under **Auto-tune on:** to select the bands for automatic tuning.

- A highlighted/yellow band button means auto-tune is enabled for that band.
- A dark band button means auto-tune is disabled for that band.
- Multiple bands can be enabled at the same time.
- The selected bands are saved in the browser.
- By default, only 40 m is enabled on first use.

Example: to automatically follow only 40 m and 20 m bunker spots, enable **40m** and **20m** and leave all other band buttons disabled.

## Settings

Open **Settings** to configure the technical and personal preferences.

| Setting | Description |
|---|---|
| CAT baud rate | Must match menu 039 on the FTDX1200. Options: 4800, 9600, 19200, or 38400 baud. |
| Stop bits | Set to 1 or 2, matching the radio configuration. |
| Auto-tune mode only | Restricts automatic tuning to one mode: All, SSB, CW, FT8, or FT4. |
| Fetch spots every (seconds) | Spot-refresh interval. The minimum is 10 seconds; the default is 60 seconds. |
| Spot API address | The URL used to retrieve WWBOTA spots. The default is `https://api.wwbota.net/spots/?age=1`. |
| Ignore QRT spots | Excludes spots for stopped bunkers. Enabled by default. |
| Table only shows spots on enabled bands | Limits the displayed table to bands enabled for auto-tune. Disabled by default. |
| Also set the radio mode | Allows the page to change the radio mode after tuning. Disabled by default. |

Settings are saved automatically in the browser when changed. Clearing browser data or using another browser or computer resets the saved settings.

## Mode handling

### Mode filter

The **Auto-tune mode only** setting determines which spots are eligible for automatic tuning:

| Setting | Effect |
|---|---|
| All | Any mode may be followed, provided its band is enabled. |
| SSB | Only SSB spots are followed automatically. |
| CW | Only CW spots are followed automatically. |
| FT8 | Only FT8 spots are followed automatically. |
| FT4 | Only FT4 spots are followed automatically. |

Spots excluded by the mode filter may still appear in the table.

### Automatic mode selection

If **Also set the radio mode** is enabled, the page sets the radio mode after tuning:

| Spot mode | Radio mode |
|---|---|
| SSB below 10 MHz | LSB |
| SSB at or above 10 MHz | USB |
| CW | CW |
| FM | FM |
| FT8, FT4, MFSK, RTTY, PSK, DIGI, or DATA | DATA-USB |

For example, an SSB spot on 7,100 kHz is set to LSB, while an SSB spot on 14,200 kHz is set to USB.

If this option is disabled, only the frequency is changed and the currently selected radio mode remains unchanged.

## Spot table

The spot table shows retrieved WWBOTA bunker spots. New spots appear at the top, sorted by time.

| Column | Meaning |
|---|---|
| Status | `Live` means the bunker is active; `QRT` means it has stopped. |
| Callsign | Callsign of the activating station or bunker. |
| Mode | Operating mode, such as SSB, CW, FT8, or FT4. |
| Frequency (kHz) | Spot frequency in kilohertz. |
| Bunker | WWBOTA reference or references. |
| Info | Additional spot information, if available. |
| UTC | Spot time in UTC. |
| By | Station that posted the spot. |

### Visual indicators

| Display | Meaning |
|---|---|
| Green `Live` | The bunker is active. |
| Grey `QRT` | The bunker has stopped; the row is dimmed. |
| Yellow marker on the left | The spot is on a band enabled for auto-tune. |
| Yellow striped row | The radio is currently close to that frequency. |
| Short green flash | The spot has just been received. |

The radio is considered “close” when it is within 500 Hz of the spot frequency. For automatic tuning, a stricter 100 Hz threshold applies: if the radio is already within 100 Hz of a new spot, it will not retune.

### Manual tuning

Double-click a value in the **Frequency (kHz)** column to tune the radio directly to that spot.

Manual tuning works even when auto-tune is disabled or paused. Before tuning, the page checks whether the radio is transmitting; if it is, the tuning action is skipped.

## Log

The log below the spot table shows application events, warnings, and errors with UTC timestamps.

Examples include:

- Successful radio response, such as “Radio responds: 14200.0 kHz”
- A new spot ignored because auto-tune is paused or disabled
- A failed spot retrieval
- A failed tuning command
- A radio response of `?;`, which indicates that the frequency command was rejected

The log keeps approximately the latest 80 lines.

## Auto-tune behavior

Automatic tuning occurs only when all of the following conditions are met:

- The radio is connected and responding to CAT commands.
- Auto-tune is enabled.
- The pause function is not active.
- The spot’s band is enabled for auto-tune.
- The spot’s mode matches the selected mode filter, unless “All” is selected.
- The spot is not QRT, if QRT spots are being ignored.
- The spot is new; existing spots are not repeatedly retuned.
- The radio is not transmitting.
- The radio is not already within 100 Hz of the new spot.

When a new spot is first loaded after opening the page, the application deliberately does not tune to it. This prevents the radio from immediately changing frequency when the page starts. Only spots that arrive afterward can trigger automatic tuning.

| Situation | New spots displayed | Automatic tuning | Use case |
|---|---:|---:|---|
| Auto-tune on | Yes | Yes | Follow new bunker spots automatically. |
| Pause active | Yes | No | Calling, listening, or operating a QSO. |
| Auto-tune off | Yes | No | Operate manually for an extended period. |
| Manual double-click | Yes | Only that spot | Select a specific bunker manually. |

## Common workflows

### Calling a station

1. Click **I’m calling now: pause auto-tune**.
2. Call or complete the QSO.
3. Click **Done: resume auto-tune**.

### Listening only

1. Click **Turn auto-tune off**.
2. Optionally double-click a frequency in the spot table to select a bunker manually.
3. Click **Turn auto-tune on** later if you want automatic tuning again.

### Following only 40 meters

1. Disable all band buttons except **40m**.
2. Optionally enable **Table only shows spots on enabled bands**.
3. Optionally select a mode filter.
4. Enable auto-tune.

### Keeping the current mode

Leave **Also set the radio mode** disabled. The page will change only the frequency, leaving your selected mode unchanged.

### Selecting a specific bunker

Find the bunker in the spot table and double-click its frequency. Always check the band and mode before transmitting.

## Troubleshooting

| Problem | Possible cause | Solution |
|---|---|---|
| **Connect radio** is unavailable | The browser does not support Web Serial. | Use Google Chrome or Microsoft Edge on a desktop or laptop computer. |
| Radio will not connect | Wrong serial port, loose cable, or radio switched off. | Select the correct port, check the USB cable, and ensure the radio is powered on. |
| “Port open, radio not responding (baud/stop bits?)” | Baud rate or stop bits do not match. | Check menu 039 on the FTDX1200 and match the baud rate and stop bits in the page. |
| Radio does not auto-tune | Auto-tune is off, pause is active, the band is disabled, or the mode filter excludes the spot. | Check the status bar, band buttons, pause button, and mode filter. |
| Radio does not tune despite a new spot | The radio is transmitting or is already within 100 Hz of the spot. | Stop transmitting. If the radio is already correctly tuned, no retune is needed. |
| Frequency does not change after double-clicking | Radio is disconnected or transmitting. | Connect the radio and stop transmitting before trying again. |
| Radio responds with `?;` | The frequency command was rejected. | Check CAT settings, radio frequency limits, and whether the radio is in a normal receive state. |
| No spots appear | No internet connection, incorrect API address, or no spots currently available. | Check the connection and API URL, then wait for the next refresh. |
| No alarm sound | Alarm is disabled or browser audio is blocked. | Enable the alarm, click somewhere on the page first, and check the computer volume. |
| Table is empty or spots disappear | “Table only shows spots on enabled bands” is enabled. | Disable that option or enable more bands. |

## Control reference

| Control | Type | Function |
|---|---|---|
| Connect radio | Button | Connect to or disconnect from the FTDX1200. |
| I’m calling now: pause auto-tune | Button | Temporarily pause automatic tuning. |
| Done: resume auto-tune | Button | End the pause and resume automatic tuning. |
| Turn auto-tune off | Button | Disable automatic tuning. |
| Turn auto-tune on | Button | Enable automatic tuning. |
| Turn alarm off | Button | Disable the audible alarm. |
| Turn alarm on | Button | Enable the audible alarm and play a test tone. |
| 80m through 6m | Band buttons | Enable or disable auto-tune per band. |
| Settings | Expandable panel | Open technical and personal preferences. |
| CAT baud rate | Dropdown | Set the serial baud rate; must match menu 039. |
| Stop bits | Dropdown | Set the serial stop-bit count. |
| Auto-tune mode only | Dropdown | Restrict automatic tuning to a selected mode. |
| Fetch spots every (seconds) | Number field | Set the spot-refresh interval. |
| Spot API address | Text field | Set the spot-source URL. |
| Ignore QRT spots | Checkbox | Exclude stopped bunkers from auto-tune. |
| Table only shows spots on enabled bands | Checkbox | Limit the table to selected bands. |
| Also set the radio mode | Checkbox | Allow the page to set the radio mode automatically. |
| Frequency in spot table | Double-click | Manually tune the radio to that spot. |
| Log | Display | View messages, warnings, and errors. |


## Quick summary

Connect the radio first, select the bands you want to follow, optionally apply a mode filter, and use **“I’m calling now”** whenever you are actively operating. Use **“Turn auto-tune off”** if you want to remain fully manual.

## The script (html page) comes in four different languages, selectable by button
