# Project Report: Android Concepts Demo

**Project type:** Educational Android application
**Language / platform:** Kotlin, Android (min API 24 / Android 7.0, target API 34 / Android 14)
**Build system:** Gradle (Kotlin DSL), Android Gradle Plugin 8.5.2
**Date:** December 2026

---

## 1. Abstract

The Android Concepts Demo is a small Task Manager application built to show the core building
blocks of Android development, **individually and in combination**. Each class shows one concept,
for example an Activity, a Fragment, a Service, a BroadcastReceiver, Room or WorkManager. The app's
features are designed so that one user action passes through several of these components together.
For example, adding a task passes through a Fragment, a ViewModel, a Repository and a Room database,
and the list then updates on its own through LiveData and a RecyclerView. The code follows Google's
recommended app architecture (MVVM with a Repository) and is commented throughout so that it can be
used as study material.

## 2. Objectives

1. Demonstrate each of the four Android application components: **Activity, Service,
   BroadcastReceiver** and, through the system's share sheet, interaction with other apps'
   components via Intents.
2. Demonstrate modern Android Jetpack libraries: **ViewModel, LiveData, Room, WorkManager,
   Fragment KTX, ViewBinding**.
3. Show how these concepts **combine** in realistic user flows rather than isolated snippets.
4. Follow a clean, layered architecture that separates UI, state and data.
5. Handle modern platform requirements: runtime permissions (Android 13 notifications),
   notification channels (Android 8+), and receiver export flags (Android 14).

## 3. Tools and technologies

| Area | Technology | Version |
|---|---|---|
| Language | Kotlin | 1.9.24 |
| Build | Gradle / Android Gradle Plugin | 8.7 / 8.5.2 |
| Annotation processing | KSP | 1.9.24-1.0.20 |
| UI | AppCompat, Material Components 3, RecyclerView | 1.7.0 / 1.12.0 / 1.3.2 |
| Architecture | Lifecycle (ViewModel, LiveData) | 2.8.6 |
| Persistence | Room | 2.6.1 |
| Background work | WorkManager | 2.9.1 |
| Concurrency | Kotlin Coroutines | 1.8.1 |
| IDE | Android Studio (Koala or newer) | – |

## 4. System architecture

The application follows the **MVVM (Model–View–ViewModel)** pattern with a **Repository**:

```
 ┌──────────────────────── UI layer ────────────────────────┐
 │ MainActivity · TaskListFragment · AddTaskFragment         │
 │ DetailActivity · SettingsActivity                         │
 └───────────────┬──────────────────────────▲───────────────┘
                 │ user events               │ observes LiveData
 ┌───────────────▼──────────────────────────┴───────────────┐
 │ TaskViewModel  (survives rotation, viewModelScope)        │
 └───────────────┬──────────────────────────────────────────┘
                 │
 ┌───────────────▼──────────────────────────────────────────┐
 │ TaskRepository  ◀── also used by SyncService & ReminderWorker
 └───────────────┬──────────────────────────────────────────┘
                 │
 ┌───────────────▼──────────────────────────────────────────┐
 │ Room: AppDatabase → TaskDao → SQLite table "tasks"        │
 └──────────────────────────────────────────────────────────┘

 Side components: SyncService (Service) · AirplaneModeReceiver / syncReceiver
 (BroadcastReceivers) · ReminderWorker (WorkManager) · NotificationHelper · Prefs
```

**Why this design:** the UI never touches the database directly. The ViewModel holds screen
state and survives configuration changes. The Repository is the single source of truth, shared by
the UI, the Service and the Worker. Room's observable `Flow` queries keep the screen up to date
without any manual refresh.

## 5. Project structure

```
AndroidConceptsDemo/
├── app/build.gradle.kts            dependencies, ViewBinding, KSP
├── app/src/main/AndroidManifest.xml
└── app/src/main/java/com/example/conceptsdemo/
    ├── App.kt                      Application class (channel + theme setup)
    ├── data/
    │   ├── Task.kt                 Room @Entity
    │   ├── TaskDao.kt              Room @Dao (Flow + suspend queries)
    │   ├── AppDatabase.kt          Room database singleton
    │   └── TaskRepository.kt       Repository
    ├── ui/
    │   ├── MainActivity.kt         host Activity: lifecycle, menu, receivers, permissions
    │   ├── TaskListFragment.kt     list screen
    │   ├── AddTaskFragment.kt      form screen
    │   ├── TaskAdapter.kt          RecyclerView ListAdapter + DiffUtil
    │   ├── TaskViewModel.kt        shared ViewModel
    │   ├── DetailActivity.kt       explicit + implicit Intents
    │   └── SettingsActivity.kt     SharedPreferences + dark mode
    ├── service/SyncService.kt      started Service
    ├── receiver/AirplaneModeReceiver.kt
    ├── worker/ReminderWorker.kt    WorkManager CoroutineWorker
    └── util/
        ├── NotificationHelper.kt   channels, notifications, PendingIntent
        └── Prefs.kt                SharedPreferences wrapper
```

