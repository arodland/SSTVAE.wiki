# Performance

Measured end-to-end (encode → modem → simulated channel → modem →
decode) on 25 validation images never seen in training, at 640×480,
with the v5 codec and the receiver as of 2026-09-22. PSNR in dB; higher
is better. SNR is in a 2.5 kHz noise bandwidth.

Decoding uses the same fallback a real receiver does: the preamble and
header first, then the blind path. The fading presets use the ITU-R
F.1487 Doppler spectrum; the simulator before 2026-09-22 was harsher
on fading, so older figures are not comparable to these.

**AWGN**:

| Mode | Time | clean | 20 dB | 10 dB | 6 dB | 4 dB | 2 dB | 0 dB | −2 dB | −4 dB | −6 dB | −8 dB |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| A | 32 s | 26.8 | 26.8 | 26.4 | 25.9 | 25.5 | 25.0 | 24.3 | 23.5 | 22.6 | 21.5 | 13.5 |
| B | 64 s | 28.0 | 27.9 | 27.6 | 27.2 | 26.9 | 26.4 | 25.7 | 24.9 | 24.0 | 22.3 | 16.2 |
| C | 95 s | 28.4 | 28.3 | 28.1 | 27.7 | 27.4 | 27.0 | 26.4 | 25.7 | 24.8 | 23.8 | 18.8 |

**Watterson "poor" multipath** (`mpp`: 2 ms second-path delay, 1 Hz Doppler spread):

| Mode | 20 dB | 10 dB | 6 dB | 4 dB | 2 dB | 0 dB | −2 dB | −4 dB | −6 dB |
|---|---|---|---|---|---|---|---|---|---|
| A | 26.0 | 25.6 | 25.0 | 24.5 | 23.9 | 23.2 | 22.2 | 20.6 (22/25) | 20.8 (6/25) |
| B | 27.3 | 26.9 | 26.3 | 25.9 | 25.3 | 24.6 | 23.7 | 22.4 (21/25) | 19.9 (6/25) |
| C | 27.9 | 27.5 | 27.0 | 26.6 | 26.1 | 25.4 | 24.6 | 23.6 (23/25) | 22.0 (8/25) |

**Watterson "disturbed" multipath** (`mpd`: 4 ms second-path delay, 2 Hz Doppler spread):

| Mode | 20 dB | 10 dB | 6 dB | 4 dB | 2 dB | 0 dB | −2 dB | −4 dB | −6 dB |
|---|---|---|---|---|---|---|---|---|---|
| A | 25.9 | 25.4 | 24.7 | 24.2 | 23.6 | 22.9 | 22.0 | 18.4 (19/25) | 20.1 (7/25) |
| B | 27.3 | 26.8 | 26.2 | 25.8 | 25.1 | 24.4 | 23.5 | 22.4 (16/25) | 21.4 (6/25) |
| C | 27.8 | 27.5 | 26.9 | 26.5 | 25.9 | 25.1 | 24.2 | 23.0 (18/25) | 22.5 (5/25) |

Reproduce with `python scripts/snr_sweep.py --conditions awgn,mpp,mpd`.
Each row stops where fewer than half the transmissions acquire. On
AWGN at −10 dB none of the 25 do.

A bracketed fraction is how many of the 25 transmissions produced a
picture at all; the PSNR beside it averages only those, so read the
pair as "how often you get a picture, and how good it is when you do".
That is also why a row can tick *up* at its last column: only the
luckiest channel draws are left in the average. Where no fraction is
shown, all 25 decoded. From 20 dB down to 0 dB, mode C gives up
1.9 dB of PSNR on AWGN for a 20 dB drop in channel SNR, and 2.5 to
2.7 dB on the two fading channels. That gentle slope is the entire
point of the design.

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

On fading channels the limit is acquisition, not image quality. Every
transmission produces a picture down to −2 dB; at −4 dB about one in
five are missed, and at −6 dB most are. A missed transmission means no
image at all rather than a poor one. So the cliff hasn't been
abolished, it has been moved off the picture and onto sync, which is a
much better place for it: the pictures that do arrive at −4 dB are
still worth looking at.

On AWGN the blind path keeps acquiring well past that: all 25 at −8 dB.
There the picture gives out first (13.5 to 18.8 dB), and at −10 dB
nothing locks.

Acquisition is probabilistic once fading is involved, because it
depends on the preamble not landing in a deep fade. The beacon's
mid-stream resync is the safety net: it gets a second chance every
~10 s for the whole length of the transmission, rather than one chance
at the start.

## The price of tuning in late

The three modes are nested and the latent groups go out in order, so
*when* you joined decides how much you lost. Mode C on a clean channel,
12 validation images:

| joined at | 0 s | 16 s | 32 s | 48 s | 64 s | 80 s |
|---|---|---|---|---|---|---|
| PSNR (dB) | 27.0 | 26.4 | 25.9 | 24.4 | 22.4 | 18.8 |

Group 0 ends at 32 s and group 1 at 63 s. The loss is gradual all the
way: missing the whole of group 0 costs about 1 dB, and joining in the
last sixth still leaves a recognisable picture. (Earlier codecs had a
cliff at 32 s, 26.2 → 19.3 dB; the v5 codec does not.)

Note what does *not* happen at any of those points: a missing region.
The interleaver scatters each frame's latents across the whole picture,
so frames you never received cost detail everywhere rather than a band
across the top. That is the useful part of the guarantee — "complete"
and "good" are separate claims, and only the first one is unconditional.
Reproduce with `python scripts/late_join_sweep.py`.

A slower mode should also be more robust in a way that isn't obvious:
with more total frames on air, there are more chances for the beacon's
~10 s resync window to land somewhere clean enough to lock, even if the
dedicated preamble was lost. At 25 transmissions per cell the tables
above don't resolve that (mpd at −4 dB: 19, 16 and 18 of 25 for modes
A, B and C). Mode C's quality gain over mode B is 0.4 to 0.8 dB
at 0 dB and up.

## Other measured properties

- **Envelope PAPR ≈ 3.4 dB** for a real transmission (3.37–3.50 over
  eight mode C pictures). This matters
  because amateur transmitters are peak-power-limited: every dB of PAPR
  is a dB of average power you don't get to transmit. The network is
  explicitly trained to keep its latents' crest factor low.
- **Frequency offset tolerance ±600 Hz** on the preamble path — no
  need to zero-beat. The blind path searches ±55 Hz by default and
  ±625 Hz with the wide setting.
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
