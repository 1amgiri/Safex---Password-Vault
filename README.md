# Safex - Password Vault

Safex is a secure mobile application designed for managing and storing your passwords safely. This repository contains the Android source code for the application.

## Prerequisites

To build and run the application locally, you will need the following installed on your machine:
- [Android Studio](https://developer.android.com/studio)
- Android SDK & Build Tools
- [Node.js & npm](https://nodejs.org/) (useful if you are working with Capacitor plugins or the web assets)

## Getting Started

Follow these steps to run the application in your local environment:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/1amgiri/Safex---Password-Vault.git
   ```

2. **Open the Project:**
   Open the `/android` directory of the cloned repository in Android Studio.

3. **Sync Gradle Dependencies:**
   Android Studio should automatically begin syncing the gradle dependencies. If it doesn't, navigate to `File > Sync Project with Gradle Files` from the top menu.

4. **Build and Run:**
   - Connect a physical Android device or set up an Android Emulator via the AVD Manager.
   - Click the **Run 'app'** button (green play icon) in Android Studio (or use `Shift + F10`).

## Architecture & Built With

- **Android Native** - The native android wrapper.
- **Capacitor** - Used for bridging cross-platform web code to native Android components.
- **Gradle** - Build and dependency management system.

## Licensing
Please reach out to the repository owner or check the project root for detailed licensing information.
