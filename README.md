# E-Assist — Emergency & Community Assistance App

**E-Assist** is a Flutter graduation-project application developed to bring emergency assistance and community support workflows into one mobile experience.

The project combines requester and donor experiences, location-aware emergency requests, blood-donation support, and a medical-domain AI assistant concept.

## Main Features in the Flutter App

- **Authentication and profiles:** Firebase Authentication with user profile data stored in Cloud Firestore.
- **Requester experience:** emergency request screens, request history, and access to the AI assistant.
- **Donor experience:** donor dashboard, emergency request feed, map, notifications, and profile screens.
- **Location and maps:** GPS location access, address search, and map markers loaded from Firestore emergency records.
- **Blood donation:** request and donor information such as blood type is represented in the app's data model and screens.
- **Localization:** English, Arabic, French, and German interface locales.
- **Theme support:** light and dark themes.
- **AI assistant:** Gemini integration is present in the code, with a local keyword-based fallback.

## Technology Stack

- Flutter and Dart
- Firebase Core, Authentication, Cloud Firestore, and Storage
- Google Generative AI package
- flutter_map, latlong2, Geolocator, and Geocoding
- Provider and shared preferences
- Flutter localization

## Repository Structure

- lib/main.dart — application entry point and app configuration
- lib/screens/ — authentication, requester, donor, hospital, dispatcher, and admin screens
- lib/services/ — authentication, AI, and notification service code
- lib/models/ — application data models
- lib/l10n/ — localization resources
- E_Assist_Screen_Documentation.md — screen-by-screen project documentation
- Graduation-Project-Proposal-2025-2.pdf — graduation project proposal

## Important Implementation Notes

This repository is an academic project/prototype and should not be represented as a production emergency-response or medical system.

- The Gemini API key in lib/services/ai_service.dart is currently a placeholder. The AI service therefore uses its local keyword-based fallback unless a key is configured. Do not commit a real API key to source control.
- The hospital, dispatcher, and admin screens currently contain presentation-level use-case tiles; their tap actions are placeholders rather than complete operational workflows.
- The notification service imports packages that are not currently declared in the root pubspec.yaml. Add and configure the required packages before expecting that service to compile.
- The AI assistant is not a medical professional and must not be relied on for diagnosis, treatment, or emergency decisions. Contact local emergency services and qualified healthcare professionals in real emergencies.
- Firebase client configuration is present in the repository. Configure Firebase project restrictions and Firestore/Storage security rules before using any real user or health-related data.

## Setup

1. Install the Flutter SDK compatible with the Dart constraint in pubspec.yaml.
2. Configure your own Firebase project and platform configuration.
3. Review the dependencies and implementation notes above.
4. Run:

```bash
flutter pub get
flutter analyze
flutter test
flutter run
```

The commands above are suggested validation steps; they have not been run as part of this repository review.

## Author

**Samy Sameer**  
Future University in Egypt — Computers and Information Systems  
Graduation Project
