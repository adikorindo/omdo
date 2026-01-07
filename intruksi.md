Suneo AI — Native Android (Kotlin)  

## Ringkasan proyek
Aplikasi mobile native yang memungkinkan pengguna membuat audio / musik menggunakan backend AI (Suno atau serupa). Aplikasi mengirim prompt ke API, menunggu hasil (atau polling task), menerima audio (URL atau base64), dan memutar audio menggunakan ExoPlayer.

Tujuan utama:
- Native UX menggunakan Kotlin + Jetpack Compose.
- Keamanan kunci API (tidak menyimpan kunci di repo).
- Stabil, offline-capable untuk playback dari cache.
- Mudah diuji via curl (terminal VSCode) & automatisasi CI.

Target pengguna: Content creators, musicians, hobbyists yang ingin generate audio dari prompt.

Success criteria (MVP):
- Pengguna dapat memasukkan prompt dan men-generate audio.
- Audio yang dihasilkan dapat dimainkan (stream atau file lokal).
- Error handling & retry (UI) bekerja.
- Aplikasi dapat di-build & run dari VS Code / Android Studio.
- Dokumentasi & curl examples tersedia untuk QA.

---

## Scope & Batasan
In scope:
- Native Kotlin app (Jetpack Compose)
- Network via Retrofit / OkHttp
- Audio playback via ExoPlayer
- Local caching (cacheDir)
- Simple polling for async tasks

Out of scope (v1):
- User auth / accounts (optional)
- In-app purchases
- Offline generation (server-side only)
- Push notifications

---

## Arsitektur singkat
- UI (Jetpack Compose) ←→ ViewModel (StateFlow) ←→ Repository ←→ ApiService (Retrofit)
- Playback: ExoPlayer streaming / file playback.
- Persistence: cacheDir untuk file audio sementara.
- CI: GitHub Actions untuk build AAB dan upload artifact.

Diagram (tekstual):
UI Compose
  ↕
ViewModel (Coroutine + StateFlow)
  ↕
AudioRepository
  ↕
Retrofit / OkHttp (API calls) → Backend AI (generate/status)  
Playback: ExoPlayer ← local file atau stream URL

---

## API contract (contoh)
Asumsi API minimal punya endpoint:
1. POST /generate  — request generate audio  
   - Request JSON: { "prompt": "text", "voice": "optional" }  
   - Response (sync): { "audio_url": "https://..." }  
   - Response (async): { "task_id": "abc123" }

2. GET /status/{taskId} — cek status task  
   - Response: { "status": "pending|processing|done|failed", "audio_url": "..." }

3. (Opsional) POST /generate-base64 — return base64 audio langsung.

Gunakan header Authorization: Bearer <API_KEY> jika diperlukan.

---

## curl examples (untuk VSCode terminal / QA)

Ganti YOUR_API_BASE dan YOUR_API_KEY sesuai environment.

1) Synchronous generate (mengembalikan audio_url langsung)
curl:
```bash
curl -s -X POST "https://YOUR_API_BASE/generate" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -d '{"prompt":"A calm ambient piano with soft pads","voice":"default"}'
```

2) Async generate (mendapat task id)
```bash
curl -s -X POST "https://YOUR_API_BASE/generate" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -d '{"prompt":"Epic cinematic synth", "async": true}'
```
Response contoh:
```json
{"task_id":"abc123"}
```

3) Poll status until done
```bash
curl -s -X GET "https://YOUR
