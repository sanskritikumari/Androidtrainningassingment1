# Android Concepts Demo

A small **Task Manager** app in Kotlin where each part demonstrates one core Android
concept, and the parts are wired together so you can see how the concepts **combine**.

[![Android build](https://github.com/sanskritikumari/Androidtrainningassingment1/actions/workflows/android-build.yml/badge.svg)](https://github.com/sanskritikumari/Androidtrainningassingment1/actions/workflows/android-build.yml)

📄 **Full project report:** [REPORT.md](REPORT.md)
📱 **Download the APK:** [latest release](https://github.com/sanskritikumari/Androidtrainningassingment1/releases/latest), built automatically by GitHub Actions on every push to `main`.

## How to run
1. Open the `AndroidConceptsDemo` folder in **Android Studio** (Koala or newer).
2. Let Gradle sync (the Gradle wrapper is included).
3. Run on an emulator or device with Android 7.0 (API 24) or newer.

Command line: `./gradlew assembleDebug`, and with an emulator running,
`./gradlew connectedDebugAndroidTest` (4 Espresso UI tests).

## Screenshots: real app on an Android emulator
Captured by the Espresso UI tests (`app/src/androidTest/.../AppFlowTest.kt`) on an Android 10 emulator in CI.

| Task added (Room → RecyclerView) | Back from DetailActivity | Form validation | Name from SharedPreferences |
|---|---|---|---|
| ![](docs/screenshots/01_task_list.png) | ![](docs/screenshots/02_back_on_list.png) | ![](docs/screenshots/03_validation.png) | ![](docs/screenshots/04_greeting.png) |

## Individual concepts → where to find them

| Concept | File |
|---|---|
| Application class | `App.kt` |
| Manifest, components & permissions | `AndroidManifest.xml` |
| Activity + full lifecycle logging | `ui/MainActivity.kt` (filter Logcat by `Lifecycle`) |
| Fragments + back stack + animations | `TaskListFragment.kt`, `AddTaskFragment.kt`, `MainActivity.showAddTask()` |
| ViewBinding | every Activity/Fragment |
| RecyclerView, ListAdapter, DiffUtil | `ui/TaskAdapter.kt` |
| ViewModel + LiveData (MVVM) | `ui/TaskViewModel.kt` |
| Room database (Entity, DAO, Database) | `data/` |
| Repository pattern | `data/TaskRepository.kt` |
| Kotlin coroutines (viewModelScope, lifecycleScope, Service scope) | ViewModel, DetailActivity, SyncService |
| Explicit Intent + extras | `DetailActivity.newIntent()` |
| Implicit Intent (share chooser) | `DetailActivity.shareTask()` |
| Options menu | `res/menu/main_menu.xml` |
| SharedPreferences | `util/Prefs.kt`, `SettingsActivity.kt` |
| Dark mode / theming | `SettingsActivity`, `App.kt`, `themes.xml` |
| Started Service | `service/SyncService.kt` |
| BroadcastReceiver: system broadcast | `receiver/AirplaneModeReceiver.kt` |
| BroadcastReceiver: custom broadcast | `MainActivity.syncReceiver` |
| Notifications, channels, PendingIntent | `util/NotificationHelper.kt` |
| Runtime permissions (Activity Result API) | `MainActivity.notificationPermission` |
| WorkManager | `worker/ReminderWorker.kt` |
| Snackbar with Undo, FAB, Material components | `TaskListFragment.kt` |

## Combinations of concepts: try these flows

1. **Add a task:** FAB → `AddTaskFragment` (back stack) → shared **ViewModel** → **Repository** → **Room** insert →
   Room's **Flow** re-emits → **LiveData** → `TaskListFragment` → **RecyclerView/DiffUtil** animates the new row.
   No manual refresh anywhere.
2. **Rotate the screen:** the Activity is destroyed and recreated (watch Logcat), but the **ViewModel** keeps
   the data and the **FragmentManager** restores the current fragment.
3. **Open a task:** row tap → **explicit Intent** with an extra → `DetailActivity` → **coroutine** loads from Room →
   **Share** fires an **implicit Intent** that any messaging/email app can handle.
4. **Sync now (menu):** **Service** starts → reads **Room** on a background coroutine → posts a **Notification**
   → sends a **custom broadcast** → `MainActivity`'s **BroadcastReceiver** shows a Toast and updates the toolbar subtitle.
5. **Remind me in 10 s:** **WorkManager** schedules a **Worker** → close the app → the Worker reads **Room** and
   posts a **Notification**, whose **PendingIntent** reopens the app.
6. **Settings:** save a name + dark mode to **SharedPreferences** → go back → `MainActivity.onResume()`
   (**lifecycle**) reads the name and greets you; **AppCompatDelegate** re-themes the whole app.
7. **Toggle airplane mode** while the list is visible: the **system broadcast** is caught. Press Home and toggle again:
   nothing happens, because the receiver is unregistered in `onStop()`.
8. **Long-press a task:** deleted from Room, **Snackbar** offers **Undo**, which re-inserts it.

## Architecture

```
 UI layer           Activities / Fragments  ──observe──▶  LiveData
                          │ events                          ▲
                          ▼                                 │
 ViewModel          TaskViewModel  (viewModelScope)  ───────┘
                          │
 Data layer         TaskRepository ◀── also used by SyncService & ReminderWorker
                          │
                    Room (TaskDao → SQLite)
```
