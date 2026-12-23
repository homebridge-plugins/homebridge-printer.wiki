## Which Printers Work

- The plugin was made for **HP** inkjet and laser printers, and was built on an HP DeskJet 2800e.
- It talks to the printer over **IPP**, the same standard AirPrint uses, so most printers that work with AirPrint should work too, from any maker.
- It only reads from the printer. Nothing in Apple Home can print, cancel a job or change a setting.

## What You See in the Home App

| Accessory | What it shows |
| --- | --- |
| **Printer Online** switch | On while the printer is switched on and reachable on your network |
| **Printer Printing** switch | On only while a job is actually printing - not while idle, asleep, switched off, or cleaning its heads |
| **Printer** sensor | The printing state as a contact sensor, with a fault when the printer is off, stopped or jammed. The Eve app shows its print history. |
| One **ink tile** per cartridge | The level in %, and a "replace" alert at or below your low-ink level (10% by default, or the printer's own low mark if higher) |

- Both switches only report. Tapping one in the Home app puts it back, because a printer can't be switched on or off over the network.
- They work well as automation triggers, for example "when Printer Printing turns on, turn on the desk lamp".
- Ink levels are remembered while the printer is switched off.
- Either switch can be turned off in the plugin settings.

## Addresses

- The printer's IP address, for example `192.168.1.20`
- Its `.local` name, for example `HP7A1B2C.local`. This works even on systems that can't normally look up `.local` names.
- A full IPP address, for example `ipp://192.168.1.20/ipp/print`. For HP printers the `/ipp/print` part is found by itself, and printers that only allow encrypted IPP (`ipps`) are handled.
- **Finding the address:** use **Find printers on my network** on the plugin's settings page, print the printer's *Network Configuration* page, look in HP Smart under *Printer Settings → Network Information*, or run `ippfind` in Terminal on a Mac.
