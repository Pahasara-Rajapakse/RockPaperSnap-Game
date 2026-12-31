# RockPaperSnap

<div align="center">
  <img src="./assets/images/appIcon.jpg" alt="RockPaperSnap app icon" width="160" />

  **A fast, colorful Rock-Paper-Scissors mobile game built with Expo and React Native.**

  Choose Rock, Paper, or Scissors and challenge a randomly generated computer move.
</div>

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Game Rules](#game-rules)
- [How to Play](#how-to-play)
- [Technology Stack](#technology-stack)
- [Application Structure](#application-structure)
- [Getting Started](#getting-started)
- [Running the Application](#running-the-application)
- [Available Scripts](#available-scripts)
- [Expo and EAS Configuration](#expo-and-eas-configuration)
- [Building the App](#building-the-app)
- [Type Checking and Linting](#type-checking-and-linting)
- [Customization](#customization)
- [Troubleshooting](#troubleshooting)
- [Future Improvements](#future-improvements)
- [Project Author](#project-author)
- [License](#license)

---

## Overview

**RockPaperSnap** is a cross-platform mobile game developed as a lab project for Mobile Application Development. The app presents the classic Rock-Paper-Scissors game in a modern, touch-friendly interface using Expo Router and React Native.

The player selects a move from the game screen. The computer independently makes a random selection, and the app immediately compares both choices. Wins, draws, and losses are recorded in a live scoreboard during the current app session.

The application supports Android, iOS, and web targets from the same codebase.

## Features

- **Three playable moves:** Rock, Paper, and Scissors
- **Random computer opponent:** Each move is selected randomly
- **Instant result feedback:** Clearly identifies wins, draws, and losses
- **Live scoreboard:** Tracks Wins, Draws, and Losses
- **Visual comparison arena:** Displays the player's and computer's choices side by side
- **Dedicated rules screen:** Explains all winning combinations
- **Emoji-based interface:** Provides quick and recognizable visual feedback
- **Tab navigation:** Uses Expo Router for Play and Rules screens
- **Cross-platform support:** Runs on Android, iOS, and web
- **Typed TypeScript codebase:** Uses typed choices and React Native components
- **EAS build profiles:** Includes development, preview, and production configurations

## Game Rules

| Player Choice | Wins Against |
| --- | --- |
| Rock ✊ | Scissors ✌️ |
| Paper 🖐️ | Rock ✊ |
| Scissors ✌️ | Paper 🖐️ |

The remaining outcomes are:

- **Win:** Your move defeats the computer move
- **Draw:** Both the player and computer choose the same move
- **Loss:** The computer move defeats your move

After a round, the matching win, draw, or loss counter is updated automatically.

## How to Play

1. Open the app on Android, iOS, or web.
2. On the **Play Game** tab, view the result and scoreboard.
3. Choose one of the three weapons:
   - Rock
   - Paper
   - Scissors
4. Review the choices in the comparison arena.
5. Read the current round result below the arena.
6. Continue playing for as long as desired.
7. Open the **Rules** tab to review the winning combinations.

Scores remain available while the Play screen remains mounted. Restarting or remounting the app resets the in-memory scoreboard.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Expo 57 | Application tooling and mobile runtime |
| React 19 | Component-based UI |
| React Native 0.86 | Native mobile interface |
| Expo Router 57 | File-based navigation and tabs |
| TypeScript 6 | Static type checking |
| React Native Gesture Handler | Gesture support |
| React Native Reanimated | Animation infrastructure |
| React Native Safe Area Context | Safe-area handling |
| `@expo/vector-icons` | Navigation and interface icons |
| Expo Splash Screen | Splash-screen configuration |
| EAS | Cloud builds and submissions |

## Application Structure

```text
RockPaperSnap/
├── assets/
│   ├── expo.icon/                 # iOS icon assets
│   └── images/                    # App, splash, and adaptive icons
├── src/
│   └── app/
│       ├── _layout.tsx            # Root Stack layout
│       └── (tabs)/                # Tab navigator group
│           ├── _layout.tsx        # Play and Rules tab configuration
│           ├── index.tsx          # Main game and scoreboard screen
│           └── rules.tsx          # Game rules screen
├── app.json                       # Expo application configuration
├── eas.json                       # EAS build and submit profiles
├── package.json                   # Dependencies and npm scripts
├── package-lock.json              # Locked npm dependencies
└── tsconfig.json                  # TypeScript configuration
```

### Main Screens

- **Play Game (`src/app/(tabs)/index.tsx`)**
  - Stores the player's choice and the computer's choice
  - Generates the computer's random move
  - Calculates the round result
  - Updates Wins, Draws, and Losses
  - Renders the selection controls and result arena

- **Rules (`src/app/(tabs)/rules.tsx`)**
  - Presents the three main winning combinations
  - Provides a scrollable rules description

- **Root and Tab Layouts**
  - `src/app/_layout.tsx` defines the root Stack
  - `src/app/(tabs)/_layout.tsx` defines the Play and Rules bottom tabs

## Getting Started

### Prerequisites

Install the following tools:

- **Node.js** - Recommended LTS release
- **npm** - Included with Node.js
- **Expo Go** - For Android or iOS device testing
- A modern browser for web testing

For native development builds, use a current version of Android Studio or Xcode when required by the target platform.

### Installation

1. Open a terminal in the project directory.

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the Expo development server:

   ```bash
   npm start
   ```

4. Open the app using one of the available options:
   - Scan the Expo QR code with Expo Go
   - Press `a` to open Android
   - Press `i` to open iOS Simulator
   - Press `w` to open the web version

## Running the Application

### Development Server

```bash
npm start
```

### Android

```bash
npm run android
```

This starts Expo and opens the app in a connected Android device or emulator.

### iOS

```bash
npm run ios
```

This starts Expo and opens the app in the iOS Simulator on macOS.

### Web

```bash
npm run web
```

The Expo development server will provide a local web URL.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm start` | Start the Expo development server |
| `npm run android` | Start Expo and open the Android app |
| `npm run ios` | Start Expo and open the iOS app |
| `npm run web` | Start Expo and open the web app |
| `npm run lint` | Run Expo's ESLint configuration |
| `npx tsc --noEmit` | Run TypeScript type checking |
| `npx expo-doctor` | Diagnose Expo dependency and configuration issues |

## Expo and EAS Configuration

Key settings from `app.json`:

- **App name:** RockPaperSnap
- **Package slug:** RockPaperSnap
- **App scheme:** `rockpapersnap`
- **Interface orientation:** Portrait
- **App icon:** `assets/images/appIcon.jpg`
- **Android package:** `com.pahasararajapakse.RockPaperSnap`
- **Typed routes:** Enabled
- **React Compiler:** Enabled
- **Web output:** Static

The project also contains an EAS project ID:

```text
0c6ddb04-78b9-43b4-80ff-157d7cf8394f
```

Do not remove or replace the EAS project ID unless the project is intentionally being migrated to another Expo account or EAS project.

## Building the App

EAS build profiles are defined in `eas.json`:

| Profile | Purpose |
| --- | --- |
| `development` | Internal development client build |
| `preview` | Internal testing build |
| `production` | Release build with remote app-version source and automatic version increments |

Install the latest EAS CLI and sign in to the Expo account before building:

```bash
npx eas-cli@latest login
```

Create a development build:

```bash
npx eas-cli@latest build --profile development --platform android
```

Create an internal preview build:

```bash
npx eas-cli@latest build --profile preview --platform android
```

Create a production build:

```bash
npx eas-cli@latest build --profile production --platform android
```

Repeat the same commands for iOS by replacing `--platform android` with `--platform ios`, or use `--platform all` for both platforms.

### Production Submission

After a production build is available, submit it with:

```bash
npx eas-cli@latest submit --platform android
```

or:

```bash
npx eas-cli@latest submit --platform ios
```

## Type Checking and Linting

Run lint validation:

```bash
npm run lint
```

Run strict TypeScript validation:

```bash
npx tsc --noEmit
```

For a dependency and SDK compatibility check:

```bash
npx expo-doctor
```

After dependency changes, use Expo's package installer rather than manually adding versions:

```bash
npx expo install <package-name>
```

## Customization

### Change Game Colors

The main color palette is defined in `COLORS` in `src/app/(tabs)/index.tsx`. Update values there to change:

- Page background
- Surface and border colors
- Win, draw, and loss colors
- Rock, Paper, and Scissors colors
- VS badge color

### Change the Rules Screen

The rules card and descriptive text are located in `src/app/(tabs)/rules.tsx`.

### Change App Icons

Update the relevant assets in `assets/images/` and confirm the paths in `app.json`. For iOS Liquid Glass icon assets, the app also uses `assets/expo.icon/`.

### Change the Android Package

The current Android package name is:

```text
com.pahasararajapakse.RockPaperSnap
```

To change it, update the `android.package` property in `app.json` before creating a new build.

## Troubleshooting

### Metro or Expo Will Not Start

Try clearing cached development data:

```bash
npx expo start --clear
```

### Dependencies Are Out of Sync

Restore dependencies from the lockfile:

```bash
npm install
```

Then run:

```bash
npx expo-doctor
```

### Expo Package Version Warning

Do not install Expo-compatible packages with npm manually. Use:

```bash
npx expo install <package-name>
```

To automatically resolve known package-version mismatches:

```bash
npx expo install --fix
```

### App Does Not Refresh

Reload the Expo client or press `r` in the Expo terminal. If the problem persists, stop the server and start it with:

```bash
npx expo start --clear
```

### Native Folders Are Missing

Do not create or edit `android/` or `ios/` directories manually when working in the Expo managed workflow. Configure native behavior in `app.json` and let Expo generate native projects through prebuild or EAS.

## Future Improvements

Potential enhancements include:

- Reset-score control
- Persistent best score or history using local storage
- Best-of-three or best-of-five rounds
- Difficulty levels or computer move patterns
- Sound effects and haptic feedback
- Round and win streak tracking
- Animated move reveals
- Dark and light theme support
- Local multiplayer
- Shareable match results
- Unit tests for the game-result logic
- Automated UI testing

## Project Author

**Pahasara Rajapakse**

GitHub: [Pahasara-Rajapakse](https://github.com/Pahasara-Rajapakse)

Repository: [Pahasara-Rajapakse/Mobile-Application-Development](https://github.com/Pahasara-Rajapakse/Mobile-Application-Development)

## License

No license has been explicitly added to this repository. All rights remain with the project author unless a license is added in the future.