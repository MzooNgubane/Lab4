# React Native Login Form UI Demo

![React Native](https://img.shields.io/badge/React_Native-Expo-20232A?logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-Managed_Workflow-000020?logo=expo&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

> Originally built for a university practical assessment ("Graded Lab 4"). Renamed to describe the actual system: a client-side login form demonstrating controlled inputs and conditional validation feedback.

## Executive Summary

A focused UI component exercise: a login form with two controlled `TextInput`s, client-side validation, and conditional success/error messaging — the presentation-layer building block that any real authentication flow (see [react-native-firebase-ecommerce-app](https://github.com/MzooNgubane/react-native-firebase-ecommerce-app)) is layered on top of.

## Key Architectural Features

- **Controlled inputs** — `username`/`password` are fully controlled via `useState`, the standard React Native form pattern.
- **Conditional validation messaging** — empty-field, invalid-credential, and success states each render distinct feedback via a single `message`/`success` state pair.
- **Secure text entry** — the password field uses `secureTextEntry` to mask input.
- **Component extraction** — the form logic lives in a standalone `Layout` component, separated from `App.js`.

## Tech Stack

| Layer | Technology |
|---|---|
| Language | JavaScript (ES6+) |
| UI Framework | React Native (Expo managed workflow) |
| Tooling | Expo CLI, Metro bundler |

## System / Data Flow

```mermaid
flowchart TD
    A[TextInput: username/password] --> B[handleLogin]
    B -- fields empty --> C[Show validation error]
    B -- credentials match mock check --> D[Show success message]
    B -- credentials don't match --> E[Show invalid-credentials error]
```

## Getting Started & Local Setup

**Prerequisites:** Node.js 18+, npm, [Expo Go](https://expo.dev/go) or a simulator.

1. Install dependencies:
   ```bash
   git clone https://github.com/MzooNgubane/react-native-login-form-ui.git
   cd react-native-login-form-ui
   npm install
   ```
2. Run the app (no environment variables needed):
   ```bash
   npx expo start
   ```

## Testing & Validation

No automated test suite is included. To validate:

```bash
npx expo start        # confirms the bundle compiles with no syntax/import errors
```

Manual QA: submit with empty fields → confirm validation message; submit with the demo credentials (`admin` / `1234`) → confirm success message; submit any other combination → confirm "Invalid credentials" message.

## Security Notes

This is a UI/form demo only — the credential check is a hardcoded client-side comparison (`admin`/`1234`), not a real authentication system, and must never be used as-is beyond a lab exercise. A production login screen should submit credentials to a real auth backend (e.g. Firebase Auth, as in [react-native-firebase-ecommerce-app](https://github.com/MzooNgubane/react-native-firebase-ecommerce-app)) rather than validating in-app.
