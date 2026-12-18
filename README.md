# Smart Workforce Management (Graphix)

Cross-platform mobile app for attendance, leave, shifts, payroll and workforce administration.
Built with **React Native + Expo SDK 58 + TypeScript** and Expo Router.

> **Status: Phase 1, frontend only.** The app runs end-to-end against a **development mock API**
> that lives inside the app (`mobile/src/mocks`). The real backend (`backend/`) and PostgreSQL
> database (`database/`) are not built yet and are waiting for frontend review and approval.

```
smart-workforce-management/
├── mobile/      React Native + Expo app (this phase)
├── backend/     Node.js + Express + TypeScript API (next phase, placeholder)
├── database/    PostgreSQL schema, migrations, seeds (next phase, placeholder)
└── docs/        Architecture and design notes
```

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for how the app is organized.

---

## 1. Prerequisites

| Tool | Version | Notes |
|---|---|---|
| Node.js | 20 LTS or 22 LTS | `node -v` |
| npm | 10+ | bundled with Node |
| Expo Go app | **must support SDK 58** | Install/update from Play Store / App Store |
| Android Studio | latest | only for the Android emulator or local native builds |
| Xcode | latest (macOS only) | only for the iOS simulator or local native builds |
| EAS CLI | `npm i -g eas-cli` | only for cloud builds (APK/AAB/IPA) |

---

## 2. Run the app (macOS / Linux)

```bash
cd smart-workforce-management/mobile
npm install
cp .env.example .env          # mock API is on by default
npx expo start                # press a = Android, i = iOS simulator, or scan the QR code with Expo Go
```

## 3. Run the app (Windows PowerShell)

```powershell
cd smart-workforce-management\mobile
npm install
Copy-Item .env.example .env
npx expo start
```

If PowerShell blocks `npx` scripts, run once:
`Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned`

If the phone cannot reach your computer (corporate Wi-Fi, firewall), use a tunnel:
`npx expo start --tunnel`

iOS simulators need macOS. On Windows, test iOS with Expo Go on a physical iPhone or with an EAS cloud build.

---

## 4. Development accounts (mock API only)

All mock accounts use the password **`Graphix Dev Pass 2026`**. They exist **only inside the
development mock API** and are rejected by any real backend. The mock API is force-disabled when
`EXPO_PUBLIC_APP_ENV=production`, and a purple **DEV MOCK DATA** banner is shown whenever it is active.

| Role | Email |
|---|---|
| Employee | aarav.sharma@graphix.dev |
| Manager | priya.nair@graphix.dev |
| HR | neha.kulkarni@graphix.dev |
| Admin | rohan.mehta@graphix.dev |

Other mock values:

* **Registration:** Employee ID `EMP1021`, email `ananya.iyer@graphix.dev`, invitation code `INVITE-DEV-1021`.
  `EMP1022` / `INVITE-DEV-1022` is an expired invitation (to test the error).
* **Forgot password:** the mock accepts the fixed reset code `DEV-RESET-2026` for an existing account.
* **GPS attendance:** mock offices are in Pune, Mumbai and Bengaluru. When testing from elsewhere, tap
  **"DEV: place mock office at my location"** on the Mark Attendance screen (dev builds only), then punch in.
* **Face verification is not simulated.** With the feature flag on, the mock API answers 501 Not Implemented.
  Face recognition will be implemented and tested with the backend.
* Mock data resets every time the app reloads.

---

## 5. Expo Go vs development build

