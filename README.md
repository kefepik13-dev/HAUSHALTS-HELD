# HaushaltsHeld - Household Planner App

A simple Android application for managing household tasks in groups (shared flats, student housing, families).

## Features

- **Authentication**: Login and registration using Firebase Authentication
- **Groups**: Create or join groups using invitation codes
- **Tasks**: Create and manage household tasks assigned to group members
- **Dashboard**: View your tasks and all group tasks
- **Calendar**: View tasks for specific dates

## Setup Instructions

### Prerequisites

- Android Studio (latest version)
- Android SDK 24 or higher
- Firebase account

### Firebase Setup

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Create a new project or select an existing one
3. Add an Android app to your project:
   - Package name: `com.example.haushaltsheld`
   - Download `google-services.json`
4. Place `google-services.json` in the `app/` directory
5. Enable Authentication:
   - Go to Authentication → Sign-in method
   - Enable Email/Password authentication
6. Enable Firestore:
   - Go to Firestore Database
   - Create database in test mode (for development)

### Building the Project

1. Open the project in Android Studio
2. Sync Gradle files
3. Build and run the app on an emulator or device

## Project Structure

```
app/src/main/java/com/example/haushaltsheld/
├── model/              # Data models (User, Group, Task)
├── ui/
│   ├── auth/          # Login and Register activities
│   ├── dashboard/     # Main dashboard activity
│   ├── group/         # Create/Join group activities
│   ├── calendar/      # Calendar activity
│   └── task/          # Task adapter
```

## Firestore Structure

### Collections

- **users**: User profiles
  - `id`: Firebase Auth UID
  - `email`: User email
  - `name`: Display name
  - `groupId`: Current group ID (optional)

- **groups**: Group information
  - `name`: Group name
  - `invitationCode`: Unique code to join
  - `adminId`: Admin user ID
  - `memberIds`: List of member user IDs

- **tasks**: Household tasks
  - `groupId`: Group this task belongs to
  - `title`: Task title
  - `assignedUserId`: Assigned user ID
  - `assignedUserName`: Assigned user name
  - `date`: Task date (Timestamp)
  - `status`: "open" or "completed"

## Usage

1. **Register/Login**: Create an account or login with existing credentials
2. **Create or Join Group**: Create a new group or join using an invitation code
3. **Add Tasks**: Click the + button to add tasks assigned to group members
4. **View Tasks**: Switch between "My Tasks" and "All Tasks" tabs
5. **Calendar**: View tasks for specific dates
6. **Complete Tasks**: Tap on a task to toggle completion status

## Technical Details

- **Language**: Kotlin
- **Min SDK**: 24
- **Architecture**: Simple MVVM pattern (Activities with direct Firebase calls)
- **UI**: XML layouts with Material Design components
- **Database**: Firebase Firestore
- **Authentication**: Firebase Authentication

## Notes for Students

This is a beginner-friendly project designed for learning:
- No dependency injection frameworks
- No coroutines (uses Firebase callbacks)
- Simple, readable code structure
- Direct Firebase SDK usage
- Basic error handling

## License

This project is for educational purposes.

