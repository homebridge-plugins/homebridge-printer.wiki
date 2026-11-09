The plugin has a live dashboard of ink levels, printing status, and paper or jam warnings:

- at the top of the plugin's **Settings** page in the Homebridge UI
- full screen at `http://<your Homebridge machine>:8587/` - handy on a wall tablet

It updates live and follows your device's dark mode.

| Offline (dark mode) | Phone |
| --- | --- |
| ![Offline, dark mode](images/offline-dark.png) | ![Printing, on a phone](images/printing-mobile.png) |

## The Settings Page

- **Find printers on my network** lists the printers it finds. Click **Add** to fill in the address for you.
- **Test connection** checks each printer's address, and shows the model and ink levels, or what is wrong.
- **Open full-screen dashboard** opens the dashboard page.

## Settings

| Setting | Default | What it does |
| --- | --- | --- |
| `dashboard.enabled` | `true` | Turn the dashboard page on or off |
| `dashboard.port` | `8587` | The port of the dashboard page |

- ⚠️ The dashboard page has no login. Anyone on your network who can reach port 8587 can see it.

## Dashboard API

- `GET /api/status` - every printer's status, ink and energy estimate
- `GET /api/events` - server-sent events, on every change
- `POST /api/refresh` - checks the printers now