| Feature | Expo Go | Development build |
|---|---|---|
| All screens, navigation, forms, mock API | ✅ | ✅ |
| GPS attendance (foreground location) | ✅ | ✅ |
| Camera preview for face capture | ✅ | ✅ |
| SecureStore ("Remember me") | ✅ | ✅ |
| Local notifications | ✅ | ✅ |
| **Remote push notifications** | ❌ Android, limited iOS | ✅ (needs EAS project ID) |
| Fake-GPS detection signal | Android only (`mocked` flag) | Android only. iOS does not expose it |
| Custom app icon, name, splash, permission texts | ❌ (Expo Go's own) | ✅ |
| PDF / CSV export and share sheet | ✅ | ✅ |

Create a development build when you need push notifications or want to test the real app identity:

```bash
npm i -g eas-cli
eas login
eas init                                   # writes your projectId into app.json
eas build --profile development --platform android    # installable APK
eas build --profile development-simulator --platform ios   # iOS simulator build
npx expo start --dev-client
```

Local native builds (needs Android Studio / Xcode on your machine):

```bash
npx expo run:android
npx expo run:ios          # macOS only
```

---

## 6. Building release files

| Output | Command |
|---|---|
| Android **APK** (internal testing, sideload) | `eas build --profile preview --platform android` |
| Android **AAB** (Google Play) | `eas build --profile production --platform android` |
| iOS internal build (registered devices) | `eas device:create` then `eas build --profile preview --platform ios` |
| iOS App Store / TestFlight | `eas build --profile production --platform ios` then `eas submit --platform ios` |

iOS device builds need a paid Apple Developer account. The `production` profile sets
`EXPO_PUBLIC_APP_ENV=production`, which turns the mock API **off**. Do not ship a production build
until the backend exists and `EXPO_PUBLIC_API_URL` points to it.

---

## 7. Quality checks

```bash
cd mobile
npm run typecheck     # TypeScript, strict mode
npm run lint          # ESLint (eslint-config-expo)
npm test              # Jest (jest-expo)
npm run check         # all three
```

Last run in the build environment (Linux, Node 22):

* `tsc --noEmit`: pass, 0 errors
* `eslint .`: 0 errors, 6 warnings (React Compiler skips forms that use react-hook-form `watch`; axios default import)
* `jest`: 5 suites, **38 tests pass** (late-allowance rule incl. all five spec examples, leave-day counting,
  auth validation, route access control, mock API security behaviour)
* `expo export --platform android` and `--platform ios`: both JS bundles compile

**Not yet tested:** the app has **not** been run on a physical Android or iOS device or on an
emulator/simulator in this environment. Please treat Android and iOS compatibility as unverified
until you have tried it on your devices (see the review checklist below).

---

## 8. Configuration (`mobile/.env`)

| Variable | Default | Purpose |
|---|---|---|
| `EXPO_PUBLIC_APP_ENV` | `development` | `development`, `preview` or `production` |
| `EXPO_PUBLIC_USE_MOCK_API` | `true` | In-app mock API. Ignored (always off) in production |
| `EXPO_PUBLIC_API_URL` | `http://localhost:4000/api` | Backend URL (next phase). Android emulator: `http://10.0.2.2:4000/api`; phone: your PC's LAN IP |
| `EXPO_PUBLIC_FEATURE_FACE_RECOGNITION` | `false` | Face verification step |
| `EXPO_PUBLIC_FEATURE_PAYROLL` | `true` (off in production) | Payroll screens |
| `EXPO_PUBLIC_OAUTH_GOOGLE_ENABLED` / `_MICROSOFT_ENABLED` | `false` | Shows SSO buttons only when OAuth is configured |
| `EXPO_PUBLIC_ALLOWED_EMAIL_DOMAINS` | `graphix.dev` | Allowed registration domains |

`EXPO_PUBLIC_*` values are compiled into the app. Never put secrets or database credentials there.
Restart `npx expo start -c` after changing `.env`.

---

## 9. Review checklist

1. Log in as each of the four roles and open every tab and menu item.
2. Employee: mark attendance (use the DEV office button), check the confirmation screen, attendance history calendar, late-allowance screen, apply for leave (try a weekend range and a holiday), request a correction.
3. Manager: approve or reject leave and corrections, view team attendance, assign shifts.
4. HR: employees directory, add/edit employee, payroll processing, reports export (CSV / PDF).
5. Admin: geofences, registered devices (reset), policies, audit logs, user roles.
6. Registration with the invitation code, forgot / reset password, "Remember me" on and off (kill and reopen the app).
7. Deny location or camera permission and confirm the app explains what to do.

Once the frontend is approved, the next phase builds `backend/` and `database/` and switches the app
to the real API with `EXPO_PUBLIC_USE_MOCK_API=false`.
