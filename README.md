# WayPoint

An Android app for saving geotagged moments: each waypoint stores the current location with a photo from the back and front cameras, an audio recording, a title and tags, and can be seen later in a list or on a map.

**Category:** Academic · Team project
**Status:** Prototype
**Stack:** Kotlin · Jetpack Compose · Material 3 · Firebase (Auth, Firestore, Storage) · Google Maps Compose · Coil

## Features

- Email and password sign up and login with Firebase Authentication
- Create a waypoint: GPS location, back and front photos, audio recording, title and tags
- Photos and audio uploaded to Firebase Storage; waypoint data saved in Firestore
- Home list and detail screen for each waypoint
- Map screen with every waypoint as a marker on Google Maps
- Profile screen and bottom navigation bar

## Getting started

Requires Android Studio and an Android device or emulator (API 24 or later).

1. Create a Firebase project with Authentication (email/password), Firestore and Storage enabled, and place its `google-services.json` in `app/` (gitignored).
2. Add your Google Maps API key to `local.properties` (gitignored) in the project root as `MAPS_API_KEY=...`; the build injects it into the manifest.
3. Build and install:

```bash
./gradlew installDebug
```

The app asks for location, camera and microphone permissions.

## Credits

Team project. Original repository: [Scurvybelt/WayPointV2](https://github.com/Scurvybelt/WayPointV2).
