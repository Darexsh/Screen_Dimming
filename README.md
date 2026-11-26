* * *

<div align="center">

<img src="Screenshots/Showcase.png"
     alt="Screen Dimming – App Showcase"
     width="100%" />

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com/?lines=Your+screen.+Your+brightness.+Your+control.;Dim+beyond+the+system+minimum.;Fine-tune+your+dimming+intensity+from+0+to+99%25.;Four+color+filters.+One+simple+toggle.;Quick+controls+directly+from+notifications.;Designed+for+comfort.+Built+with+safety+in+mind.&center=true&width=760&color=9BAEFF&pause=1200&duration=3500&size=20" alt="Screen Dimming Features" />
</a>

![Project Status](https://img.shields.io/badge/Status-Active-brightgreen) 
![License](https://img.shields.io/badge/License-GPLv3-blue) 
![Version](https://img.shields.io/badge/Version-1.0.1-orange)

[![Telegram Bot](https://img.shields.io/badge/Telegram-Bot-2AABEE?logo=telegram&logoColor=white)](https://t.me/darexsh_bot)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-yellow?logo=buy-me-a-coffee)](https://buymeacoffee.com/darexsh)
<br><sub>Get release updates on Telegram.<br>If you want to support more apps, you can leave a small donation for a coffee.</sub>

</div>


* * *

✨ Authors
---------

| Name | GitHub | Role | Contact | Contributions |
| --- | --- | --- | --- | --- |
| **[Darexsh by Daniel Sichler](https://github.com/Darexsh)** | [Link](https://github.com/Darexsh?tab=repositories) | Android App Development 📱🛠️, UI/UX Design 🎨 | 📧 [E-Mail](mailto:sichler.daniel@gmail.com) | Concept, Feature Implementation, Overlay Service Logic, Notification Controls, UI Design |

* * *

🚀 About the Project
==============

**Screen Dimming** is an Android application that places a dim color overlay across all apps to reduce brightness below the system minimum. It includes quick controls, notification actions, color filters, safety mechanisms to avoid lockout, and steady-state service optimizations to reduce unnecessary background work while dimming is active.

* * *

✨ Features
----------

* 🌙 **System-Wide Dimming Overlay**: Adds a fullscreen dim color overlay over all apps using a foreground service.

* ☀️➡️🌙 **Animated Main Toggle**: Large round Sun/Moon control with smooth transition animation.

* 🎚️ **Intensity Control (0-99%)**: Adjustable dimming level with safety cap at 99%.

* 🔒 **Safety Protection**: 100% dimming is blocked to reduce risk of getting locked out.

* 🔔 **Notification Controls**: Change intensity (`-5%` / `+5%`) or turn dimming off directly from the notification panel.

* 📴 **Auto Safety Stop on Screen Off**: Dimming automatically turns off when the screen is turned off.

* 🔋 **Reduced Service Overhead While Active**: Avoids redundant overlay updates, notification refreshes, broadcasts, and repeated preference writes when the dim state has not changed.

* ⚙️ **Settings Screen**:

  * Overlay permission status + button to open system settings.

  * Notification permission status + button to grant/open system settings.

  * Color filter selection (Black, Warm, Red, Blue) with active selection highlight.

  * Language selection (System default/English/German).

  * App Info dialog with version, developer, and action buttons.

* 🌍 **Bilingual UI**: Full English and German support.

* 🌑 **Forced Dark Theme**: App UI is locked to dark mode.

* 📱 **Portrait-Only UI**: Main and Settings screens stay in portrait orientation.


* * *

📸 Screenshots
--------------

<table>
  <tr>
    <td align="center"><b>Home Screen (inactive)</b><br><img src="Screenshots/Home_inactive.png" width="200" height="450"></td>
    <td align="center"><b>Home Screen (active)</b><br><img src="Screenshots/Home_active.png" width="200" height="450"></td>
    <td align="center"><b>Settings</b><br><img src="Screenshots/Settings.png" width="200" height="450"></td>
    <td align="center"><b>About</b><br><img src="Screenshots/About.png" width="200" height="450"></td>
  </tr>
</table>

* * *

📥 Installation
---------------

1. **Build from source**:

    * Clone or download the repository from GitHub:

        ```bash
        git clone https://github.com/Darexsh/ScreenDimming.git
        ```

    * Open the project in **Android Studio**.

    * Sync Gradle and build the project.

    * Run the app on an Android device or emulator (Android 8+ recommended).

2. **Install via APK**:

    * Build a release/debug APK in Android Studio.

    * Install it on your device.

    * 🔒 Enable installation from unknown sources if prompted.


* * *

📝 Usage
--------

1. **Grant Permissions**:

    * On first launch, grant **Overlay permission**.

    * Grant **Notification permission** (Android 13+) to enable notification controls.

2. **Enable Dimming**:

    * Tap the large round Sun/Moon button.

3. **Adjust Intensity**:

    * Use the slider in app.

    * Or use quick actions in the notification panel.

4. **Emergency Disable**:

    * Use **Turn off** in the persistent notification.
    * Dimming also turns off automatically when the screen is turned off.

5. **Manage Settings**:

    * Open Settings for permission checks, color filter selection, language, and app info.

6. **Power Behavior**:

    * The app reduces unnecessary service work while active.
    * A fullscreen system-wide dim overlay still has unavoidable GPU/compositor cost on Android, so battery usage depends on device and screen-on time.


* * *

🔑 Permissions
--------------

* 🪟 **Overlay (`SYSTEM_ALERT_WINDOW`)**: Required to draw the dim overlay above other apps.

* 🔔 **Notifications (`POST_NOTIFICATIONS`)**: Required for notification controls on Android 13+.

* 🧩 **Foreground Service (`FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_SPECIAL_USE`)**: Required to keep dimming active across apps.


* * *

⚙️ Technical Details
--------------------

* 📦 Built with **Java** and Android SDK.

* 📱 Uses a dedicated **Foreground Service** for overlay rendering.

* 🎚️ Intensity, color filter, and language preferences are stored locally via **SharedPreferences**.

* 🔔 Notification controls are implemented with **NotificationCompat** actions.

* 🌍 Runtime language switching via **AppCompatDelegate locales**.

* 🔋 Overlay, notification, and broadcast updates are **deduplicated** so unchanged state does not trigger extra work.

* ⚠️ Because dimming is implemented as a **fullscreen system-wide overlay**, some power cost from display composition remains inherent to this approach.

* * *

🔒 Privacy
----------

Privacy policy: [PRIVACY_POLICY.md](PRIVACY_POLICY.md)

* * *

📜 License
----------

This project is licensed under the **GNU General Public License v3.0 (GPL-3.0)**.

This license applies to the updater application code in this repository. Upstream patch and app projects remain under their own licenses and notice terms.

**Copyright (c) 2025 Darexsh by Daniel Sichler**

You are free to use, study, modify, and redistribute this software under the terms of GPL-3.0.

Please include the following notice when redistributing this project:

> **Developer:** Darexsh by Daniel Sichler. Licensed under GNU GPL v3.0. See `LICENSE` for details.

The full license is available in the [LICENSE](LICENSE) file.

* * *

<div align="center"> <sub>Created with ❤️ by Daniel Sichler</sub> </div>
