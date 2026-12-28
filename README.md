<p align="center"><img src="logo.png" width="128" alt="winEufy logo"></p>

# winEufy

**Watch your Eufy Security cameras and their recordings on Windows.**

winEufy is a small Windows app that signs in with your Eufy account and shows all your cameras live, side by side, in one dark "control room" window. No phone, no browser, no Home Assistant server needed.

> winEufy is an unofficial, independent app. It is not made by, affiliated with or endorsed by Anker or Eufy.

## Download

Get the latest **winEufy x.y.z.exe** from the [Releases](../../releases/latest) page.

It is a portable app: there is nothing to install. Put the `.exe` anywhere you like (for example your desktop) and double-click it.

**Windows warning on first start**
winEufy is not code-signed, so Windows SmartScreen may show *"Windows protected your PC"*. Click **More info** → **Run anyway**. This only happens the first time.

Starting takes a moment, because the app unpacks itself first. A small "Starting, please wait" window shows while it does.

## Requirements

- Windows 10 or 11 (64-bit)
- A Eufy Security account with your cameras on it
- Your PC on a network that can reach your cameras (normally your home network)

## Features

- **All cameras live at once** in a 1, 2×2 or 3×2 grid, or one camera full screen
- **Start all / Stop all** with one click
- **Events**: browse the recordings on your HomeBase day by day, and save them to your PC as `.mp4` (earlier days need a HomeBase 3)
- **HomeBase mode**: switch between Home, Away, Disarmed, Schedule and the other modes
- **Spotlight and siren** buttons on cameras that have them (the siren needs two clicks)
- **Sound** of the camera in full screen, with a mute button
- **Your own layout**: drag tiles to reorder them and hide devices you don't want to see
- **Battery level** on battery cameras
- **Keyboard navigation**: in full screen or single view, `Space` or `→` goes to the next camera, `Shift+Space` or `←` to the previous one, `Esc` goes back
- **Zoom**: in full screen, drag a rectangle with the left mouse button to zoom in on that area; right-click to zoom out
- **Live-view quality** per camera, up to 4K, with the choices your camera model supports
- **Stream info** on every tile: camera name, model, resolution, frame rate, video codec and Wi-Fi signal (can be switched off)
- **Remembers your login** (optional) and your layout
- **Update check**: winEufy tells you when a new version is available

## Getting started

1. Start winEufy and sign in with your Eufy account email, password and country.
2. The first time, Eufy sends you a verification code by email or SMS. Enter it in winEufy. After that, winEufy remembers the session.
3. Click a camera tile to start or stop its live view, or use **Start all**.

## Privacy

- winEufy talks directly to Eufy's own servers and to your HomeBase or cameras, just like the Eufy app. There is no other server in between.
- Your login details stay on your PC. If you tick **Remember password**, the password is stored encrypted with Windows' own protection, readable only by your Windows account.
- winEufy does not record by itself: it only saves the recordings you choose, in the `winEufy` folder of your Videos folder. It does not collect or send any usage data. The only other connection it makes is the update check, which reads the latest release from this GitHub page.

## Good to know

- **Battery cameras** can take a few seconds to wake up before the picture appears. If a camera does not respond, winEufy retries automatically.
- **H.265 cameras** play directly on most PCs. On a PC without H.265 support, winEufy converts the video itself. Nothing extra needs to be installed.
- **Live-view quality** is a setting on the camera itself, so a change made in winEufy may also show up in the Eufy app.
- **Saving a recording** can take longer when the camera switched resolution while recording. winEufy then converts the clip, so it plays without interruptions.
- No two-way audio for now.

## Built with

- [eufy-sdk](https://github.com/mega-yfue/eufy-sdk): unofficial SDK for the Eufy cloud
- [Electron](https://www.electronjs.org)
- [JMuxer](https://github.com/samirkumardas/jmuxer)
- [FFmpeg](https://ffmpeg.org) 6.1.1, included under the [GPLv3](https://www.gnu.org/licenses/gpl-3.0.html) license (Windows build by [gyan.dev](https://www.gyan.dev/ffmpeg/builds/), through [ffmpeg-static](https://github.com/eugeneware/ffmpeg-static))

## Author

Made by **Erik Lenaerts**.
