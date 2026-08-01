# Development

```sh
uv sync --extra dev --extra cli
uv run pytest                 # fast suite, ~10 s
uv run pytest -m slow         # + multi-minute listener/end-to-end tests
```

`sstvae/config.py` holds every constant shared between the modem,
channel simulator and training code — all waveform and latent numbers
must agree through that module.
[`CLAUDE.md`](https://github.com/arodland/SSTVAE/blob/master/CLAUDE.md)
has a full architecture tour and a long list of non-obvious gotchas; it
is the best thing to read before changing anything.

## Layout

- `sstvae/modem/` — the DSP, NumPy only, no torch: OFDM, sync, framing,
  the beacon side-channel, Golay coding.
- `sstvae/models/`, `sstvae/latent_channel.py`,
  `sstvae/waveform_channel.py` — the network and the two training
  channels. The only torch in the project.
- `sstvae/codec.py` — the runtime codec, on ONNX Runtime.
- `sstvae/rx/`, `sstvae/tx/` — the live reception state machine and the
  transmit path.
- `sstvae/overlay/` — the composition document and its PIL renderer.
- `native/` — the C++20 desktop application (see below).

## The native port

`native/` is a C++20 rewrite of the whole application — modem, codec,
engines, and a Qt 6 GUI. **Python remains the normative definition of
the on-air format**: when the two disagree, Python is right until proven
otherwise, because that is the only thing that keeps "compatible
implementation" a checkable claim.

```sh
tools/build_native.sh --test     # build native/, run ctest and pytest --native
tools/build_native.sh --no-codec # modem only, no downloads
```

`pytest --native` substitutes the C++ implementations into the reference
Python modules, so the existing suite becomes the port's acceptance
suite. `tests/test_native_parity.py` is the complement: it holds both
implementations in one process and diffs them, which is what you want
when `--native` fails and you need to know *where*.

Design and phase history:
[`docs/native-app.md`](https://github.com/arodland/SSTVAE/blob/master/docs/native-app.md).

## Building the desktop app from source

You need CMake, Ninja, a C++20 compiler and **Qt 6**. Hamlib and ONNX
Runtime are pinned and fetched by the build, so they are not
prerequisites.

```sh
git clone https://github.com/arodland/SSTVAE
cd SSTVAE
cmake -S native -B native/build -G Ninja
cmake --build native/build
./native/build/sstvae-gui
```

On Linux, Qt's plugins `dlopen` a handful of system libraries that a
build does not need — on Debian/Ubuntu, `libgl1-mesa-dev
libxkbcommon-x11-0 libxcb-cursor0 libxcb-icccm4 libxcb-image0
libxcb-keysyms1 libxcb-randr0 libxcb-render-util0 libxcb-shape0
libxcb-xinerama0 libpulse0`. Without them the build succeeds and the app
dies at startup.

`tools/package_app.sh` stages a runnable copy with Qt beside it, which is
what the CI artifacts are; `tools/make_installer.sh` wraps that same tree
in an AppImage, a `.dmg` or an NSIS setup `.exe`.

## Generated files

Three artifacts are generated and committed, and CI fails if any is
stale — committed so a plain `cmake` build needs no Python, generated so
there is only ever one source of truth:

- `native/core/config.hpp` ← `tools/gen_config_header.py` from
  `sstvae/config.py`. Never hand-edit it.
- `native/tests/golden/` ← `tools/gen_golden_vectors.py`.
- The icon set ← `tools/gen_icons.py` from `native/packaging/sstvae.svg`.

Layering rules (nothing under `core/` includes QtWidgets, and so on) are
checked by `tools/check_layering.py`, not by good intentions.
