# iOS Mobile Application Development Projects

A collection of Swift-based iOS coursework projects demonstrating native app development with SwiftUI, structured data models, navigation, external API integration, and Firebase-backed data features.

## Featured project: National Parks Explorer

The `FinalProject` folder contains an application that presents U.S. National Park information retrieved from the National Park Service API.

The source includes:
- A `ParkModel` and Codable response model for decoding API JSON.
- A view model that requests park data using `URLSession` and `JSONDecoder`.
- A SwiftUI parks list and park detail view.
- A MapKit map displaying a park's coordinates.
- Park contact information and a horizontal image gallery.
- Firestore note retrieval and save operations included in the application code.

**Important security note:** The original source contained a hardcoded National Park Service API key. That credential must be revoked/rotated and must not be committed again. The API integration is being changed to read a replacement key from local Xcode configuration. See the setup note below.

## Other project exercises
- **Notes** — a SwiftUI notes application exercise.
- **CryptoConvert** — a cryptocurrency conversion exercise.
- **Emoji Counter** — a small interactive iOS application.
- **Assignment 3** — an additional mobile development exercise.

## Technologies and concepts
- Swift and SwiftUI
- URLSession and REST API requests
- Codable and JSON decoding
- Firebase Cloud Firestore
- MapKit
- Xcode and iOS SDK
- Model/view/view-model organization

## Repository structure
```text
.
├── FinalProject/                 # National Parks / notes application work
├── Notes/                        # Notes app exercise
├── assignment3/                  # Additional coursework
├── cryptoconvert-assignment2-Butler5/
└── emojicounter-assignment1-Butler5/
```

## Run locally
1. Use macOS with a compatible version of Xcode.
2. Clone the repository and open the relevant `.xcodeproj` file.
3. For the National Parks project, add a local `NPS_API_KEY` entry to the app's Info configuration. Do not commit the key or a file containing it.
4. Configure Firebase and add the appropriate local Firebase configuration if using Firestore functionality.
5. Select the project scheme and an iOS Simulator or connected device.
6. Build and run from Xcode.

The separate exercises may have different setup requirements. Review each project folder before running it.

## Security
Never store API keys, access tokens, passwords, or private service credentials in source files. Rotate any key that has previously been committed. Removing a key from the latest version does not remove it from earlier commits; review Git history and clean it if the repository will remain public.

## Project status
Academic mobile application coursework. The projects are presented as examples of learning and implementation across several iOS development exercises. Screenshots, simulator verification, and test results should be added after each project is run and checked in a clean environment.