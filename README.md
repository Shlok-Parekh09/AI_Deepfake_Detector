<p align="center">
  <img src="assets/readme-banner.svg" alt="AI Deepfake Detector banner with a forensic grid and speech waveform" width="100%">
</p>

# AI Deepfake Detector

**Investigate suspicious speech, images, and video.** Upload a file or submit a public media URL, review the detector’s Real/Fake assessment and the evidence it sampled, then download a PDF for follow-up.

[Try the app](https://huggingface.co/spaces/Shlok0829/deepfake) · [Screenshots](#see-it-in-action) · [Quick start](#quick-start) · [Detection pipeline](#detection-pipeline) · [API](#api) · [Research and training](#research-and-training) · [Star on GitHub](https://github.com/Shlok-Parekh09/AI_Deepfake_Detector)

## See it in action

The dashboard, results, and report below come from a local run using a computer-generated speech clip. The detector labeled this clip **Real**, a false negative that illustrates why the verdict needs human review.

### 1. Start a scan

![Dashboard showing the upload and public URL controls and shortcuts for image, audio, and video analysis](assets/screenshots/dashboard.png)

### 2. Review the result

![Completed speech scan with the model verdict, audio visualization, and report download](assets/screenshots/scan-results.png)

### 3. Open the PDF report

[<img src="assets/screenshots/pdf-report.png" alt="First page of the PDF assessment exported from the completed speech scan" width="560">](assets/screenshots/pdf-report.png)


## What you can do

| Workflow | What you get |
| --- | --- |
| Analyze a file | Decoder-based routing for speech, still images, and video, with a 1 GB upload limit in the local app. |
| Check a public URL | Submit media through the dashboard or send a list of URLs to the batch API. |
| Inspect the evidence | Review speech coverage, image face results, or sampled video frames when available. Waveforms and spectrograms help navigate audio. |
| Export an assessment | Download a PDF when report generation succeeds. The audit record includes source-file hashes and model provenance. |
| Revisit a scan | Use browser history and, when configured, signed-in history sync through Firebase and Cloud Firestore. |

## Detection pipeline

![Pipeline diagram showing media intake, three modality-specific detector paths, and a reviewable assessment](assets/readme-pipeline.svg)

| Input | Detector | How the assessment is produced |
| --- | --- | --- |
| Speech | [Spectra-AASIST3][spectra] | Decodes to 16 kHz mono, applies preemphasis, and aggregates native logit margins across up to 32 distributed windows of 64,600 samples. Short windows are filled by repeating the crop. |
| Image | EfficientNet-B4 + [Community Forensics ViT-S/16][commfor] | Scores up to 16 detected faces, averages their evidence, and records disagreements. Without a detected face, the whole-image model evaluates a central crop. |
| Video | [GenD CLIP-L/14][gend] + Community Forensics ViT-S/16 | Samples up to 15 frames, aligns up to 16 faces per frame, averages face evidence within each frame, and then averages frame evidence. If the sampled frames contain no faces, the whole-image model evaluates central crops from those frames. |

The backend identifies media by its contents. Audio-only MP4 or WebM files route to speech analysis. Decoder support depends on the codec and runtime, and browser playback can support fewer formats than the backend. See the [decoder reference](docs/MEDIA_SUPPORT.md#decoding).

## Quick start

Clone the repository and run the following commands from its root. The browser interface uses Node.js and npm. For local inference, you also need Python, FFmpeg/FFprobe for broad media support, and compatible model checkpoints.

```bash
git clone https://github.com/Shlok-Parekh09/AI_Deepfake_Detector.git
cd AI_Deepfake_Detector
npm ci --prefix frontend
npm run dev
```

Open the local address printed by Vite. To configure the UI, copy [frontend/.env.example](frontend/.env.example) to `frontend/.env.local`. The dashboard currently sends scans to the hosted API configured in the [dashboard source](frontend/src/app/pages/Dashboard.tsx). Use the local API directly with the curl example below. The Firebase variables configure account features. Restart Vite after changing the file.

### Run the API locally

Create and activate a Python virtual environment. Install matching PyTorch and torchvision builds for your platform before installing the remaining runtime dependencies. The Dockerfile uses Python 3.10 and CPU builds. Start FastAPI from the repository root.

```bash
python -m venv .venv
# PowerShell activation: .venv\Scripts\Activate.ps1
# macOS/Linux activation: source .venv/bin/activate
# Install matching torch and torchvision builds first.
python -m pip install -r backend/requirements-space.txt
python -m uvicorn backend.main:app --host 127.0.0.1 --port 8000
```

Open the interactive API reference at `http://localhost:8000/docs`. Check `/api/v1/model/status` before running an inference request.

| Checkpoint | Configuration |
| --- | --- |
| Speech | Place weights at `model_weights/audio/spectra_aasist3/model.safetensors` or set `DEEPFAKE_AUDIO_CHECKPOINT`. |
| Video faces | Place weights at `model_weights/video/gend_clip_l14/model.safetensors` or set `DEEPFAKE_VIDEO_CHECKPOINT`. |
| Image faces | Supply the compatible EfficientNet-B4 checkpoint through the local weight registry or `DEEPFAKE_VISION_CHECKPOINT`. |
| Whole-image fallback | Supply the pinned Community Forensics checkpoint using the path specified by the [model loader](backend/models/whole_image.py). |

Checkpoint files are excluded from Git. The hosted backend uses pinned copies from a private model repository. See the [checkpoint registry](backend/models/weight_registry.py), [inference loader](backend/inference/predictor.py), and [Dockerfile](Dockerfile) for weight discovery and deployment details.

## API

All paths below begin with `/api/v1`.

| Method | Path | Input or purpose |
| --- | --- | --- |
| POST | `/detect` | Multipart upload with a `file` field |
| POST | `/detect/url` | JSON object with a `url` string |
| POST | `/detect/batch` | JSON object with a `urls` array |
| GET | `/health` | Service health |
| GET | `/model/status` | Model runtime status |
| GET | `/media/capabilities` | Decoder availability and candidate formats |

```bash
curl -F "file=@sample.wav" http://localhost:8000/api/v1/detect
```

Use `curl.exe` in Windows PowerShell if `curl` resolves to a PowerShell alias. The [response schema](backend/api/routes.py) describes the verdict, analysis scope, and optional report fields.

## Interpretation and limits

- Treat a verdict as one piece of evidence in a review. Scores are uncalibrated, and performance can change with generators, codecs, recording conditions, and edits.
- Video assessment samples frames. It can miss brief changes and does not assess the soundtrack. Submit extracted speech separately for an audio assessment.
- Whole-image inference evaluates central crops. Changes outside those crops can be missed.
- Speech assessment requires at least one second of non-silent audio. The coverage report shows which windows were processed, and short inserted segments can fall between them.
- For sensitive media, review the app’s privacy information before uploading. Saved scans may include filenames, hashes, previews, assessment metadata, and PDFs.

## Research and training

| Resource | What it covers |
| --- | --- |
| [Research notes](docs/RESEARCH_NOTES.md) | Detector revisions, checkpoint provenance, dataset admission, and experiment history |
| [Audio training protocol](backend/training/AUDIO_TRAINING.md) | Training and evaluation procedures |
| [Native Kaggle source registry](backend/training/kaggle_native_sources.json) | Dataset inputs for native waveform training |
| [Vision training log](docs/training/vision_training_log.txt) | Recorded vision training history |
| [Evaluation code](backend/evaluation/) | Metrics and confusion matrix utilities |
| [Local layout](docs/LOCAL_LAYOUT.md) · [Frontend checks](docs/FRONTEND_CHECKS.md) | Repository structure and front-end verification |

When filing a bug, include the media type, codec if known, the endpoint or dashboard action, and the error. Share a reproducible sample only when you have permission. See the model cards for the terms that apply to the upstream weights.

If this project helps your work, **star the repository** to support it.

[spectra]: https://huggingface.co/lab260/Spectra-AASIST3
[gend]: https://huggingface.co/yermandy/GenD_CLIP_L_14
[commfor]: https://huggingface.co/OwensLab/commfor-model-384
