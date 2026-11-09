⚠️ It is recommended (and easier) to use the Homebridge UI plugin settings screen to configure the plugin. The settings screen is generated from the same source as this page, and always reflects the full, current set of options.

This page is for reference and for users who edit their configuration JSON manually.

## Required Settings

Add the following to your configuration file inside the `platforms` array.

```json
{
   "name": "Printer",
   "printers": [
      {
         "address": "192.168.1.20"
      }
   ],
   "platform": "Printer"
}
```

- ⚠️ The `"platform": "Printer"` line **must not** be changed
- The printer's address is the only setting you need - its IP address, its `.local` name, or a full IPP address such as `ipp://192.168.1.20/ipp/print`. No account or credentials are needed.

## Optional Settings

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `matterOnly` | `boolean` | `false` | Publish the printer to Apple Home over Matter only: Switch 1 "Printer Online" (with energy use) and Switch 2 "Printer Printing" become Matter outlets, and the HomeKit accessories from this plugin are removed. Apple Home has no Matter tile for ink, so ink levels are shown on the dashboard only. Needs Homebridge 2.3 or newer with Matter turned on (Settings → Matter Settings) and the Matter bridge added to the Home app; until then the HomeKit accessories are kept. |
| `debug` | `boolean` | `false` | Debug logging |

## Dashboard web page (`dashboard`)

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `enabled` | `boolean` | `true` | Show the ink & status dashboard web page |
| `port` | `number` | `8587` | Open http://(your Homebridge address):(this port)/ in any browser. |

## Device Settings

These sections are arrays: each entry is an object defining custom options for one device (or one group of settings). In the Homebridge UI these appear as their own sections in the plugin settings.

### Printers (`printers`)

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `address` | `string` | - | Just the IP or name is enough. A full address such as ipp://192.168.1.20/ipp/print also works. |
| `name` | `string` | - | The switches are called "(printer name) Online" and "(printer name) Printing" (default "Printer Online" / "Printer Printing"). |
| `onlineSwitch` | `boolean` | `true` | With Matter turned on, this is an outlet that also shows the printer's energy use. |
| `printingSwitch` | `boolean` | `true` | Switch 2: "Printer Printing" – on only while printing |
| `lowInkThreshold` | `number` | `10` | Warn when ink is below (%) |
| `polling` | `number` | `5` | How quickly the switches react. 5 seconds catches even short one-page prints. |
| `marker` | `boolean` | `true` | Show ink levels in the Home app |
| `history` | `boolean` | `true` | Printing history in the Eve app |
| `manufacturer` | `string` | - | Manufacturer |
| `model` | `string` | - | Model |
| `serialNumber` | `string` | - | Serial number |
| `energy` | `object` | - | Energy in Apple Home |
