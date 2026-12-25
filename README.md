# TODO_Liat - Android To-Do List App (Java)

A feature-rich To-Do list application for Android, written in **Java**. It lets you create tasks with a date, time, and event label, stores them locally with **Room (SQLite)**, and reminds you with **alarms and notifications** - including an early reminder 10 minutes before the task is due.

## Features

- **Splash Screen** - Animated splash screen with a fade-in transition on app launch.
- **Task List (Home Screen)** - All tasks displayed in a `RecyclerView` with a clean card layout showing day, date, month, time, title, description, and status (`UPCOMING` / `COMPLETED`). A friendly animated GIF is shown when there are no tasks yet.
- **Create Task** - A Material **Bottom Sheet** for adding a new task with:
  - Title, description, and event fields
  - **DatePicker** dialog (past dates are blocked)
  - **TimePicker** dialog
  - Full input validation with helpful toast messages
- **Edit Task** - Reopen any task in the same bottom sheet, pre-filled with its saved data, and update it.
- **Delete Task** - With a confirmation dialog before removal.
- **Mark as Complete** - Confirmation dialog followed by a celebration dialog with an animated GIF.
- **Alarms & Notifications**
  - An exact alarm fires at the task's date and time using `AlarmManager` (works even in Doze mode via `setAndAllowWhileIdle`)
  - A **second reminder fires 10 minutes early** so you never miss a task
  - Notifications with a custom sound, delivered through a `BroadcastReceiver` + `Service`
  - Alarms are restored after device reboot (`BOOT_COMPLETED` receiver)
- **Calendar View** - A bottom sheet with a Material Calendar that **highlights every day that has a task** with a dot marker.
- **Navigation Drawer** - Side menu with a custom header and background.
- **Custom Typography** - The entire app uses the **Nunito** font family (7 weights) applied globally with Calligraphy.

## Tech Stack & Architecture

| Layer | Technology |
|---|---|
| Language | Java |
| Local Database | Room (SQLite) - Entity / DAO / Singleton database client |
| UI | Material Components, `RecyclerView`, `BottomSheetDialogFragment`, Navigation Drawer |
| Background Work | `AsyncTask` for all DB operations (off the main thread) |
| Scheduling | `AlarmManager` + `BroadcastReceiver` + `Service` |
| View Binding | ButterKnife |
| Image Loading | Glide (GIF support) |
| Calendar Widget | Applandeo Material Calendar View |
| Fonts | Calligraphy 3 / ViewPump (Nunito) |

## Project Structure

```
src/main/java/com/codegama/todolistapplication/
├── AppController.java                    # Application class - global font setup (Calligraphy)
├── activity/
│   ├── BaseActivity.java                 # Base activity (ViewPump context wrapping)
│   ├── SplashScreenActivity.java         # Animated splash screen
│   ├── MainActivity.java                 # Task list, navigation drawer, entry point
│   └── AlarmActivity.java                # Screen shown when an alarm fires
├── adapter/
│   └── TaskAdapter.java                  # RecyclerView adapter + popup menu (edit/delete/complete)
├── bottomSheetFragment/
│   ├── CreateTaskBottomSheetFragment.java # Create & edit tasks, schedules alarms
│   └── ShowCalendarViewBottomSheet.java   # Calendar with task days highlighted
├── broadcastReceiver/
│   ├── AlarmBroadcastReceiver.java       # Receives alarm broadcasts, posts notifications
│   └── AlarmService.java                 # Builds and shows notifications (channel support)
├── database/
│   ├── AppDatabase.java                  # Room database definition
│   ├── DatabaseClient.java               # Singleton database access
│   └── OnDataBaseAction.java             # DAO - queries (select, insert, update, delete)
└── model/
    └── Task.java                         # Room @Entity - task model
```

## Database Schema (`Task` entity)

| Column | Type | Description |
|---|---|---|
| `taskId` | int (PK, auto-generate) | Unique task ID |
| `taskTitle` | String | Task title |
| `taskDescription` | String | Task details |
| `date` | String | Due date (`dd-M-yyyy`) |
| `lastAlarm` | String | Due time (`HH:mm`) |
| `event` | String | Event label |
| `isComplete` | boolean | Completion status |
| `firstAlarmTime` / `secondAlarmTime` | String | Reminder times |

## Permissions

- `WAKE_LOCK` - wake the device for alarms
- `RECEIVE_BOOT_COMPLETED` - re-register alarms after reboot

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/nima1991zare/TODO_Liat-JAVA.git
   ```
2. Open the project in **Android Studio**.
3. Note: this repository contains the app module `src/` folder. Make sure your module's `build.gradle` includes the dependencies listed in the tech stack above (Room, ButterKnife, Glide, Material Components, Calligraphy 3 / ViewPump, and Applandeo Material Calendar View).
4. Sync Gradle, then build and run on an emulator or device.

## How It Works

1. **Add a task** - tap *Add Task*, fill in the fields, pick a date and time, and save.
2. The task is inserted into the Room database on a background thread and the list refreshes automatically.
3. Two exact alarms are scheduled: one **10 minutes before** the due time and one **at** the due time.
4. When an alarm fires, a notification (with sound) is shown - even after a device restart.
5. Track everything at a glance in the **calendar view**, and mark tasks complete when you're done.

---

### Built by Nima Zare

**Nima Zare** — Full-Stack Developer & Product Builder · Shiraz, Iran · remote worldwide

- Portfolio: [nimabuild.podu.dev](https://nimabuild.podu.dev/)
- GitHub: [@nima1991zare](https://github.com/nima1991zare)
- LinkedIn: [nima-zare-dev](https://www.linkedin.com/in/nima-zare-dev/)
- Email: nima1991zare@gmail.com
