[简体中文](https://github.com/chokoreto365/LMU-Gamepad-Toolbox) ｜ **English**

# LMU Gamepad Toolbox

**A 4-in-1 controller toolbox for Le Mans Ultimate: steering correction, trigger haptics, roof camera, and trigger deadzone removal.**
Free to use, with a Chinese and English interface. Single-file launcher, on-demand modules, and per-module automatic updates.

> **Car class note:** Currently only Hyper and GT3 cars are individually tuned and optimized through 50+ hours of real-car testing; actual experience on other car classes is not guaranteed.

> **V2.0.12 fixes missing light trigger vibrations.** Previously, strong vibrations could still be felt in game while light vibrations disappeared.

**[Download for Windows x64 (latest)](https://github.com/chokoreto365/LMU-Gamepad-Toolbox/releases/latest/download/LMU-Toolbox.exe)** · [All releases](https://github.com/chokoreto365/LMU-Gamepad-Toolbox/releases) · [☕ Support](#support)

<img src="screenshots/v2.0.12/en.png" width="100%" alt="LMU Gamepad Toolbox English interface">

## What's inside

- **Trigger Haptics** *(built in, works offline)*: Real-time trigger cues for braking slip / lock-up risk and throttle wheelspin. Separate brake and throttle strength, Smooth Wave or Hold Peak, swapped left/right triggers, and a customizable global stop hotkey.
- **Steering Correction** *(downloads on first open)*: During online races with a gamepad, a collision can shift the steering center so the car no longer drives straight. This tool records the current straight-ahead direction and continuously corrects the gamepad steering input, so the gamepad can keep the car driving straight without moving the analog stick. Corrected input is forwarded to LMU as a virtual controller via ViGEmBus. Your settings are preserved across module updates.
- **Roof Camera** *(downloads on first open)*: One-click roof-camera installation per car, automatic car detection (built-in common 35-car list), and in-tool camera adjustment applied by reloading the session. Keeps mirrors and guides — no manual file renaming or MAS repacking.
- **Trigger Deadzone** *(built in, works offline)*: Removes the front deadzone on throttle and brake triggers, with check, one-click undo/restore, and monitoring.

Modules are installed under `%LOCALAPPDATA%\LMUToolbox\modules\` (pure ASCII path), keeping your game folder clean.

## Steering Correction — what it does

During online races with a gamepad, a collision can shift the steering center so the car no longer drives straight. This tool records the current straight-ahead direction and continuously corrects the gamepad steering input, helping the car return to stable straight-line driving.

- The **Tool Purpose** button at the top-right of the Steering page in the app shows this explanation at any time (Chinese and English interfaces supported).
- [ViGEmBus](https://github.com/nefarius/ViGEmBus/releases) virtual controller driver is required (the app provides a link to install it).
- When using steering forwarding, disable **Steam Input** for LMU (Steam → right-click LMU → Properties → Controller); otherwise the physical controller may take the XInput slot. If the game does not detect the controller after stopping forwarding, unplug and reconnect it once.
- If you use HidHide filters, whitelist `%LOCALAPPDATA%\LMUToolbox\modules\steering\Steering.exe`.

## First launch notice (SmartScreen)

This is a free, unofficial community utility without a paid code-signing certificate. The first time you run `LMU-Toolbox.exe` downloaded from a browser, Windows may show the blue **"Windows protected your PC"** prompt (Microsoft Defender SmartScreen). It is not a virus warning. To continue:

1. Click **More info**, then **Run anyway**.
2. Or right-click `LMU-Toolbox.exe` → **Properties** → tick **Unblock** at the bottom → click OK and run again.
3. Or run `Unblock-File -LiteralPath "C:\path\to\LMU-Toolbox.exe"` in PowerShell, then launch the app.

Removing the prompt completely requires a trusted code-signing certificate. The current free build is unsigned; please download only from this repository's Releases page.

## Quick start

1. Download **`LMU-Toolbox.exe`** and run it. Approve the Windows administrator prompt (UAC) when asked.
   - On the Releases page, **regular players only need `LMU-Toolbox.exe`**. The `lmu-toolbox-*.zip` files are module packages downloaded by the app itself — you do not need to download them manually.
2. For **Steering Correction** or **Roof Camera**, open the corresponding tab on first use and click **Download module**. Offline? Download the matching `steering` / `roof` zip from Releases and use **Import local zip** inside the tab.
3. Click **EN / 中文** in the top-right corner of the app to switch languages at any time.

## Automatic updates

Click **Modules** in the bottom footer of the app. The update source for this repository is pre-configured by default.

Each module is checked independently by package SHA256, so unchanged components — especially the large roof data pack — are never re-downloaded. App-shell updates are confirmed first, then applied and restarted automatically. Live output and running modules are stopped safely before replacing files.

## Compatibility & notes

- **OS**: Windows 10 / 11 (x64), .NET Framework 4.8, administrator privileges required.
- **Steering driver**: Steering forwarding requires the [ViGEmBus virtual controller driver](https://github.com/nefarius/ViGEmBus/releases) (installed once). Disable **Steam Input** for LMU in Steam → Properties → Controller to avoid controller-slot conflicts.
- **HidHide users**: Whitelist the steering worker path if you use HidHide filters: `%LOCALAPPDATA%\LMUToolbox\modules\steering\Steering.exe` (fixed path across updates).
- **Trigger haptics hardware** (feel varies by hardware, firmware and connection):
  - **Xbox / GameInput**: Requires trigger-rumble hardware; the official GameInput runtime is bundled, so no separate installation is needed.
  - **Standard PS5 DualSense**: USB cable only, using the device's own adaptive-trigger effects.
  - **Flydigi Vader 5 Pro and similar Flydigi pads**: Fixed peak output (USB or 2.4 GHz, one at a time).
  - Turning off the game's built-in controller vibration is recommended to avoid overlap; ABS and TC can stay on. Haptic cues are risk indicators, not exact grip measurements.

## Credits

- **Toolbox, Steering Correction & Trigger Haptics author**: **搬罐帝** — [Bilibili](https://b23.tv/pkHeYC8)
- **Trigger Haptics special thanks (inspiration)**: **糖人强** — [Bilibili](https://b23.tv/isTTmTX)
- **Roof camera original creator**: **LOTTTEE** — [Bilibili](https://b23.tv/oYBooKp)
- **Trigger deadzone method author**: **菠萝老鼠王** — [Bilibili](https://b23.tv/x8EnrsR)
- **Virtual controller driver**: Nefarius [ViGEmBus](https://github.com/nefarius/ViGEmBus). Bundled SDL3 and Python runtime license files are included in the package.

## Support

If this toolbox helped you find a little more pace, a coffee would help fuel the next update. **All features are free. Support is entirely optional.**
Scan the QR code below with your phone to open the support page:

<img src="support/coffee.png" width="210" alt="Scan to support the project">

A ⭐ on GitHub or feedback about a tricky corner is always appreciated, too.

## Feedback

[Report an issue](https://github.com/chokoreto365/LMU-Gamepad-Toolbox/issues) with your app version, controller model, connection type, car class and steps to reproduce. Please leave out personal information.

This is an unofficial community utility. This repository distributes binaries and documentation only, not source code.
