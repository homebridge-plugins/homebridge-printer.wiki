## Energy in Apple Home

With Matter turned on (Homebridge `v2.3` or above), the **Printer Online** switch becomes a Matter outlet that does two jobs:

- it is on while the printer is reachable
- it shows the printer's power in watts, and a running kWh total for the Home app's **Electricity** view (iOS `27` or above)

With Matter off, Printer Online stays a normal HomeKit switch. If you turn the Online switch off in the settings, the outlet is called **Printer Energy** instead.

![Dashboard while printing](images/printing.png)

## It Is an Estimate

- Printers don't report their real power use, only what they are doing. The plugin multiplies the time spent in each state by a wattage.
- The defaults are HP's figures for the DeskJet 2800 series:
  - ready 2.8 W, sleep 1.4 W, off 0.3 W
  - HP doesn't publish a printing figure, so 10 W is a guess
- Change them under **Energy in Apple Home** in the settings. For real figures, use a smart plug that measures energy instead.
- The kWh total is saved, and carries on over restarts.

## Turning It On

1. You need Homebridge `v2.3` or above.
2. In the Homebridge UI, open **Settings** → **Matter Settings**, turn **Matter** on for the main bridge, and restart.
3. On the Homebridge UI **Status** page, find the Matter QR code. In the Home app, tap **+** → **Add Accessory** and scan it. This is a separate pairing from the HomeKit one, and your other accessories stay as they are.
4. The log then says the outlet is published. If something is missing, the log says what.

- If the plugin runs as a child bridge, turn Matter on in its child bridge settings instead.
- Once Printer Online moves to Matter, the old HomeKit switch is removed, so add the outlet to any automations that used the switch.
- Apple lists only directly paired devices by name in the Electricity view, so the printer adds to the home's total but isn't listed on its own.

## Matter Only

Turn on **Matter only** under *Apple Home connection* to publish the printer over Matter alone:

| HomeKit (default) | Matter only |
| --- | --- |
| Printer Online switch | Printer Online outlet, with watts and kWh when energy is on |
| Printer Printing switch | Printer Printing outlet, on only while printing |
| Printer sensor and ink tiles | Not available - Apple Home has no Matter tile for ink, so ink levels show on the dashboard |

- It only takes effect when Matter is available. Until then the HomeKit accessories are kept, and the log says why.
- ⚠️ When it takes effect, the HomeKit accessories are removed, so put the Matter ones in their rooms and add them to your automations again.
