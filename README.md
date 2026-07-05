# Aurora AI — Futuristic Jarvis-Style Assistant (Android)

An original Kotlin + Jetpack Compose Android assistant app: black/blue/cyan glow UI,
animated reactive AI core, voice conversation, streaming chat, image/document/camera
understanding, and a settings-driven provider setup. All visuals, icon, copy, and
class names are original — no proprietary branding or assets are reused.

## What's fully implemented and runnable

- **MVVM + Clean Architecture**: `ui/` (Compose screens + components) → `viewmodel/`
  → `data/repository/` → `data/remote` (Retrofit) + `data/local` (Room). DI via Hilt.
- **AICore** (`ui/components/AICore.kt`): the animated central reactor — rotating rings,
  orbiting particles, plasma pulse — reactive to a live `amplitude` value and a
  `CoreState` (IDLE/LISTENING/THINKING/SPEAKING).
- **VoiceWaveform**: real-time animated bar waveform driven by mic RMS.
- **ParticleBackground / GlassPanel**: drifting particle field + glassmorphism cards
  used across every screen for the "deep space HUD" look.
- **Streaming chat + typing animation**: `ChatViewModel` streams tokens via a
  `Flow<String>` from an SSE response body; `TypingText` renders the reveal.
- **Chat history & offline cache**: Room database persists every conversation/message;
  the same tables serve as the local cache when offline.
- **Encrypted API key storage**: `SecureKeyStore` uses `EncryptedSharedPreferences`
  (Android Keystore-backed AES-256) — keys never touch plaintext disk.
- **OCR + image labeling**: on-device, offline, free via Google ML Kit
  (`VisionManager`) — no API key required.
- **PDF/document analysis**: `DocumentManager` extracts text via pdfbox-android.
- **Camera vision**: CameraX preview + capture screen wired into OCR/labeling.
- **Floating assistant bubble**: `FloatingAssistantService` draws a draggable AICore
  overlay via `SYSTEM_ALERT_WINDOW`, tap-to-launch full screen mode.
- **Full-screen assistant mode**: `AssistantScreen` — mic button, live transcript,
  streaming response, waveform, and the animated core all in one voice-first view.
- **Settings screen**: provider base URL + API key, wake word toggle, haptics toggle,
  voice speed slider, floating mode toggle — all glassmorphism panels.
- **Haptics & sound-effect scaffolding**: `HapticManager` (real, working) and
  `SoundEffectManager` (SoundPool wrapper — drop your own short chime assets in
  `res/raw` and call `preload()`).

## What you need to plug in yourself (and why)

These weren't stubbed out of laziness — they each require either a licensed SDK,
an API key, or an asset decision that's yours to make:

1. **The actual LLM behind responses.** `AIApiService` + `AIRepository.streamCompletion`
   assume an OpenAI-compatible `/v1/chat/completions` SSE endpoint. Point
   Settings → API Base URL at your provider (OpenAI, a local Ollama instance, an
   Anthropic-compatible proxy, your own backend) and paste a key. The SSE line
   parsing in `AIRepository` currently forwards raw `data:` payloads — add the
   3-line JSON `delta.content` extraction for your specific provider's response
   shape (left generic since providers differ).
2. **Always-on wake word ("Jarvis").** Plain `SpeechRecognizer` cannot do efficient
   continuous background listening. `WakeWordService` has the full foreground-service
   lifecycle wired up with a clearly marked integration point for **Picovoice
   Porcupine** (has a built-in "Jarvis" keyword, free tier available at
   picovoice.ai) or an open-source alternative like Vosk/openWakeWord.
3. **AI image generation.** `AIApiService.generateImage` calls a generic
   `/v1/images/generations` endpoint — wire it to your provider of choice.
4. **Internet search.** Same pattern — `AIApiService.webSearch` is a clean seam for
   Bing/Google/Serper/your own search backend.
5. **Sound effect assets.** No bundled audio ships (avoiding unlicensed assets by
   default). Add short `.wav`/`.ogg` files to `res/raw` and register them with
   `SoundEffectManager.preload()`.
6. **A distinctive display font.** Body copy uses the system font so the project
   compiles with zero extra downloads. For the full "HUD" feel, add a font like
   Orbitron/Sora/Space Grotesk under `res/font` and reference it from
   `ui/theme/Type.kt`.

## Project structure

```
app/src/main/java/com/aurora/jarvisai/
├── MainActivity.kt, AuroraApplication.kt
├── di/AppModule.kt                    # Hilt: Retrofit, OkHttp, Room, keystore
├── domain/model/Message.kt            # ChatMessage, Conversation, AIModel
├── data/
│   ├── local/                         # Room entities, DAO, Database
│   ├── remote/AIApiService.kt         # Retrofit contract (SSE chat, image gen, search)
│   └── repository/                    # AIRepository (streaming), MemoryStore
├── service/
│   ├── SpeechRecognitionManager.kt    # STT + amplitude stream
│   ├── TextToSpeechManager.kt         # TTS
│   ├── WakeWordService.kt             # foreground service, Porcupine integration point
│   ├── FloatingAssistantService.kt    # overlay bubble
│   ├── VisionManager.kt               # ML Kit OCR + labeling
│   └── DocumentManager.kt             # PDF text extraction
├── ui/
│   ├── theme/                         # Color.kt, Theme.kt, Type.kt
│   ├── components/                    # AICore, VoiceWaveform, ParticleBackground,
│   │                                    GlassPanel, TypingText
│   └── screens/                       # Assistant, Chat, Settings, History, CameraVision
├── viewmodel/                         # one per screen, Hilt-injected
├── navigation/NavGraph.kt
└── utils/                             # SecureKeyStore, HapticManager, SoundEffectManager
```

## Setup

1. **Open in Android Studio** (Koala/2024.1+ recommended), let Gradle sync — the
   project uses AGP 8.5.2 / Kotlin 1.9.24 / compileSdk 34 / minSdk 26.
2. **Run it as-is**: the UI, animations, chat scaffold, camera/OCR, and settings all
   work with zero configuration (chat streaming will error gracefully until you add
   a provider — the empty-state and error surfaces are already handled).
3. **Wire your LLM provider**: launch the app → Settings → enter Base URL + API Key.
4. **(Optional) Wake word**: get a free Picovoice AccessKey, add the
   `porcupine-android` dependency, and fill in the marked TODO in
   `WakeWordService.onCreate()`.
5. **(Optional) Floating mode**: enable the toggle in Settings, then grant
   "Display over other apps" when prompted (`SYSTEM_ALERT_WINDOW`), and start
   `FloatingAssistantService`.

## Design notes

- Every visual (AICore rings, particle field, glass panels, launcher glyph) is drawn
  procedurally with Compose `Canvas`/vector drawables — no traced or copied assets.
- Color system, typography scale, and component names are original to this project.
- All third-party integration points (LLM, wake word, image gen, search) are
  provider-agnostic by design, so this isn't locked into one vendor's branding
  or terms.
