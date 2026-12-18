# E-Assist — Emergency & Community Assistance

E-Assist is a Flutter-based graduation project designed to bring emergency-request and community-support workflows into one mobile application.

The app brings together requester and donor experiences, location-aware request discovery, blood-donation support, and a medical-domain AI assistant prototype.

> **Project status:** Academic prototype. E-Assist is not a production emergency-response service or a medical device. It must not be used as a substitute for local emergency services or qualified healthcare professionals.

## Project Highlights

- **User authentication:** Firebase Authentication with profile data stored in Cloud Firestore.
- **Emergency requests:** Requester and donor-oriented screens for creating and discovering assistance requests.
- **Location features:** GPS access, address lookup, and map-based request discovery.
- **Community support:** Blood-donation and charity-support concepts represented in the application.
- **AI assistant prototype:** Gemini integration with a local keyword-based fallback.
- **Localization:** English, Arabic, French, and German.
- **Appearance:** Light and dark themes.

Some role-specific areas (including hospital, dispatcher, and admin screens) are currently UI/prototype flows; not every displayed action represents a completed backend workflow.

## Technology Stack

| Area | Technologies |
|---|---|
| Mobile app | Flutter, Dart |
| Backend services | Firebase Core, Firebase Authentication, Cloud Firestore, Firebase Storage |
| AI integration | Google Generative AI |
| Maps & location | flutter_map, Google Maps Flutter, Geolocator, Geocoding, latlong2 |
| State & preferences | Provider, shared_preferences |
| Localization | Flutter localization, intl |

## Repository Guide

- `lib/main.dart` — app entry point and Firebase initialization
- `lib/screens/` — authentication, requester, donor, hospital, dispatcher, and admin screens
- `lib/services/` — authentication, AI, and notification service code
- `lib/models/` — application data models
- `lib/l10n/` — localization resources
- `assets/images/` — application assets
- [Screen documentation](E_Assist_Screen_Documentation.md) — screen-by-screen overview
- [Graduation project proposal](Graduation-Project-Proposal-2025-2.pdf)

## Configuration & Safety Notes

- The Gemini key in `lib/services/ai_service.dart` is a placeholder. The app uses its local keyword-based fallback unless a valid key is configured. Do not commit private API keys.
- The notification service source imports `firebase_messaging`, `flutter_local_notifications`, and `permission_handler`, but these packages are not declared in the current root `pubspec.yaml`. The notification service is therefore not documented here as a verified working feature.
- The current app entry point initializes Firebase, theme preferences, and the app UI. Review Firebase project settings and Firestore/Storage security rules before connecting real user data.
- Do not use the AI assistant for diagnosis, treatment decisions, or emergency instructions. In an emergency, contact the appropriate local emergency service.

## Getting Started

1. Install the Flutter SDK compatible with the Dart SDK constraint in `pubspec.yaml`.
2. Configure Firebase for your own project and supported platform.
3. From the repository root, install dependencies:

   ```bash
   flutter pub get
   ```

4. Run static analysis and the existing widget test:

   ```bash
   flutter analyze
   flutter test
   ```

5. Launch the application on a configured device:

   ```bash
   flutter run
   ```

These are setup and validation commands; they have not been executed as part of this documentation update.

## Screenshots

The repository currently contains the application logo but no verified screenshots captured from a running build. Screenshots should be added after launching the app on a real device or emulator so the portfolio shows the actual interface rather than mockups.

## Author

**Samy Sameer**  
B.Sc. in Computers and Information Systems — Future University in Egypt  
Graduation project