## 6. Concepts demonstrated

### 6.1 Individual concepts

| # | Concept | Where | What it shows |
|---|---|---|---|
| 1 | Application class | `App.kt` | One-time, app-wide setup before any screen opens |
| 2 | Manifest | `AndroidManifest.xml` | Declaring components, the launcher intent-filter, permissions |
| 3 | Activity lifecycle | `MainActivity.kt` | All callbacks logged under the Logcat tag `Lifecycle` |
| 4 | Fragments and back stack | `TaskListFragment`, `AddTaskFragment` | Swapping screens in one Activity; Back returns to the list |
| 5 | ViewBinding | All screens | Type-safe view access; binding cleared in `onDestroyView` to avoid leaks |
| 6 | RecyclerView + DiffUtil | `TaskAdapter.kt` | Efficient lists with automatic change animations |
| 7 | ViewModel + LiveData | `TaskViewModel.kt` | State that survives rotation; derived LiveData (`pendingCount`) |
| 8 | Room | `data/` | Entity, DAO, database; observable `Flow` queries |
| 9 | Repository | `TaskRepository.kt` | One source of truth shared by UI, Service and Worker |
| 10 | Coroutines | ViewModel, DetailActivity, SyncService | `viewModelScope`, `lifecycleScope`, a custom Service scope |
| 11 | Explicit Intent + extras | `DetailActivity.newIntent()` | Passing a task id between Activities |
| 12 | Implicit Intent | `DetailActivity.shareTask()` | `ACTION_SEND` share sheet to any capable app |
| 13 | Options menu | `res/menu/main_menu.xml` | Toolbar actions |
| 14 | SharedPreferences | `Prefs.kt`, `SettingsActivity` | Saving the user's name and theme |
| 15 | Theming / dark mode | `SettingsActivity`, `App.kt` | `AppCompatDelegate` night mode with a DayNight theme |
| 16 | Started Service | `SyncService.kt` | Background work that is independent of any screen; stops itself |
| 17 | BroadcastReceiver (system) | `AirplaneModeReceiver.kt` | Reacting to airplane-mode changes |
| 18 | BroadcastReceiver (custom) | `MainActivity.syncReceiver` | Service → Activity communication |
| 19 | Notifications | `NotificationHelper.kt` | Channels, notifications, `PendingIntent` |
| 20 | Runtime permissions | `MainActivity` | `POST_NOTIFICATIONS` through the Activity Result API |
| 21 | WorkManager | `ReminderWorker.kt` | Deferred work that runs even after the app is closed |
| 22 | Material UI | Layouts | FAB, Snackbar with Undo, cards, text fields, switch |

### 6.2 Combinations of concepts (user flows)

| Flow | Concepts combined | Sequence |
|---|---|---|
| **A. Add a task** | Fragment, back stack, shared ViewModel, Repository, Room, Flow, LiveData, RecyclerView | FAB → AddTaskFragment → `viewModel.add()` → Room insert → Flow re-emits → LiveData → list animates the new row |
| **B. Rotate the device** | Activity lifecycle, ViewModel, FragmentManager | The Activity is destroyed and recreated, but the data and current fragment are kept |
| **C. View and share** | Explicit Intent, coroutines, Room, implicit Intent | Tap a row → DetailActivity loads the task by id → Share opens the system share sheet |
| **D. Sync now** | Service, coroutines, Room, Notification, custom broadcast, BroadcastReceiver | Menu → Service reads pending count → posts a notification → broadcasts → Activity shows a Toast and updates the subtitle |
| **E. Reminder** | WorkManager, Room, Notification, PendingIntent | Schedule → close the app → Worker posts a notification after 10 s → tap it to reopen the app |
| **F. Settings** | SharedPreferences, Activity lifecycle (`onResume`), theming | Save name and theme → return → greeting appears and the theme changes |
| **G. Airplane mode** | System broadcast, lifecycle-scoped registration | The receiver only reacts while the screen is visible (registered in `onStart`, removed in `onStop`) |
| **H. Delete with undo** | RecyclerView, ViewModel, Room, Snackbar | Long-press → delete → Undo re-inserts the task |

## 7. Implementation highlights

- **No manual refresh:** the DAO returns `Flow<List<Task>>`, which the ViewModel converts to
  LiveData. Any insert, update or delete, from any component, updates the visible list.
