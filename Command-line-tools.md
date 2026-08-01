# Command-line tools

The desktop app covers ordinary sending and receiving. These tools are
for scripting, batch work and experiments.

## Install

Needs **Python 3.10+**. [uv](https://docs.astral.sh/uv/) is recommended
but not required.

```sh
git clone https://github.com/arodland/SSTVAE     # or your fork/source
cd SSTVAE

uv sync --extra cli                      # with uv
pip install -e '.[cli]'                  # or plain pip, ideally in a venv
```

The published model is fetched on first use and cached, so there is
nothing else to download.

**Sending and receiving pictures does not install PyTorch at all.** The
encoder and decoder are two convolutional passes, and
[ONNX Runtime](https://onnxruntime.ai/) runs them in 53 MB where torch
needs 345 MB — so `cli` and `listen` come to about 263 MB installed
instead of ~555 MB, and the old "make sure pip doesn't give you the CUDA
build" dance is gone. Only the `train` extra uses torch. See
[`docs/onnx.md`](https://github.com/arodland/SSTVAE/blob/master/docs/onnx.md).

With `uv`, prefix commands with `uv run`; with pip, activate your venv
and call `python` directly. Examples below use `uv run`.

### Platform notes

- **Linux** — nothing extra. (Before the ONNX switch this needed a
  CPU-torch pin to avoid ~2.5 GB of unused CUDA runtime; no longer.)
- **macOS** (Intel or Apple Silicon) — nothing extra.
- **Windows** — works in PowerShell or WSL. In PowerShell, quote the
  extras differently: `pip install -e ".[cli]"`.
- **AMD GPU / ROCm** — nothing to do. You do not need a GPU for
  encode/decode; only training benefits.

## Transmit

```sh
# image -> transmit audio (any PIL-readable format; --callsign optional)
uv run sstvae_encode.py photo.jpg tx.wav --mode B --callsign N0CALL
```

Play `tx.wav` into your transmitter at a level that doesn't trip ALC.
Modes: **A** (32 s, coarse), **B** (64 s), **C** (95 s, best).

`--optimize [SECONDS]` runs transmit-time latent optimization before
modulating, worth 1.4–1.8 dB of recovered picture at the far end for
nothing but sender-side CPU. The default budget is 20 s. See
[`docs/latent-optimization.md`](https://github.com/arodland/SSTVAE/blob/master/docs/latent-optimization.md).

## Receive from a recording

```sh
uv run sstvae_decode.py rx.wav out.png
uv run sstvae_decode.py rx.wav out.png --snapshots 4   # progressive
```

It prints the recovered beacon frame position and callsign alongside the
image. It does not need the recording to start at the beginning of the
transmission.

## Receive live

Adds PortAudio bindings and a preview window on top of the `cli` extra:

```sh
uv sync --extra listen
pip install -e '.[listen]'
```

<details>
<summary>PortAudio is a system dependency — install it first</summary>

- **Debian/Ubuntu** — `sudo apt install libportaudio2`
- **Fedora** — `sudo dnf install portaudio`
- **Arch** — `sudo pacman -S portaudio`
- **macOS** — `brew install portaudio`
- **Windows** — nothing to do; the `sounddevice` wheel bundles PortAudio.

If `sstvae_listen.py --list-devices` raises an OSError about PortAudio,
that library is missing or not on the loader path.

</details>

```sh
uv run sstvae_listen.py --list-devices   # find your input
uv run sstvae_listen.py --device 3       # GUI preview
uv run sstvae_listen.py --no-gui         # headless
uv run sstvae_listen.py --low-cpu        # small machines
```

Route receiver audio to the computer however you normally would for
digital modes — a rig interface, a VAC/VB-Cable loopback, `pulse`/
PipeWire monitor sources, or just a microphone near the speaker.

Received images land in `received/` (`--out-dir`). The listener keeps a
rolling buffer and decodes continuously, so it can lock onto a
transmission already in progress and still reconstruct every frame that
reached the buffer — including those recorded before it locked. Leave it
running and a transmission whose preamble you missed still decodes in
full; start it midway through one and you get the rest, at the reduced
fidelity described in [Performance](Performance). `--low-cpu` trades that
retrospective capability for much lower idle CPU — useful on a Pi.

The desktop app has its own implementation of the same state machine;
this is the Python one, without a window.

## Using a different model

All three tools take `--model /path/to/checkpoint` to override the
published default — for testing a checkpoint you trained yourself, or one
someone else published. It accepts a directory, a single `.onnx`, or a
`.pt` (which needs torch, and the `cli`/`listen` extras no longer install
it).

Both stations have to be running the same one: latents from a different
network are meaningless to this decoder, and there's no handshake to
detect the mismatch, so a wrong checkpoint decodes to noise rather than
an error.

See also: **[Channel simulator](Channel-simulator)**, **[Training](Training)**.
