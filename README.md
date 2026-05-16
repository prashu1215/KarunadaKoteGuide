# ಕರುನಾಡ ಕೋಟೆ | Karunada-Kote Guide
### MindMatrix VTU Internship Program – Project Title 57
### Android App Development using GenAI – Karnataka Pride

---

## 📱 Project Overview

**Karunada-Kote Guide** is a "Virtual Historian" Android app that brings Karnataka's magnificent forts (Kotes) to life. As users walk through a fort, the app uses location-aware maps to tell the history of each gate, temple, and landmark in both Kannada and English.

---

## ✅ Features Implemented

| Feature | Status |
|---|---|
| Fort Selection Screen (Chitradurga, Bidar, Raichur) | ✅ |
| Google Maps with Historic Parchment Style | ✅ |
| Landmark Markers (Red=Unvisited, Green=Visited, Orange=Challenge) | ✅ |
| History Audio Narration (Background playback even when screen locked) | ✅ |
| Kannada / English Language Toggle | ✅ |
| Photo Challenge System | ✅ |
| Progress Tracking (visited landmarks) | ✅ |
| Historic "Parchment & Royal" UI Theme | ✅ |

---

## 🛠 Setup Instructions

### Step 1: Open Project in Android Studio
1. Open Android Studio (Hedgehog 2023.1.1 or newer)
2. File → Open → Select the `KarunadaKoteGuide` folder
3. Wait for Gradle sync to complete

### Step 2: Add Google Maps API Key
1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Enable **Maps SDK for Android**
3. Create an API Key
4. In `app/build.gradle`, replace:
   ```
   manifestPlaceholders = [mapsApiKey: "YOUR_GOOGLE_MAPS_API_KEY"]
   ```
   with your actual API key.

### Step 3: Add Audio Files (Optional)
- Place `.mp3` narration files in `app/src/main/res/raw/`
- In `FortRepository.kt`, update `audioResId = R.raw.your_audio_file`
- Example: `audioResId = R.raw.onake_obavva_story`

### Step 4: Run the App
- Connect an Android device (API 24+) or use an emulator
- Click **Run** ▶ in Android Studio

---

## 📁 Project Structure

```
app/src/main/
├── java/com/karunadakote/guide/
│   ├── activities/
│   │   ├── SplashActivity.kt          ← Splash screen
│   │   ├── MainActivity.kt            ← Home screen
│   │   ├── FortSelectionActivity.kt   ← Choose fort
│   │   ├── FortMapActivity.kt         ← Google Map + landmarks
│   │   ├── LandmarkDetailActivity.kt  ← History + audio player
│   │   └── PhotoChallengeActivity.kt  ← Camera challenge
│   ├── adapters/
│   │   └── FortAdapter.kt             ← RecyclerView adapter
│   ├── models/
│   │   └── Models.kt                  ← Fort, Landmark, Progress
│   └── utils/
│       ├── AudioService.kt            ← Background audio service
│       ├── FortRepository.kt          ← Fort data (add more forts here!)
│       └── ProgressManager.kt         ← SharedPreferences tracker
├── res/
│   ├── layout/                        ← All XML layouts
│   ├── raw/map_style_historic.json    ← Parchment map style
│   ├── values/colors.xml              ← Fort color palette
│   └── drawable/                      ← Icons and placeholders
└── AndroidManifest.xml
```

---

## 🏰 Adding More Forts

Edit `FortRepository.kt` and add a new `Fort(...)` object:

```kotlin
Fort(
    id = "belavadi",
    name = "Belavadi Fort",
    nameKannada = "ಬೆಳವಾಡಿ ಕೋಟೆ",
    district = "Hassan",
    // ... add landmarks
)
```

---

## 🎵 Adding Real Audio Narrations

1. Record or generate MP3 audio in Kannada/English
2. Place in `res/raw/landmark_audio.mp3`
3. Update the landmark: `audioResId = R.raw.landmark_audio`

---

## 🏆 Success Criteria (as per project spec)

- ✅ Audio continues playing even when screen is locked (Foreground Service)
- ✅ Map accurately shows user position relative to fort landmarks (GPS + Google Maps)
- ✅ UI feels "Historic" (Parchment textures, Royal gold color scheme, Serif fonts)

---

## 📱 Screenshots Flow

```
Splash → Fort Selection → Fort Map (Google Maps) → Landmark Detail (Audio) → Photo Challenge
```

---

## 🔧 Tech Stack

- **Language**: Kotlin
- **Min SDK**: 24 (Android 7.0)
- **Maps**: Google Maps SDK for Android
- **Audio**: MediaPlayer + Foreground Service
- **UI**: Material Components + ConstraintLayout
- **Storage**: SharedPreferences (progress tracking)
- **Camera**: CameraIntent + FileProvider

---

*Built for MindMatrix VTU Internship Program – Karnataka Pride* 🏰
