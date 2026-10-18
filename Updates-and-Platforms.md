# Updates and Platforms

The game is one file. Every platform runs the same build and updates itself.

## Android

Install once from the rolling release:

**[AscentToTheStars.apk](https://github.com/silvariasereneblossom/ascent-to-the-stars-releases/releases/latest/download/AscentToTheStars.apk)**

After that, updates are automatic. The app checks on launch and resume, downloads in
the background, and offers the installer when ready. Content-only updates can also apply
silently in place. Your save survives every update.

## Windows

**[AscentToTheStars-Setup.exe](https://github.com/silvariasereneblossom/ascent-to-the-stars-releases/releases/latest/download/AscentToTheStars-Setup.exe)**
(an `.msi` is on the [same release](https://github.com/silvariasereneblossom/ascent-to-the-stars-releases/releases/latest)).
The install is small because it uses the OS webview instead of a bundled browser. On launch it pulls the
latest game from the release mirror and falls back to its bundled copy offline. You
essentially never need to reinstall.

## Browser

Download [index.html](https://raw.githubusercontent.com/silvariasereneblossom/ascent-to-the-stars-releases/main/index.html)
and open it, or host it anywhere static. The page checks for updates on its own and
offers a reload when one lands.

## Saves

Saves are local to the device (browser localStorage / the app's private storage), with
5 slots plus the cross-life Soul. The Config tab can export a save as text or a file.
There is no cloud sync, so export before switching devices.

## If an update seems stuck

Give it an hour. The app package build can trail a content release briefly. The Config
tab's **Check for Updates Now** button forces a check and reports plainly what happened.
