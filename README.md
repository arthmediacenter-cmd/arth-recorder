# Arth Recorder

Downloads of Arth Recorder, the home recorder for Live TV in Arth on iPhone
and Apple TV. It runs on a computer that stays on at home and records your
Live TV even when your iPhone is asleep or away.

Get the files from [Releases](../../releases/latest):

- **Mac**: `Arth-Recorder-mac-<version>.zip`, a menu bar app for macOS on
  Apple silicon and Intel, signed and notarised by Apple. FFmpeg and Comskip
  come inside the app. Unzip it, move Arth Recorder to Applications and open
  it.
- **Windows**: `Arth-Recorder-win-x64-<version>.zip`, a tray app for 64-bit
  Windows 10 and 11. It is not code-signed, so Windows may show "Windows
  protected your PC" the first time: choose More info, then Run anyway.
  Allow it on private networks when Windows Firewall asks.
- **Linux**: `Arth-Recorder-linux-x64-<version>.zip` or `-arm64-`, the
  `arth-recorder` command as one static program. Install FFmpeg 7 or newer
  (for example `sudo apt install ffmpeg`), then run `./arth-recorder`.
- **Docker**: `Arth-Recorder-Docker-<version>.zip` for a Raspberry Pi 4 or 5
  (64-bit), a Linux PC or a NAS (amd64 and arm64). Unpack it, set your time
  zone in `docker-compose.yml`, then run `docker compose up -d`.

Then pair it with Arth. The recorder shows a six-digit pairing code that
changes every 5 minutes.

- **iPhone**: go to Settings > Live TV > Recordings > Arth Recorder, pick the
  recorder and enter the code.
- **Apple TV**: open Live TV, choose Recordings at the top, then Record On in
  the list on the left. Pick the recorder under Nearby Recorders and enter the
  code. You don't need an iPhone for this.

Each iPhone and Apple TV pairs on its own. If Arth doesn't find the recorder,
turn on Local Network for Arth in the device's privacy settings.

The packages include FFmpeg (LGPL 2.1 or later) and Comskip (GPL-2.0) as
separate programs, with their licences and source.
