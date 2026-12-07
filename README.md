# QueueLess — Smart Hospital & Service Queue Management System

[![Flutter](https://img.shields.io/badge/Flutter-3.47%2B-02569B?logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-3.12%2B-0175C2?logo=dart&logoColor=white)](https://dart.dev)
[![Firebase](https://img.shields.io/badge/Firebase-Auth%20%7C%20Firestore-FFCA28?logo=firebase&logoColor=black)](https://firebase.google.com)

**QueueLess** is a cross-platform Flutter and Firebase application built to eliminate physical waiting lines in hospitals and clinics. It connects **Patients** (mobile app), **Hospital Admins** (web/desktop dashboard), and **Reception/Medical Staff** (staff portal) in real time using Cloud Firestore.

---

## Key Features

### 1. Patient / Customer App (Mobile)
- **Hospital & Service Discovery**: View live hospital queue status (`Open` / `Closed`), operating details, and available medical services.
- **QR Code Check-In**: Built-in camera QR scanner (`mobile_scanner`) supporting universal web URLs (`https://queueless.web.app/join?...`), custom deep links (`queueless://join?...`), and direct hospital IDs.
- **Instant & Scheduled Token Booking**:
  - Choose between **Live Walk-in** tokens or **Scheduled Time Slots**.
  - View assigned doctor details (name, specialization, and chamber/room).
  - Transparent **Estimated Wait Time Ranges** (e.g., `10–15 mins`) across service cards, booking sheets, live banners, and token slips.
- **Live Queue Tracking & Digital Pass**:
  - Real-time status updates (`WAITING IN QUEUE` → `NOW CALLING • GO TO COUNTER`).
  - Digital token slip with scannable QR code (`queueless://token?id=...&number=...`).
  - **My Tokens** tab with live active-token badge count and **Profile** tab with profile image management (`image_picker`).

### 2. Hospital Admin Portal (Web & Desktop Responsive)
- **Admin Dashboard**: Real-time KPI summary cards (total tokens, waiting count, active services, staff on duty, average wait), live queue snapshot, quick actions, recent activity feed, and built-in **Firebase Health & Latency Monitor**.
- **Hospital Services Management**:
  - Add, edit, activate/deactivate, or delete hospital services.
  - Assign doctors, specializations, and consultation rooms/chambers.
  - Configure **Estimated Time Ranges** (`Min` to `Max` minutes) with quick preset chips (`5-10`, `10-15`, `15-20`, `20-30`, `30-45 min`).
- **Live Queue Management**:
  - Responsive live token table with real-time search (by token number, patient name, or service) and filter tabs (`Active`, `Waiting`, `Called`, `Completed`, `All`).
  - **Current Patient** & **Up Next** control panels for calling, re-calling, completing, skipping, re-queuing, or cancelling tokens.
  - **Add Walk-in Patient** dialog with validated patient input and automatic service/doctor mapping.
  - One-click **Open / Close Queue** control.
- **Staff Management**: Unified directory of registered staff/doctors (`users` and `businesses/{businessId}/staff`) tracking duty status and assigned counters.
- **Hospital Profile**: Manage hospital name, category, address, contact details, and operating hours.
- **QR Code Studio**: Generate general or service-specific check-in QR codes in Web Link, Deep Link, or Raw ID format, copy links, and preview printable **QR Standees**.

### 3. Staff Portal
- Dedicated sidebar workspace for reception and medical staff (`StaffMainScreen`).
- Service-scoped **Staff Dashboard** showing tokens relevant to the staff member's assigned service (`assignedService` or `All services`) alongside full **Queue Management** controls.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Framework** | Flutter (Material UI, responsive Web/Desktop & Mobile layouts) |
| **Language** | Dart (`^3.12.1`) |
| **Backend & Database** | Cloud Firestore (`cloud_firestore: ^6.8.0`) |
| **Authentication** | Firebase Authentication (`firebase_auth: ^6.5.7`) |
| **QR Generation & Scanning** | `qr_flutter: ^4.1.0`, `mobile_scanner: ^7.4.2` |
| **Media & Typography** | `image_picker: ^1.2.3`, `google_fonts: ^6.1.0` |
| **Android Build Toolchain** | Gradle `9.5.0`, AGP `9.3.1`, Kotlin `2.4.20`, Java `17` |

---

## Project Structure

```text
lib/
├── main.dart                              # App entry point, Firebase init, Web/Mobile routing
├── firebase_options.dart                  # Multi-platform Firebase configuration
├── SplashScreen.dart                      # Mobile splash & session routing
├── LoginScreen.dart                       # Customer sign-in screen
├── SignUpScreen.dart                      # Customer registration screen
├── CustomerHomeScreen.dart                # Patient Home, Live Pass, My Tokens, & Profile tabs
├── QRScannerScreen.dart                   # Camera QR scanner for hospital/service check-in
├── QueueManagement.dart                   # Shared live queue console (Admin & Staff)
├── BusinessAdmin/
│   ├── AdminLoginScreen.dart              # Admin & Staff portal authentication
│   ├── AdminDashboard.dart                # Admin shell, KPIs, snapshot, & Firebase diagnostics
│   ├── AdminDataHelper.dart               # Business ID resolution & Firebase health metrics
│   ├── ServiceScreen.dart                 # Service CRUD & estimated time range configuration
│   ├── StaffScreen.dart                   # Staff directory & duty status management
│   ├── HospitalProfile.dart               # Hospital profile editor & guidelines
│   └── QRScreen.dart                      # QR generator & printable standee preview
└── Staff/
    ├── StaffMainScreen.dart               # Staff portal navigation shell
    ├── StaffDashboardScreen.dart          # Service-filtered staff queue dashboard
    └── Services_screen.dart               # Service browser, booking sheet, & token slip dialog
```

---

## Firestore Data Model

```text
users/{uid}
  ├── name, email, role ("customer" | "staff" | "doctor" | "admin")
  ├── businessId, assignedService, profileImage

businesses/{businessId}
  ├── name, category, address, phone, email, operatingHours
  ├── isQueueOpen, tokenCount, activeTokens, averageWait
  ├── services/{serviceId}
  │     ├── name, description, isActive
  │     ├── estimatedMinMinutes, estimatedMaxMinutes, estimatedTimeRange, estimatedMinutes
  │     └── doctorName, doctorDesignation, doctorRoom
  ├── tokens/{tokenId}
  │     ├── tokenNumber, status ("waiting" | "called" | "completed" | "skipped" | "cancelled")
  │     ├── serviceId, serviceName, userId, userName, phoneNumber
  │     ├── bookingType ("Walk-in" | "Live Walk-in" | "Scheduled Slot"), timeSlot, counter
  │     ├── estimatedMinMinutes, estimatedMaxMinutes, estimatedMinutes
  │     └── doctorId, doctorName, doctorDesignation, doctorRoom, joinedAt, calledAt, completedAt
  └── staff/{staffId}
        └── name, email, role, assignedCounter, status, isOnDuty
```

---

## Getting Started

### Prerequisites
- [Flutter SDK](https://docs.flutter.dev/get-started/install) (Dart SDK `^3.12.1`)
- Android Studio / Xcode / Chrome (for Web)
- A configured [Firebase Project](https://console.firebase.google.com/) with **Email/Password Authentication** and **Cloud Firestore** enabled

### Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/Prince-097/queue_less.git
   cd queue_less
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Configure Firebase**
   - Ensure `android/app/google-services.json`, `lib/firebase_options.dart`, and `firestore.rules` match your Firebase project (or regenerate using `flutterfire configure`).
   - Deploy Firestore security rules if needed:
     ```bash
     firebase deploy --only firestore:rules
     ```

4. **Run the application**
   - **Mobile (Customer App)**
     ```bash
     flutter run
     ```
   - **Web (Admin & Staff Portal)**
     ```bash
     flutter run -d chrome
     ```
   - **Build Android Debug APK**
     ```bash
     flutter build apk --debug
     # Or smaller ABI-split APKs for emulators/devices:
     flutter build apk --debug --split-per-abi
     ```

---

## Platform Routing Behavior

In [`lib/main.dart`](lib/main.dart), `QueueLessApp` automatically adapts the entry screen based on platform:
- **Web (`kIsWeb == true`)**: Opens `AuthScreen` (`BusinessAdmin/AdminLoginScreen.dart`) for Hospital Admin and Staff access.
- **Mobile (`Android` / `iOS`)**: Opens `SplashScreen` for Patient onboarding, authentication, and queue booking.

Named routes registered in `MaterialApp`:
- `/login` → `LoginScreen`
- `/signup` → `SignupScreen`
- `/home` → `HomeScreen`
- `/adminDashboard` → `DashboardScreen`
- `/staffDashboard` → `StaffMainScreen`

---

## Notes & Troubleshooting

- **Windows Cross-Drive Builds**: If your Pub cache is on `C:\` and the repository is on another drive (e.g., `D:\`), `android/gradle.properties` includes `kotlin.incremental=false` to prevent Kotlin incremental cache path-root conflicts.
- **Emulator Storage Space**: Universal debug APKs are ~170 MB. If an Android emulator reports `INSTALL_FAILED_INSUFFICIENT_STORAGE`, either increase AVD internal storage in Device Manager or run `flutter build apk --debug --split-per-abi` and install the matching ABI APK (e.g., `app-x86_64-debug.apk`).
- **Security Rules Notice**: The included `firestore.rules` file is configured for development/testing convenience. Restrict `businesses` read/write rules with proper authentication and role checks before deploying to production.
