<div align="center">

# 👁️ TRINETRA

### Voice-First AI Assistive Companion for Visually Impaired Individuals

**Empowering independence through Artificial Intelligence, Voice Assistance and Smart Accessibility.**

<p>
  <img src="https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" />
  <img src="https://img.shields.io/badge/Language-Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" />
  <img src="https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white" />
  <img src="https://img.shields.io/badge/AI-Gemini%20AI-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" />
  <img src="https://img.shields.io/badge/Backend-Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" />
</p>

<p>
  <b>See Beyond Vision. Experience Independence.</b>
</p>

</div>

---

# 📌 About the Project

**Trinetra** is an AI-powered Android assistive application developed to improve the independence, mobility and everyday accessibility of visually impaired individuals.

The application combines Artificial Intelligence, computer vision, voice interaction, GPS navigation and cloud-based services into a unified accessibility platform.

Instead of depending entirely on visual interactions, users can communicate with the application through natural voice commands and receive spoken responses.

Trinetra helps users understand their surroundings, recognize objects, read printed documents and medicine labels, navigate unfamiliar locations, manage medication schedules, access public transportation and request emergency assistance.

Our goal is to make everyday activities more accessible through an intelligent, voice-first mobile experience.

---

# 🎯 Problem Statement

Visually impaired individuals face several challenges in performing everyday activities independently.

Some of the major challenges include:

- Identifying objects and obstacles in unfamiliar surroundings.
- Reading printed documents, medicine labels and prescriptions.
- Understanding their current location and navigating unfamiliar places.
- Managing medication schedules and remembering medicine timings.
- Accessing public transportation and booking bus seats.
- Contacting emergency services and sharing their current location.

Existing solutions often address these challenges individually.

**Trinetra aims to bring multiple assistive capabilities together into a single intelligent, voice-controlled Android application.**

---

# 🚀 Key Features

## 1. 👁️ AI-Powered Live Vision

Helps users understand their surroundings through the smartphone camera.

- Real-time object detection.
- Obstacle awareness.
- AI-powered surroundings description.
- Camera-based visual understanding.
- Text recognition using OCR.
- Voice-based descriptions of detected objects and surroundings.

**Technologies:** CameraX, ML Kit, Gemini AI.

## 2. 📖 Smart OCR and Text Recognition

Enables visually impaired users to read printed information.

- Scans printed documents.
- Recognizes text from captured images.
- Reads medicine labels and prescriptions.
- Converts recognized text into speech.
- Uses AI assistance to interpret extracted information.

**Technologies:** ML Kit Text Recognition, Gemini AI, Android Text-to-Speech.

## 3. 🏥 Healthcare and Medicine Assistant

Provides voice-assisted healthcare-related functionality.

- Scan medicine labels and prescriptions.
- Read medicine information aloud.
- Schedule medicine reminders.
- Support daily, twice-daily and weekly reminders.
- Receive notifications for scheduled medicines.
- Discover nearby hospitals.

**Technologies:** Gemini AI, Firebase, Android Alarm and Notification APIs, GPS.

*Note: Medicine information is provided for accessibility purposes and should not replace professional medical advice.*

## 4. 📍 GPS-Based Smart Navigation

Helps users understand their location and discover nearby places.

- Voice-based current location updates.
- Spoken location information.
- GPS-based location tracking.
- Route guidance.
- Nearby place discovery.
- Location-based accessibility assistance.

**Technologies:** Google Play Services Location.

## 5. 🚌 Smart Bus Booking

Provides public transportation assistance through a simplified interface.

- Search available bus routes.
- Book passenger seats.
- Access booking information.
- View passenger bookings.
- Driver Mode for transportation-related operations.

## 6. 🆘 Emergency SOS

Provides quick access to emergency assistance.

- Emergency contact management.
- Voice-confirmed SOS functionality.
- Emergency alert functionality.
- GPS coordinate sharing through SOS events.
- Quick access to the Indian emergency number 112.

## 7. 🔐 Authentication and Accessibility

