<!--lint ignore awesome-git-repo-age-->

<div align="center">

<!-- Badges -->
[![Awesome](https://awesome.re/mentioned-badge.svg)](https://github.com/sindresorhus/awesome)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-green)](https://github.com/NotUnHackable/awesome-hyprland/pulls)
[![Last Updated](https://img.shields.io/github/last-commit/NotUnHackable/awesome-hyprland)](https://github.com/NotUnHackable/awesome-hyprland)
[![License: CC0](https://img.shields.io/badge/License-CC0-blue)](LICENSE)
[![GitHub Stars](https://img.shields.io/github/stars/NotUnHackable/awesome-hyprland?style=flat&color=gold)](https://github.com/NotUnHackable/awesome-hyprland/stargazers)

<!-- Logo -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://upload.wikimedia.org/wikipedia/commons/thumb/b/b2/Hyprland_logo.svg/1200px-Hyprland_logo.svg.png#gh-dark-mode-only" width="200">
  <source media="(prefers-color-scheme: light)" srcset="https://upload.wikimedia.org/wikipedia/commons/thumb/b/b2/Hyprland_logo.svg/1200px-Hyprland_logo.svg.png#gh-light-mode-only" width="200">
  <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/b/b2/Hyprland_logo.svg/1200px-Hyprland_logo.svg.png" width="200" alt="Hyprland Logo">
</picture>

# Awesome Hyprland

*A curated list of plugins, tools, dotfiles, and resources for the modern Wayland compositor*

<kbd>[Hyprland](https://github.com/hyprwm/Hyprland) is a dynamic tiling Wayland compositor written in C++ that doesn't sacrifice on its looks.</kbd>

</div>

## Legend

| Icon | Meaning |
|:----:|---------|
| ⭐ | Recommended — Best-in-class, widely adopted |
| 🦀 | Rust — Written in Rust |
| ➕ | C/C++ — Written in C or C++ |
| 🐍 | Python — Written in Python |
| 🐹 | Go — Written in Go |
| 📜 | Shell — Scripts or shell-based tools |
| 🔥 | Actively maintained — Recent updates, responsive maintainers |
| ⚠️ | Unknown maintenance — May be unmaintained, use with caution |
| 🐧 | NixOS — Includes Nix/NixOS configuration |

---

## Table of Contents

1. [Getting Started](#getting-started)
2. [Language Bindings](#language-bindings)
3. [Hyprlang Configuration Tools](#hyprlang-configuration-tools)
4. [Plugins](#plugins)
   - [Community Plugins](#community-plugins)
   - [Official Plugins](#official-plugins)
   - [IPC Plugins](#ipc-plugins)
5. [Bar / Status Bar](#bar--status-bar)
6. [Launchers](#launchers)
7. [Notifications](#notifications)
   - [Notification Daemons](#notification-daemons)
   - [OSD (On-Screen Display)](#osd-on-screen-display)
8. [Wallpaper Daemons](#wallpaper-daemons)
9. [Screenshots & Screen Recording](#screenshots--screen-recording)
10. [Theming & Appearance](#theming--appearance)
11. [Dotfiles & Configs](#dotfiles--configs)
    - [Hall of Fame Dotfiles](#hall-of-fame-dotfiles)
    - [NixOS Configurations](#nixos-configurations)
12. [Tools & Scripts](#tools--scripts)
    - [Official Tools](#official-tools)
    - [Display & Brightness](#display--brightness)
    - [Clipboard & Input](#clipboard--input)
    - [Session & Locking](#session--locking)
    - [Miscellaneous](#miscellaneous)
13. [IPC & Scripting Libraries](#ipc--scripting-libraries)
14. [Widgets & Overlays](#widgets--overlays)
15. [Resources & Learning](#resources--learning)
    - [Official](#official)
    - [YouTube Channels](#youtube-channels)
    - [Related Awesome Lists](#related-awesome-lists)
    - [Community](#community)
16. [Contributing](#contributing)

---

## Getting Started

> **Beginner-Friendly Setup Stack** — The easiest starting combination for newcomers:
> 
> **Hyprland + Waybar + Fuzzel + Mako + SWWW + Hyprlock**

- Install `hyprland` from your package manager (Arch, Nix, Fedora)
- Pick a bar: [Waybar](#bar--status-bar) is the easiest to configure
- Pick a launcher: [Fuzzel](#launchers) or [Wofi](#launchers) for simplicity
- Set up notifications with [Mako](#notifications)
- Add wallpaper via [SWWW](#wallpaper-daemons) or [Hyprpaper](#wallpaper-daemons)
- Lock your screen with [Hyprlock](#session--locking)

---

## Language Bindings

> Libraries for interacting with Hyprland in various programming languages.

| Project | Description | Language |
|:-------|:------------|:--------:|
| [hyprland-rs](https://github.com/hyprland-community/hyprland-rs) | ⭐🔥 Events, hyprctl, binds wrapper | 🦀 Rust |
| [Hyprland-py](https://github.com/hyprland-community/hyprland-py) | Async Python wrapper for IPC | 🐍 Python |
| [Hyprland_nim](https://github.com/xTrayambak/hyprland_ipc) | Nim bindings for Hyprland IPC | Nim |
| [Hyprpy](https://github.com/ulinja/hyprpy) | Python bindings for Hyprland | 🐍 Python |
| [hyprland-go](https://github.com/thiagokokada/hyprland-go) | 🐹 Go wrapper for Hyprland IPC | 🐹 Go |
| [hyprland-ipc-client](https://github.com/labi-le/hyprland-ipc-client) | 🐹 Go IPC client and event receiver | 🐹 Go |
| [Hyprland_ipc](https://github.com/FlafyDev/hyprland_ipc) | Dart bindings for Hyprland | Dart |
| [hyprlua](https://github.com/cacarico/hyprlua/) | Lua bindings for Hyprland | Lua |
| [Shell Events](https://github.com/hyprwm/contrib/tree/main/shellevents) | 📜 Shell scripts for Hyprland events | 📜 Shell |
| [Hypr Events](https://github.com/vilari-mickopf/hyprevents) | 📜 Shell wrapper for Hyprland events | 📜 Shell |

---

## Hyprlang Configuration Tools

> Tools for editing and parsing Hyprland configuration files.

| Project | Description | Language |
|:-------|:------------|:--------:|
| [tree-sitter-hyprlang](https://github.com/luckasRanarison/tree-sitter-hyprlang) | Tree-sitter grammar for Hyprland config | C |
| [hyprlang-ts-mode](https://github.com/Nathan-Melaku/hyprlang-ts-mode) | Emacs major mode for hyprland config | Emacs Lisp |
| [hyprls](https://github.com/ewen-lbh/hyprls) | LSP server for Hyprland config files | 🦀 Rust |
| [Hyprparse](https://github.com/hyprland-community/hyprparse) | Hypr config file parser for web | 🦀 Rust |

---

## Plugins

> [hyprpm](https://github.com/hyprwm/hyprpm)-compatible plugins extending Hyprland's functionality.

### Community Plugins

| Project | Description | Stars |
|:-------|:------------|------:|
| [Hyprspace](https://github.com/KZDKM/Hyprspace) | ⭐ Workspace overview plugin like KDE Plasma/macOS | ![Stars](https://img.shields.io/github/stars/KZDKM/Hyprspace?color=gold) |
| [hyprtasking](https://github.com/raybbian/hyprtasking) | Powerful workspace management plugin | ![Stars](https://img.shields.io/github/stars/raybbian/hyprtasking) |
| [hyprkool](https://github.com/thrombe/hyprkool) | Replicates KDE activities and desktop grid layout feel | ![Stars](https://img.shields.io/github/stars/thrombe/hyprkool) |
| [hyprview](https://github.com/yz778/hyprview) | Hyprland overview plugin for workspace visualization | ![Stars](https://img.shields.io/github/stars/yz778/hyprview) |
| [hyprwnd](https://github.com/KZDKM/hyprwnd) | Window tiling/decoration plugin | ![Stars](https://img.shields.io/github/stars/KZDKM/hyprwnd) |
| [split-monitor-workspaces](https://github.com/Duckonaut/split-monitor-workspaces) | Awesome-like workspace behavior per monitor | ![Stars](https://img.shields.io/github/stars/Duckonaut/split-monitor-workspaces) |
| [hyprgrass](https://github.com/horriblename/hyprgrass) | Touch screen gestures support | ![Stars](https://img.shields.io/github/stars/horriblename/hyprgrass) |
| [hyprNStack](https://github.com/zakk4223/hyprNStack) | N-stack tiling layout | ![Stars](https://img.shields.io/github/stars/zakk4223/hyprNStack) |
| [hyprRiver](https://github.com/zakk4223/hyprRiver) | River layouts for Hyprland | ![Stars](https://img.shields.io/github/stars/zakk4223/hyprRiver) |
| [hyprfocus](https://github.com/pyt0xic/hyprfocus) | Flashfocus-inspired focus flashing | ![Stars](https://img.shields.io/github/stars/pyt0xic/hyprfocus) |
| [hyprland-dwindle-autogroup](https://github.com/ItsDrike/hyprland-dwindle-autogroup) | Overrides grouping behavior on dwindle layout | ![Stars](https://img.shields.io/github/stars/ItsDrike/hyprland-dwindle-autogroup) |
| [hy3](https://github.com/outfoxxed/hy3) | Adds i3-like manual tiling | ![Stars](https://img.shields.io/github/stars/outfoxxed/hy3) |
| [hyprland-virtual-desktops](https://github.com/levnikmyskin/hyprland-virtual-desktops) | Multiple screen's workspaces as virtual desktop | ![Stars](https://img.shields.io/github/stars/levnikmyskin/hyprland-virtual-desktops) |
| [Hypr-DarkWindow](https://github.com/micha4w/Hypr-DarkWindow) | Invert color of specific windows | ![Stars](https://img.shields.io/github/stars/micha4w/Hypr-DarkWindow) |
| [hycov](https://github.com/bighu630/hycov) | Grid view of all open clients | ![Stars](https://img.shields.io/github/stars/bighu630/hycov) |
| [hyprscroller](https://github.com/dawsers/hyprscroller) | Scrolling layout like PaperWM/niri | ![Stars](https://img.shields.io/github/stars/dawsers/hyprscroller) |
| [hyprland-easymotion](https://github.com/zakk4223/hyprland-easymotion) | Easymotion-style navigation | ![Stars](https://img.shields.io/github/stars/zakk4223/hyprland-easymotion) |
| [hyprslidr](https://gitlab.com/magus/hyprslidr) | Sliding window layout (PaperWM-inspired) | ![Stars](https://img.shields.io/gitlab/stars/magus/hyprslidr) |
| [dynamic-cursors](https://github.com/VirtCode/hypr-dynamic-cursors) | Realistic cursor with shake-to-find | ![Stars](https://img.shields.io/github/stars/VirtCode/hypr-dynamic-cursors) |
| [hyprchroma](https://github.com/alexhulbert/Hyprchroma) | Transparent background for apps | ![Stars](https://img.shields.io/github/stars/alexhulbert/Hyprchroma) |
| [Hyprmodoro](https://github.com/0xFMD/hyprmodoro) | Pomodoro timer in window borders | ![Stars](https://img.shields.io/github/stars/0xFMD/hyprmodoro) |
| [hyprtoplr](https://github.com/SsubezZ/hyprtoplr) | Toggle top layer above fullscreen | ![Stars](https://img.shields.io/github/stars/SsubezZ/hyprtoplr) |
| [hyprdrag](https://github.com/yz778/hyprdrag) | Windowrules and IPC for move/resize | ![Stars](https://img.shields.io/github/stars/yz778/hyprdrag) |
| [hyprwindowrules](https://github.com/khalid151/hypr-window-rules) | 🦀 Hyprland window rules in YAML | ![Stars](https://img.shields.io/github/stars/khalid151/hypr-window-rules) |

### Official Plugins

| Project | Description |
|:-------|:------------|
| [border++](https://github.com/hyprwm/hyprland-plugins/tree/main/borders-plus-plus) | Adds additional borders to windows |
| [cs:go-vulkan-fix](https://github.com/hyprwm/hyprland-plugins/tree/main/csgo-vulkan-fix) | Fixes custom resolutions on CS:GO |
| [hyprbars](https://github.com/hyprwm/hyprland-plugins/tree/main/hyprbars) | Adds title bars to windows |
| [hyprexpo](https://github.com/hyprwm/hyprland-plugins/tree/main/hyprexpo) | Expo-like workspace overview |
| [hyprfocus](https://github.com/hyprwm/hyprland-plugins/tree/main/hyprfocus) | Flashfocus for Hyprland |
| [hyprscrolling](https://github.com/hyprwm/hyprland-plugins/tree/main/hyprscrolling) | Scrolling layout |
| [hyprtrails](https://github.com/hyprwm/hyprland-plugins/tree/main/hyprtrails) | Trails behind windows |
| [hyprwinwrap](https://github.com/hyprwm/hyprland-plugins/tree/main/hyprwinwrap) | Put any app as wallpaper |
| [xtra-dispatchers](https://github.com/hyprwm/hyprland-plugins/tree/main/xtra-dispatchers) | Additional dispatchers |

### IPC Plugins

> Extend Hyprland functionality using only IPC (no plugin required).

| Project | Description | Stars |
|:-------|:------------|------:|
| [pyprland](https://github.com/hyprland-community/pyprland) | ⭐🔥 Python IPC plugin with many features | ![Stars](https://img.shields.io/github/stars/hyprland-community/pyprland?color=gold) |
| [hdrop_python](https://github.com/ZeroMapleQvQ/hdrop_python) | Python re-implementation of hdrop | ![Stars](https://img.shields.io/github/stars/ZeroMapleQvQ/hdrop_python) |

#### pyprland Plugins

- [expose](https://github.com/hyprland-community/pyprland/wiki/expose) - Brings every window to focused workspace
- [layout_center](https://github.com/hyprland-community/pyprland/wiki/layout_center) - Layout maximizing window with margin
- [lost_windows](https://github.com/hyprland-community/pyprland/wiki/lost_windows) - Recover out-of-reach windows
- [magnify](https://github.com/hyprland-community/pyprland/wiki/magnify) - Toggle magnified state
- [scratchpads](https://github.com/hyprland-community/pyprland/wiki/scratchpads) - Dropdown applications
- [system_notifier](https://github.com/hyprland-community/pyprland/wiki/system_notifier) - Custom desktop notifications
- [shortcuts_menu](https://github.com/hyprland-community/pyprland/wiki/shortcuts_menu) - Menus with rofi/dmenu
- [fetch_client_menu](https://github.com/hyprland-community/pyprland/wiki/fetch_client_menu) - Move windows with rofi
- [toggle_dpms](https://github.com/hyprland-community/pyprland/wiki/toggle_dpms) - Toggle DPMS on monitors
- [toggle_special](https://github.com/hyprland-community/pyprland/wiki/toggle_special) - Special workspaces stash
- [wallpapers](https://github.com/hyprland-community/pyprland/wiki/wallpapers) - Random wallpapers
- [fcitx5_switcher](https://hyprland-community.github.io/pyprland/fcitx5_switcher) - Auto-switch fcitx5
- [monitors](https://github.com/hyprland-community/pyprland/wiki/monitors) - Flexible monitor placement
- [shift_monitors](https://github.com/hyprland-community/pyprland/wiki/shift_monitors) - Swap monitor workspaces
- [workspaces_follow_focus](https://github.com/hyprland-community/pyprland/wiki/workspaces_follow_focus) - Any workspace on any monitor

---

## Bar / Status Bar

> Highly customizable status bars for Hyprland.

| Project | Description | Stars |
|:-------|:------------|------:|
| [Waybar](https://github.com/Alexays/Waybar) | ⭐🔥 Highly customizable bar | ![Stars](https://img.shields.io/github/stars/Alexays/Waybar?color=gold) |
| [eww](https://github.com/elkowar/eww) | ⭐ ElKowars wacky widgets | ![Stars](https://img.shields.io/github/stars/elkowar/eww?color=gold) |
| [AGS (Astal)](https://github.com/Aylur/ags) | ⭐ Customizable shell for Hyprland | ![Stars](https://img.shields.io/github/stars/Aylur/ags?color=gold) |
| [Astal](https://github.com/Aylur/astal) | Building blocks for desktop shells | ![Stars](https://img.shields.io/github/stars/Aylur/astal) |
| [HyprPanel](https://github.com/Jas-SinghFSU/HyprPanel) | Extensive customizability | ![Stars](https://img.shields.io/github/stars/Jas-SinghFSU/HyprPanel) |
| [Ironbar](https://github.com/JakeStanger/ironbar) | GTK4 bar with GUI components | ![Stars](https://img.shields.io/github/stars/JakeStanger/ironbar) |
| [yambar](https://codeberg.org/dnkl/yambar) | Lightweight (⚠️ unmaintained) | ![Stars](https://img.shields.io/codeberg/stars/dnkl/yambar) |
| [bar-rs](https://github.com/faervan/bar-rs) | Simple Rust status bar | ![Stars](https://img.shields.io/github/stars/faervan/bar-rs) |
| [quickshell](https://quickshell.outfoxxed.me/) | QtQuick-based desktop shell toolkit | - |
| [fabric](https://github.com/Fabric-Development/fabric) | Python widgets for Wayland/X11 | ![Stars](https://img.shields.io/github/stars/Fabric-Development/fabric) |
| [sysshell](https://github.com/System64fumo/sysshell) | Generic shell for Wayland | - |
| [Hybrid](https://github.com/vars1ty/HybridBar) | Featureful bar for wlroots | ![Stars](https://img.shields.io/github/stars/vars1ty/HybridBar) |
| [hyprland-autoname-workspaces](https://github.com/cyrinux/hyprland-autoname-workspaces) | Auto renamer for workspaces | ![Stars](https://img.shields.io/github/stars/cyrinux/hyprland-autoname-workspaces) |
| [nwg-panel](https://github.com/nwg-piotr/nwg-panel) | GTK3-based panel | ![Stars](https://img.shields.io/github/stars/nwg-piotr/nwg-panel) |
| [nwg-dock-hyprland](https://github.com/nwg-piotr/nwg-dock-hyprland) | GTK3-based dock | ![Stars](https://img.shields.io/github/stars/nwg-piotr/nwg-dock-hyprland) |
| [gBar](https://github.com/scorpion-26/gBar) | Blazingly fast GTK3 bar | ![Stars](https://img.shields.io/github/stars/scorpion-26/gBar) |
| [sysbar](https://github.com/System64fumo/sysbar) | Modular status bar | - |
| [hyprpanel](https://github.com/pdf/hyprpanel) | Opinionated GTK4 panel | - |
| [ashell](https://github.com/MalpenZibo/ashell) | Ready-to-go Wayland bar | ![Stars](https://img.shields.io/github/stars/MalpenZibo/ashell) |
| [ignis](https://github.com/linkfrg/ignis) | GTK4 widget framework | ![Stars](https://img.shields.io/github/stars/linkfrg/ignis) |
| [hypr-dock](https://github.com/lotos-linux/hypr-dock) | Interactive dock-panel | - |

### Waybar Modules

| Project | Description | Stars |
|:-------|:------------|------:|
| [waybar-groupie](https://github.com/aegroto/waybar-groupie) | Show grouped window titles | ![Stars](https://img.shields.io/github/stars/aegroto/waybar-groupie) |
| [waybar-pomodoro](https://github.com/0xboz/waybar-pomodoro) | Pomodoro timer module | - |
| [waybar-mpris](https://github.com/waybar-modules/mpris) | Media player module | - |

---

## Launchers

> Application launchers and dmenu replacements for Wayland.

| Project | Description | Stars |
|:-------|:------------|------:|
| [Wofi](https://hg.sr.ht/~scoopta/wofi) | ⭐ GTK-based launcher | ![Stars](https://img.shields.io/badge/stars-500+-green) |
| [Fuzzel](https://codeberg.org/dnkl/fuzzel) | ⭐ Fuzzy finder, rofi-inspired | ![Stars](https://img.shields.io/codeberg/stars/dnkl/fuzzel) |
| [Tofi](https://github.com/philj56/tofi) | Tiny dynamic menu | ![Stars](https://img.shields.io/github/stars/philj56/tofi) |
| [Rofi](https://github.com/lbonn/rofi) (Wayland) | Window switcher/app launcher | ![Stars](https://img.shields.io/badge/stars-10k+-green) |
| [Anyrun](https://github.com/anyrun-org/anyrun) | ⭐ Wayland native runner | ![Stars](https://img.shields.io/github/stars/anyrun-org/anyrun) |
| [Worf](https://github.com/alexmohr/worf) | 🦀 Rust replacement | ![Stars](https://img.shields.io/github/stars/alexmohr/worf) |
| [rofi-wayland](https://github.com/in0ni/rofi-wayland) | Rofi fork with Wayland support | ![Stars](https://img.shields.io/github/stars/in0ni/rofi-wayland) |

---

## Notifications

### Notification Daemons

| Project | Description | Stars |
|:-------|:------------|------:|
| [Mako](https://github.com/emersion/mako) | ⭐🔥 Lightweight notification daemon | ![Stars](https://img.shields.io/github/stars/emersion/mako?color=gold) |
| [Dunst](https://github.com/dunst-project/dunst) | Customizable notification daemon | ![Stars](https://img.shields.io/github/stars/dunst-project/dunst) |
| [SwayNotificationCenter](https://github.com/ErikReider/SwayNotificationCenter) | ⭐ GTK-based with control center | ![Stars](https://img.shields.io/github/stars/ErikReider/SwayNotificationCenter) |
| [fnott](https://codeberg.org/dnkl/fnott) | Featureful notification daemon | ![Stars](https://img.shields.io/codeberg/stars/dnkl/fnott) |
| [hyprnotify](https://github.com/codelif/hyprnotify) | 🐹 Notification daemon | ![Stars](https://img.shields.io/github/stars/codelif/hyprnotify) |

### OSD (On-Screen Display)

| Project | Description | Stars |
|:-------|:------------|------:|
| [SwayOSD](https://github.com/ErikReider/SwayOSD) | GNOME-like OSD | ![Stars](https://img.shields.io/github/stars/ErikReider/SwayOSD) |
| [Avizo](https://github.com/misterdanb/avizo) | macOS-like OSD | ![Stars](https://img.shields.io/github/stars/misterdanb/avizo) |
| [Wob](https://github.com/francma/wob) | Simple OSD (xob-inspired) | ![Stars](https://img.shields.io/github/stars/francma/wob) |
| [syshud](https://github.com/System64fumo/syshud) | Simple heads up display | - |

---

## Wallpaper Daemons

> Wallpaper utilities for setting and managing backgrounds.

| Project | Description | Stars |
|:-------|:------------|------:|
| [SWWW](https://github.com/LGFae/swww) | ⭐🔥 Animated wallpaper | ![Stars](https://img.shields.io/github/stars/LGFae/swww?color=gold) |
| [Hyprpaper](https://github.com/hyprwm/hyprpaper) | ⭐ Official with IPC controls | ![Stars](https://img.shields.io/github/stars/hyprwm/hyprpaper?color=gold) |
| [Waypaper](https://github.com/anufrievroman/waypaper) | GUI wallpaper manager | ![Stars](https://img.shields.io/github/stars/anufrievroman/waypaper) |
| [wpaperd](https://github.com/danyspin97/wpaperd) | Playlist support | ![Stars](https://img.shields.io/github/stars/danyspin97/wpaperd) |
| [Waypaper-Engine](https://github.com/0bCdian/Waypaper-Engine) | Playlist functionality | ![Stars](https://img.shields.io/github/stars/0bCdian/Waypaper-Engine) |
| [mpvpaper](https://github.com/ghostiam/mpvpaper) | Video wallpaper | ![Stars](https://img.shields.io/github/stars/ghostiam/mpvpaper) |

---

## Screenshots & Screen Recording

> Tools for capturing screenshots and recording your screen.

| Project | Description | Stars |
|:-------|:------------|------:|
| [Grimblast](https://github.com/hyprwm/contrib/blob/main/grimblast/grimblast) | ⭐🔥 Helper for Hyprland screenshots | - |
| [Grim](https://github.com/emersion/grim) | Screenshot utility | ![Stars](https://img.shields.io/github/stars/emersion/grim) |
| [Slurp](https://github.com/emersion/slurp) | Region selection | - |
| [Swappy](https://github.com/jtheoof/swappy) | ⭐ Snapshot editing | ![Stars](https://img.shields.io/github/stars/jtheoof/swappy) |
| [wf-recorder](https://github.com/ammen99/wf-recorder) | ⭐ Screen recorder | ![Stars](https://img.shields.io/github/stars/ammen99/wf-recorder) |
| [wl-screenrec](https://github.com/russelltg/wl-screenrec) | Hardware encoding | ![Stars](https://img.shields.io/github/stars/russelltg/wl-screenrec) |
| [Gripper](https://github.com/spitulax/gripper) | Simple screenshot | ![Stars](https://img.shields.io/github/stars/spitulax/gripper) |
| [obs-wlrobs](https://github.com/arkorty/obs-wayland-fix) | OBS plugin | ![Stars](https://img.shields.io/github/stars/arkorty/obs-wayland-fix) |
| [Satty](https://github.com/gABLez/satty) | 🦀 Annotation tool | ![Stars](https://img.shields.io/github/stars/gABLez/satty) |
| [screensht](https://github.com/ThatOneCalculator/screensht) | grimblast wrapper | ![Stars](https://img.shields.io/github/stars/ThatOneCalculator/screensht) |

---

## Theming & Appearance

> Tools for theming, colors, cursors, and visual customization.

| Project | Description | Stars |
|:-------|:------------|------:|
| [Matugen](https://github.com/InioX/matugen) | ⭐ Material You color generation | ![Stars](https://img.shields.io/github/stars/InioX/matugen?color=gold) |
| [Pywal](https://github.com/dylanaraps/pywal) | ⭐ Generate palettes from wallpapers | ![Stars](https://img.shields.io/github/stars/dylanaraps/pywal) |
| [Hyprcursor](https://github.com/hyprwm/hyprcursor) | ⭐ Cursor format and utilities | ![Stars](https://img.shields.io/github/stars/hyprwm/hyprcursor?color=gold) |
| [Hyprcursor Themes](https://github.com/sakshatshinde/hyprcursor-themes) | Collection of themes | - |
| [Gradience](https://github.com/GradienceTeam/Gradience) | Adwaita theming | ![Stars](https://img.shields.io/github/stars/GradienceTeam/Gradience) |
| [nwg-look](https://github.com/nwg-piotr/nwg-look) | GTK3 settings manager | ![Stars](https://img.shields.io/github/stars/nwg-piotr/nwg-look) |
| [Pywal16 Templates](https://github.com/eylles/pywal16-libadwaita) | Templates for GTK apps | ![Stars](https://img.shields.io/github/stars/eylles/pywal16-libadwaita) |
| [Wallust](https://github.com/leyyho/wallust) | Wallpaper color scheme | ![Stars](https://img.shields.io/github/stars/leyyho/wallust) |

### Color Schemes

| Project | Description |
|:-------|:------------|
| [Catppuccin](https://github.com/catppuccin/hyprland) | Popular pastel theme |
| [Nord](https://github.com/NordicHP/nord-hyprland) | Arctic north-bluish |
| [Dracula](https://github.com/dracula/hyprland) | Dark theme |

---

## Dotfiles & Configs

> Curated dotfile repositories showcasing Hyprland setups.

### Hall of Fame Dotfiles

| Project | Description | Stars |
|:-------|:------------|------:|
| [end-4/dots-hyprland](https://github.com/end-4/dots-hyprland) | ⭐🔥 Usability-first with QML widgets | ![Stars](https://img.shields.io/github/stars/end-4/dots-hyprland?color=gold) |
| [JaKooLit/Hyprland-Dots](https://github.com/JaKooLit/Hyprland-Dots) | ⭐ Comprehensive with install scripts | ![Stars](https://img.shields.io/github/stars/JaKooLit/Hyprland-Dots?color=gold) |
| [AymanLyesri/ArchEclipse](https://github.com/AymanLyesri/ArchEclipse) | Polished, performance-focused | ![Stars](https://img.shields.io/github/stars/AymanLyesri/ArchEclipse) |

### Popular Dotfiles

| Project | Description | Stars |
|:-------|:------------|------:|
| [JaKooLit/Arch-Hyprland](https://github.com/JaKooLit/Arch-Hyprland) | Automated install script | ![Stars](https://img.shields.io/github/stars/JaKooLit/Arch-Hyprland) |
| [sameemul-haque/dotfiles](https://github.com/sameemul-haque/dotfiles) | Catppuccin theme | ![Stars](https://img.shields.io/github/stars/sameemul-haque/dotfiles) |
| [LierB/dotfiles](https://github.com/LierB/dotfiles) | Pywal-based | ![Stars](https://img.shields.io/github/stars/LierB/dotfiles) |
| [niksingh710/gdots](https://github.com/niksingh710/gdots) | Graphical interface | - |
| [LinuxBeginnings/Hyprland-Dots](https://github.com/LinuxBeginnings/Hyprland-Dots) | Well-rounded | ![Stars](https://img.shields.io/github/stars/LinuxBeginnings/Hyprland-Dots) |
| [PrawnBalls/dotfiles](https://github.com/PrawnBalls/dotfiles) | Catppuccin Mocha | ![Stars](https://img.shields.io/github/stars/PrawnBalls/dotfiles) |
| [TobyM7/Hyprland-Dotfiles](https://github.com/TobyM7/Hyprland-Dotfiles) | Dracula/Nord/Catppuccin | ![Stars](https://img.shields.io/github/stars/TobyM7/Hyprland-Dotfiles) |
| [gaurav23b/simple-hyprland](https://github.com/gaurav23b/simple-hyprland) | Transition guide | ![Stars](https://img.shields.io/github/stars/gaurav23b/simple-hyprland) |
| [SirEthanator/Hyprland-Dots](https://github.com/SirEthanator/Hyprland-Dots) | Everforest/Catppuccin/Rose Pine | ![Stars](https://img.shields.io/github/stars/SirEthanator/Hyprland-Dots) |
| [slain-sh/hyprland-catppuccin-dotz](https://github.com/slain-sh/hyprland-catppuccin-dotz) | Catppuccin themed | ![Stars](https://img.shields.io/github/stars/slain-sh/hyprland-catppuccin-dotz) |
| [AnanyTanwar/hyprland-dotfiles](https://github.com/AnanyTanwar/hyprland-dotfiles) | Minimal, aesthetic | ![Stars](https://img.shields.io/github/stars/AnanyTanwar/hyprland-dotfiles) |
| [Firstp1ck/Hyprland-Simple-Setup](https://github.com/Firstp1ck/Hyprland-Simple-Setup) | Simple setup | ![Stars](https://img.shields.io/github/stars/Firstp1ck/Hyprland-Simple-Setup) |

### NixOS Configurations

| Project | Description | Stars |
|:-------|:------------|------:|
| [XNM1/linux-nixos-hyprland-config-dotfiles](https://github.com/XNM1/linux-nixos-hyprland-config-dotfiles) | 🐧 Catppuccin Macchiato | ![Stars](https://img.shields.io/github/stars/XNM1/linux-nixos-hyprland-config-dotfiles) |
| [gpskwlkr/nixos-hyprland-flake](https://github.com/gpskwlkr/nixos-hyprland-flake) | 🐧 Full system config | ![Stars](https://img.shields.io/github/stars/gpskwlkr/nixos-hyprland-flake) |
| [JaKooLit/NixOS-Hyprland](https://github.com/JaKooLit/NixOS-Hyprland) | 🐧 Automated install | ![Stars](https://img.shields.io/github/stars/JaKooLit/NixOS-Hyprland) |
| [dileep-kishore/nixos-hyprland](https://github.com/dileep-kishore/nixos-hyprland) | 🐧 niri/hyprland | ![Stars](https://img.shields.io/github/stars/dileep-kishore/nixos-hyprland) |
| [soymou/illogical-flake](https://github.com/soymou/illogical-flake) | 🐧 For end4's dots | ![Stars](https://img.shields.io/github/stars/soymou/illogical-flake) |
| [louis-thevenet/nixos-config](https://github.com/louis-thevenet/nixos-config) | 🐧 NixOS flake | ![Stars](https://img.shields.io/github/stars/louis-thevenet/nixos-config) |

---

## Tools & Scripts

### Official Tools

| Project | Description | Stars |
|:-------|:------------|------:|
| [hyprpaper](https://github.com/hyprwm/hyprpaper) | ⭐ Wallpaper daemon | ![Stars](https://img.shields.io/github/stars/hyprwm/hyprpaper?color=gold) |
| [hyprpicker](https://github.com/hyprwm/hyprpicker) | ⭐ Color picker | ![Stars](https://img.shields.io/github/stars/hyprwm/hyprpicker?color=gold) |
| [hyprlock](https://github.com/hyprwm/hyprlock) | ⭐🔥 Lock screen | ![Stars](https://img.shields.io/github/stars/hyprwm/hyprlock?color=gold) |
| [hypridle](https://github.com/hyprwm/hypridle) | ⭐ Idle daemon | ![Stars](https://img.shields.io/github/stars/hyprwm/hypridle?color=gold) |
| [hyprcursor](https://github.com/hyprwm/hyprcursor) | ⭐ Cursor utilities | ![Stars](https://img.shields.io/github/stars/hyprwm/hyprcursor?color=gold) |
| [hyprsunset](https://github.com/hyprwm/hyprsunset) | Color temperature filter | ![Stars](https://img.shields.io/github/stars/hyprwm/hyprsunset) |
| [hyprutils](https://github.com/hyprwm/hyprutils) | Utilities library | ![Stars](https://img.shields.io/github/stars/hyprwm/hyprutils) |
| [hyprwayland-scanner](https://github.com/hyprwm/hyprwayland-scanner) | Wayland-scanner | ![Stars](https://img.shields.io/github/stars/hyprwm/hyprwayland-scanner) |
| [hyprlang](https://github.com/hyprwm/hyprlang) | Config language lib | ![Stars](https://img.shields.io/github/stars/hyprwm/hyprlang) |

### Display & Brightness

| Project | Description | Stars |
|:-------|:------------|------:|
| [Kanshi](https://github.com/emersion/kanshi) | ⭐ Dynamic display config | ![Stars](https://img.shields.io/github/stars/emersion/kanshi) |
| [gammastep](https://gitlab.com/chinstrap/gammastep) | Color temperature | ![Stars](https://img.shields.io/gitlab/stars/chinstrap/gammastep) |
| [wl-gammarelay](https://github.com/jeremija/wl-gammarelay) | Brightness/gamma keys | ![Stars](https://img.shields.io/github/stars/jeremija/wl-gammarelay) |
| [Gamma-Manager](https://github.com/KrasnovM/Gamma-Manager) | Multi-monitor gamma | ![Stars](https://img.shields.io/github/stars/KrasnovM/Gamma-Manager) |
| [nwg-displays](https://github.com/nwg-piotr/nwg-displays) | Output management | ![Stars](https://img.shields.io/github/stars/nwg-piotr/nwg-displays) |
| [way-displays](https://github.com/alex-courtis/way-displays) | Auto manage displays | ![Stars](https://img.shields.io/github/stars/alex-courtis/way-displays) |

### Clipboard & Input

| Project | Description | Stars |
|:-------|:------------|------:|
| [wl-clipboard](https://github.com/bugaevc/wl-clipboard) | ⭐ Copy/paste utilities | ![Stars](https://img.shields.io/github/stars/bugaevc/wl-clipboard) |
| [Cliphist](https://github.com/sentriz/cliphist) | ⭐ Clipboard manager | ![Stars](https://img.shields.io/github/stars/sentriz/cliphist) |
| [Hyprpicker](https://github.com/hyprwm/hyprpicker) | ⭐ Color picker | ![Stars](https://img.shields.io/github/stars/hyprwm/hyprpicker) |
| [copyq](https://github.com/hluk/CopyQ) | Clipboard with tabs | ![Stars](https://img.shields.io/github/stars/hluk/CopyQ) |
| [wofi-pass](https://github.com/bwrsandman/wofi-pass) | Pass integration | - |

### Session & Locking

| Project | Description | Stars |
|:-------|:------------|------:|
| [Hyprlock](https://github.com/hyprwm/hyprlock) | ⭐🔥 GPU-accelerated lock | ![Stars](https://img.shields.io/github/stars/hyprwm/hyprlock?color=gold) |
| [Hypridle](https://github.com/hyprwm/hypridle) | ⭐ Idle daemon | ![Stars](https://img.shields.io/github/stars/hyprwm/hypridle) |
| [Wlogout](https://github.com/ArtsyMacaw/wlogout) | Logout menu | ![Stars](https://img.shields.io/github/stars/ArtsyMacaw/wlogout) |
| [Hyprautotile](https://github.com/hyprland-community/hyprautotile) | Auto-tile windows | ![Stars](https://img.shields.io/github/stars/hyprland-community/hyprautotile) |
| [Hyprsunset](https://github.com/hyprland-community/hyprsunset) | Blue light filter | - |
| [gamescope](https://github.com/ValveSoftware/gamescope) | Steam compositing | ![Stars](https://img.shields.io/github/stars/ValveSoftware/gamescope) |

### Miscellaneous

| Project | Description | Stars |
|:-------|:------------|------:|
| [Hyprls](https://github.com/hyprland-community/hyprls) | LSP server | ![Stars](https://img.shields.io/github/stars/hyprland-community/hyprls) |
| [Hyprhelpr](https://github.com/tannerellen/hyprhelpr) | Helper app | ![Stars](https://img.shields.io/github/stars/tannerellen/hyprhelpr) |
| [HyDE-IPC](https://github.com/HyDE-Project/hyde-ipc) | 🦀 Rust IPC bindings | ![Stars](https://img.shields.io/github/stars/HyDE-Project/hyde-ipc) |

---

## IPC & Scripting Libraries

> Libraries for interacting with Hyprland programmatically.

| Project | Description | Language |
|:-------|:------------|:--------:|
| [hyprland-rs](https://github.com/hyprland-community/hyprland-rs) | ⭐🔥 Rust wrapper | 🦀 Rust |
| [Hyprpy](https://github.com/ulinja/hyprpy) | Python bindings | 🐍 Python |
| [hyprland-py](https://github.com/hyprland-community/hyprland-py) | Async Python wrapper | 🐍 Python |
| [hyprland-go](https://github.com/thiagokokada/hyprland-go) | 🐹 Go wrapper | 🐹 Go |
| [hyprland-ipc-client](https://github.com/labi-le/hyprland-ipc-client) | 🐹 IPC client | 🐹 Go |
| [HyDE-IPC](https://github.com/HyDE-Project/hyde-ipc) | 🦀 Rust IPC | 🦀 Rust |

---

## Widgets & Overlays

> Custom widgets and overlay tools for Hyprland.

### Eww Widgets

| Project | Description | Stars |
|:-------|:------------|------:|
| [eww](https://github.com/elkowar/eww) | ⭐🔥 Widget framework | ![Stars](https://img.shields.io/github/stars/elkowar/eww?color=gold) |
| [adi1090x/widgets](https://github.com/adi1090x/widgets) | Collection | ![Stars](https://img.shields.io/github/stars/adi1090x/widgets) |
| [eww-ws](https://github.com/dlasky/eww-ws) | Workspace daemon | ![Stars](https://img.shields.io/github/stars/dlasky/eww-ws) |
| [conkeww](https://github.com/angelofallars/conkeww) | Conky on Eww | ![Stars](https://img.shields.io/github/stars/angelofallars/conkeww) |

### AGS/Astal Widgets

| Project | Description | Stars |
|:-------|:------------|------:|
| [AGS](https://github.com/Aylur/ags) | ⭐ Shell for Hyprland | ![Stars](https://img.shields.io/github/stars/Aylur/ags?color=gold) |
| [HighBar](https://github.com/h0i5/HighBar) | Bar using AGS/Astal | ![Stars](https://img.shields.io/github/stars/h0i5/HighBar) |
| [AGS-Hyprland](https://github.com/Praczet/ags-hyprland) | Opinionated config | ![Stars](https://img.shields.io/github/stars/Praczet/ags-hyprland) |

---

## Resources & Learning

### Official

| Resource | Description |
|:--------|:------------|
| [Hyprland Wiki](https://wiki.hypr.land/) | ⭐🔥 Official documentation |
| [Hyprland GitHub](https://github.com/hyprwm/Hyprland) | Official repository |
| [Hyprland Discord](https://discord.gg/hyprland) | Official Discord |
| [Hyprland Forum](https://forum.hypr.land/) | Discussion forum |
| [r/hyprland](https://reddit.com/r/hyprland) | Subreddit |

### YouTube Channels

| Channel | Description |
|:--------|:------------|
| [TechHeart](https://youtube.com/@TechHeart) | Hyprland tutorials |
| [My Linux For Work](https://youtube.com/@MyLinuxForWork) | Step-by-step guides |
| [DistroTube](https://youtube.com/@DistroTube) | WM tutorials |
| [Mental Outlaw](https://youtube.com/@MentalOutlaw) | Linux ricing |
| [Brodie Robertson](https://youtube.com/@BrodieRobertson) | Customization |

### Related Awesome Lists

| List | Description | Stars |
|:-----|:------------|------:|
| [awesome-wayland](https://github.com/natpen/awesome-wayland) | General Wayland | ![Stars](https://img.shields.io/github/stars/natpen/awesome-wayland) |
| [awesome-wm-utils](https://github.com/nicknds/awesome-wm-utils) | WM utilities | - |
| [NotUnHackable/awesome-hyprland](https://github.com/NotUnHackable/awesome-hyprland) | Original list | ![Stars](https://img.shields.io/github/stars/NotUnHackable/awesome-hyprland) |
| [awesome-nix](https://github.com/nix-community/awesome-nix) | NixOS resources | - |

### Community

| Resource | Description |
|:--------|:------------|
| [r/unixporn](https://reddit.com/r/unixporn) | Rice showcases |
| [Hyprland Master Tutorial](https://wiki.hypr.land/0.54.0/Getting-Started/Master-Tutorial/) | Getting started |
| [Hyprland Wiki - Window Rules](https://wiki.hypr.land/Configuring/Window-Rules/) | Window rules |
| [Hyprland Wiki - hyprctl](https://wiki.hypr.land/Configuring/Using-hyprctl/) | Command reference |

---

## Contributing

Contributions are welcome! Please read the [CONTRIBUTING.md](CONTRIBUTING.md) guidelines before submitting PRs.

```bash
# Quick steps to contribute
1. Fork the repository
2. Create your feature branch (git checkout -b feature/amazing-feature)
3. Commit your changes (git commit -m 'Add amazing feature')
4. Push to the branch (git push origin feature/amazing-feature)
5. Open a Pull Request
```

---

<div align="center">

[![GitHub forks](https://img.shields.io/github/forks/NotUnHackable/awesome-hyprland?style=flat&social)](https://github.com/NotUnHackable/awesome-hyprland/fork)
[![GitHub stars](https://img.shields.io/github/stars/NotUnHackable/awesome-hyprland?style=flat&social&color=gold)](https://github.com/NotUnHackable/awesome-hyprland/stargazers)

**License**: [CC0](./LICENSE) — No rights reserved.

Made with 💜 for the Hyprland community

</div>
