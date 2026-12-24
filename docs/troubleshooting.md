# Troubleshooting

The widget names most problems itself. Find the message below, or the symptom further down.

## Messages on the widget

| Message | Meaning and fix |
|---|---|
| `No RX connected` | Not an error: no link to the model. If the model is powered, check the receiver and that telemetry is switched on in ExpressLRS. |
| `MODE UNKNOWN` | Link Sentinel does not know the limit of this RF mode, see [The warning never stops](#the-warning-never-stops). |
| `Configuration error` / `Please check Tool Flight Bag` | A required sensor is missing or the settings file is damaged, see the next table. |
| `Core missing` / `Reinstall Link Sentinel` | `/SCRIPTS/SNTNL/core.lua` is missing. Copy the folders to the SD card again and restart the radio. |
| `Widget error` / `Restart radio` | An internal fault stopped the widget, and with it the warnings. Restart the radio. If it comes back, please [open an issue](../../../issues). |
| small `Widget error` in the corner | Only the drawing failed, the warnings keep running. Please [open an issue](../../../issues). |

## Messages in Flight Bag

Open **SYS → Tools → Apps → Flight Bag** (EdgeTX 2.11: **SYS → Tools → Flight Bag**) and tap the Link Sentinel icon. The popup says what is wrong:

| Message | Fix |
|---|---|
| `Missing sensors: …` / `Check sensors config` | Power the model and run **Discover new** on its telemetry page. The sensors must keep their names `1RSS`, `RQly` and `RFMD`. |
| `Settings file damaged` | Press **Recreate**. This writes a new file with the default settings, so set your own values again. Until then Link Sentinel warns with the defaults. |
| `No settings file yet` | Normal after a new installation. Press **Create**, then the settings appear. Until then the defaults apply. |
| `Not used on this model`, `Off for this model in Wingman` | Not an error: neither the widget nor the function script is active on this model, or its part is switched off in Flight Wingman. |
| `Update needed: …` | The files on the card do not belong together. Copy all folders of the latest release again. |

## Sound and vibration

### No warning

- On the **Alerts** page, **Sounds** and the sound of the warning must not be `Off`. **Play** tests a sound.
- The widget must be on one of the model's screens, or the function script must be active under **Special Functions**.
- Check that the `.wav` files are in `/SOUNDS/en/SCRIPTS/SNTNL/`, and the volume of the radio.
- Close Flight Bag and other tools, EdgeTX pauses the warnings while one is open.

### The warning never stops

The signal looks fine, but *link quality low* repeats all the time and RANGELIMIT shows `--`: the limit of your RF mode is not known yet. Please [open an issue](../../../issues) with the RF mode, and use another packet rate until then.

If RANGELIMIT shows a number, the signal really is that weak. Check the antennas and the TX power. A high value for **Link quality low** on the **Warnings** page also makes it warn earlier.

### A tone every 30 seconds

A required sensor is missing. The widget shows `Configuration error`; with the function script this tone is the only sign. Run **Discover new** while the model is on.

### One beep, then silence

With the function script, an internal fault has stopped it, and with it the warnings. Restart the radio. If it comes back, please [open an issue](../../../issues).

### Every announcement plays twice

The function script and the widget are both active, the widget is on two screens, or Flight Wingman runs on the same model. Keep one of them.

### No vibration

It is off by default, switch on **Vibration** on the **Alerts** page. The radio needs a vibration motor.

## Values

### `FM --`

The flight mode comes from the flight controller, not from ExpressLRS. The warnings work without it. Switch on telemetry in the flight controller, see [Compatibility](compatibility.md#setup), then run **Discover new** while the model is on.

### The flight page comes only after 15 seconds

Link Sentinel does not know that the model is armed. It reads this from `FM`, and ArduPilot and INAV need a setting for it, see [Compatibility](compatibility.md#setup). The model must also have been disarmed once since it connected.

### No paler end on the bar

It appears only with dynamic power, while the module sends below its maximum. The widget reads both from the TX module after connecting.

## Not in the list

**The widget:** `/WIDGETS/SNTNL/main.lua` must be on the card, and the radio restarted. It needs a color display and EdgeTX 2.11 or newer.

**The function script:** the file must be named exactly `sntnl.lua` and lie in `/SCRIPTS/FUNCTIONS/`.

Still stuck? Please [open an issue](../../../issues) with your radio, the EdgeTX and ExpressLRS versions and what the widget shows.
