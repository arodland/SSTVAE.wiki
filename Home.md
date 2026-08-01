# SSTVAE wiki

[SSTVAE](https://github.com/arodland/SSTVAE) is an experimental amateur-radio
image mode that sends autoencoder latents as analog values on OFDM carriers.
The [README](https://github.com/arodland/SSTVAE#readme) covers what it is and
how to run the desktop app; everything else lives here.

## Pages

- **[Comparison with other modes](Comparison-with-other-modes)** — how it
  differs from analog SSTV, HamDRM and SSDV, and what it costs you.
- **[Performance](Performance)** — measured PSNR against SNR for every mode,
  AWGN and Watterson fading, where acquisition breaks, and the price of tuning
  in late.
- **[How it works](How-it-works)** — the beacon side-channel, nested modes, the
  interleaver, and the waveform table.
- **[Command-line tools](Command-line-tools)** — install, encode, decode, live
  receive, and using a different model.
- **[Channel simulator](Channel-simulator)** — test the whole path end to end
  with no radio.
- **[Training](Training)** — the two-stage recipe and how to run it.
- **[Development](Development)** — test suites, the layout of the code, and the
  native C++ port.

## Also in the repository

- [`docs/onnx.md`](https://github.com/arodland/SSTVAE/blob/master/docs/onnx.md)
  — the ONNX runtime path and quantisation results.
- [`docs/latent-optimization.md`](https://github.com/arodland/SSTVAE/blob/master/docs/latent-optimization.md)
  — transmit-time latent optimization.
- [`docs/native-app.md`](https://github.com/arodland/SSTVAE/blob/master/docs/native-app.md)
  — design of the native C++/Qt desktop app.
- [`docs/cyclic-prefix.md`](https://github.com/arodland/SSTVAE/blob/master/docs/cyclic-prefix.md)
  — what the cyclic prefix does and why the carriers sit where they do.
