# Notes

Offline notes for Android. Create a note, give it a color, find it later, or swipe it away. Notes stay on the device.

## What it does

- Lists saved notes on the home screen. An empty list asks you to create the first one.
- Adds a note and edits an existing one: title, body, and one of four colors (red, pink, yellow, aqua).
- Saves only when the title is at least 5 characters, the body is at least 10, and something actually changed. Leaving with unsaved edits asks you to keep or discard them.
- Opens an existing note in read mode and switches to editing.
- Searches loaded notes by title and description, case-insensitive.
- Deletes a note by swiping it left.
- Follows the system light and dark theme.

## Stack

| | |
|---|---|
| Language | Kotlin 1.9.20 |
| UI | Jetpack Compose, Material 3, Compose BOM `2023.10.01`, compiler extension `1.5.4` |
| Navigation | Voyager `1.0.0-rc10` |
| DI | Koin `3.4.3` |
| Async | Kotlin coroutines and `Flow` |
| Storage | SQLDelight `1.5.5` (Android driver) |
| Build | Android Gradle Plugin `8.2.0-rc03`, Gradle `8.2` |
| SDK | min 23, compile/target 34 |
| App id | `com.javakotlindev.notes` |

The manifest declares `INTERNET`. The app does not call a network API.

## Architecture

Three layers, wired in `NotesApplication` with Koin:

- **presentation** — Compose screens (`Home`, `Note`, `Search`), a small MVI-style `BaseViewModel` (`State` + one-off side effects), and Voyager navigation. `NoteModel` is `Parcelable` so a screen can receive the note it opens.
- **domain** — `NoteModel`, `NotesRepository`, and two use cases: validate fields before save, and filter notes by the search query.
- **data** — SQLDelight `NotesEntity` (`id`, `title`, `description`, `color`), a DAO, mappers, and `NotesRepositoryImpl`.
