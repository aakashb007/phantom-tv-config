# Phantom Live TV config

Phantom Live TV downloads these files each time it starts. Edit a file here and every TV gets the change on its next start, with no new APK.

- `index.html`: the app's screens (home, browse, search, My List, menus). Video playback stays inside the app.
- `live_channels.txt`: Live TV channels, one per line: `@handle | Name | logo URL`. A `# Group` line starts a new row.
- `cams.txt`: YouTube channels whose live streams appear under Live Cams.
- `iptv.json`: IPTV channels.
- `config.json`: YouTube client settings. Only change these if YouTube playback breaks.

If GitHub can't be reached, the app uses the last copy it downloaded.
