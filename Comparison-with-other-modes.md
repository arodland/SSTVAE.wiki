# Comparison with other modes

**Analog SSTV** fails softly — noise looks like noise — but QRM tears a
band across the image, lost sync slants the frame, and tuning in late
means the top of the picture is simply gone.

**HamDRM** and **SSDV** send a compressed file. While the FEC holds, the
picture is pixel-perfect; when it doesn't, you lose whole blocks or the
image outright. That's the digital cliff: excellent, excellent,
excellent, nothing.

SSTVAE aims at the middle. Latents are real numbers, so channel noise
adds to them instead of corrupting a bitstream — there's no threshold to
fall off. And a fixed interleaver scatters every frame's latents across
the whole picture, so losing part of a transmission dims detail
*everywhere* slightly rather than removing a region.

![SSTVAE mode B and analog Scottie 2 received over the same path](https://raw.githubusercontent.com/arodland/SSTVAE/master/docs/images/ota-vs-analog.png)

The same picture between the same two stations, on the same frequency,
100 W both, a few minutes apart — and comparable airtime, 64 s against
71 s. The analog copy shows what the channel did to it: impulse noise as
coloured streaks, speckle through the sky, softened detail. The SSTVAE
copy absorbed the same channel into a slightly softer picture.

One comparison on one path at one moment isn't a controlled study —
propagation shifts minute to minute. And Scottie 2 is 320×256 *by
design*; it isn't failing, it's doing its job at its own resolution.

## Side by side

| | Analog SSTV | HamDRM | SSDV | SSTVAE |
|---|---|---|---|---|
| Payload | Scanlines as tones | Compressed file + FEC | JPEG in FEC'd packets | Autoencoder latents |
| Degradation | Gradual, but localized damage | Digital cliff | Lost packets = missing blocks | Gradual, spread over whole image |
| Missed the start? | Top of image lost | Usually unrecoverable | Depends on transport | **Whole image**, softer — never a missing region |
| Bandwidth | ~1200 Hz, most modes | 2200 or 2500 Hz | Depends on transport | ~1200 Hz |
| Time on air | 36–120 s, common modes | ~30–180 s, varies with size and FEC | Depends on transport and size | 32 / 64 / 95 s |
| Needs a trained model | No | No | No | **Yes — both ends** |
| Exactness | Faithful-but-noisy | Exact or nothing | Exact, or blocks missing | Reconstruction, never exact |

SSDV is a packet format, not a mode — its bandwidth and timing depend
entirely on how you carry it.

SSTVAE targets the same airtime and bandwidth as the common analog
modes. The bandwidth saving is only against HamDRM, and frame size isn't
a differentiator either: PD120 already sends 640×496 in 126 s. The claim
is picture quality for comparable time on air.

## Two caveats on the last two rows

**You need the model.** The network *is* the codec, so both stations
need the same ~40 MB checkpoint — an interoperability cost analog SSTV
doesn't have.

**It's a reconstruction, not a photograph.** The decoder produces the
most plausible image consistent with the latents that arrived. Fine
detail, small text especially, can come back subtly wrong rather than
merely blurry — and it looks confident either way. Judge it by how the
pictures look, not the pixel count, and don't use it where exactness
matters.

See also: **[Performance](Performance)**, **[How it works](How-it-works)**.