Designed to provide a simple and accessible user experience.

- Google Sign-In.
- Firebase Authentication.
- Guest login support.
- Voice-assisted onboarding.
- Adjustable Text-to-Speech speed.
- Voice guidance controls.
- High-contrast dark and light themes.
- Simplified navigation.

## 8. 🎙️ Voice-First Interaction

Voice interaction is a central part of Trinetra.

- Speech-to-Text for voice commands.
- Text-to-Speech for spoken responses.
- AI-assisted voice intent recognition.
- Voice-based navigation between application modules.
- Hardware volume button shortcuts.

### Hardware Voice Shortcuts

| Button | Function |
|---|---|
| Volume Up | Activate voice listening |
| Volume Down | Stop current speech or active operation |

---

# 🏗️ System Architecture

Trinetra follows an Android application architecture that separates the user interface, application logic, AI services and cloud data operations.

### Architecture Overview

```text
              USER
                |
                |
       Voice / Touch Interaction
                |
                v
       ANDROID APPLICATION
                |
       Jetpack Compose UI
                |
                v
        VIEWMODEL LAYER
                |
       TrinetraViewModel
                |
        +-------+--------+
        |       |        |
        v       v        v
      VOICE    VISION   NAVIGATION
     SERVICE  ANALYSIS   SERVICE
        |       |        |
        v       v        v
      Speech   CameraX   GPS
      APIs     ML Kit    Services
        |       |        |
        +-------+--------+
                |
                v
          AI PROCESSING
                |
             Gemini AI
                |
                v
        FIREBASE SERVICES
                |
        +-------+--------+
        |       |        |
        v       v        v
       Auth  Firestore  App Check
                |
                v
        SPOKEN USER RESPONSE
```

### Architecture Components

| Component | Responsibility |
|---|---|
| Jetpack Compose | Builds the Android user interface. |
| ViewModel | Manages application state and business logic. |
| Voice Controller | Handles speech recognition and spoken responses. |
| Vision Analyzer | Processes camera frames for visual analysis. |
| Gemini AI | Provides AI-powered interpretation and assistance. |
| ML Kit | Supports object detection and text recognition. |
| Firebase Authentication | Manages user authentication. |
| Cloud Firestore | Stores application data. |
| Google Location Services | Provides GPS and location information. |

---

# 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Kotlin |
| Android Development | Android SDK |
| UI Framework | Jetpack Compose |
| UI Components | Material Design 3 |
| Architecture | ViewModel, StateFlow |
| Artificial Intelligence | Google Gemini AI |
| Computer Vision | CameraX |
| Object Detection | ML Kit |
| Text Recognition | ML Kit Text Recognition |
| Voice Recognition | Android Speech Recognition APIs |
| Text-to-Speech | Android Text-to-Speech |
| Authentication | Firebase Authentication |
| Cloud Database | Firebase Cloud Firestore |
| Application Security | Firebase App Check |
| Location Services | Google Play Services Location |
| Background Tasks | Android AlarmManager and BroadcastReceiver |
| Build System | Gradle |
| Development Environment | Android Studio |
| Version Control | Git and GitHub |

---

# 📂 Project Structure

