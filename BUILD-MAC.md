# Build Color Me Pretty for macOS (.dmg)

This package wraps the existing HTML/CSS/JavaScript app in Electron. Build the DMG on a Mac.

## Requirements
- macOS
- Node.js LTS (https://nodejs.org)
- Internet for the first dependency install

## Build
1. Extract this project folder on your Mac.
2. Open Terminal and `cd` into `personal-color-app`.
3. Run `npm install`.
4. Run `bash build/MAKE-ICON-ON-MAC.command` to create the Mac `.icns` icon.
5. Run `npm start` to test the desktop app.
6. Run `npm run dist:mac` to create a DMG in `release/`.

For an Apple Silicon + Intel universal build, run `npm run dist:mac:universal`.

## Sharing with other people
The DMG can be shared after building. Without Apple Developer ID code signing and notarization, macOS may show a warning that the app is from an unidentified developer. For smooth public distribution, sign and notarize the app with an Apple Developer account. Users should only bypass Gatekeeper if they trust the source of the app.

## Camera
The app requests camera permission through Electron and declares the macOS camera usage description. Camera access still depends on the user's macOS Privacy & Security settings.
