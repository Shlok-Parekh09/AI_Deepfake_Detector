# Research and training notes

See the [project README](../README.md) for setup and current detector behavior.

## Local project layout

The original theme is preserved. The dashboard supports phone, tablet and desktop layouts with
a mobile navigation drawer, touch-sized controls, native media playback and
stacked result panels on narrow screens. Results use the backend's Real/Fake
decision without displaying prediction scores or percentages. Optional preview graphics never
block playback or model results.

See [media support and detection limits](MEDIA_SUPPORT.md) for decoder-based
format handling, video score aggregation and audio coverage reporting.

- `frontend/`: web interface; run `npm run dev` from the project root.
- `backend/`: API, inference, model definitions, preprocessing, evaluation and training source.
- `model_weights/audio/`, `model_weights/video/`, `model_weights/image/`: local detector weights, excluded from Git and deployment bundles.
- `audio_kaggle_run/`: existing training notebooks, checkpoint archives, reports and continuation records; paths retained for reproducibility.
- `kaggle_kernel/`: existing vision training and dataset-builder notebooks.
- `docs/`: reports, training history and [local organization notes](LOCAL_LAYOUT.md).
- `tools/reports/`: optional report-generation utilities.
- `archive/`: ignored recovery copies of obsolete helpers; not part of the application.
- `assets/`: documentation images. Dependencies and virtual environments stay in their existing locations.

