# Frosty V2 releases

## 2.6.2 (2027-01-02)

Security: Frosty now refuses requests from other websites, and its setup network no longer opens by itself when Wi-Fi drops. To set up Wi-Fi again, hold the top button for 3 seconds (the light pulses blue).

## 2.6.1 (2027-01-02)

Security: Frosty now refuses requests from other websites, so a web page open on a phone on your Wi-Fi can't control it or read its settings. The unused ESPHome connection (port 6053) is closed.

## 2.6.0 (2027-01-01)

Learning gets its own tab: Run 4 am test again, Stop learning and Learn again at the top, the 4 am test as part of learning, and all graphs at the bottom. Active clean moves to Settings under Unit care. The app calls the hardware Frosty instead of the bridge.

## 2.5.0 (2026-12-31)

Heat pump model: choose your unit in Settings (MRCOOL DIY 9k–36k, 4th and 5th gen) so heat loss and thermal mass use its own figures, from NEEP. Your room now says the coldest outside your heat pump can hold 20 °C, the heat and electricity it takes to warm the room 1°, and how much of the room's heat sits in the air and furniture. The capacity chart is back. With "Not listed", Your room shows only what doesn't depend on the model.

## 2.4.14 (2026-12-31)

Learning card: "Your room" shows as soon as the numbers are in, even before the last night of learning.

## 2.4.13 (2026-12-31)

Learning card made simple: one Start button (it also runs the 4 am test), a progress bar while it learns, then "Your room" with a headline, one chart and three numbers. The charts, the test and the data are under Details and data. Tabs: the bottom bar keeps its labels on short tabs like Comfort.

## 2.4.12 (2026-12-30)

Learning card: shows only your chosen units (°C in watts and kWh, °F in BTU), and says what each figure's hours are.

## 2.4.11 (2026-12-30)

Fast mass: the fit now allows for the few minutes the unit's heat takes to reach the room (first test: 1.5 kWh per °C, heat arriving after about 4 min).

## 2.4.10 (2026-12-30)

Heat loss: the line goes through zero while the outdoor range is narrow (a windy day no longer skews it), so the card shows a steady figure.

## 2.4.9 (2026-12-29)

Fast mass test: a one-time 4 am heating pulse (Learning card) shows how much heat the air and furniture take before the walls catch up. Unit put back as it was at 4:58.

## 2.4.8 (2026-12-29)

Learning: hours where the compressor ran only a few minutes (up to 150 Wh) now count as cool-down hours for the thermal mass, with their small bit of heat subtracted, so the edges of quiet holds and Learning nights are no longer thrown away.

## 2.4.7 (2026-12-29)

Learning card: shows at once when the page opens, from the last log this phone loaded, then updates from the bridge a few seconds later.

## 2.4.6 (2026-12-28)

Heat loss: the bridge now works out the heat delivered every 10 seconds, at that moment's power, so hours where the unit sped up or slowed down (boosts, warm-ups) are no longer overstated. Hours logged before this update keep the hourly estimate. The CSV says which way each hour was worked out.

## 2.4.5 (2026-12-28)

Efficiency: the COP estimate now follows the unit's power, using the NEEP listing's min, rated and max figures, so slow running (about 4.7 at 800 W) is no longer counted at the flat-out efficiency (2.9). The heat delivered and the heat loss on the Learning card rise to match.

## 2.4.4 (2026-12-28)

Learning: on a Learning night the vane stays parked at Top and the fan goes to Whisper, and the Logs show when an Off by hand pauses it. Heat loss counts heating hours where the room stayed within 0.5° (was 0.3°), and quiet-hold hours with the compressor off are no longer counted as heating.

## 2.4.3 (2026-12-28)

Logs: holds and defrosts now show the last 24 hours, survive an update's restart, and the counts match the list. Schedule entries that changed nothing are left out, and "Tight Hold off" now reads "Comfort hold off". Saved to flash only when the bridge restarts on purpose.

## 2.4.2 (2026-12-27)

Learning card: Thermal mass now has its own heading, number (kWh per °C and BTU per °F) and plot of the heat-off hours, with the line it predicts. Heat loss gets its own heading, and the long explanation is replaced by one line under each plot.

