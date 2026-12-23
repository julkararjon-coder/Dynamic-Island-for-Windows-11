# Lumora Island v1.0.0

[Windows x64 installer releases](https://github.com/julkararjon-coder/Dynamic-Island-for-Windows-11/releases/latest) · [Build status](https://github.com/julkararjon-coder/Dynamic-Island-for-Windows-11/actions/workflows/build.yml)

Choose **Lumora-Island-x64-Setup** ending in **.exe** under Assets. Installers are unsigned. A release requires automated tests and a Windows installation and launch check.

Based on [Islet](https://github.com/goprocker/Islet) under MIT. The initial source is version 2.6.20. The original author retains copyright.

- Liquid Glass, theme presets, motion and accent settings
- Desktop view with eight-second Windows notification overlays. Full-screen and Do Not Disturb preferences apply.
- Drop files on the island to keep them on the shelf, invoke Quick Share or share selected files by QR on trusted Wi-Fi. QR is a browser transfer, not native AirDrop. If the Windows shell action is unavailable, drag from the shelf to the opened Quick Share app.
- Use the tray for settings, Start with Windows and Quit. For a desktop drop from Explorer, drag the file and use Win+D to reveal the desktop.
- Music, lyrics, activity, notifications, focus tools, weather and other modules retain their individual settings where supported.

## Development

On Windows x64 with Node.js 22.12 or later run `npm ci`, `npm test`, then `npm start`. To package locally run `npm run dist -- --x64 --publish never`.

The daily workflow checks stable upstream releases. Conflicts stop the import. App updates use this repository's releases. The local network sharing session can expose selected files to anyone with its QR link. Use only on trusted networks.

## Lumora Island v1.0.0

The compact display puts the charge ring on the left, weekday and time in the middle and weather on the right. Hover for media, system usage, Bluetooth, network throughput, game settings and privacy indicators. Use Settings to choose a weather city. Open-Meteo receives the search text and selected coordinates.

Liquid Glass approximates the desktop tint using seven nearby pixels sampled about once per second. Only averaged RGB values are passed to the panel. Text switches between light and dark. The visual effect depends on Windows composition. The recording shortcut requests Windows Snipping Tool. If your version does not handle the recording link, press Win+Shift+R.

The original Islet manual is included for inherited features. Lumora uses a separate application ID. Quit older builds from the tray before installing. Lumora releases begin at 1.0.0, tagged lumora-v1.0.0. The updater reads lumora.yml.

Windows CI runs application tests, checks legacy documentation and publishing conventions against the pinned original, exercises renderer layouts using simulated readings, and performs a silent install and startup check. A skipped application test blocks publication. Actual paired devices and live transfers require manual verification.
