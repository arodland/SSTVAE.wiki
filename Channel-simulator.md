# Channel simulator

`sstvae_simulate.py` puts an HF channel between the encoder and the
decoder, so you can check the whole path end to end with no radio:

```sh
uv run sstvae_encode.py photo.jpg tx.wav --mode C
uv run sstvae_simulate.py tx.wav rx.wav --snr 10 --fading mpp --freq-offset 43
uv run sstvae_decode.py rx.wav out.png
```

## Options

- `--snr` — AWGN signal-to-noise ratio, quoted in a **2.5 kHz noise
  bandwidth** (`config.SNR_REF_BW_HZ`). Figures from before 2026-07-26
  used 3 kHz and read 0.79 dB lower.
- `--fading` — `mpg` (good), `mpp` (poor), or `mpd` (disturbed), the
  standard Watterson presets.
- `--freq-offset` — carrier frequency error in Hz.
- `--ppm` — sample-clock error.
- `--zero-span` — blank an interval, for testing dropouts.
- `--seed` — pick a different random channel realization.

## Interpreting what you get

Push it harder and sync will eventually fail rather than the picture
getting worse — that's the acquisition threshold described in
[Performance](Performance), and it's the expected behaviour, not a bug.

If a particular combination won't decode, **try another `--seed` before
concluding anything**: with fading enabled, whether the preamble lands in
a fade is luck. Acquisition near threshold succeeds 40–80% of the time,
so any sweep with single-digit trials per cell will invent a pattern that
isn't there. Use 25 or more.

## Sweeps

`scripts/snr_sweep.py` reproduces the [Performance](Performance) tables;
`scripts/late_join_sweep.py` reproduces the tuning-in-late table.
