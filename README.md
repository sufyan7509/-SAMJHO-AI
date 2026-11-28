# SAMJHO AI — Android starter

A Kotlin + Jetpack Compose Android starter for SAMJHO AI.

## Included
- Premium dark blue/purple Compose UI
- Google sign-in using Firebase Authentication + Android Credential Manager
- Image selection from the phone gallery
- Chat UI with Urdu/English language preference
- Authenticated Firebase Callable Function client
- Secure Node.js Cloud Function that calls Gemini using a server-side secret
- GitHub Actions workflow to build a debug APK

## Important
This is a starter project, not a production-ready release. Firebase configuration and deployment are required before sign-in or AI chat can work. The source has not been built in this environment.

## 1. Create Firebase project
1. Open https://console.firebase.google.com/ and create a project named `SAMJHO AI`.
2. Add an Android app with package name `com.samjho.ai`.
3. Download `google-services.json` and place it in `app/google-services.json`.
4. In Firebase Console → Authentication → Sign-in method, enable Google.
5. Add your app SHA-1/SHA-256 fingerprints in Firebase project settings. For the first GitHub build, configure a signing key locally or add the final release fingerprints later.
6. Create a Firestore database if you later want cloud-synced chat history. This starter keeps chat messages in app memory for the first MVP.

Firebase setup guide: https://firebase.google.com/docs/android/setup
Google sign-in guide: https://firebase.google.com/docs/auth/android/google-signin

## 2. Set up the AI backend
The backend is in `functions/`.

From a computer or a cloud terminal (GitHub Codespaces works):
```bash
cd functions
npm install
```

Create a Gemini API key in Google AI Studio. Then configure it as a Firebase secret:
```bash
firebase functions:secrets:set GEMINI_API_KEY
```
Paste the key when prompted. Do not put the key in Android source code or GitHub commits.

Deploy:
```bash
firebase deploy --only functions
```

The function uses `GEMINI_MODEL` if set; otherwise it defaults to `gemini-2.5-flash`. Change the model in `functions/index.js` if your account uses a different supported model.

## 3. Build from Android phone with GitHub
1. Create a new empty GitHub repository named `SAMJHO-AI`.
2. Upload all files and folders from this ZIP (not the ZIP itself) into the repository. On Android, GitHub's website supports **Add file → Upload files**; for many files, extracting the ZIP first with a file manager is easier.
3. Add the repository workflow from `.github/workflows/android.yml` (it is included).
4. Open the repository → **Actions** → **Build SAMJHO Android APK**.
5. Wait for the workflow to finish. Open the successful run and download the `samjho-debug-apk` artifact.
6. Extract the artifact ZIP and install `app-debug.apk` on your Android phone. Allow installation from that source if Android asks.

The workflow uses a cloud Gradle installation and Android SDK, so you do not need a PC.

## 4. First run
- Sign in with Google after Firebase setup.
- Chat requires the deployed `askSamjho` Firebase Callable Function.
- The image picker currently selects an image and shows its filename. Image understanding upload is the next implementation step; do not assume selected images have been sent to AI yet.

## Project package
`com.samjho.ai`

## Suggested next milestones
1. Add persistent Firestore conversation history.
2. Send selected images securely to the backend for vision understanding.
3. Add Urdu voice input and text-to-speech.
4. Add App Check, rate limits, abuse protection and privacy controls before public launch.
