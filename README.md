<div align="center">

# fun

41 animated scenes that run right in your Linux terminal.

<br>

<img src="assets/motion/koi.gif" alt="Animated koi swimming among lily pads in fun" width="100%">

</div>

<br>

Pick a scene, or let `fun` rotate through them automatically while your terminal sits idle. Uses Kitty graphics when you're in Kitty, and falls back to crisp truecolor Unicode half-blocks in any other terminal.

*Looking for a GPU-accelerated desktop app with ambient sound and live wallpapers? Check out [Lull](https://github.com/Slavro-1/lull), which started here and grew into its own project.*

## Scenes

`fun` ships with 41 scenes and switches every 10 minutes by default. Run `fun --list` to see them all, or lock onto one with `fun --scene aurora`.

<p align="center">
  <img src="assets/gallery/aurora.png" alt="Aurora over mountains" width="49%">
  <img src="assets/gallery/stainedglass.png" alt="Stained glass window" width="49%">
  <br><sub>Aurora · Stained glass</sub>
</p>

<p align="center">
  <img src="assets/gallery/jellyfish.png" alt="Glowing jellyfish in deep water" width="49%">
  <img src="assets/gallery/lanterns.png" alt="Floating lanterns over water" width="49%">
  <br><sub>Jellyfish · Lanterns</sub>
</p>

<p align="center">
  <img src="assets/gallery/nebula.png" alt="Nebula and stars" width="49%">
  <img src="assets/gallery/silk.png" alt="Flowing silk strands" width="49%">
  <br><sub>Nebula · Silk</sub>
</p>

<p align="center">
  <img src="assets/motion/nebula.gif" alt="Animated nebula" width="49%">
  <img src="assets/motion/silk.gif" alt="Animated silk" width="49%">
  <br><sub>Nebula &amp; Silk in motion</sub>
</p>

## Install

```bash
git clone https://github.com/Slavro-1/fun.git
cd fun
./install.sh
```

The installer checks what's missing, prints the package command for your distro (Debian, Ubuntu, Pop!_OS, Fedora, Arch), and asks before running it. After that, just run:

```bash
fun
```

Press `q` or `Ctrl+C` to exit. You can also try a scene straight from the cloned folder without installing: `./fun --scene aurora`.

No Git? Click **Code -> Download ZIP** on GitHub, unzip it, and run `bash install.sh` inside the extracted folder.

## Settings & CLI

Run `fun-config` to pick which scenes rotate, set the quality and interval, or tweak auto-idle behavior.

<p align="center">
  <img src="assets/gallery/fun-config.png" alt="fun-config GTK4 settings window" width="680">
</p>

Useful commands:

```bash
fun --scene koi                             # run one scene
fun --list                                  # list all 41 scenes
fun --order sequential --scenes koi,silk    # rotate only these scenes
fun --quality medium                        # low, medium, high, or ultra
FUN_GFX=0 fun --scene koi                   # force Unicode half-block mode
fun-config                                  # open the GTK4 settings window
fun-idle --diagnose                         # check auto-idle status
fun-idle --test                             # test a 10-second idle launch
```

## Auto-idle screensaver

By default, `fun-idle` starts `fun` fullscreen after **13 minutes** of inactivity while plugged in, and pauses automatically whenever you're watching a video or an app inhibits idle. Change the delay or charging-only toggle anytime in `fun-config` (log out and back in once after installing so the desktop autostart entry picks it up).

Kitty is used by default for idle launches. To use another terminal instead, set `FUN_TERMINAL` to the full foreground launch command (for example `FUN_TERMINAL='xterm -fullscreen -e /usr/local/bin/fun' fun-idle --now`).

## Troubleshooting

- **Check scenes:** `fun --selftest` (logs live in `~/.cache/fun/launcher.log`).
- **Kitty graphics not showing:** run inside a local Kitty window outside tmux/screen, or use `FUN_GFX=0 fun`.
- **Auto-idle not firing:** run `fun-idle --diagnose` (see [docs/idle-inhibition.md](docs/idle-inhibition.md) for KDE blocker tips).
- **Terminal looks weird after a crash:** run `reset`.
- **Uninstall:** run `./uninstall.sh` from the repo folder (your saved settings are kept).

<details>
<summary><b>Requirements, session support, and development</b></summary>

### Dependencies

Needs Linux, Bash, and Python 3.11+ (the scene renderer uses only the Python standard library). The optional `fun-config` GUI uses GTK 4.8+ and PyGObject; Pillow adds scene thumbnails and Kitty enables graphics mode.

| Distro | Required (GUI) | Recommended |
| --- | --- | --- |
| Debian / Ubuntu / Pop!_OS (`apt`) | `python3 python3-gi gir1.2-gtk-4.0` | `python3-pil kitty` |
| Fedora (`dnf`) | `python3 python3-gobject gtk4` | `python3-pillow kitty` |
| Arch (`pacman`) | `python python-gobject gtk4` | `python-pillow kitty` |

### Idle backends

| Session | Backend |
| --- | --- |
| KDE Plasma Wayland / wlroots | `ext_idle_notifier_v1` |
| GNOME Wayland | Native idle notify or Mutter D-Bus counter |
| X11 (Plasma, XFCE, i3, etc.) | `xprintidle` (with logind/inhibitor checks) |

### Repo layout & tests

- `fun_app/scenes/`: scene code and registry
- `fun_app/renderers/`: Kitty graphics & half-block terminal output
- `fun_app/gui/` and `fun_app/idle/`: GTK4 settings window and idle watcher
- `installer/`, `tests/`, `tools/rendering/`: installer, tests, and renderer diagnostics

```bash
/usr/bin/python3 -m unittest discover -s tests -p 'test_*.py'
./fun --selftest
```

</details>

## License

MIT. See [LICENSE](LICENSE).
