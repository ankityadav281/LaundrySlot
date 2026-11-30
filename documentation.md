@
# LaundrySlot - Project Documentation

## 1. Project Overview
**LaundrySlot** is an Android application built for hostellers/students to manage and book washing machines in their hostel blocks. The app aims to prevent queues and conflicts by providing a digital queue system where users can view live availability, reserve slots, start wash cycles, and report machine issues. 

It handles two primary states of connectivity:
- **Online:** Data is synchronized seamlessly with Firebase (Firestore) in real-time.
- **Offline:** The app allows some functionality using a local Room database, deferring sync requests until the network is restored.

## 2. Tech Stack & Architecture
- **Language:** Kotlin
- **UI Framework:** Jetpack Compose (Material 3)
- **Architecture:** MVVM (Model-View-ViewModel) + Clean Architecture principles
- **Dependency Injection:** Hilt
- **Local Database:** Room (with Coroutines Flow for reactive updates)
- **Cloud Backend:** Firebase (Authentication, Firestore, Analytics)
- **Background Tasks:** WorkManager (for cycle reminders, slot reminders, and background sync)
- **Local Key-Value Storage:** Preferences DataStore & EncryptedSharedPreferences (for secure MPIN/session storage)

## 3. Directory Structure and File Responsibilities

The codebase is organized by feature/layer within com.example.laundryslot.

### domain/model/ (Core Data Structures)
*   **User.kt**: Data class representing a hosteller (ID, name, room, etc.).
*   **WashingMachine.kt**: Entity for a machine (id, block, status, current cycle info).
*   **SlotBooking.kt**: Entity for a reserved time slot (times, user info, sync status).
*   **MachineIssueReport.kt**: Entity for a reported broken machine.
*   **LaundryNotice.kt**: Represents notice board items/guidelines shown to users.
*   **SlotTimeHelper.kt**: Business logic for calculating half-hourly slots and time overlaps.
*   **MachineStatus.kt & SyncStatus.kt**: Enums for machine states (AVAILABLE, IN_USE, OUT_OF_ORDER) and sync states (PENDING, SYNCED).

### data/local/ (Local Persistence)
*   **AppDatabase.kt**: Room database configuration.
*   **WashingMachineDao.kt, SlotBookingDao.kt, MachineIssueDao.kt**: Data Access Objects for local CRUD operations.
*   **SessionManager.kt**: Handles DataStore (session info, offline mode flags) and EncryptedSharedPreferences (MPIN and credential caching).
*   **Converters.kt**: Room type converters (e.g., Enum to String).

### data/repository/ (Single Source of Truth)
*   **AuthRepository.kt**: Wraps Firebase Authentication calls.
*   **FirestoreRepository.kt**: Handles direct interactions with Firebase Firestore.
*   **LaundryRepository.kt**: The core data orchestrator. It manages the complex logic of deciding whether to fetch/write to Room or Firestore, handling slot locks, and triggering background syncs.

### data/worker/ & data/sync/ (Background Processing)
*   **LaundryCycleReminderWorker.kt**: Triggers a local notification when a wash cycle finishes.
*   **SlotReminderWorker.kt**: Triggers a local notification 15 minutes before a reserved slot begins.
*   **SyncWorker.kt**: Executes offline-to-online data synchronization when the device reconnects to the internet.
*   **BootReceiver.kt**: Restores alarms/WorkManager jobs if the device reboots.

### viewmodel/ (UI Logic & State Management)
*   **LoginViewModel.kt**: Manages sign-up, login, and MPIN validation.
*   **DashboardViewModel.kt**: Prepares live machine availability and notices for the home screen.
*   **BookingViewModel.kt**: Handles the slot selection and reservation logic.
*   **MySlotsViewModel.kt**: Manages the user's personal history of active and completed bookings.
*   **ProfileViewModel.kt**: Handles user profile display, language switching, and logout.
*   **SessionViewModel.kt & SplashViewModel.kt**: Global session state management.

### ui/screens/ (Jetpack Compose Screens)
*   **MainScreen.kt**: The main scaffold housing the NavHost and the Bottom Navigation Bar.
*   **splash/SplashScreen.kt**: Animated entry point of the app. Routes the user based on their session state.
*   **login/LoginScreen.kt**: Handles ID/Password and MPIN login flows.
*   **dashboard/DashboardScreen.kt**: Main view showing machine status cards and notices.
*   **booking/BookingScreen.kt**: The UI for picking a date, time slot, and wash cycle.
*   **activity/MySlotsScreen.kt**: Shows upcoming, active, and completed wash cycles.
*   **issues/ReportIssueScreen.kt**: Form for reporting a broken machine.
*   **profile/ProfileScreen.kt**: User settings and logout.

### ui/components/ (Reusable UI Elements)
*   Contains modular Jetpack Compose views like LaundryButton.kt, LaundryTextField.kt, MachineCard.kt, ActiveWashProgressCard.kt, and Bottom Sheets.

### ui/theme/ (Design System)
*   **Color.kt, Theme.kt, Type.kt**: Material 3 theming (colors, typography, shapes) specific to the LaundrySlot brand.

### di/ (Dependency Injection)
*   **DatabaseModule.kt, FirebaseModule.kt**: Hilt modules that provide Singleton instances of Repositories, DAOs, and Firebase instances.

### util/*   **NetworkMonitor.kt**: Utility for observing live internet connectivity state.
*   **LocaleHelper.kt**: Utility for switching in-app languages.

## 4. Key Features & Workflows
1.  **Secure MPIN Login:** The app caches the user session locally. If the session is active, the user can quickly log back in using a 4-digit MPIN.
2.  **Instant Wash vs. Reserved Booking:** 
    *   *Instant Wash:* Claims a currently available machine. Requires internet.
    *   *Reserved Booking:* Claims a future 30-minute block.
3.  **Conflict Resolution:** Firestore transactions are used with machine_slot_locks to ensure two users cannot book the same machine at the same exact second.
4.  **Offline Tolerance:** Actions like canceling a booking or completing a cycle when the internet drops are queued as PENDING in Room and fired off via SyncWorker later.
@
