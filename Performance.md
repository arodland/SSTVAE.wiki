# Performance

Measured end-to-end (encode → modem → simulated channel → modem →
decode) on 25 validation images never seen in training, at 640×480.
PSNR in dB; higher is better.

**AWGN** (SNR in a 2.5 kHz noise bandwidth):

| Mode | Time | clean | 20 dB | 10 dB | 6 dB | 3 dB | 0 dB | −2 dB |
|---|---|---|---|---|---|---|---|---|
| A | 32 s | 25.9 | 25.9 | 25.5 | 24.9 | 24.1 | 22.6 (22/25) | 21.5 (14/25) |
| B | 64 s | 27.0 | 26.9 | 26.6 | 26.1 | 25.4 | 24.1 (21/25) | 23.0 (11/25) |
| C | 95 s | 27.4 | 27.4 | 27.1 | 26.7 | 26.0 | 24.9 (20/25) | 23.8 (11/25) |

**Watterson "poor" multipath** (`mpp`: 2 ms second-path delay, 1 Hz Doppler spread):

| Mode | 20 dB | 10 dB | 6 dB |
|---|---|---|---|
| A | 25.1 (24/25) | 24.6 (24/25) | 24.0 (19/25) |
| B | 26.2 | 25.7 | 24.8 (24/25) |
| C | 26.8 | 26.2 (24/25) | 25.5 (22/25) |

Reproduce with `python scripts/snr_sweep.py`.

A bracketed fraction is how many of the 25 transmissions acquired sync at
all; the PSNR beside it averages only those, so read the pair as "how
often you get a picture, and how good it is when you do". Where no
fraction is shown, all 25 decoded with **100% of frames**. Across the
whole range where acquisition is reliable — 20 dB down to 3 dB — mode C
gives up just 1.4 dB of PSNR for a 17 dB drop in channel SNR, and that
gentle slope is the entire point of the design.

## Reading these against the on-air pictures

Don't read the on-air results on the front page straight off these
rows: absolute PSNR depends far more on the picture than on the channel.
The irises scored 25.5 dB at 100 W and 24.6 dB at 10 W, below most of
the mode B row; the airplane shot scored 28.2 / 27.2 dB, above all of
it. That gap is iris petals versus a smooth sky, not one path being
better than the other, and the table's own images span a comparable
range.

What *is* comparable is the difference between two passes of the same
image over the same path. Dropping 10 dB of power moved the picture by
0.9 dB on the Utah path and 1.0 dB on the Minnesota one — the same
shallow slope the table shows, arrived at over real ionosphere.

## Where it actually breaks

The limit is acquisition, not image quality. Down to 3 dB every
transmission is detected; by 0 dB about a fifth are missed, and at −2 dB
more than half — and a missed preamble means no image at all rather than
a poor one. So the cliff hasn't been abolished, it has been moved off the
picture and onto the sync problem, which is a much better place for it:
the pictures that do arrive at −2 dB are still worth looking at.

Acquisition is probabilistic once fading is involved, because it depends
on the preamble not landing in a deep fade. At 6 dB with a 43 Hz
frequency offset, mode C sync succeeded on 20–22 of 25 random channel
realizations across the three fading presets — an individual over can
miss even when conditions are nominally fine. The beacon's mid-stream
resync is the safety net here: it gets a second chance every ~10 s for
the whole length of the transmission, rather than one chance at the
start.

## The price of tuning in late

The three modes are nested and the latent groups go out in order, so
*when* you joined decides how much you lost. Mode C on a clean channel,
12 validation images:

| joined at | 0 s | 16 s | 32 s | 48 s | 64 s | 80 s |
|---|---|---|---|---|---|---|
| PSNR (dB) | 26.2 | 25.6 | 19.3 | 18.4 | 16.3 | 10.5 |

Group 0 ends at 32 s and group 1 at 63 s. Losing *part* of group 0 is
almost free (26.2 → 25.6 dB); losing *all* of it costs about 6 dB at a
stroke, and everything after that is refinement without a base to refine.
Join in the last third and you get a recognisable but poor picture.

Note what does *not* happen at any of those points: a missing region.
The interleaver scatters each frame's latents across the whole picture,
so frames you never received cost detail everywhere rather than a band
across the top. That is the useful part of the guarantee — "complete"
and "good" are separate claims, and only the first one is unconditional.
Reproduce with `python scripts/late_join_sweep.py`.

This is also why a slower mode is more robust in a way that isn't
obvious: with more total frames on air, there are more chances for the
beacon's ~10 s resync window to land somewhere clean enough to lock, even
if the dedicated preamble was lost. Mode C's quality gain over mode B is
minimal, but it gives a better chance of a picture getting through at all
on a poor channel.

## Other measured properties

- **Envelope PAPR ≈ 4.5 dB** for a real transmission. This matters
  because amateur transmitters are peak-power-limited: every dB of PAPR
  is a dB of average power you don't get to transmit. The network is
  explicitly trained to keep its latents' crest factor low.
- **Frequency offset tolerance > ±50 Hz** — no need to zero-beat.
- **Late lock costs nothing.** If you were already recording but the
  preamble was buried in noise or a fade, the beacon lets the decoder
  work out where it is partway through and then decode everything it
  captured — including the frames from before it locked. Full quality;
  the transmission is all there.
- **Tuning in late costs fidelity, not area.** If you genuinely joined
  partway, the earlier frames were never received. You still get a
  complete picture rather than a truncated one — no lost scanlines, no
  missing blocks — but a softer one, per the table above.
- **Transmit-time latent optimization** is worth a further **1.4–1.8 dB**
  of recovered picture, entirely sender-side. See
  [`docs/latent-optimization.md`](https://github.com/arodland/SSTVAE/blob/master/docs/latent-optimization.md).

See also: **[How it works](How-it-works)**,
**[Channel simulator](Channel-simulator)**.
