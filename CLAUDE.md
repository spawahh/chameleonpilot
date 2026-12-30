# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A personal fork of [commaai/openpilot](https://github.com/commaai/openpilot) for the comma 3X. It adds selectable HUD theme packs with night mode, aircraft-style HUD elements, and features ported from sunnypilot. `README.md` describes the features; `INSTALL.md` covers putting it on a device.

**The constraint behind every design decision: keep the upstream diff small enough to rebase on comma's `master` indefinitely.** Fork code goes in fork directories. Upstream files get one-line hooks, not logic.

- `main` is the default branch and the PR base. `master` mirrors upstream unmodified; never commit to it.
- Every fork feature defaults **off**, and off must mean stock behaviour.

## Commands

Linux only (macOS builds too, Windows does not). Python 3.12 via `uv`.

```bash
# Full setup: system packages, submodules, venv, LFS files
tools/op.sh setup

# Or the minimum for fork UI and controls work
git submodule update --init
uv sync --frozen --all-extras
source .venv/bin/activate       # scons also needs this, it finds capnpc on PATH

# Minimal build, seconds rather than a full `scons`
scons -j$(nproc) openpilot/common/libparams_c.so msgq_repo/msgq/ipc_pyx.so msgq_repo/msgq/visionipc/visionipc_pyx.so

# All fork tests
export RAYLIB_BACKEND=headless
pytest -n 4 openpilot/chameleon openpilot/selfdrive/ui/chameleon openpilot/selfdrive/ui/themes openpilot/selfdrive/controls/lib/chameleon

# One file, or one test
pytest openpilot/selfdrive/ui/themes/tests/test_themes.py
pytest openpilot/selfdrive/ui/themes/tests/test_themes.py -k stock_matches

# Lint
scripts/lint/lint.sh -f         # fast checks: ruff, indentation, file size, shebangs. Must pass
scripts/lint/lint.sh            # adds ty and codespell

# Render the 3X UI to openpilot/selfdrive/ui/tests/diff/report/ (takes a couple of minutes)
python openpilot/selfdrive/ui/tests/diff/replay.py --big
```

- Rebuild `libparams_c.so` after any change to `openpilot/common/params_keys.h`, including one that arrives with a branch switch.
- UI tests that fail at collection usually mean a missing build target above, or a missing GL library (`libGLESv2.so.2`: `apt-get install libgles2 libegl1`). Check those before suspecting the code.
- `ty` and `codespell` already fail on existing fork code (codespell flags `assertIn`, British spelling and a copyright holder's name). Don't add new `ty` errors, and don't mass-fix spelling.
- The GitHub `tests` workflow is upstream's and has not been a reliable signal on this fork. Run the fork tests locally, and say so in the PR.

## Architecture

### Where fork code lives

| Path | Contents |
|---|---|
| `openpilot/selfdrive/ui/themes/` | Palettes, active-theme resolution, night mode |
| `openpilot/selfdrive/ui/chameleon/` | HUD widgets, settings panels, brightness |
| `openpilot/selfdrive/controls/lib/chameleon/` | Auto lane change and NNLC (neural steering feedforward) |
| `openpilot/chameleon/` | Offline map daemon (`mapd/`) and the UI-to-soundd chime bus |

The UI has two device trees. `selfdrive/ui/onroad/` and `selfdrive/ui/layouts/` serve the comma 3X (`tizi`/`tici`); `selfdrive/ui/mici/` serves the comma four and is deliberately untouched. On a PC, `BIG=1` selects the 3X layout.

### Themes

Renderers read colours through the proxies `HUD_COLORS`, `ROAD_COLORS` and `OFFROAD_COLORS` in `themes/__init__.py`, which resolve against the active theme and night state on each access. The UI is one process, so a switch lands on the next frame.

- Read a proxy colour at draw time. Binding it to a module constant or in `__init__` freezes it.
- The schema in `themes/base.py` is frozen dataclasses with no defaults, so an incomplete theme fails at construction. A new theme is one file plus an entry in the `THEMES` tuple.
- `stock.py` is upstream's colours verbatim and the regression baseline. Do not tune it.
- Safety and status colours (road edge, lead marker, prompt/critical alerts, sidebar status) are identical in every palette, enforced by `test_themes.py`. Never weaken that test.
- Night auto mode combines ambient light (hysteresis plus dwell) with a solar schedule. Ambient light can only darken the palette, never override solar night.

### Hooks into the onroad view

`AugmentedRoadView` constructs the subclasses in `chameleon/onroad/renderers.py` instead of upstream's renderers. Each override gates one upstream draw method, which is how stock elements are hidden. `chameleon/onroad/overlays.py` owns every fork widget and its draw order, so a new widget is registered there.

`chameleon/layouts/nav.py` subclasses upstream's `SettingsLayout` to add the fork's panels. Don't register panels or toggle rows in upstream's settings files.

### Adding a toggle

1. `openpilot/common/params_keys.h`: add the key in the fork's alphabetical block at the end of the map, then rebuild.
2. `ui/chameleon/ui_params.py`: map a `ui_state` attribute to the key. Never read a fork param directly in `ui_state.py`; it loads params in two places, and missing one means the toggle only works after a restart. This module must stay free of imports.
3. `ui/chameleon/toggles.py`: add the description and the row definition.
4. `ui/chameleon/layouts/settings.py`: name the key in one of the `*_PARAMS` tuples. A test fails if it is missing.

### Controls and messaging

- **Steering:** `LatControlTorque` calls the NNLC extension, which returns upstream's output untouched unless it is armed. `setup_nnlc()` in `card.py` can move a PID-tuned car onto upstream's torque tune, and does so while `CP` is still mutable.
- **Lane changes:** nudgeless changes are allowed only when `CP.enableBsm` is true. Keep that gate.
- **Maps:** the third-party `mapd` binary is downloaded at runtime and checked against a pinned SHA-256. It exchanges data through memory params, and `mapd/manager.py` republishes it as `liveMapData`. It is display only, and `selfdrived` ignores both map processes so they can never block engagement.
- **New messages** reuse a `CustomReserved*` slot: rename the struct in `custom.capnp` and its field in `log.capnp`, keep the `@0x` ID and ordinal, then add an entry to `services.py`.
- The safety model lives in the `panda` and `opendbc` submodules.

## Conventions

- Tests use `unittest` or `OpenpilotTestCase` (`openpilot/common/test.py`). `pytest` is only the runner; importing it is banned.
- 2-space indentation, 160 columns. `pyproject.toml` lists banned APIs, including `time.time` and several `pyray` calls, with their replacements.
- Widget tests run without a window: stub `gui_app.texture` and `gui_app.font`, patch the `rl.draw_*` call, and patch `ui_state` in the module under test. Copy the pattern from `ui/chameleon/onroad/tests/`.
- raylib silently culls filled triangles wound the wrong way. Pass vertices through `front_facing()` in `chameleon/onroad/aircraft/tapes.py`.
- raylib's named colours (`rl.WHITE`) are plain tuples with no `.r` or `.a`. Only `rl.Color(...)` has fields.
- Files ported from sunnypilot must keep their copyright header (see `LICENSE.md`).

## On the device

- Never run `launch_openpilot.sh` by hand. If the branch pins a different AGNOS version, it starts an OS reflash.
- The first boot after an install or a cereal schema change compiles on the device: 10 to 20 minutes with a dark screen is normal.
