Here are some of the common problems you may experience with the plugin and how to resolve them.

### "Not Connected" on the Dashboard

The plugin can't reach the printer.

* Check you can open `http://<printer address>` in a browser from the Homebridge machine.
* Make sure IPP is turned on in the printer's own web page (often under *Network* → *Advanced* → *IPP*).
* Use **Test connection** on the plugin's settings page to see what is wrong.

### No Ink Levels

* Some printers only report ink levels after a first print, or while they are awake.
* HP "Instant Ink" and setup cartridges sometimes report the level as unknown (`?`).

### "Port 8587 Is Already in Use"

Something else on the machine uses port 8587.

* Change the port under **Dashboard web page** in the settings.

### A `.local` Name Is Not Found

* The printer and Homebridge must be on the same network - not a guest Wi-Fi.
* Use the printer's IP address instead.

### "Printer 1 Has No IP Address or .local Name Yet"

* A printer in the settings has no address. Fill it in, or remove that printer.

### No Watts in the Home App

* Watts need Homebridge `v2.3` or above, Matter turned on, and iOS `27` or above - see [[Energy and Matter]].
* The log says why the plugin can't use Matter.

### Clear Cache

To remove a single printer accessory from the Homebridge cache:

* In the Homebridge UI, open **Settings**.
* In the **Accessories** section, click **Remove Individual Accessories**.
* Find the accessory you want to remove, and remove it.
* Homebridge restarts, and the plugin adds the accessory again as if it was new.