## 2.4.1 (2026-12-27)

New Learning card (was Heat loss): Start learning for 3, 5 or 7 nights. While learning, a scheduled Off runs as Fan at Whisper with the vane level, so the unit keeps reading the outdoor temperature; every other schedule entry runs as usual and Off by hand still turns it off. While the unit is off it gives no outdoor temperature, so those hours are logged without one and don't count.

## 2.4.0 (2026-12-27)

New Heat loss card: the bridge logs each hour (room, outdoor, energy) for 8 days, and Frosty shows how much heat the house loses per degree (W/°C and BTU/h·°F), how much heat it takes to warm it 1° (kWh/°C and BTU/°F), and a CSV download.

## 2.3.8 (2026-12-26)

Schedule: entries now simply turn Comfort hold on or off (e.g. on at 8 pm, off at 11 pm). Quiet holds always use Whisper; the Quiet fan speed choice is gone.

## 2.3.7 (2026-12-24)

Schedule: new "Quiet hold on / off" entries switch Comfort hold between Quiet fan (Whisper) and Stay in Heat at set times, e.g. quiet after 8 pm.

## 2.3.6 (2026-12-24)

Controls: during a Whisper quiet hold, the Fan row shows "Whisper" with no button lit (it showed Auto).

## 2.3.5 (2026-12-24)

Comfort hold: new Quiet fan speed "Whisper" (1%), quieter than Silent. Used only during quiet holds; the bridge refuses 1% at any other time and puts the normal fan back within seconds if the unit is ever at 1% outside a quiet hold.

## 2.3.4 (2026-12-23)

Used today was about ten times too high: the bridge read the unit's energy counter in tenths of a kWh instead of hundredths. Today's figure is corrected through the update and carries on. Also since 2.3.2: the round dial is back, and in the Home Screen app the tab bar sits at the bottom of the screen on every tab.

## 2.3.3 (2026-12-23)

The round dial is back, in Cards and Tabs. In the Home Screen app, the tab bar now sits at the bottom of the screen on every tab instead of floating up with a dark strip under it.

## 2.3.2 (2026-12-23)

Tabs: the bottom bar now stays in the same place on every tab, and the Controls tab is one compact card like in Cards. Eco only shows in Cool, the one mode the unit accepts it in. The status chips beside the room name show a dot and a word again (Connected, Room sensor). Metrics drops the lifetime kWh tile.

## 2.3.1 (2026-12-23)

New Layout setting under Settings › General: Cards (one page of folding cards) or Tabs (the bar along the bottom with Controls, Comfort, Schedule, Metrics and Settings, each tab laid out as its own page). It switches at once, and each phone keeps its own choice.

## 2.3.0 (2026-12-23)

Back to one page of cards, without tabs: Controls, Comfort hold, Schedule, Metrics, Settings, then Logs last. Tap a card's title to open or close it; Frosty remembers which cards you keep open. Kept: the big setpoint number, the status chips beside the room name, schedule days, and the unit's readings in their own Metrics card (energy, coils, fan, compressor, defrosts).

## 2.2.2 (2026-12-23)

Each tab is laid out as its own page: the tab's name once as the title, small headings above each group, and each group its own rounded list. The Connected and Room sensor status moved beside the room name as two small chips. They stay grey while all is well and turn amber or red with a word when something is wrong; tap one for details.

## 2.2.1 (2026-12-23)

Schedule by day of week: each time can run on chosen days, and the Schedule tab groups times by days (Every day, Weekdays, Weekends, then any other mix). Existing times keep running every day. The round dial is replaced by a big setpoint number with − and + beside it. The tab bar is now docked at the very bottom, so nothing shows below or behind it.

## 2.2.0 (2026-12-23)

Frosty in tabs: Controls, Comfort, Schedule, Metrics and Settings, on a bar at the bottom. New Metrics tab: energy used today and since install, efficiency, the indoor and outdoor coil temperatures, the indoor fan, compressor speed and defrosts, with the logs below. "Follow Me" is now "Room sensor", and Settings' sensor row is now "Bluetooth sensor".

## 2.1.15 (2026-12-22)

