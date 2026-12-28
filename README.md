# SIFAT AI — Native Android (Kotlin + Jetpack Compose)

A clean MVVM personal AI assistant supporting Bengali (বাংলা) and English with secure Gemini backend integration, voice input/output, and confirmation-gated Android phone actions.

## Security Architecture
- **No hardcoded API keys**: Gemini API calls run on your secure backend server (`BACKEND_BASE_URL` configured via `local.properties` / `BuildConfig`). Never place `GEMINI_API_KEY` inside APK source files.
- **Minimal permissions**: Requests `RECORD_AUDIO` only when tapping the mic, and `READ_CONTACTS` only when matching names for calls/messages. Never requests `CALL_PHONE` or `SEND_SMS`.
- **Confirmation-first intents**: Uses `Intent.ACTION_DIAL`, `Intent.ACTION_SENDTO`, and `https://wa.me/...` links after showing an explicit review dialog. Never dials or sends messages silently.
- **No background recording**: Voice input is strictly single-turn and user-initiated via the in-app orb or the Quick Settings tile.

## Running in Android Studio
1. Extract this ZIP archive and open the folder in Android Studio Ladybug (or newer).
2. Add your deployed backend URL to `local.properties`:
   ```properties
   SIFAT_BACKEND_URL=https://your-backend-server.example.com
   ```
3. Sync Gradle and run on an Android 8.0+ (API 26+) device or emulator with Google Speech Services installed.
4. Swipe down the notification shade, tap Edit, and drag the **SIFAT AI** tile into Quick Settings for one-tap voice activation.
