# Monetization

## Download

Get the latest build from **[Releases](../../releases/latest)**:

| System  | File | How |
|---------|------|-----|
| Windows | `Monetization-Setup-x.y.z.exe` | Installer (recommended) |
| Windows | `Monetization-Portable-x.y.z.exe` | No install, just run |
| Linux   | `Monetization-x.y.z-x64.tar.gz` | Extract, then run `./monetization --no-sandbox` |

Windows may show a SmartScreen warning because the app isn't code-signed: click **More info → Run anyway**.

## Use

- The app opens **paused**. Press **▶ Start** to turn it on and **❚❚ Pause** to stop it. Both are also in the tray icon menu.
- Closing the window keeps the app in the tray. Use **Quit** in the tray menu to exit.

## Develop

```bash
npm install
npm start            # run from source
npm run dist:win     # Windows installer + portable into dist/
npm run dist:linux   # Linux builds (run on Linux)
```
