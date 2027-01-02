# SigmaOS-hyprland-config

Hyprland Wayland compositor configuration for SigmaOS persona with keybindings, window rules, and theme integration

**Status:** Implemented · stability `beta` · rust · GPL-3.0-or-later

## Component Contract

- **Provides:** `sigmaos-hyprland-config`
- **Depends on:** none declared
- **Test evidence:** `Compiles and passes AAA unit tests`
- **Next milestone:** Hardware and runtime integration

## Modules

- `sigmawalker`

## Overview

> Hyprland Wayland compositor configuration for SigmaOS

## Overview

This repository contains the Hyprland Wayland compositor configuration for SigmaOS, including keybindings, window rules, monitor configuration, and theme integration with Wallust.

## Features

- Dynamic tiling window management
- Keyboard-driven navigation
- Wallust wallpaper-driven theming
- Waybar/Quickshell integration
- Custom keybindings optimized for productivity
- Window rules for consistent application behavior
- Multi-monitor support

## Installation

```bash
# Clone the repository
git clone https://github.com/AaryanSinghChauhan09/SigmaOS-hyprland-config.git

# Copy configuration to Hyprland config directory
mkdir -p ~/.config/hypr
cp -r SigmaOS-hyprland-config/* ~/.config/hypr/
```

## Configuration Structure

```
~/.config/hypr/
├── hyprland.conf          # Main Hyprland configuration
├── keybindings.conf       # Keybinding definitions
├── windowrules.conf       # Window rules
├── monitors.conf          # Monitor configuration
└── themes/                # Theme configurations
    └── wallust.conf      # Wallust integration
```

## Keybindings

### Window Management
- `Super + Return`: Terminal
- `Super + D`: Application launcher
- `Super + Shift + Q`: Close window
- `Super + Shift + Space`: Toggle floating
- `Super + F`: Toggle fullscreen
- `Super + J/K/L/H`: Move focus (vim-style)
- `Super + Shift + J/K/L/H`: Move window

### Workspace Management
- `Super + 1-9`: Switch to workspace
- `Super + Shift + 1-9`: Move to workspace
- `Super + Mouse Scroll`: Cycle workspaces

### Media Keys
- `XF86AudioRaiseVolume`: Volume up
- `XF86AudioLowerVolume`: Volume down
- `XF86AudioMute`: Toggle mute
- `XF86MonBrightnessUp`: Brightness up
- `XF86MonBrightnessDown`: Brightness down

## Theming

The configuration integrates with Wallust for wallpaper-driven theming:

```bash
# Set wallpaper and generate theme
wallust run ~/.config/wallpaper.png

# Reload Hyprland to apply theme
hyprctl reload
```

## Requirements

- Hyprland Wayland compositor
- Waybar or Quickshell
- Wallust (for theming)
- Swaylock (for lock screen)
- Wofi or rofi (for application launcher)

## Development

See [SigmaOS Development Guide](https://github.com/AaryanSinghChauhan09/SigmaOS/wiki/development-guidelines) for general guidelines.

## License

GPL-3.0-or-later — Free and Open Source Software.
© SigmaOS Contributors

## What's next

- Declared next milestone: Hardware and runtime integration
- Harden edge cases, extend differential tests against the reference behavior, and wire the component into the ISO image / dependent suites.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

## See Also

- [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet connector & registry
- [SigmaOS-meta](https://github.com/AaryanSinghChauhan09/SigmaOS-meta) — fleet status & agent guide
- [SigmaOS-ISO](https://github.com/AaryanSinghChauhan09/SigmaOS-ISO) — bootable images + installers

## Links

- [Repository](https://github.com/AaryanSinghChauhan09/SigmaOS-hyprland-config)
- [README](../README.md) · [AGENTS](../AGENTS.md) · [COMPONENT.toml](../COMPONENT.toml)
- [SigmaOS Fleet Registry](https://github.com/AaryanSinghChauhan09/SigmaOS)
- [SigmaOS Documentation](https://github.com/AaryanSinghChauhan09/SigmaOS/wiki)
