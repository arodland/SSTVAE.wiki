# How it works

An image goes through a convolutional autoencoder's encoder, producing a
few hundred thousand *continuous-valued* numbers ("latents"). Those
numbers are sent directly as OFDM carrier amplitudes — no bits, no
packets, no JPEG — and the receiving station's decoder network turns them
back into a picture. The decoder is trained with a simulated HF channel
in the loop, so channel noise lands on the latents as *noise* rather than
as bit errors.

## The beacon side-channel

One of the 24 carriers is permanently reserved for a **beacon
side-channel**: a continuously repeating, Golay-coded packet carrying an
absolute frame counter and an optional 8-character callsign. Because
that counter is absolute rather than relative, a receiver that never
heard the transmission's start can recover its exact position in the
stream from any ~10 s window — and then decode frames it recorded
*before* it locked on. This costs about 4.2% of latent capacity but no
airtime.

That last part is worth separating from a superficially similar case:

- **The preamble was lost, but you were recording.** The beacon recovers
  your position and the buffered frames decode normally. Nothing is
  missing, so the picture is as good as the noise allows. This is what
  the beacon was built for, and it is the common failure it rescues.
- **You tuned in partway.** The earlier frames never reached you and
  decode as erasures. The beacon still tells the receiver where it is,
  so the picture is complete rather than truncated — but it is a
  lower-fidelity picture, and how much lower depends on *what* you
  missed. [Performance](Performance) has the numbers.

## Nested modes

The three modes are **nested**: the latents are ordered into 3 groups,
and modes A/B/C send 1/2/3 of them. Mode A's transmission is literally a
prefix of mode C's. A mode C reception can therefore be decoded
progressively as it arrives, and a truncated or partly-faded reception
simply decodes at lower fidelity.

Group 0 is the base layer that B and C only refine, and it goes out
first — which is what makes losing the *start* of a transmission far more
expensive than losing the end.

## The interleaver

A fixed per-group interleaver scatters every frame's latents across the
whole picture. Frames you never received therefore cost detail
everywhere, slightly, rather than removing a region: there is no band
across the top and no missing blocks, whatever you lost.

## Waveform

| property | value |
|---|---|
| audio | 8 kHz mono, SSB-compatible |
| carriers | 24 × 50 Hz spacing, 950–2100 Hz |
| occupied bandwidth | ~1200 Hz (99% power) |
| symbol | 20 ms + 4 ms cyclic prefix |
| frame | 1 pilot + 5 data symbols (144 ms), 230 latents + 5 beacon chips |
| sync | preamble + Golay(24,12) BPSK header, plus continuous beacon |
| freq offset tolerance | > ±50 Hz |
| envelope PAPR | ~3.4 dB |
| image size | 640×480 (inputs ≥320×240 accepted, upscaled) |

The carriers sit on integer multiples of the 50 Hz symbol rate so the
cyclic prefix is truly cyclic;
[`docs/cyclic-prefix.md`](https://github.com/arodland/SSTVAE/blob/master/docs/cyclic-prefix.md)
explains what the CP handles (delay spread) versus what the pilots handle
(Doppler).

Every waveform and latent constant lives in one module,
[`sstvae/config.py`](https://github.com/arodland/SSTVAE/blob/master/sstvae/config.py)
— the modem, the channel simulator and the training code all agree
through it.

See also: **[Performance](Performance)**,
**[Comparison with other modes](Comparison-with-other-modes)**.