- **Shared ViewModel:** both Fragments use `activityViewModels()`, so they share one
  instance without passing data between them.
- **Lifecycle safety:** Fragments observe with `viewLifecycleOwner` and clear their binding in
  `onDestroyView`. Receivers are registered and unregistered in `onStart` and `onStop`.
- **Thread safety:** all database work runs in `suspend` functions. The database is a
  double-checked-locking singleton.
- **Modern platform compliance:** notification channels (API 26+), the runtime notification
  permission (API 33+), `RECEIVER_NOT_EXPORTED` via `ContextCompat.registerReceiver` (API 34),
  `FLAG_IMMUTABLE` PendingIntents, and a package-restricted custom broadcast.
- **Readable code:** each class starts with a `CONCEPT:` or `COMBINATION:` comment saying what it
  teaches.

## 8. How to build and run

**Quickest:** download `AndroidConceptsDemo-debug.apk` from the repository's
[latest release](https://github.com/sanskritikumari/Androidtrainningassingment1/releases/latest)
and install it on an Android 7.0+ phone.

**From source:**

1. Clone the repository and open the folder in Android Studio (Koala or newer).
2. Let Gradle sync. Android Studio supplies the Gradle wrapper jar if it is missing.
3. Run on an emulator or device with Android 7.0 (API 24) or newer.
4. Open **Logcat** and filter by `Lifecycle` or `SyncService` to watch components at work.

## 9. Suggested test checklist

| # | Test | Expected result |
|---|---|---|
| 1 | Add a task with an empty title | "Title is required" error shown; nothing saved |
| 2 | Add a valid task | Returns to the list; new row appears; pending count increases |
| 3 | Tick a task's checkbox | Title is struck through; pending count decreases; row moves down |
| 4 | Rotate on any screen | Data and current screen are preserved |
| 5 | Tap a task, then Share | Detail screen shows the task; share sheet opens |
| 6 | Menu → Sync now | Toast "Syncing…", then after about 2 s a notification and "Sync finished" Toast |
| 7 | Menu → Remind me in 10 s, then close the app | Reminder notification appears if tasks are pending |
| 8 | Settings → enter a name, enable dark mode | Toolbar shows "Hi, <name>"; app switches to dark theme |
| 9 | Toggle airplane mode while the app is open, then in the background | Toast only while the app is visible |
| 10 | Long-press a task, then Undo | Task disappears, then comes back |
| 11 | Deny the notification permission (Android 13+) | App keeps working; notifications are skipped silently |

## 10. Limitations and status

- **Build status:** the project compiles successfully. A GitHub Actions workflow
  (`.github/workflows/android-build.yml`) builds the debug APK on every push to `main`
  (first successful build: `BUILD SUCCESSFUL in 1m 27s`) and publishes it under
  [Releases → latest](https://github.com/sanskritikumari/Androidtrainningassingment1/releases/latest).
- **Emulator UI tests:** 4 Espresso tests (`app/src/androidTest/.../AppFlowTest.kt`) run the
  real app on an Android 10 emulator in CI on every push, and **all pass**: adding a task
  (Fragment → ViewModel → Room → RecyclerView), opening DetailActivity through an explicit Intent
  and returning, rejecting an empty title, and the Settings name appearing in the toolbar through
  SharedPreferences and `onResume`. Screenshots are in `docs/screenshots/`.
- Checklist items not covered by those tests (Sync service and notification, WorkManager reminder,
  airplane-mode receiver, share sheet, swipe/undo) should still be checked by hand on a phone.
- The Gradle wrapper (`gradlew`, Gradle 8.7) is included.
- "Sync" is simulated with a 2-second delay; there is no real server.
- The Room schema is version 1 with no migrations.
- There are no automated unit or instrumented tests yet.

## 11. Future enhancements

- Add **unit tests** (ViewModel, Repository) and **instrumented tests** (Room DAO, Espresso UI).
- Use **Hilt** for dependency injection in place of manual construction.
- Use the **Navigation component** with Safe Args in place of manual fragment transactions.
- Add a **Jetpack Compose** version of the screens for comparison with XML Views.
- Add a **bound Service** and a **ContentProvider** to complete the four component types.
- Add a real backend sync with **Retrofit**.

## 12. Conclusion

The project shows the main Android building blocks in one small, readable codebase. More
importantly, it shows how they fit together: data moves from the database to the screen on its
own, background components share the same data layer as the UI, and lifecycle awareness keeps the
app correct across rotation, backgrounding and permission changes. It works both as a reference
implementation and as a starting point for larger Android applications.
