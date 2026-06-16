# Container deployment

`lab-ui` is the control plane. In container mode it does not spawn long-lived
model services with local subprocesses. It calls service URLs provided by
Compose instead.

## Local container smoke

From the repository root:

```bash
docker compose -f deploy/compose.dev.yml up --build lab-ui serve
```

Open `http://127.0.0.1:7860`.

Optional service profiles:

```bash
docker compose -f deploy/compose.dev.yml --profile tts up --build piper-tts
docker compose -f deploy/compose.dev.yml --profile stt up --build whisper-stt
```

`piper-tts` expects voice files under `tts-gen/models`. Prepare them first with
the existing local workflow if the mounted model is not present.

## GPU server

Use `deploy/compose.gpu.yml` on a Linux host with the NVIDIA container runtime.

```bash
docker compose -f deploy/compose.gpu.yml --profile tts --profile stt up --build
```

For CSM:

```bash
CSM_HOST_DIR=/path/to/SesameAILabs/csm \
HF_TOKEN=... \
docker compose -f deploy/compose.gpu.yml --profile s2s up --build csm-tts
```

## Runtime contract

- `LAB_RUN_MODE=container` makes `lab-ui` treat model services as externally
  managed.
- `SERVICE_SERVE_URL`, `SERVICE_TTS_URL`, `SERVICE_STT_URL`, `SERVICE_S2S_URL`,
  and `SERVICE_MELO_URL` define service endpoints.
- Model weights and generated artifacts stay outside images. Use mounted
  volumes or host directories for `models`, `outputs`, and caches.
- BentoML build files for TTS/STT now have matching `requirements.txt` files,
  so `bentoml build` no longer points at missing dependency manifests.
