# Kokoro-Turbo for the small CPU TTS benchmark

This repository adds a `kokoroturbo` entry to Eren Golge's small CPU TTS benchmark
(https://erogol.com/small_tts_bench/). It contains a patch and my measurements. The benchmark source is
not included; it is available from that site.

[Kokoro-Turbo](https://huggingface.co/kirillvh/Kokoro-Turbo) is Kokoro-82M with only its waveform generator
replaced. The replacement is a complex-valued ComVo iSTFT vocoder, distilled to reproduce Kokoro's own audio in
its 28 English voices. Kokoro's text side, durations, pitch, decoder front and voice packs are unchanged.

Kokoro-82M did not qualify for the benchmark due to having a single-thread real-time factor (RTF) above 1.0. 
But Kokoro-Turbo should pass this requirement because it is ~4x faster than Kokoro at single threaded speed.

## My results

These were measured on an Intel Core i9-12900K under Windows, pinned to performance cores. I ran two passes of
the benchmark's three-run protocol, and the table shows the median of the two passes. nano-edge-tts and
Kokoro-82M ran alongside for calibration.

| model | RTF, 1 thread | RTF, 4 threads | first audio, 1 thread |
|---|---|---|---|
| nano-edge-tts | 0.049 | 0.017 | 275 ms |
| Kokoro-Turbo | 0.155 | 0.051 | 846 ms |
| Kokoro-82M | 0.648 | 0.190 | 3536 ms |

Scores from the benchmark's own `utmos.py` (UTMOS22 strong) and `wer.py` (Whisper large-v3), on my 1-thread clips:

| model | UTMOS | WER |
|---|---|---|
| nano-edge-tts | 4.49 | 1.6% (Whisper heard "3.45 p.m." for "3:45 p.m.") |
| Kokoro-Turbo | 4.47 | 0.0% |
| Kokoro-82M | 4.47 | 0.0% |

My nano-edge-tts UTMOS is 4.495; the benchmark published 4.499, so the scoring reproduces.

The harness targets Linux. To run it on Windows I made three local changes that the patch leaves out: the
working directory comes from an environment variable, memory is read through Win32, and the process is
pinned to chosen cores. None of them touches a loader or the timing.

## How to Apply the Patch

Run these from the benchmark's working directory, the folder that holds `bench.py` and `run_all.sh`:

    patch -p1 < kokoroturbo.patch
    hf download kirillvh/Kokoro-Turbo --revision 64dced0fabda0a360439618e6174ab4d4e539cc4 \
      kokoro_comvo.py model.safetensors config.json --local-dir models/Kokoro-Turbo

The patch adds a `load_kokoroturbo` loader to `bench.py` (23 lines) and one `run_all.sh` entry. The loader feeds
one sentence at a time and uses voice `af_heart`, as the `kokoro` loader does. It needs only kokoro 0.9.4 and
safetensors, so `run_all.sh` runs it with the `nanoedge` environment.

Two scoring files need the new entry added by hand, as for any new model:

- `wer.py`: add `"kokoroturbo"` to `MODELS`.
- `build_html.py`: add it to `ORDER`, and add an entry to the model table.

Suggested facts for the model table:

    "kokoroturbo": dict(name="Kokoro-Turbo", repo="kirillvh/Kokoro-Turbo", released="2026-11-25",
                        params="79.8M (Kokoro-82M without its 19.7M generator + 17.7M ComVo vocoder, "
                               "complex weights counted once, card)",
                        license="Apache-2.0", langs="en", stream="no (per sentence)", voice="af_heart"),



## Disclosure

These are my numbers on my machine, not the benchmark's, and I made the model.

The patch is Apache-2.0, the same license as the model.
