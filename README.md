# Dynamic Island for Windows 11

[Windows x64 installer releases](../../releases/latest) · [Build status](../../actions/workflows/build.yml)

Choose **Dynamic-Island-x64-Setup** ending in **.exe** under Assets. Installers are unsigned. A release requires automated tests and a Windows installation and launch check.

Based on [Islet](https://github.com/goprocker/Islet) under MIT. The initial source is version 2.6.20. The original author retains copyright.

- Liquid Glass, theme presets, motion and accent settings
- Desktop view with eight-second Windows notification overlays. Full-screen and Do Not Disturb preferences apply.
- Drop files on the island to keep them on the shelf, invoke Quick Share or share selected files by QR on trusted Wi-Fi. QR is a browser transfer, not native AirDrop. If the Windows shell action is unavailable, drag from the shelf to the opened Quick Share app.
- Use the tray for settings, Start with Windows and Quit. For a desktop drop from Explorer, drag the file and use Win+D to reveal the desktop.
- Music, lyrics, activity, notifications, focus tools, weather and other modules retain their individual settings where supported.

## Development

On Windows x64 with Node.js 22.12 or later run `npm ci`, `npm test`, then `npm start`. To package locally run `npm run dist -- --x64 --publish never`.

The daily workflow checks stable upstream releases. Conflicts stop the import. App updates use this repository's releases. The local network sharing session can expose selected files to anyone with its QR link. Use only on trusted networks.
