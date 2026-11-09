This plugin replaces [homebridge-printer](https://www.npmjs.com/package/homebridge-printer) by SeydX, which stopped working on Homebridge `v2` (it fails with `Class constructor Service cannot be invoked without 'new'`). This plugin is based on it, rewritten for Homebridge `v1.11.4` and `v2`.

## Moving Across

1. Uninstall `homebridge-printer`.
2. Install `@homebridge-plugins/homebridge-printer` - see [[Installation]].
3. Copy your printers' addresses across. In the JSON config, the platform is now `"Printer"`. The old `"printer"` list name and `switchType` setting are still understood.
4. Restart Homebridge.

- The accessories are new, so put them in their rooms and add them to your automations again, once.