Power reads right: the bridge now decodes the unit's power figure as binary, as this unit sends it. Power showed about a quarter of the real draw (around 650 W while the unit drew about 2.6 kW); Frosty's Power, Heating indicator and cost estimate now get the real number.

## 2.1.14 (2026-12-22)

Defrosts in the Logs card: each defrost appears between the hold and schedule lines (blue, with a snowflake), "running" while it lasts, with its length and the heating time before it. The count beside Logs adds the day's defrosts.

## 2.1.13 (2026-12-22)

Defrost log: while heating, the bridge checks every 30 s whether the unit is defrosting. On the bridge's diagnosis page: Defrosting (on during a defrost), Defrost Log (the last 20, e.g. "14:32 defrost 6m 20s · after 48m heating") and Defrosts Today.

## 2.1.12 (2026-12-21)

Sweep low is switched off: the unit keeps its vane angle through a power cut, so stepping the vane would likely wear its memory chip. The button, its setting and the schedule choice are hidden; if Sweep low was chosen, the unit uses its normal Sweep instead.

## 2.1.11 (2026-12-19)

Sweep low: a new Louvre choice in Heat. The vane moves back and forth between Down and a tilt you pick (Settings › General › Sweep low: 1, 2 or 3; starts at 2), one position at a time with a 10 s rest at each, silently. Outside Heat it uses the unit's full Sweep, and it starts again when you go back to Heat. The schedule can set it on Heat entries.

## 2.1.10 (2026-11-25)

Internal cleanup: the firmware is now built from separate parts (Frosty, the heat pump driver, the board) so other brands can be added. Nothing should behave differently from 2.1.9.

## 2.1.9 (2026-11-25)

Internal cleanup: Frosty now uses its own names for heat pump modes and fan speeds, and knows what each unit can do. Nothing should behave differently from 2.1.8.

## 2.1.8 (2026-11-25)

Internal cleanup: everything Frosty sends to or reads from the heat pump now lives in one Midea driver file, with automatic tests. Nothing should behave differently from 2.1.7.

## 2.1.7 (2026-11-25)

Internal cleanup: the Comfort hold and Schedule logic now live in their own files and are tested automatically on every change. Nothing should behave differently from 2.1.6.

## 2.1.6 (2026-11-19)

The louvre shows Sweep while the unit is sweeping (it showed the last fixed position, e.g. Top). 

## 2.1.5 (2026-11-04)

Fixes a restart (update install) ending a quiet hold and leaving the unit in Fan; an install and a rescue update can no longer block each other; turning Follow Me off during a quiet hold reliably reaches the unit; a schedule time no longer runs twice when the clocks go back; a rescue update tapped while offline says so. 

## 2.1.4 (2026-11-04)

Fixes from the second and third code reviews: a hold pause now survives a restart; tapping Heat during a quiet hold (in Frosty or a home app) keeps the hold's setpoint; the dial shows a new quiet hold at once; Follow Me warns earlier when the room sensor goes quiet; the louvre comes back after a hold you took over; schedule times no longer repeat when the clocks go back and still run when they go forward; home apps show the right setpoint; installs, checks and rescue updates no longer overlap; a stronger block on requests from other websites; clearer update and rescue messages. 

## 2.1.3 (2026-11-04)

Fixes two regressions from 2.1.0: a restart (update install or power blip) during a hold no longer ends the hold; turning Follow Me off during a quiet hold puts back your own fan speed instead of leaving the unit on Silent. 

## 2.1.2 (2026-11-03)

Follow Me shows green during a quiet hold while the room sensor is heard (tap it to see the temperature where the hold ends). 

## 2.1.1 (2026-11-03)

Safety and smaller fixes from the code review: the bridge refuses requests from other websites; a damaged rescue firmware slot is reported; °C/°F no longer flips once after a restart; home apps show the unit's real setpoint; Matter no longer slows the bridge while pairing or gives up its start on a brief memory dip; room sensors use less processing; display Resync reads the unit and fixes it; Active clean's Stop survives a restart; setup page scans tidied; old code cleaned up. 

## 2.1.0 (2026-11-03)

