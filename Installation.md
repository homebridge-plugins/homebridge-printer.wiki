## 1. Install

### Homebridge UI

Simply go to the 'Plugins' page, search `Printer` and install the `@homebridge-plugins/homebridge-printer` plugin.

### Manually

This will only work if you are using a platform which installs plugins globally.

```bash
sudo npm i -g @homebridge-plugins/homebridge-printer
```

## 2. Configure

If you use the Homebridge UI then a configuration screen will appear after installing the plugin, with a button to find the printers on your network and a button to test the connection - no account or credentials are needed.

See the [[Configuration]] page for JSON configuration templates and other optional settings if editing the configuration manually.

## 3. Restart

And voila, your printer *should* be added to your Homebridge instance, with its ink levels and the Online and Printing switches.
