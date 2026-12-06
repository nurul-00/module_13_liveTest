# Contact List App — Flutter Module 13 Live Test

<p align="center"><strong>A simple contact-list application demonstrating Flutter forms, state updates, and list interactions.</strong></p>

## Table of Contents
- [Overview](#overview)
- [Implemented Features](#implemented-features)
- [User Flow](#user-flow)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Requirements](#requirements)
- [Getting Started](#getting-started)
- [Run the App](#run-the-app)
- [Data Storage and Privacy](#data-storage-and-privacy)
- [Testing](#testing)
- [Current Scope](#current-scope)
- [Possible Improvements](#possible-improvements)
- [License](#license)

## Overview
This repository contains a small Flutter contact-list application created as a Module 13 live-test exercise. It demonstrates how a Flutter screen can collect contact information, display a list, and allow a user to remove an item after confirmation.

The current implementation uses an in-memory list. It is a learning exercise rather than a full address-book product with persistent storage, synchronization, or device contact integration.

## Implemented Features
- Add a contact using name and phone-number fields.
- Display contacts in a scrollable list.
- Check that both input fields are non-empty before adding a record.
- Long-press a contact to open a delete confirmation dialog.
- Remove the selected contact after confirmation.

## User Flow
1. Launch the app.
2. Enter a contact name.
3. Enter a phone number.
4. Use the Add action to insert the contact into the visible list.
5. Scroll through the saved-in-memory contacts.
6. Long-press a contact to request deletion.
7. Confirm the deletion to remove the item from the list.

The exact visual layout and validation messages are defined in `lib/main.dart`.

## Technology Stack
| Technology | Purpose |
|---|---|
| Flutter | UI framework |
| Dart | Programming language |
| Material UI | Material-style widgets and visual components |
| Stateful widget state | Manages the current in-memory contact list |

## Project Structure
```text
module_13_liveTest/
├── lib/
│   └── main.dart       # App entry point and contact-list screen
├── pubspec.yaml        # Package and dependency configuration
└── README.md
```

## Requirements
- Flutter SDK compatible with the project's `pubspec.yaml`.
- Dart SDK bundled with that Flutter installation.
- Android Studio or VS Code with Flutter tooling.
- Android emulator or a supported physical device.

Check your setup:
```bash
flutter doctor
```

## Getting Started
Clone the repository:
```bash
git clone https://github.com/nurul-00/module_13_liveTest.git
cd module_13_liveTest
```

Install dependencies:
```bash
flutter pub get
```

## Run the App
```bash
flutter run
```

List available devices if needed:
```bash
flutter devices
```

## Data Storage and Privacy
Contacts are stored in an in-memory list in the current implementation. They are not synchronized to a server or persisted after the application is closed.

Use sample contact information while testing. Do not enter other people's real personal contact details unless you have a legitimate reason and their permission.

## Testing
Run static analysis:
```bash
flutter analyze
```

Run the Flutter test suite:
```bash
flutter test
```

Useful manual checks include adding a valid contact, leaving one field empty, adding several contacts, cancelling a delete confirmation, and confirming a delete.

## Current Scope
This is an educational live-test project. It does not document persistent storage, edit-contact functionality, search, import from device contacts, cloud synchronization, or account-based access as implemented features.

## Possible Improvements
- Add phone-number format validation.
- Add edit-contact functionality.
- Add local persistence using an appropriate storage solution.
- Add search and sorting.
- Separate the contact model from the screen widget.
- Add unit and widget tests for add/delete behavior.
- Improve accessibility labels and empty-list presentation.

## License
No explicit open-source license is currently specified. Unless a license is added, the source remains subject to the repository owner's rights. Contact the owner before reuse or redistribution.
