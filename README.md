<p align="center">
  <img src="assets/readme-banner.svg" alt="AI Deepfake Detector banner with a forensic grid and speech waveform" width="100%">
</p>

# AI Deepfake Detector

**Investigate suspicious speech, images, and video.** Upload a file or submit a public media URL, review the detector’s Real/Fake assessment and the evidence it sampled, then download a PDF audit report for follow-up.

[Try the app](https://huggingface.co/spaces/Shlok0829/deepfake) · [Screenshots](#see-it-in-action) · [Capabilities](#what-you-can-do) · [Detection pipeline](#detection-pipeline) · [Tech stack](#architecture--tech-stack) · [Quick start](#quick-start) · [API](#api) · [Research and training](#research-and-training) · [Roadmap](#roadmap) · [License](#license) · [Star on GitHub](https://github.com/Shlok-Parekh09/AI_Deepfake_Detector)

---

## Overview

Most open-source deepfake detectors are single-modality research scripts that break on real-world codecs, while commercial tools are opaque, cloud-only black boxes that force investigators to upload sensitive media to paid third-party servers.

**AI Deepfake Detector** bridges that gap with a transparent, self-hostable forensic workflow across **speech, still images, and video**:
- **Content-based routing:** Inspects media streams rather than trusting file extensions (for example, audio-only `.mp4` or `.webm` files route automatically to speech forensics).
- **Evidence-first review:** Surfaces waveforms, spectrograms, face-level disagreements, and sampled video frames alongside every verdict so a human reviewer can verify what the models actually saw.
- **Audit-ready exports:** Generates downloadable PDF reports containing source-file hashes, analysis scope, and model provenance.

---

## See it in action

The dashboard, results, and report below come from a local run using a computer-generated speech clip. The detector labeled this clip **Real**, a false negative that illustrates why the verdict needs human review.

### 1. Start a scan

![Dashboard showing the upload and public URL controls and shortcuts for image, audio, and video analysis](assets/screenshots/dashboard.png)

### 2. Review the result

![Completed speech scan with the model verdict, audio visualization, and report download](assets/screenshots/scan-results.png)

### 3. Open the PDF report

[<img src="assets/screenshots/pdf-report.png" alt="First page of the PDF assessment exported from the completed speech scan" width="560">](assets/screenshots/pdf-report.png)

---

## What you can do

| Workflow | What you get |
| --- | --- |
| **Analyze a file** | Decoder-based routing for speech, still images, and video, with a 1 GB upload limit in the local app. |
| **Check a public URL** | Submit media through the dashboard or send a list of URLs to the batch API (`/api/v1/detect/batch`). |
| **Inspect the evidence** | Review speech coverage windows, image face results and disagreements, or sampled video frames when available. Waveforms and spectrograms help navigate audio. |
| **Export an assessment** | Download a PDF when report generation succeeds. The audit record includes source-file hashes and model provenance. |
| **Revisit a scan** | Use browser history and, when configured, signed-in history sync through Firebase and Cloud Firestore. |

---

## Detection pipeline

![Pipeline diagram showing media intake, three modality-specific detector paths, and a reviewable assessment](assets/readme-pipeline.svg)

| Input | Detector | How the assessment is produced |
| --- | --- | --- |
| **Speech** | [Spectra-AASIST3][spectra] | Decodes to 16 kHz mono, applies preemphasis, and aggregates native logit margins across up to 32 distributed windows of 64,600 samples. Short windows are filled by repeating the crop. |
| **Image** | EfficientNet-B4 + [Community Forensics ViT-S/16][commfor] | Scores up to 16 detected faces, averages their evidence, and records disagreements. Without a detected face, the whole-image model evaluates a central crop. |
| **Video** | [GenD CLIP-L/14][gend] + Community Forensics ViT-S/16 | Samples up to 15 frames, aligns up to 16 faces per frame, averages face evidence within each frame, and then averages frame evidence. If the sampled frames contain no faces, the whole-image model evaluates central crops from those frames. |

### Media routing & decoder notes
- The backend identifies media by its **contents**, not just its file extension. Audio-only MP4 or WebM files route directly to speech analysis.
- Decoder support depends on the codec and runtime (FFmpeg/FFprobe), and browser playback can support fewer formats than the backend.
- See the [decoder reference](docs/MEDIA_SUPPORT.md#decoding) for supported containers, codecs, and fallback behavior.

---

## Architecture & tech stack

| Layer | Technologies | Role |
| --- | --- | --- |
| **Frontend** | React, TypeScript, Vite | Interactive upload/URL dashboard, audio waveform & spectrogram viewer, scan history, and PDF report download. |
| **Backend API** | Python 3.10+, FastAPI, Uvicorn | Multipart file intake, URL/batch fetching, content-based routing, inference orchestration, and PDF report generation. |
| **AI & Forensics** | PyTorch, Torchvision, Spectra-AASIST3, GenD CLIP-L/14, EfficientNet-B4, Community Forensics ViT-S/16 | Modality-specific deepfake detection, face alignment, windowing, and whole-image fallback inference. |
| **Media Processing** | FFmpeg, FFprobe | Broad container/codec decoding, frame sampling, and 16 kHz mono audio extraction. |
| **Persistence & Auth** | Browser Storage, Firebase, Cloud Firestore (optional) | Local scan history and optional signed-in cross-device sync. |
| **Deployment** | Docker, Hugging Face Spaces | Containerized CPU/GPU inference deployment. |

---

## Quick start

### Prerequisites
- **Frontend:** Node.js and `npm`
- **Backend / Local Inference:** Python 3.10+, `pip`, FFmpeg/FFprobe (on your `PATH`), and compatible model checkpoints

### 1. Run the frontend

Clone the repository and start the Vite development server from the repository root:

```bash
git clone [https://github.com/Shlok-Parekh09/AI_Deepfake_Detector.git](https://github.com/Shlok-Parekh09/AI_Deepfake_Detector.git)
cd AI_Deepfake_Detector
npm ci --prefix frontend
npm run dev
```

Open the local address printed by Vite. To configure the UI, copy [frontend/.env.example](frontend/.env.example) to `frontend/.env.local`.
- The dashboard currently sends scans to the hosted API configured in the [dashboard source](frontend/src/app/pages/Dashboard.tsx). To test your local backend directly, use the `curl` examples in the [API](#api) section below.
- Firebase variables in `.env.local` enable optional account and history-sync features. Restart Vite after editing `.env.local`.

### 2. Run the API locally

Create and activate a Python virtual environment. Install matching `torch` and `torchvision` builds for your platform (CPU or CUDA) before installing the remaining runtime dependencies. The `Dockerfile` uses Python 3.10 and CPU builds. Start FastAPI from the repository root:

```bash
python -m venv .venv
# PowerShell activation: .venv\Scripts\Activate.ps1
# macOS/Linux activation: source .venv/bin/activate

# Install matching torch and torchvision builds for your platform first.
python -m pip install -r backend/requirements-space.txt
python -m uvicorn backend.main:app --host 127.0.0.1 --port 8000
```

Open the interactive OpenAPI/Swagger docs at `http://localhost:8000/docs`, and check `/api/v1/model/status` before running an inference request.

### 3. Configure model checkpoints

| Checkpoint | Default Path / Environment Variable |
| --- | --- |
| **Speech** | Place weights at `model_weights/audio/spectra_aasist3/model.safetensors` or set `DEEPFAKE_AUDIO_CHECKPOINT`. |
| **Video faces** | Place weights at `model_weights/video/gend_clip_l14/model.safetensors` or set `DEEPFAKE_VIDEO_CHECKPOINT`. |
| **Image faces** | Supply the compatible EfficientNet-B4 checkpoint through the local weight registry or `DEEPFAKE_VISION_CHECKPOINT`. |
| **Whole-image fallback** | Supply the pinned Community Forensics checkpoint using the path specified by the [model loader](backend/models/whole_image.py). |

Checkpoint files are excluded from Git. For self-hosting, download the public upstream weights from [Spectra-AASIST3][spectra], [GenD CLIP-L/14][gend], and [Community Forensics ViT-S/16][commfor] (the hosted backend pulls pinned copies from a private mirror for uptime). See the [checkpoint registry](backend/models/weight_registry.py), [inference loader](backend/inference/predictor.py), and [Dockerfile](Dockerfile) for weight discovery and deployment details.

---

## API

All endpoints below are prefixed with `/api/v1`.

| Method | Path | Input or purpose |
| --- | --- | --- |
| `POST` | `/detect` | Multipart upload with a `file` field |
| `POST` | `/detect/url` | JSON object with a `url` string |
| `POST` | `/detect/batch` | JSON object with a `urls` array |
| `GET` | `/health` | Service health check |
| `GET` | `/model/status` | Loaded model runtime status |
| `GET` | `/media/capabilities` | Decoder availability and candidate formats |

### Example requests

**Analyze a local file:**
```bash
curl -F "file=@sample.wav" http://localhost:8000/api/v1/detect
```

**Analyze a public media URL:**
```bash
curl -X POST http://localhost:8000/api/v1/detect/url \
  -H "Content-Type: application/json" \
  -d '{"url": "[https://example.com/media/sample.mp4](https://example.com/media/sample.mp4)"}'
```

**Batch-analyze multiple URLs:**
```bash
curl -X POST http://localhost:8000/api/v1/detect/batch \
  -H "Content-Type: application/json" \
  -d '{"urls": ["[https://example.com/a.jpg](https://example.com/a.jpg)", "[https://example.com/b.wav](https://example.com/b.wav)"]}'
```

**Check runtime & decoder status:**
```bash
curl http://localhost:8000/api/v1/model/status
curl http://localhost:8000/api/v1/media/capabilities
```

> **Windows PowerShell note:** Use `curl.exe` if `curl` resolves to PowerShell's `Invoke-WebRequest` alias. See the [response schema](backend/api/routes.py) for the full verdict payload, analysis scope, and optional report fields.

---

## Interpretation and limits

- **Human review required:** Treat a verdict as one piece of evidence in an investigation. Scores are uncalibrated, and performance can shift with new generators, codecs, recording conditions, and post-processing edits.
- **Video soundtrack separation:** Video assessment samples visual frames only—it can miss brief edits and does **not** assess the soundtrack. Extract and submit the speech track separately for audio analysis.
- **Whole-image crop scope:** When no faces are detected, whole-image inference evaluates central crops. Manipulations outside those crops can be missed.
- **Speech coverage:** Speech assessment requires at least one second of non-silent audio. The coverage report shows which windows were processed; short spliced segments can fall between sampled windows.
- **Privacy:** For sensitive media, review the app’s privacy behavior before uploading. Saved scans may include filenames, hashes, previews, assessment metadata, and generated PDFs.

---

## Research and training

| Resource | What it covers |
| --- | --- |
| [Research notes](docs/RESEARCH_NOTES.md) | Detector revisions, checkpoint provenance, dataset admission, and experiment history |
| [Audio training protocol](backend/training/AUDIO_TRAINING.md) | Training and evaluation procedures |
| [Native Kaggle source registry](backend/training/kaggle_native_sources.json) | Dataset inputs for native waveform training |
| [Vision training log](docs/training/vision_training_log.txt) | Recorded vision training history |
| [Evaluation code](backend/evaluation/) | Metrics and confusion matrix utilities |
| [Local layout](docs/LOCAL_LAYOUT.md) · [Frontend checks](docs/FRONTEND_CHECKS.md) | Repository structure and front-end verification |

---

## Roadmap

- [ ] **Joint audio-visual video analysis:** Demux video soundtracks with FFmpeg and run `Spectra-AASIST3` alongside `GenD CLIP-L/14` frame analysis.
- [ ] **Score calibration & regression suite:** Add temperature/Platt scaling and automated codec-compression benchmarks to reduce synthetic-speech false negatives.
- [ ] **Tiled whole-image inference:** Replace central-crop fallback with multi-crop/tiled evaluation so off-center edits are not missed.
- [ ] **Local-first UI toggle:** Route the Vite frontend to a local FastAPI backend via `.env.local` out of the box.

---

## Contributing

Contributions are welcome—especially around decoder edge cases, evaluation datasets, calibration benchmarks, and frontend accessibility.

When filing a bug report, please include:
1. The media type and codec (if known)
2. The API endpoint or dashboard action
3. The full error message or unexpected output

Share a reproducible media sample only when you have permission to do so.

---

## License

This project's source code is licensed under the [MIT License](./LICENSE). Upstream model weights remain subject to their respective model cards and licenses:
- [Spectra-AASIST3][spectra]
- [GenD CLIP-L/14][gend]
- [Community Forensics ViT-S/16][commfor]

If this project helps your work, **star the repository** to support it.

[spectra]: https://huggingface.co/lab260/Spectra-AASIST3
[gend]: https://huggingface.co/yermandy/GenD_CLIP_L_14
[commfor]: https://huggingface.co/OwensLab/commfor-model-384
