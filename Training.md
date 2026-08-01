# Training

Most people won't need this; a checkpoint is published and the tools
fetch it automatically. If you do:

```sh
uv sync --extra train

# pipeline smoke test (tiny model, synthetic data, any torch device)
uv run scripts/train.py --smoke --out runs/smoke

# stage 1 — autoencoder with a simple latent-domain channel
uv run scripts/train.py --hf-dataset arodland/coco640-sstvae \
    --epochs 60 --out runs/s1

# stage 2 — fine-tune through a differentiable replica of the real modem
uv run scripts/train.py --hf-dataset arodland/coco640-sstvae \
    --stage2 --resume runs/s1/checkpoint.pt --lr 1e-4 \
    --papr-weight 0.002 --out runs/s2
```

## The two stages

**Stage 1** trains the autoencoder against
[`sstvae/latent_channel.py`](https://github.com/arodland/SSTVAE/blob/master/sstvae/latent_channel.py)
— a cheap differentiable channel in the latent domain: AWGN, group
truncation, and erasures. That is enough to teach the network the nested
group ordering and to make it tolerate missing latents.

**Stage 2**
([`sstvae/waveform_channel.py`](https://github.com/arodland/SSTVAE/blob/master/sstvae/waveform_channel.py))
puts OFDM synthesis, envelope clip-and-filter, Watterson fading,
noisy-pilot equalization and burst erasures in the training loop, with a
RADE-style PAPR penalty in the loss. That's where the low crest factor
and the graceful SNR curve come from. It runs in fp32 outside autocast
(complex ops); `train.py --stage2` handles that split.

## Remote GPUs

`scripts/train_job.py` is a self-contained uv script for remote GPUs; it
pulls code and data from the Hub and pushes checkpoints back every epoch
(interruption-safe, `SSTVAE_RESUME=1` to resume).
`scripts/launch_job.sh` packages and launches it.

## Exporting

Training produces a `.pt`; the runtime is ONNX.
`scripts/export_onnx.py` produces the published artifacts — encoder and
decoder, each at fp32/fp16/int8, plus the fp32 gradient graph used by
transmit-time latent optimization. See
[`docs/onnx.md`](https://github.com/arodland/SSTVAE/blob/master/docs/onnx.md)
for what quantisation costs (much less than you'd expect — latents are
analog, so it lands as additive noise under the channel's).

## Data

The autoencoder is trained on [COCO](https://cocodataset.org) (Common
Objects in Context), Lin *et al.*, 2014 — resized to 640×480 as
`arodland/coco640-sstvae` on the Hugging Face Hub.
