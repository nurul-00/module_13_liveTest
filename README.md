# Contact List App — Flutter Module 13 Live Test

A simple Flutter contact-list application demonstrating form input, in-memory state updates, list rendering, and delete confirmation.

## Features
- Add a contact using name and phone-number fields
- Display contacts in a scrollable list
- Validate that both fields are non-empty before adding
- Long-press a contact to open a delete confirmation dialog
- Remove a selected contact after confirmation

## Technology
- Flutter
- Dart
- Material UI

## Getting Started
1. Install Flutter and run `flutter doctor`.
2. Clone the repository:
   ```bash
   git clone https://github.com/nurul-00/module_13_liveTest.git
   cd module_13_liveTest
   ```
3. Install dependencies:
   ```bash
   flutter pub get
   ```
4. Launch the app:
   ```bash
   flutter run
   ```

## Project Structure
- `lib/main.dart`: application entry point and contact-list screen
- `pubspec.yaml`: dependency and package configuration

## Data and Privacy
Contacts are stored in an in-memory list in the current implementation. They are not synced to a server or persisted after the app is closed. Use sample data only.

## Status
Educational live-test project. No license is currently specified.
