# RR RDX AI — Android starter prototype

A Flutter starter app for the RR RDX AI Creator Studio.

## Included
- Black & red cinematic home screen
- Six tool cards: Photo, Video, Image Generator, Chatbot, Poster/Logo, Voice
- Navigation to each tool
- Prompt text fields and prototype responses
- No paid API required to run this UI prototype

## Run
1. Install Flutter SDK and Android Studio.
2. In a terminal, open this project folder.
3. Run `flutter pub get`
4. Run `flutter run` with an Android device/emulator connected.
5. To build an APK: `flutter build apk --release`

## Important
This is a working UI prototype, not a connected AI service yet.
The buttons demonstrate the flow and collect prompts locally in the current screen.
Real image/video generation, chatbot responses, voice synthesis, media picking,
accounts, cloud storage and payments require backend/API integration.

## Low-budget architecture for the next phase
- Flutter Android app
- Firebase Authentication + Firestore + Storage (start on free quotas; monitor usage)
- A small backend (Cloud Functions or your own server) to keep API keys secret
- AI provider APIs selected by cost, output quality and commercial-use terms
- FFmpeg for video processing

Never put private AI API keys directly inside the Android app.