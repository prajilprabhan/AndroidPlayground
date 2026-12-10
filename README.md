# Android Playground

A modular Android Java application showcasing core Android SDK fundamentals, UI components, activity lifecycle callbacks, intents, menus, dialogs, and persistent storage.

## Overview

**Android Playground** organizes a collection of standalone Android lab experiments behind a central launcher dashboard ([`MainActivity.java`](app/src/main/java/com/example/myapplication/MainActivity.java)). Each button on the main screen launches a dedicated activity demonstrating a specific Android concept.

## Features

| Feature | Description | Activity |
| :--- | :--- | :--- |
| **Hello World** | Basic starter activity rendering a simple XML layout and text view | [`HelloWorld.java`](app/src/main/java/com/example/myapplication/HelloWorld.java) |
| **Profile & Info** | Formatted student/personal detail view | [`MainActivity2.java`](app/src/main/java/com/example/myapplication/MainActivity2.java) |
| **Quiz / Q&A** | Interactive question-and-answer interface with answer checking | [`QuestionandAnswer.java`](app/src/main/java/com/example/myapplication/QuestionandAnswer.java) |
| **Toast Notifications** | Displays standard and custom Toast feedback messages | [`ToastActivity.java`](app/src/main/java/com/example/myapplication/ToastActivity.java) |
| **Calculator** | Basic arithmetic calculator (addition, subtraction, multiplication, division) | [`Calculator.java`](app/src/main/java/com/example/myapplication/Calculator.java) |
| **Date & Time Picker** | Interactive date and time picker dialogs | [`Dateandtime.java`](app/src/main/java/com/example/myapplication/Dateandtime.java) |
| **Activity Lifecycle** | Demonstrates and logs Android lifecycle callbacks (`onCreate`, `onStart`, `onResume`, etc.) | [`LifecycleActivity.java`](app/src/main/java/com/example/myapplication/LifecycleActivity.java) |
| **Implicit Intent** | Uses `Intent.ACTION_VIEW` to open a web URL (`https://www.google.com`) in an external browser | [`ImplicitActivity.java`](app/src/main/java/com/example/myapplication/ImplicitActivity.java) |
| **Explicit Intent** | Direct navigation between internal application activities | [`ExplicitActivity.java`](app/src/main/java/com/example/myapplication/ExplicitActivity.java) |
| **Data Passing Intent** | Sends and receives string payloads across activities using Intent extras | [`Data_passing_intent.java`](app/src/main/java/com/example/myapplication/Data_passing_intent.java) → [`Main_datapassing_intent.java`](app/src/main/java/com/example/myapplication/Main_datapassing_intent.java) |
| **Options & Context Menus** | App bar Options Menu (`res/menu/options_menu.xml`) and long-press Context Menu | [`ContextOptionMenu.java`](app/src/main/java/com/example/myapplication/ContextOptionMenu.java) |
| **Alert Dialog** | Modal confirmation dialog with positive and negative action handlers | [`AlertMsg.java`](app/src/main/java/com/example/myapplication/AlertMsg.java) |
| **Shared Preferences** | Persistent local key-value storage (`MODE_PRIVATE`) to save and load user inputs | [`SharedPrefence.java`](app/src/main/java/com/example/myapplication/SharedPrefence.java) |

## Project Structure

```text
app/src/main/
├── AndroidManifest.xml
├── java/com/example/myapplication/
│   ├── AlertMsg.java
│   ├── Calculator.java
│   ├── ContextOptionMenu.java
│   ├── Data_passing_intent.java
│   ├── Dateandtime.java
│   ├── ExplicitActivity.java
│   ├── HelloWorld.java
│   ├── ImplicitActivity.java
│   ├── LifecycleActivity.java
│   ├── MainActivity.java
│   ├── MainActivity2.java
│   ├── Main_datapassing_intent.java
│   ├── QuestionandAnswer.java
│   ├── SharedPrefence.java
│   └── ToastActivity.java
└── res/
    ├── layout/          # XML layouts for all activities
    ├── menu/            # Menu resources (options_menu.xml)
    └── values/          # Colors, strings, styles, and themes
```

## Tech Stack & Requirements

- **Language:** Java (`JavaVersion.VERSION_1_8`)
- **Min SDK:** `23` (Android 6.0)
- **Compile / Target SDK:** `32` (Android 12L)
- **Android Gradle Plugin:** `7.3.1`
- **Libraries:** AndroidX AppCompat `1.4.2`, Material Components `1.6.1`, ConstraintLayout `2.1.4`
- **JDK:** JDK 17 (configured in [`gradle.properties`](gradle.properties))

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/prajilprabhan/AndroidPlayground.git
   ```
2. **Open in Android Studio:**
   - Open the cloned root directory in Android Studio.
   - Ensure JDK 17 is available (or adjust `org.gradle.java.home` in [`gradle.properties`](gradle.properties) for your local machine).
3. **Sync & Run:**
   - Let Gradle sync dependencies.
   - Run the `app` configuration on an Android emulator or physical device (API 23+).

## Author

- **Prajil** — [@prajilprabhan](https://github.com/prajilprabhan)