```text
Trinetra/
│
├── app/
│   └── src/
│       └── main/
│           ├── java/com/example/
│           │
│           │   ├── MainActivity.kt
│           │   │
│           │   ├── ai/
│           │   │   ├── TrinetraAiService.kt
│           │   │   └── TrinetraIntentSchema.kt
│           │   │
│           │   ├── auth/
│           │   │   ├── AppCheckConfig.kt
│           │   │   └── GoogleAuthHelper.kt
│           │   │
│           │   ├── data/
│           │   │   ├── TrinetraModels.kt
│           │   │   ├── TrinetraRepository.kt
│           │   │   └── FirestoreErrorHandler.kt
│           │   │
│           │   ├── healthcare/
│           │   │   ├── MedicineReminderReceiver.kt
│           │   │   └── MedicineReminderScheduler.kt
│           │   │
│           │   ├── navigation/
│           │   │   └── LocationAndPlacesService.kt
│           │   │
│           │   ├── ui/
│           │   │   ├── TrinetraAppShell.kt
│           │   │   ├── AuthAndOnboardingScreens.kt
│           │   │   ├── VisionCameraStudioScreen.kt
│           │   │   ├── HealthcareNavigationScreens.kt
│           │   │   ├── BusAndSosScreens.kt
│           │   │   └── theme/
│           │   │
│           │   ├── viewmodel/
│           │   │   └── TrinetraViewModel.kt
│           │   │
│           │   ├── vision/
│           │   │   └── VisionAnalyzer.kt
│           │   │
│           │   └── voice/
│           │       └── VoiceController.kt
│           │
│           └── AndroidManifest.xml
│
├── gradle/
│
├── .env.example
├── .gitignore
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
├── firestore.rules
├── firebase.json
├── firebase-blueprint.json
├── firestore.test.js
├── gradlew
└── README.md
```

### Important Source Files

| File | Purpose |
|---|---|
| MainActivity.kt | Application entry point and hardware volume button handling. |
| TrinetraAiService.kt | Gemini AI integration. |
| VoiceController.kt | Speech recognition and Text-to-Speech functionality. |
| VisionAnalyzer.kt | Camera frame analysis. |
| TrinetraViewModel.kt | Central application state management. |
| TrinetraRepository.kt | Firebase Firestore data operations. |
| LocationAndPlacesService.kt | GPS location and nearby places functionality. |
| MedicineReminderScheduler.kt | Medicine reminder scheduling. |
| GoogleAuthHelper.kt | Google Sign-In and authentication handling. |
| AppCheckConfig.kt | Firebase App Check configuration. |

---

# ⚙️ Getting Started

Follow these instructions to download, configure and run Trinetra locally.

## Prerequisites

Make sure you have the following installed:

- Android Studio.
- JDK 21 or compatible Android Studio JBR.
- Android SDK.
- Android device running Android 7.0 (API 24) or later.
- USB Debugging enabled (for physical devices).
- Git.
- Active internet connection.

## 1. Clone the Repository

Open your terminal or Android Studio terminal.

```bash
git clone https://github.com/mayurapavanaskar-source/Trinetra.git
```

Navigate into the project:

```bash
cd Trinetra
```

## 2. Open in Android Studio

1. Launch Android Studio.
2. Select **Open**.
3. Navigate to the cloned Trinetra folder.
4. Open the project.
5. Allow Gradle synchronization to complete.

## 3. Firebase Configuration

Trinetra uses Firebase services for authentication, cloud storage and AI access.

Create a Firebase project using the Firebase Console.

Configure the following services:

- Firebase Authentication.
- Google Sign-In.
- Anonymous Authentication (for Guest access).
- Cloud Firestore.
- Firebase App Check.
- Firebase AI Logic.

### Add Firebase Configuration

Download your Firebase Android configuration file:

`google-services.json`

Place it inside:

```text
Trinetra/
└── app/
    └── google-services.json
```

### Configure Google Sign-In

1. Open Firebase Console.
2. Navigate to Project Settings.
3. Select your Android application.
4. Register the required SHA-1 fingerprint.
5. Ensure Google Sign-In is enabled in Firebase Authentication.

## 4. Firebase App Check

Trinetra uses Firebase App Check to protect supported Firebase services.

The application uses Firebase AI Logic for Gemini integration.

A separate `GEMINI_API_KEY` entry in `.env` is not required for this Firebase AI Logic configuration.

Configure the appropriate App Check provider for your environment:

- Debug provider for local development.
- reCAPTCHA provider where configured for the application.

Follow Firebase's App Check configuration instructions before running the application.

## 5. Run the Application

Connect your Android device or start an emulator.

### Using Android Studio

1. Select your connected device.
2. Wait for Gradle synchronization.
3. Click the Run button.
4. Allow the required application permissions.
5. Start exploring Trinetra.

