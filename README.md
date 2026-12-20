# Toolula Luma releases

Installers and update manifests for Toolula Luma. Details: https://toolula.com/apps/luma

## Install

Toolula Luma is not notarized by Apple and its Windows installer is not code-signed yet, so the first time you open it your system asks you to allow it. You only do this once. Each file's SHA-256 checksum is listed on [toolula.com/apps/luma](https://toolula.com/apps/luma#download) if you want to check your download first.

### Mac (Apple silicon)

1. Open the downloaded DMG and drag Toolula Luma into Applications.
2. Open the app. macOS blocks it the first time, because it is not notarized by Apple yet.
3. Go to **System Settings › Privacy & Security**, scroll down and click **Open Anyway** next to Toolula Luma, then confirm. (macOS 12: System Preferences › Security & Privacy › General.)
4. Toolula Luma opens. From now on a normal double-click is enough, and it updates itself when you agree.

If macOS says the app is "damaged and can't be opened", run this line in Terminal once, then open it again:

```
xattr -dr com.apple.quarantine "/Applications/Toolula Luma.app"
```

### Windows 10 / 11 (x64)

1. Double-click the installer you downloaded.
2. Windows SmartScreen stops it the first time, because the installer isn't signed yet. Click **More info**.
3. Click **Run anyway**.
4. Follow the installer; Toolula Luma then opens from the Start menu.
