# Installing Afterglow

Afterglow is a spectroscopy analysis app for photoluminescence mapping, transient absorption, Raman, FTIR, and UV-Vis data. It runs on Apple Silicon Macs and on 64-bit Windows 10 and 11, and needs no administrator rights.

Download the file for your computer from the [latest release](https://github.com/garrekstemo/afterglow-releases/releases/latest):

| Computer | File |
| --- | --- |
| Mac (Apple Silicon: M1 or newer) | `Afterglow-<version>-macos-arm64.zip` |
| Windows PC | `Afterglow_<version>_x64-setup.exe` |

The apps are not signed by Apple or Microsoft, so the first launch shows a warning. The steps below get past it once; after that, Afterglow opens normally.

## Mac

1. Double-click the downloaded ZIP to unpack it, then drag **Afterglow** into your **Applications** folder.
2. Open Afterglow. macOS says it can't verify the app. Click **Done**. Don't click **Move to Trash**.
3. Open **System Settings > Privacy & Security**, scroll down to the message about Afterglow, and click **Open Anyway**. Enter your Mac password if asked, then click **Open Anyway** again.

If macOS instead says Afterglow "is damaged and can't be opened", open Terminal and run the command below, then open the app again:

```
xattr -dr com.apple.quarantine /Applications/Afterglow.app
```

## Windows

1. Double-click the downloaded `Afterglow_<version>_x64-setup.exe`.
2. If Windows shows "Windows protected your PC", click **More info**, then **Run anyway**.
3. Click through the installer. It installs for your user account only, so it doesn't ask for an administrator password. Afterglow is then in the Start menu.

Afterglow needs the Microsoft Edge WebView2 runtime. The installer adds it if it's missing; it is already on Windows 11 and on up-to-date Windows 10.

## First launch

The first time it opens, Afterglow downloads its analysis engine, a few hundred MB, with a progress bar on the start screen. This needs an internet connection and happens once. Later versions download the engine again only when it has changed.

## Updating

Afterglow checks for new versions when it starts, and shows a notice when one is available. You can also check yourself: **Afterglow > Check for Updates…** on a Mac, or **Help > Check for Updates…** on Windows. You can turn off the automatic check in **Settings > General**.

To update, click **Download** in the notice, quit Afterglow, and install the new version the same way:

- **Mac:** drag the new Afterglow into Applications and choose **Replace**. You may need to click **Open Anyway** again.
- **Windows:** run the new installer. It replaces the old version.

Your settings and recent files carry over, and your data files are never touched.