Audio inference uses [Spectra-AASIST3](https://huggingface.co/lab260/Spectra-AASIST3)
(Apache-2.0), revision `bc0ded888080ddad493177bb53aa6f5b95219d7c`.
It applies 16 kHz mono decoding, preemphasis 0.97 and 64,600-sample windows,
with tile repetition for short crops. Up to 32 uniformly distributed windows
are evaluated. The published bona-fide raw-logit threshold is preserved; long
recordings aggregate native logit margins. This multi-window extension has not
been independently calibrated. The UI shows Real/Fake, not certainty percentages.
Local weights: `model_weights/audio/spectra_aasist3/model.safetensors`.

Video inference uses [GenD CLIP-L/14](https://huggingface.co/yermandy/GenD_CLIP_L_14)
(MIT), revision `891ce014a0308386c4d7d25b3dcf436a22db5504`. Five-landmark face
alignment at scale 1.3 precedes CLIP resizing, cropping and normalization.
L2-normalized visual features feed the trained classifier. Real=0 and Fake=1;
softmax evidence is assessed on up to 16 aligned faces per sampled frame. The mean face evidence per frame is averaged across up to 15 sampled frames. This application aggregation rule is uncalibrated.
It assesses visible face manipulation, not arbitrary edits or audio-only fakes.
When no faces are detected in the sampled frames, a separate whole-image ViT-S/16 checkpoint assesses central crops of those frames. This fallback does not analyze motion or the soundtrack.

Images retain the existing EfficientNet-B4 face classifier, extended to score up to 16 faces independently using mean face evidence, retaining individual scores and noting mixed face predictions. Images without detected faces use [Community Forensics ViT-S/16](https://huggingface.co/OwensLab/commfor-model-384) (MIT), pinned revision `6076002bf0d9dd37537f965ee2f06f826c333b61`, with the official 440-pixel resize, 384-pixel central crop and ImageNet normalization. Source provenance stays in the audit metadata; PDFs present architecture names and checkpoint fingerprints. These changes add coverage, not a measured accuracy guarantee.
Local weights: `model_weights/video/gend_clip_l14/model.safetensors`.

Both adapters load checkpoints strictly and verify SHA-256 checksums. Architecture
construction is offline, without redundant base-weight downloads or Hub remote
code. Image detection retains its existing checkpoint. Weights remain ignored
by Git and deployment bundles; the hosted backend retrieves pinned copies from
private `Shlok0829/deepfake-models`. Original checkpoints remain for rollback.
Reference-file checks are not an accuracy or false-positive benchmark, and no
checkpoint guarantees detection of every unseen generator.
`DEEPFAKE_AUDIO_CHECKPOINT` and `DEEPFAKE_VIDEO_CHECKPOINT` explicitly override defaults.

Audio training uses the document-defined registry below. See [the audio training
protocol](../backend/training/AUDIO_TRAINING.md) for the earlier experiments. A submitted
notebook is not proof of completed training; use its admission, deduplication and
epoch coverage reports. Candidates never automatically replace the deployed model.

## Audio datasets and current training workflow

**Current repair: `audio-native-waveform-15-fp32-v3`.** Adds the user-labeled
real-only `shlokparekh08/voxceleb2-real-audio-500k` as the fifteenth audio source.
The fourteen-source run stopped on nonfinite FP16 gradients. This repair uses
FP32, stabilized variance pooling, finite-gradient checks and same-batch retries.
At the user's request, this phase starts fresh, without prior weights or a checkpoint
attachment; its optimizer, duplicate ledger and full-pass count start from zero.
Indexing logs combined real/fake candidate totals; epoch reports contain trained
counts and exclusions. It never advances coverage for a failed optimizer step.

**Previous submission: `audio-native-waveform-14-v1`.** The standalone
training notebook (`audio_kaggle_run/native_waveform14/training.ipynb` in the local training workspace) uses exactly
the fourteen audio inputs in [the source registry](../backend/training/kaggle_native_sources.json).
It has no Hugging Face or Transformers code, tokens, package installation, model
downloads or network access. A fresh PyTorch network learns raw waveform features
alongside short-time Fourier spectral patterns. It does not reuse the old encoder.
The GPU session has an eight-hour work budget and nine-hour timeout; twenty full
epochs may require multiple resumed sessions. Automatic continuation is not yet
configured for this new architecture.

Metadata indexing precedes training and logs progress. Decoding rejects recordings
under one second, silent/corrupt recordings, and encountered duplicate decoded
waveforms. Exact duplicates share a deterministic recording holdout assignment;
cross-label waveform conflicts halt the run rather than inventing labels. This is
not a perceptual duplicate or verified speaker-disjoint split. Epoch coverage reports
contain actual training counts by class/source and exclusions. Original audio is
read-only; four-second training crops receive augmentation. Checkpoint ZIPs saved
every five minutes and each epoch contain weights, optimizer, cursor, random state
and matching duplicate ledger. Attach the prior output and set `RESUME_CHECKPOINT`
to continue. Internal validation is not proof of unseen-generator accuracy; this
candidate requires independent evaluation and inference integration before deployment.

The following paragraphs describe earlier experiments:

The replacement `audio-kaggle-only-v4` notebook uses
`kaggle_only_v4.json`, attaches a
Kaggle-hosted XLS-R Bengali ASR-adapted encoder, and disables remote Hub/model
access with offline mode. Dataset indexing and audio loading do not initialize
Hugging Face clients. Transformers' internal Hub package remains a library
dependency; no Hugging Face token, datasets or model downloads are used at runtime.
The faster indexer uses directory listings rather than individual file-size
requests and prints progress every 15 seconds. This phase changes encoder
initialization from the original multilingual base weights and needs evaluation.

**17 October update:** the active direct-audio experiment uses
`kaggle_direct_v3.json`, the updated
`datasets.docx`: 14 training sources and two reserved evaluation sources. Kathbath,
IndicSynth, Svarah and Gary Stafford now use the user's Kaggle copies. Indian English
Fake Audio and DEEP-VOICE are added; Multilingual TTS and LibriSpeech are absent from
the updated document and are not attached to this phase. Audio is read directly from
Kaggle inputs, including M4A through FFmpeg; no HF dataset token or Parquet extraction
is needed. The table below records the preceding document version.

Launch: `python -m backend.scripts.launch_document_multisource --registry research/audio_datasets/kaggle_direct_v3.json --kernel shlokparekh08/audio-kaggle-direct-v3 --submit`.

The authoritative registry is `document_exact_v1.json`,
transcribed from the user's `datasets.docx` on 16 October 2026, including the subsequently
provided ASV part 3 link. Only these sources enter this experiment. Real is class **0**;
fake/spoof is class **1**. Matching uses exact directory components, case-insensitively.

| Source | Label and partition rule |
| --- | --- |
| [Kathbath](https://huggingface.co/datasets/ai4bharat/Kathbath) | Real; official training language shards; gated access requires an authorized HF_TOKEN. |
| [IndicSynth](https://huggingface.co/datasets/vdivyasharma/IndicSynth) | Fake; official training shards; source/target speakers are grouped to prevent leakage. |
| [Svarah](https://huggingface.co/datasets/ai4bharat/Svarah) | Real; reserved for evaluation, never used for training. |
| [Multilingual TTS](https://huggingface.co/datasets/MohamedRashad/multilingual-tts) | Fake; documented training Parquet shards. |
| [Gary Stafford](https://huggingface.co/datasets/garystafford/deepfake-audio-detection) | Mixed; original `real/` and `fake/` audio, including FLAC. Parquet copies are not also included. |
| [MLAAD Kaggle copy](https://www.kaggle.com/datasets/trapka/mlaadthe-multi-languagaudioanti-spoofing-dataset) | Fake; audio within `fake/`, with its language subfolders. |
| [Adarsh Singh](https://www.kaggle.com/datasets/adarshsingh0903/audio-deepfake-detection-dataset) | `real_samples` is real; the explicitly listed synthesis folders are fake. Unexpected folders block source admission. |
| [Fake-or-Real](https://www.kaggle.com/datasets/mohammedabdeldayem/the-fake-or-real-dataset) | Mixed; `training/real` and `training/fake` only. Official test/validation remain reserved. |
| [In-The-Wild evaluation copy](https://www.kaggle.com/datasets/abdallamohamed312/in-the-wild-audio-deepfake) | Reserved; must check overlap with the release-in-the-wild training copy before evaluation. |
| [LibriSpeech](https://huggingface.co/datasets/openslr/librispeech_asr) | Real; `all` configuration, its three official training splits only. Do not also load duplicate `clean`/`other` configurations. |
| [Release In The Wild](https://www.kaggle.com/datasets/bhaveshkumars/release-in-the-wild) | Mixed; only `train/real` and `train/fake`. |
| [Human and AI-Generated Voices](https://www.kaggle.com/datasets/kambingbersayaphitam/speech-dataset-of-human-and-ai-generated-voices) | Mixed; exact `Real` and `Fake` folders. |
| [ASV 2021 PA parts 1–2](https://www.kaggle.com/datasets/abdallamohamed312/asv-2021-pa-pt12-into-real-and-fake) | Mixed; `real`/`fake`. PA includes replay attacks; it is not exclusively TTS. |
| [ASV 2021 PA part 3](https://www.kaggle.com/datasets/abdallamohamed312/asv-2021-pa-part-3) | Mixed; `real`/`fake`. These admitted files cannot also serve as an independent ASV PA test. |
| [Gender Balanced Audio Deepfake](https://www.kaggle.com/datasets/triciaestella/gender-balanced-audio-deepfake-dataset) | Training audio only, `REAL`/`FAKE`; spectrogram PNGs and test folders excluded. |
| [LJSpeech](https://www.kaggle.com/datasets/shlokparekh08/ljspeech) | Real; `wavs/`; its single speaker stays entirely in training. |

Prepare the private notebook with `python -m backend.scripts.launch_document_multisource`;
submit with `--submit`. Submission reads local credentials without putting them into
notebook source. Enable the existing `HF_TOKEN` Kaggle Secret for gated sources.
All bulk decoding and training run on Kaggle; the laptop packages code and reads reports.

The revised direct-training phase indexes source labels, then decodes audio while
loading training segments instead of scanning every waveform before the first batch.
It rejects corrupt/silent clips and clips shorter than one second, and checks decoded
waveform hashes against recordings already encountered. This is **not** a global
pretraining duplicate audit: a conflicting copy found later can reveal contamination
of an earlier segment. Independent evaluation requires a separate overlap audit.
Original audio bytes are
preserved; model-input decoding/resampling is separate. Matching speaker tuples alone
does not establish duplicate audio. Lossy near-duplicate detection is not guaranteed.

Unavailable sources are explicitly reported as pending and excluded as whole sources
from a new, pinned admitted phase; they are never silently counted as trained. The
user-authorized ready-source phase can proceed while blocked sources await a later phase.
No file-count caps are imposed on the admitted training partitions. An epoch visits each
eligible unique training recording once, using a random four-second crop (or the full
shorter recording with padding); this does not process every second of long recordings.
The target is **20 full corpus passes**, with class-weighted loss, completed-segment and
epoch checkpoints, and per-epoch real/fake coverage. An eight-hour work budget leaves
room before the nine-hour session timeout. Automatic successor scheduling for this new
experiment is not yet verified; a saved checkpoint alone does not schedule another run.

Inspect `direct_audio_index/index_report.json` and `large_training/progress.json`
in Kaggle outputs. `direct_audio_verified/index_report.json` belongs to the older
full-pre-scan mode and is not produced by the direct-training phase. Progress exists only after a
training segment completes. No 80–90% or unseen-generator performance claim is made
until independent, overlap-checked tests substantiate it.