### Using Command Line (Windows)

Build the debug APK:

```powershell
.\gradlew assembleDebug
```

Check connected Android devices:

```powershell
adb devices
```

Install the application:

```powershell
adb install -r app\build\outputs\apk\debug\app-debug.apk
```

The APK will be generated at:

```text
app/build/outputs/apk/debug/app-debug.apk
```

---

# 🔒 Security and Privacy

Security is important because Trinetra handles user profiles, healthcare-related information, emergency contacts and location data.

### Authentication

- Firebase Authentication manages user identity.
- Google Sign-In provides authenticated access.
- Anonymous Authentication supports Guest access.

### Firestore Security

Firestore security rules restrict access to protected user data based on authenticated ownership.

The repository includes:

```text
firestore.rules
```

The rules use authenticated user identity and ownership checks to control access to protected records.

### Firebase App Check

Firebase App Check helps protect supported backend resources against unauthorized clients.

### Passcode Handling

The application includes client-side salted SHA-256 hashing for passcodes in `GoogleAuthHelper.kt`.

SHA-256 is a general-purpose hash function, not a password-specific hashing algorithm. Production deployments should use a dedicated password-hashing mechanism where custom password authentication is required.

### Privacy Considerations

- Location access requires appropriate permissions.
- Camera access requires user permission.
- Microphone access requires user permission.
- Healthcare and emergency information should be protected through appropriate access controls.
- Never commit Firebase credentials, private keys or sensitive configuration files to GitHub.

---

# 💡 What Makes Trinetra Different?

Trinetra focuses on combining multiple assistive capabilities into one voice-first ecosystem.

Its key differentiating aspects include:

1. **Unified Accessibility:** Combines vision assistance, OCR, healthcare, navigation, transportation and emergency assistance in one application.

2. **Voice-First Experience:** Reduces dependency on traditional visual navigation and touch-based interactions.

3. **AI-Powered Understanding:** Uses Gemini AI alongside on-device computer vision capabilities to interpret visual information.

4. **Context-Based Assistance:** Provides functionality across different real-world situations rather than focusing on a single accessibility feature.

5. **Integrated Emergency Support:** Combines emergency contact management, GPS coordinates and SOS functionality.

6. **Hardware-Based Interaction:** Uses physical volume buttons as shortcuts for voice interaction.

---

# 🔮 Future Enhancements

Potential improvements for future versions include:

- Multilingual voice interaction, including Kannada and other regional languages.
- Improved real-time obstacle detection.
- Offline OCR and voice assistance.
- More accurate indoor navigation.
- Integration with wearable assistive devices.
- Enhanced public transportation information.
- Personalized AI assistance.
- Improved accessibility testing with visually impaired users.
- Context-aware assistance using environmental information.

---

# 👥 Team

**Project:** Trinetra – Voice-First AI Assistive Companion

**Team Size:** 4 Members

Developed as a collaborative project focused on applying Artificial Intelligence and mobile technology to real-world accessibility challenges.

Each team member contributes to application development, integration, testing, documentation and project presentation.

---

# 🤝 Contributing

Contributions and suggestions are welcome.

If you would like to improve Trinetra:

1. Fork the repository.
2. Create a new feature branch.
3. Make your changes.
4. Test your implementation.
5. Submit a Pull Request.

```bash
git checkout -b feature/your-feature-name
```

---

# ⚠️ Disclaimer

Trinetra is an assistive technology project intended to support visually impaired individuals.

It is not a replacement for:

- Human assistance when required.
- Professional medical advice.
- Official emergency services.
- Certified navigation and mobility equipment.

AI-generated descriptions, object detection and navigation information may contain errors. Users should exercise caution in safety-critical situations.

---

# 📄 License

A license has not yet been specified for this repository.

Before making the project open source, choose an appropriate license and add a `LICENSE` file.

---

<div align="center">

### 👁️ TRINETRA

**Technology for Accessibility. Innovation for Independence.**

*See Beyond Vision. Experience Independence.*

</div>
