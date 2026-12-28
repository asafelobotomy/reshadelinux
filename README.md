# ReShadeLinux

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/U5R225QZH3)

![ReShadeLinux logo](packaging/appimage/AppDir/reshadelinux.png)

**Install the official ReShade runtime for Wine and Proton games on Linux.**

Automatic Steam game detection, per-game shader selection, AppImage packaging, and a CLI path for scripted installs.

| Version | License | Delivery |
| --- | --- | --- |
| See [CHANGELOG.md](CHANGELOG.md) | [GPL-2.0-or-later](LICENSE) | AppImage or source checkout |

## Understand credit and scope

> [!IMPORTANT]
> ReShade itself is created and maintained by [crosire](https://reshade.me/) and the wider ReShade contributor community. This repository does not replace ReShade. It automates downloading the official ReShade release, selecting shader packs, and wiring everything into Wine or Proton game installs on Linux.
> [!NOTE]
> This project continues the work started in [kevinlekiller/reshade-steam-proton](https://github.com/kevinlekiller/reshade-steam-proton). Credit for the original Linux installer flow belongs to [kevinlekiller](https://github.com/kevinlekiller). Credit for ReShade itself belongs to [crosire](https://github.com/crosire) and ReShade contributors.

## Start with the AppImage

Download the latest AppImage from the [Releases](https://github.com/asafelobotomy/reshadelinux/releases) page.

```bash
chmod +x reshadelinux-*-x86_64.AppImage
./reshadelinux-*-x86_64.AppImage
```

The AppImage bundles the launcher and project scripts. It does **not** bundle the tools they call, so install `7z` (`p7zip-full` on Debian and Ubuntu, `7zip` on Arch), `git`, `curl`, `file` and `python3` first, plus `yad` for the graphical interface. If one is missing the app shows an error dialog naming it and the package to install. The first run downloads the official ReShade payload from [reshade.me](https://reshade.me/).

## Run from source

Install `grep`, `7z`, `curl`, `git`, `file`, `python3`, `sed`, and `sha256sum`.

```bash
git clone https://github.com/asafelobotomy/reshadelinux.git
cd reshadelinux
./reshadelinux.sh
```

Install `yad` when you want the graphical flow. If `yad` is unavailable, the script falls back to `whiptail`, then `dialog`, then plain CLI prompts. When it is started from the application menu (no terminal) without `yad`, `reshadelinux-gui.sh` opens a terminal emulator for the text interface instead of doing nothing.

## See what the installer handles

| Capability | What it does |
| --- | --- |
| Steam detection | Scans every Steam library and reads `appinfo.vdf` metadata to find the real launch executable. |
| DLL selection | Uses PE import analysis to choose the most likely ReShade hook such as `dxgi`, `d3d9`, `opengl32`, `ddraw`, or `dinput8`. |
| Per-game state | Saves DLL, architecture, path, App ID, and selected shader repos per game in `~/.local/share/reshade/game-state/`. |
| Shader curation | Lets each game keep its own selected shader packs while still linking shared `.fxh` headers needed for compile-time includes. |
| Prefix support | Detects the right Wine or Proton prefix and installs `d3dcompiler_47.dll` where ReShade 6.5+ expects it. |
| Repeat updates | Reuses tracked state for reinstall runs and supports `--update-all` for every known game. |
| Multiple interfaces | Supports `yad`, `whiptail`, `dialog`, and direct CLI execution over the same install flow. |

## Choose how first-run installs behave

Brand-new installs do not preselect the entire shader catalog anymore. The first shader checklist now starts with a curated starter set:

- `reshade-shaders`
- `sweetfx-shaders`
- `quintfx`
- `prod80-shaders`
- `astrayfx-shaders`

Legacy installs still keep backward-compatible behavior. If an older state file has no `selected_repos` entry, the script falls back to all configured repos.

## Drive installs from the CLI

Use the CLI path when you want deterministic automation or test coverage.

```bash
./reshadelinux.sh --cli --app-id=255710 --dll-override=dxgi --shader-repos=all
./reshadelinux.sh --no-input --game-path="$HOME/Games/MyGame" --dll-override=d3d9 --shader-repos=none
./reshadelinux.sh --dry-run --no-input --app-id=255710
./reshadelinux.sh --no-input --uninstall --app-id=255710
./reshadelinux.sh --list-shader-repos --json
./reshadelinux.sh --version
```

The graphical and terminal UIs are wrappers over the same install logic. The CLI path is the canonical scripted interface.

- `--no-input` guarantees the run never waits for an answer. It uses the flags, then the game's stored settings, then what was detected (the DLL from the executable, the shader packs from the last install or the starter set), and stops with status 2 and the flag to add when something is still missing, such as which game.
- `--dry-run` prints what a run would download, link and write, including whether each shader pack would be cloned, updated or moved to its pinned commit, and changes nothing: no file is written and the network is not used.
- `--quiet` silences progress and summaries. Warnings, errors and the Steam launch option are still printed, so `--update-all --quiet` in a timer only says something when there is something to see.

### Exit status

| Status | Meaning |
| --- | --- |
| `0` | Success, including a cancelled dialog and `--dry-run`. |
| `1` | Any other failure. |
| `2` | Usage: an unknown or conflicting flag, a bad value, or input that `--no-input` could not ask for. |
| `3` | A required program is missing. |
| `4` | Network: reshade.me, a ReShade or `d3dcompiler_47.dll` download could not be reached. |
| `5` | Integrity: a download did not match its checksum, or the ReShade build has no checksum (see [Know what is trusted](#know-what-is-trusted)). |

## Update every tracked install

Use the dialog entry named `Update all installed games`, or run:

```bash
./reshadelinux.sh --update-all
```

Override the tracked shader selection for every game in that batch with:

```bash
./reshadelinux.sh --update-all --shader-repos=alpha,beta
```

When a requested repo is missing locally, the script relinks only what is available and rewrites the stored state to match the actual result.

## Inspect shader repositories

The built-in registry covers official ReShade shaders plus a wide set of community packs for sharpening, SSR, AO, CRT effects, HDR workflows, LUT grading, cinematic blur, and VR-specific adjustments.

Inspect the active registry with:

```bash
./reshadelinux.sh --list-shader-repos
```

Every picker label is attribution-first:

```text
Pack title by creator | highlights
```

That keeps credit visible in CLI, `dialog`, `whiptail`, and `yad` pickers.

Replace or trim the registry with `SHADER_REPOS`. Each entry uses this format:

```text
URI|local-name[|branch[|title[|description[|requires]]]]
```

`requires` is a comma-separated list of other local names whose effects the pack needs, for example `immerse-shaders` for a pack that reads the iMMERSE LAUNCHPAD motion vectors. Required packs are cloned and merged automatically without being shown as selected.

Examples:

```bash
SHADER_REPOS='https://github.com/crosire/reshade-shaders|reshade-shaders|slim|ReShade Shaders|Official built-ins' ./reshadelinux.sh
SHADER_REPOS='https://github.com/martymcmodding/qUINT|quintfx||qUINT|MXAO, SSR, Bloom' ./reshadelinux.sh --list-shader-repos
```

Older four-field overrides still work. When `title` is omitted, the script falls back to the repo name.

## Configure runtime behavior

Set environment variables inline when you need a different runtime profile.

```bash
VARIABLE=value ./reshadelinux.sh
```

| Variable | Default | Description |
| --- | --- | --- |
| `MAIN_PATH` | `~/.local/share/reshade` | Store ReShade payloads, shader clones, and per-game state here. Flatpak Steam is auto-detected. |
| `UI_BACKEND` | `auto` | Force `auto`, `yad`, `whiptail`, `dialog`, or `cli`. Forced non-CLI backends must exist on `PATH`. |
| `UPDATE_RESHADE` | `1` | Skip update checks when set to `0`. |
| `RESHADE_VERSION` | `latest` | Pin a specific ReShade version such as `4.9.1`. |
| `RESHADE_ADDON_SUPPORT` | `0` | Use the addon-enabled ReShade build when set to `1`. When unset, interactive (GUI/TUI) installs ask which build to use; setting it explicitly skips the dialog. Add-on support is required for REST, ReGrade+, LUT Manager and ReLight. |
| `SHADER_REPOS` | built-in registry | Provide a semicolon-separated list of `URI\|local-name[\|branch[\|title[\|description[\|requires]]]]` entries. |
| `FIRST_RUN_SHADER_REPOS` | `reshade-shaders,sweetfx-shaders,quintfx,prod80-shaders,astrayfx-shaders` | Pick the default first-run shader subset. Unknown names are ignored. If none match, the full configured list is used. |
| `GAME_DIR_PRESETS` | empty | Override exe subdirectories for specific App IDs such as `12345\|Binaries/Win64`. |
| `EXTRA_DLL_OVERRIDES` | empty | Add DLL override names to the accepted list (`d3d8 d3d9 d3d11 d3d12 ddraw dinput8 dxgi opengl32`), separated by spaces or commas, for example `winmm`. Only plain names are accepted. Applies to `--dll-override`, the manual prompt and `--update-all`. |
| `SHADER_CORE_REPOS` | `reshade-shaders` | Packs that hold the headers every other pack includes (`ReShade.fxh`, `ReShadeUI.fxh`). They are always cloned and their headers linked, so a pack selected on its own still compiles; their effects only appear when selected. |
| `SHADER_BROKEN_EFFECTS` | see `lib/config.sh` | Comma-separated effect paths (relative to a pack's `Shaders` folder) left out of every game because they fail to compile with ReShade 6.8 on Proton. Set it empty to keep them. |
| `GLOBAL_INI` | `ReShade.ini` | Use this as the per-game template. Set to `0` to let ReShade create it later. |
| `LINK_PRESET` | empty | Copy a preset `.ini` from `MAIN_PATH` into a game directory on first install. |
| `WINEPREFIX` | auto | Force a specific Wine or Proton prefix instead of auto-detecting from `compatdata`. |
| `DELETE_RESHADE_FILES` | `0` | Also remove `ReShade.log` and `ReShadePreset.ini` during uninstall. |
| `FORCE_RESHADE_UPDATE_CHECK` | `0` | Bypass the four-hour update throttle. |
| `PROGRESS_UI` | `1` | Disable progress widgets without changing the selected dialog backend. |
| `RESHADE_DEBUG_LOG` | empty | Append timestamped debug lines here for backend or flow debugging. |
| `RESHADE_SETUP_SHA256` | empty | Require the downloaded ReShade setup executable to match this 64-character sha256, instead of the checksum built into the installer. Use it to install a ReShade build newer than this release. Anything that is not a plain hex digest is rejected. |
| `RESHADE_ALLOW_UNPINNED` | `0` | Set to `1` to install a ReShade build that has no built-in checksum without verifying it. A warning is printed. |
| `SHADER_REPOS_TRACK_HEAD` | `0` | Set to `1` to install every shader pack at the head of its branch instead of its reviewed, pinned commit. |
| `NO_COLOR` | unset | Turn colour off even on a terminal ([no-color.org](https://no-color.org)). Output that is not a terminal is never coloured. |
| `CLICOLOR_FORCE` | unset | Set to `1` to colour output that is not a terminal, for example when piping into a pager. |
| `UI_AUTO_CONFIRM` | `0` | Testing hook: answers every dialog automatically. A warning is printed when it is on. Do not set it for normal use. |

## Pass explicit command-line options

Use flags when you want to drive the installer directly.

| Option | Description |
| --- | --- |
| `--update-all` | Re-link ReShade for every tracked game without entering the per-game install flow. Combine with `--shader-repos` when you want a batch-wide override. |
| `--cli` | Force the plain CLI backend. This is shorthand for `--ui-backend=cli`. |
| `--ui-backend=<backend>` | Force `auto`, `yad`, `whiptail`, `dialog`, or `cli`. Do not combine with `--cli`. |
| `--game-path=<path>` | Use an explicit game directory or `.exe` path. |
| `--app-id=<appid>` | Select a detected Steam game by App ID, or persist that App ID alongside `--game-path`. |
| `--dll-override=<name>` | Use an explicit DLL override such as `dxgi`, `d3d9`, `opengl32`, or `dinput8`. |
| `--shader-repos=<value>` | Use `all`, `none`, or a comma-separated list of repo names. With `--update-all`, this becomes the batch override. |
| `--uninstall` | Remove ReShade from the game chosen with `--game-path` or `--app-id`, without the action menu. |
| `--list-shader-repos` | Print configured shader repo names and human-readable labels, then exit. |
| `--json` | With `--list-shader-repos`, print a JSON array instead: name, URL, branch, title, description, creator, required packs and pinned commit of each pack. |
| `--no-input` | Never prompt, never open a dialog; fail with status 2 when an answer is missing. Implies `--cli`. |
| `--dry-run`, `-n` | Describe what would be downloaded, linked and written, and change nothing. |
| `--quiet`, `-q` | Print only warnings, errors and the Steam launch option. |
| `--version`, `-V` | Print the current script version. |
| `--help`, `-h` | Show the built-in usage summary, with examples. |

## Launch the GUI wrapper directly

```bash
./reshadelinux-gui.sh
```

This wrapper prefers `UI_BACKEND=yad` when `yad` is installed and otherwise falls back to the normal backend selection. AppImage launcher assets live in [packaging/appimage/AppDir](packaging/appimage/AppDir).

## Explore the repository

| Path | Purpose |
| --- | --- |
| `reshadelinux.sh` | Main entrypoint for install, update, and uninstall flows. |
| `reshadelinux-gui.sh` | Small wrapper that prefers the graphical backend when `yad` exists. |
| `lib/` | Production Bash modules for config, UI, state, shaders, Steam detection, and flow orchestration. |
| `packaging/appimage/` | AppImage launcher assets, metadata, and icon files. |
| `scripts/diagnostics/` | Local smoke scripts and troubleshooting helpers. |
| `tests/` | Shell regression suites, fixtures, and helper loaders. |
| `scripts/release/` | Release automation that builds and publishes the AppImage, and the scripts that refresh the ReShade and shader pack pins. |
| `docs/testing/` | Manual test checklists for every interface, and the GUI audit. |
| `docs/research/` | Ideas that are not implemented yet. |

## Know what is trusted

- ReShade itself is downloaded only from `reshade.me` or `static.reshade.me`, and only from an exact `ReShade_Setup_<version>.exe` address. ReShade publishes no checksums, so each release of this installer carries the SHA-256 of the ReShade builds it was tested with (`lib/reshade_pins.sh`) and refuses a download that does not match. When reshade.me offers a newer build than the installer knows, the newest known build is installed and a warning says so; update reshadelinux to get the new one, or set `RESHADE_SETUP_SHA256` (a digest you trust) or `RESHADE_ALLOW_UNPINNED=1` (no check). `d3dcompiler_47.dll` is always checked against a built-in hash.
- The shader packs are third-party Git repositories. Each built-in pack is installed at a reviewed commit (`lib/shader_pins.sh`), not whatever its branch holds that day, so an upstream change reaches you only in a new release. A clone with your own edits or commits is never moved. Packs you add through `SHADER_REPOS` have no pin and follow their branch; `SHADER_REPOS_TRACK_HEAD=1` makes every pack follow its branch. Shader packs are source that ReShade compiles, not programs this installer runs.
- A real `ReShade_shaders` folder already in a game directory is moved aside to `ReShade_shaders.bak-<timestamp>` rather than deleted.

Report security problems privately; see [SECURITY.md](SECURITY.md). Contributions are welcome; see [CONTRIBUTING.md](CONTRIBUTING.md).

## Pick alternatives for Vulkan-native games

For native Vulkan games, or Windows games running through DXVK or VKD3D, use one of these instead:

- [vkBasalt](https://github.com/DadSchoorse/vkBasalt) for a Vulkan post-processing layer that works with native Linux games, DXVK, and VKD3D.
- [Gamescope](https://github.com/Plagman/gamescope/) plus vkBasalt when you want compositor-level post-processing instead of injecting into the game itself.
