# niri dotfiles

Configuration for [niri](https://github.com/YaLTeR/niri), a scrollable-tiling Wayland compositor, integrated with [Dank Material Shell](https://github.com/DankBSD/DankMaterialShell)(DMS).

## Structure

```
niri/
├── config.kdl          # Main config: inputs, layout, animations, window rules
├── dms/
│   ├── alttab.kdl      # Alt-Tab switcher styling (auto-generated)
│   ├── binds.kdl       # All keybindings (Dvorak-optimized)
│   ├── colors.kdl      # Color scheme (auto-generated)
│   ├── cursor.kdl      # Cursor theme & size (auto-generated)
│   ├── layout.kdl      # Gaps, borders, corner radius (auto-generated)
│   └── windowrules.kdl # Additional window rules (extendable)
└── README.md
```

## Key features

- **Keyboard layout**: Polish + Polish Dvorak, toggled via `grp:shifts_toggle`
- **DMS integration**: App launcher, clipboard manager, notification center, task manager, power menu, screen recorder, wallpaper browser — all via IPC
- **Dvorak navigation**: `Mod+H/N/C/T` for left/right/up/down (home row), with arrow key aliases
- **Theming**: Transparent background, `<border-width>`px borders, subtle shadows, `12px` corner radius
- **Animations**: Spring-based workspace switches, window open/close/resize with custom curves
- **Window rules**: Floating dialogs for GNOME apps, Picture-in-Picture support, Steam toast positioning

## Startup

```kdl
spawn-at-startup "oniri"
spawn-at-startup "kanshi"
spawn-at-startup "/usr/bin/gnome-keyring-daemon" "--start" "--components=secrets,ssh,pkcs11"
```

- `oniri` — OSD notifications for niri
- `kanshi` — auto output profile switching
- `gnome-keyring-daemon` — SSH, secrets, and PKCS#11 integration

## Common binds

| Key | Action |
|-----|--------|
| `Mod+Space` | App launcher (DMS spotlight) |
| `Mod+Return` | Terminal (kitty) |
| `Mod+Z` | Zen browser |
| `Mod+Q` / `Mod+'` | Close window |
| `Mod+D` | Toggle overview |
| `Mod+F` | Maximize column |
| `Mod+W` | Toggle tabbed display |
| `Mod+Slash` | Toggle floating |
| `Print` | Screenshot area |
| `Ctrl+Print` | Screenshot screen |
| `Mod+Shift+E` | Quit niri |
| `Mod+Shift+P` | Turn off monitors |

Full list in `dms/binds.kdl`.
