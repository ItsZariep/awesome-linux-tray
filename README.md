# Awesome Linux Tray

This list showcases programs that act like bar plugins. However, since they are simple tray applications, they are quite universal.

## Why?

For users of KDE, Gnome, or even Xfce, this may seem unnecessary because these environments usually allow the installation of panel plugins. However, those plugins only work on their respective panels. For users of more obscure DEs/WMs like IceWM, i3WM, Hyprland, Wayfire, etc., or other panels like [Tint2](https://gitlab.com/o9000/tint2), [Waybar](https://github.com/Alexays/Waybar/), [ZWPanel](https://codeberg.org/itszariep/zwbar), etc., the closest equivalent to a "plugin" is to program a manual script or use a program that runs in the tray.

## Rules

- The programs need to focus their functionality on the tray, with at most a main window.
- The programs have to use fairly modern libraries (e.g., GTK2, Python2, or Qt4 are excluded).
- The programs need to have a last commit of three years or less, and not be archived (with some exceptions if no other alternatives exist).

## Format

1. If it works on Wayland, display: ![Wayland support](https://img.shields.io/badge/-FFBC00?style=flat-square&logo=wayland&logoColor=fff)
2. Language used, example: ![C](https://img.shields.io/badge/-044f99?style=flat-square&logo=c&logoColor=fff)
3. Toolkit used, example: ![GTK3](https://img.shields.io/badge/GTK3-527999?style=flat-square&logo=gtk&logoColor=fff)
4. Name
5. Description

Full example:

- ![Wayland support](https://img.shields.io/badge/-FFBC00?style=flat-square&logo=wayland&logoColor=fff) ![Python](https://img.shields.io/badge/-4584b6?style=flat-square&logo=python&logoColor=fff) ![GTK3](https://img.shields.io/badge/GTK3-527999?style=flat-square&logo=gtk&logoColor=fff) [Cool tray app](https://github.com/itszariep/awesome-linux-tray): Example entry.

## List

### Hardware Indicators

#### Battery

- ![Wayland support](https://img.shields.io/badge/-FFBC00?style=flat-square&logo=wayland&logoColor=fff) ![C](https://img.shields.io/badge/-044f99?style=flat-square&logo=c&logoColor=fff) ![GTK3](https://img.shields.io/badge/GTK3-527999?style=flat-square&logo=gtk&logoColor=fff) [Cbatticon Ayatana](https://github.com/ItzSelenux/cbatticon): Personal cbatticon fork that uses ayatana, awaiting to be merged
- ![Wayland support](https://img.shields.io/badge/-FFBC00?style=flat-square&logo=wayland&logoColor=fff) ![C++](https://img.shields.io/badge/-5e97d0?style=flat-square&logo=c%2B%2B&logoColor=fff) ![Qt6](https://img.shields.io/badge/Qt6-41CD52?style=flat-square&logo=qt&logoColor=fff) [QBattIndicator](https://codeberg.org/ItsZariep/QBattIndicator): Monitor battery devices and set actions per percentage - Simple Qt tray battery monitor

#### Performance

- ![Wayland support](https://img.shields.io/badge/-FFBC00?style=flat-square&logo=wayland&logoColor=fff) ![Python](https://img.shields.io/badge/-4584b6?style=flat-square&logo=python&logoColor=fff) ![GTK3](https://img.shields.io/badge/GTK3-527999?style=flat-square&logo=gtk&logoColor=fff) [powerprofilesctl-tray](https://github.com/N0rbert/powerprofilesctl-tray): Tray icon indicator for powerprofilesctl

#### Keyboard

- ![X.org support](https://img.shields.io/badge/-F28834?style=flat-square&logo=x.org&logoColor=fff) ![Wayland support](https://img.shields.io/badge/-FFBC00?style=flat-square&logo=wayland&logoColor=fff) ![C++](https://img.shields.io/badge/-5e97d0?style=flat-square&logo=c%2B%2B&logoColor=fff) ![Qt6](https://img.shields.io/badge/Qt6-41CD52?style=flat-square&logo=qt&logoColor=fff) [QXCapIndicator](https://codeberg.org/ItsZariep/QXCapIndicator): Simple and universal Cap/Num lock key indicator in the tray
- ![X.org support](https://img.shields.io/badge/-F28834?style=flat-square&logo=x.org&logoColor=fff) ![C](https://img.shields.io/badge/-044f99?style=flat-square&logo=c&logoColor=fff) ![GTK3](https://img.shields.io/badge/GTK3-527999?style=flat-square&logo=gtk&logoColor=fff) [gxkb](https://github.com/zen-tools/gxkb): X11 keyboard indicator and switcher

#### Volume

- ![C](https://img.shields.io/badge/-044f99?style=flat-square&logo=c&logoColor=fff) ![GTK3](https://img.shields.io/badge/GTK3-527999?style=flat-square&logo=gtk&logoColor=fff) [PaSysTray](https://github.com/christophgysin/pasystray): PulseAudio system tray

#### Others

- ![Wayland support](https://img.shields.io/badge/-FFBC00?style=flat-square&logo=wayland&logoColor=fff) ![Python](https://img.shields.io/badge/-4584b6?style=flat-square&logo=python&logoColor=fff) ![Qt6](https://img.shields.io/badge/Qt6-41CD52?style=flat-square&logo=qt&logoColor=fff) [PipeWire Controller](https://github.com/apapamarkou/pipewire-controller): Change sample rate and buffer size when using pipewire

#### PCI/USB/Bluetooth Devices

- ![Wayland support](https://img.shields.io/badge/-FFBC00?style=flat-square&logo=wayland&logoColor=fff) ![Python](https://img.shields.io/badge/-4584b6?style=flat-square&logo=python&logoColor=fff) ![Qt6](https://img.shields.io/badge/Qt6-41CD52?style=flat-square&logo=qt&logoColor=fff) [Headset Battery Indicator](https://github.com/ruflas/headset-battery-indicator): Shows your headset's battery level using HeadsetControl
- ![Wayland support](https://img.shields.io/badge/-FFBC00?style=flat-square&logo=wayland&logoColor=fff) ![Python](https://img.shields.io/badge/-4584b6?style=flat-square&logo=python&logoColor=fff) ![GTK3](https://img.shields.io/badge/GTK3-527999?style=flat-square&logo=gtk&logoColor=fff) [Indicator sound switcher](https://github.com/yktoo/indicator-sound-switcher): Sound input/output selector indicator for Linux.
- ![Vala](https://img.shields.io/badge/-6d5f92?style=flat-square&logo=vala&logoColor=white) ![GTK3](https://img.shields.io/badge/GTK3-527999?style=flat-square&logo=gtk&logoColor=fff) [Mictray](https://github.com/Junker/MicTray): Control the microphone state and volume from system tray.
- ![Claude Code](https://img.shields.io/badge/-D97757?style=flat-square&logo=claude&logoColor=fff) ![Wayland support](https://img.shields.io/badge/-FFBC00?style=flat-square&logo=wayland&logoColor=fff) ![Python](https://img.shields.io/badge/-4584b6?style=flat-square&logo=python&logoColor=fff) ![Qt6](https://img.shields.io/badge/Qt6-41CD52?style=flat-square&logo=qt&logoColor=fff) [cam_mic_tray](https://github.com/6801318d8d/cam_mic_tray): Shows when any program uses the microphone or webcam or shares the screen, with a frame around the screen and a session log; can turn them off after N minutes

### Software Indicators

#### Networking

- ![Wayland support](https://img.shields.io/badge/-FFBC00?style=flat-square&logo=wayland&logoColor=fff) ![C++](https://img.shields.io/badge/-5e97d0?style=flat-square&logo=c%2B%2B&logoColor=fff) ![Qt6](https://img.shields.io/badge/Qt6-41CD52?style=flat-square&logo=qt&logoColor=fff) [cmst](https://codeberg.org/ItsZariep/QBattIndicator): QT GUI for Connman
- ![C](https://img.shields.io/badge/-044f99?style=flat-square&logo=c&logoColor=fff) ![GTK3](https://img.shields.io/badge/GTK3-527999?style=flat-square&logo=gtk&logoColor=fff) [Network Manager Applet](https://gitlab.gnome.org/GNOME/network-manager-applet): Tray applet and an advanced network connection editor
- ![Wayland support](https://img.shields.io/badge/-FFBC00?style=flat-square&logo=wayland&logoColor=fff) ![C++](https://img.shields.io/badge/-5e97d0?style=flat-square&logo=c%2B%2B&logoColor=fff) ![Qt6](https://img.shields.io/badge/Qt6-41CD52?style=flat-square&logo=qt&logoColor=fff) [nm-tray](https://github.com/palinek/nm-tray): NetworkManager tray icon -> simple front end

#### Updates

- ![TypeScript](https://img.shields.io/badge/-3178c6?style=flat-square&logo=typescript&logoColor=fff) ![GTK3](https://img.shields.io/badge/GTK3-527999?style=flat-square&logo=gtk&logoColor=fff) [Upkeep](https://github.com/lcestou/upkeep): Tray updater for the apps the package manager misses (AppImages, release binaries, .deb/.rpm files, source builds, self-updating tools), with restore points and rollback

### Multimedia

#### Music

- ![Wayland support](https://img.shields.io/badge/-FFBC00?style=flat-square&logo=wayland&logoColor=fff) ![C++](https://img.shields.io/badge/-5e97d0?style=flat-square&logo=c%2B%2B&logoColor=fff) ![wxWidgets](https://img.shields.io/badge/WxWidgets-337ab7?style=flat-square&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAEAAAAAuCAYAAACYlx/0AAAABGdBTUEAALGPC/xhBQAAAAFzUkdCAdnJLH8AAAAgY0hSTQAAeiYAAICEAAD6AAAAgOgAAHUwAADqYAAAOpgAABdwnLpRPAAABM9JREFUaIHtmT2IJEUUx3/VXTMLwjQ77YGBq2hiJAgHB0bndyqYGRzoBcIhIqwYCIZioMGBindgcsaKCmd2aCDGIgjGnqGiTrNbuyxOd5XBbs3V1lZ118zUHor7h2Vn3qt69d6r99U9cIYz/K8hTkOoUuoC8BbwBHCvzzfGpIjZN8Z8D3xcVdXXeTW8g+wOUEpdAa4JIURZlsE1fQ5weV3X2e/Xq6p6Na+mh8jqAKXU08C3ZVkyGo0QQkSNDdF9mjGGruto2xbg9aqqPsqpL+R3wHdCiIsbGxsIcUe0a1iK4T5tPp+jtf5DCHHfZDLROXUucgna29sbARdt2LsOgEODQjecQiuKAmPMOa31Y7n0tZAZZT1gjAka7mNZmpUphDiXQ1EXOR0QTSdryKrOcPZnL9rZHODnecyI2PdlaDmRMwKAsCPWLYKniewOgPVCPbYuVF9yIKsDUm9tyPD/dA3ou+m+243xhRAIIZBSAryolDofkx/Bn8CtyWRyO8Q89RSIGefSY4YbY9D62NzzcuiMFF12dnZuAK9VVbXv8nNGgFim0scMh0PjtdYURcFoNKIoiuhYPURzxunLwEO7u7vPTCaTxYJsk6CF1jqY036oDz0QCSEYj8eUZZlsfExuWZY2hZ4yxrzi8nojQCn1KDAhYcjpum7LVmk3bIfmA19WURRorRmPx4v8zzFTlGVpny4vAZ9YetABSqnLwDvA/TFFfVjF3XZlDbb0GGI1YGjdMvODdW7bthdc+gkHKKWuAttFUSClTJ7tjTEcHBwED48h5VF53cEpIGvD5R9zgFLqWWBbSsloNAoKcW/XpXnVeukbDylroyllRkg9w4cfAdtOz10p//qK3TrKriOrT77vgMeL4rAxLOt5W7Bs+/ILYa55P9Vwf/6IdRLpbZoO5XyfIVJK5vP54l1eKF36jEg9p48WKrh97fdEEQxNbqk3KKWk67oT3aAPvoyjtz8LXqoTA1Nj0pwQbINDyveF4Xg8XkSBr1CKPJuCMaVjFxGbPYaQNAqHoiLEXwiVEinlQiljDPP5HGPMu0KIr/r2Ai8Aby8z+Q3p18cLpkAoZ9YZRW2BFEL8urm5+UNUS6BpmvMx2f5n3wEhDEWDXwR7F8fWDYXpKtVea43WGv/HFStrlelysAvEFg5FQUoIrgqb3+7/dYas5C4wtHHZ3FvXOUPhvuqQFU2BFE+m3kTOgSd1Xer+YATY3IsZu8pNrAL31lPaYeL5x3pzbxfwBd4lw3+z8uxYnXLO0PmO7j+79N4UcP9iQ806LSiCb4wxs67rpkII2rZdzPGplT3Ed/Z/4fKTXokNVf8h3jKO2Nzc3AfeMObwXZ79eTw05g453zX+aP8vwFV3XVIbzMFL4VtMp9NPZ7NZpbV+X2u9kfJSJuG8n4Dn67pWLtF3wG1jzMOhQ9btvUef91IUB5hOpx/OZrObwEvGmEeAe1J08dABfwG3gC/ruj6Rx8dc2zTNdeCKlJKyLBfP9bGpK7UgHcmYA1t1Xf+eqv3dgF8D3gP22ral67pjz/Yu+gpSxHiAD/5txkPgdXfTNE8CN4HJKs/zPu+I/zlwqa7rv1dV9LQQtLBpmi1jzJvAc8CDDHSLiBN2gR+BG3Vdf7amnmc4wxlOB/8A+uVS19dRL5EAAAAASUVORK5CYII=&logoColor=fff) [Radiotray-NG](https://github.com/ebruck/radiotray-ng): An Internet radio player for Linux

#### Video

- ![Wayland support](https://img.shields.io/badge/-FFBC00?style=flat-square&logo=wayland&logoColor=fff) ![Python](https://img.shields.io/badge/-4584b6?style=flat-square&logo=python&logoColor=fff) ![Qt6](https://img.shields.io/badge/Qt6-41CD52?style=flat-square&logo=qt&logoColor=fff) [Lurkiti](https://github.com/tarzasai/Lurkiti): A lightweight system-tray app that monitors livestreams and opens them in VLC/MPV with [Streamlink](https://streamlink.github.io/).

#### Control

- ![Wayland support](https://img.shields.io/badge/-FFBC00?style=flat-square&logo=wayland&logoColor=fff) ![Python](https://img.shields.io/badge/-4584b6?style=flat-square&logo=python&logoColor=fff) ![GTK3](https://img.shields.io/badge/GTK3-527999?style=flat-square&logo=gtk&logoColor=fff) [playerctl_systray](https://github.com/kj-sh604/playerctl_systray): A minimal system tray applet for "playerctl".

### Miscellaneous

#### Manage an external program

- ![Wayland support](https://img.shields.io/badge/-FFBC00?style=flat-square&logo=wayland&logoColor=fff) ![C++](https://img.shields.io/badge/-5e97d0?style=flat-square&logo=c%2B%2B&logoColor=fff) ![Qt6](https://img.shields.io/badge/Qt6-41CD52?style=flat-square&logo=qt&logoColor=fff) [Birdtray](https://github.com/gyunaev/birdtray): System tray notification for new mail for Thunderbird
- ![C](https://img.shields.io/badge/-044f99?style=flat-square&logo=c&logoColor=fff) ![GTK3](https://img.shields.io/badge/GTK3-527999?style=flat-square&logo=gtk&logoColor=fff) [Spotify Tray](https://github.com/tsmetana/spotify-tray): Adds a tray icon to the Spotify Linux client application

#### Panel/Bar utils

- ![Wayland support](https://img.shields.io/badge/-FFBC00?style=flat-square&logo=wayland&logoColor=fff) ![Python](https://img.shields.io/badge/-4584b6?style=flat-square&logo=python&logoColor=fff) ![GTK3](https://img.shields.io/badge/GTK3-527999?style=flat-square&logo=gtk&logoColor=fff) [Caffeine-ng](https://codeberg.org/WhyNotHugo/caffeine-ng): Temporarily inhibits the screensaver and sleep mode.
- ![C++](https://img.shields.io/badge/-5e97d0?style=flat-square&logo=c%2B%2B&logoColor=fff) ![Qt6](https://img.shields.io/badge/Qt6-41CD52?style=flat-square&logo=qt&logoColor=fff) [Kdocker](https://github.com/user-none/KDocker): Docks other application software into the system tray
- ![Haskell](https://img.shields.io/badge/-5b4e7e?style=flat-square&logo=haskell&logoColor=fff) ![GTK3](https://img.shields.io/badge/GTK3-527999?style=flat-square&logo=gtk&logoColor=fff) [gtk-sni-tray](https://github.com/mbt/alltray): Provides a StatusNotifierHost widget written using the gtk+3 bindings for haskell (recommended for taffybar)

#### Panel/Bar Widgets

- ![Perl](https://img.shields.io/badge/-39457E?style=flat-square&logo=perl&logoColor=white) ![GTK3](https://img.shields.io/badge/GTK3-527999?style=flat-square&logo=gtk&logoColor=fff) [Menutray](https://github.com/trizen/menutray): A simple GTK+ application menu tray.
- ![Wayland support](https://img.shields.io/badge/-FFBC00?style=flat-square&logo=wayland&logoColor=fff) ![Python](https://img.shields.io/badge/-4584b6?style=flat-square&logo=python&logoColor=fff) ![Qt5](https://img.shields.io/badge/Qt5-41CD52?style=flat-square&logo=qt&logoColor=fff) [Meteo Qt](https://github.com/dglent/meteo-qt): Display weather information in desktop panels, desktop notifications and its own window
- ![Wayland support](https://img.shields.io/badge/-FFBC00?style=flat-square&logo=wayland&logoColor=fff) ![C++](https://img.shields.io/badge/-5e97d0?style=flat-square&logo=c%2B%2B&logoColor=fff) ![Qt6](https://img.shields.io/badge/Qt6-41CD52?style=flat-square&logo=qt&logoColor=fff) [KTeaTime](https://invent.kde.org/utilities/kteatime): A handy timer for steeping tea

#### Fun

- ![Wayland support](https://img.shields.io/badge/-FFBC00?style=flat-square&logo=wayland&logoColor=fff) ![C](https://img.shields.io/badge/-044f99?style=flat-square&logo=c&logoColor=fff) ![GTK3](https://img.shields.io/badge/GTK3-527999?style=flat-square&logo=gtk&logoColor=fff) [runcat-tray](https://github.com/chux0519/runcat-tray): A runcat port for Linux using libappindicator (Another useless cat here..)

## Programming libraries to create tray programs

- ![Wayland support](https://img.shields.io/badge/-FFBC00?style=flat-square&logo=wayland&logoColor=fff) ![C](https://img.shields.io/badge/-044f99?style=flat-square&logo=c&logoColor=fff) [Ayatana AppIndicator](https://github.com/AyatanaIndicators/ayatana-indicator-application): Modern continuation of Canonical AppIndicator
- ![C](https://img.shields.io/badge/-044f99?style=flat-square&logo=c&logoColor=fff) [Gtk StatusIcon](https://docs.gtk.org/gtk3/class.StatusIcon.html): GTK Base status icon implementation
- ![Wayland support](https://img.shields.io/badge/-FFBC00?style=flat-square&logo=wayland&logoColor=fff) ![C++](https://img.shields.io/badge/-5e97d0?style=flat-square&logo=c%2B%2B&logoColor=fff) [QSystemTrayIcon](https://doc.qt.io/qt-6/qsystemtrayicon.html): Qt Base tray implementation
- ![C](https://img.shields.io/badge/-044f99?style=flat-square&logo=c&logoColor=fff) [StaloneTray](https://github.com/kolbusa/stalonetray): Minimal tray implementation for x11
- ![Wayland support](https://img.shields.io/badge/-FFBC00?style=flat-square&logo=wayland&logoColor=fff) ![C++](https://img.shields.io/badge/-5e97d0?style=flat-square&logo=c%2B%2B&logoColor=fff) [wxTaskBarIcon](https://wiki.wxwidgets.org/WxTaskBarIcon): WxWidgets Base status icon implementation