Fixes from a full code review: a quiet hold now ends if the room sensor goes silent or Comfort hold is switched off; turning Follow Me off no longer turns it back on or changes Silent/Turbo; the louvre comes back after a hold ended by the remote; a hold pause and a schedule time missed during a restart are no longer lost; taps in Frosty no longer bounce back; the Matter panel refreshes; a failed install brings Install back; hold offsets show in °F; the Unit beeper setting shows again. 

## 2.0.10 (2026-11-01)

Check now shows "Checking… · about 20 s", finishes as soon as the bridge's check is done, and then says "Up to date · checked just now" (or which update is available). 

## 2.0.9 (2026-11-01)

Schedule times can also set the fan speed and louvre position (Keep leaves them as they are). The hold's running time stays visible when a reading is missed or right after a restart, instead of showing "…". 

## 2.0.8 (2026-11-01)

When Comfort hold is collapsed, its line shows "Holds in 4m" while waiting and "Holding for 12m" during a hold, and nothing when it's simply on

## 2.0.7 (2026-10-30)

Settings sections laid out like Controls; Logs has its own tab at the bottom; Check now waits for the answer

## 2.0.6 (2026-10-30)

Fixes Follow Me stopping after a Wi-Fi blip on bridges with Home apps on; the Settings dot only shows when something needs attention

## 2.0.5 (2026-10-29)

Settings is back as a tab under Schedule; the − and + buttons sit closer to the dial.

## 2.0.4 (2026-10-29)

The rescue firmware (what the bridge starts after a factory reset) can now be updated from Frosty: Settings → Software update. It downloads, checks the signature, then installs

## 2.0.3 (2026-10-28)

The rescue firmware is signed too and only installs signed releases (takes effect after a USB flash of this release's image).

## 2.0.2 (2026-10-28)

Updates are now signed: the bridge installs only firmware signed by Frosty.

## 2.0.1 (2026-10-27)

Frosty shows the louvre position after using the handheld remote again, and the unit's own Follow Me and display reports.

## 2.0.0 (2026-10-27)

Matter: Frosty in Apple Home, Google Home and Alexa (off until switched on in Settings → Home apps). Updates and installs pause Bluetooth to save memory. Frosty no longer flashes when switching views.

## 1.2.3 (2026-10-26)

A schedule entry during a Comfort hold now releases it right away if the room needs it, without waiting out Min Hold. Holds that start right after a restart are timed correctly.

## 1.2.2 (2026-10-25)

New: Settings screen behind the gear; the main page keeps the dial, Controls, Comfort hold and Schedule Settings: General, Connections and Software update open by default, Logs folded; an "Update available" line and a dot on the gear when an update is waiting. Controls: Gear is now "Power cap"; Active clean moved here and asks before starting. 

## 1.2.1 (2026-10-25)

Fix: Sweep (and the other louvre positions) now come back when the unit is switched on by the Schedule or from Frosty Comfort hold: "Holding in 7m" countdown while the room waits at the hold point; Hold at least moved under Wait before holding. Comfort hold: Resume at no longer shows the swing note. 

## 1.2.0 (2026-10-25)

New: Comfort hold at the setpoint, with adjustable band and wait

## 1.1.10 (2026-10-23)

New: Gear power cap (100/75/50%), Super heat preset, and Active clean in Settings

## 1.0.9 (2026-10-23)

Louvre and display changes no longer beep, and the display can be switched during quiet holds.

## 1.0.8 (2026-10-23)

Settings: choose Serial or IR for the unit's display and °C/°F.

## 1.0.7 (2026-10-23)

Settings: choose Serial or IR for the unit's display and °C/°F.

## 1.0.6 (2026-10-23)

Unit display button no longer flips back for a moment.

## 1.0.5 (2026-10-23)

Switching the unit's display and °C/°F no longer beeps (with the Unit beeper off).

## 1.0.4 (2026-10-23)

Logs: heating times now leave out time the unit was off.

## 1.0.3 (2026-10-22)

Open Frosty at frosty.local — no address to remember.

## 1.0.2 (2026-10-22)

Simpler Connections settings: the temperature sensor Frosty follows is now listed as "Temp sensor".

## 1.0.1 (2026-10-22)

Tidier firmware: no changes you'll notice. The heat pump connection shows as built in.

## 1.0.0 (2026-10-22)

First V2 release: Frosty over the unit's own serial port, no dongle needed.

