# Firebase Setup Required

## Important: Add google-services.json

Before building the app, you **must** add your Firebase configuration file:

### Schritt-für-Schritt Anleitung:

1. **Öffne die Firebase Console**
   - Gehe zu [Firebase Console](https://console.firebase.google.com/)
   - Melde dich mit deinem Google-Konto an

2. **Wähle dein Projekt aus**
   - Klicke auf dein Firebase-Projekt (mit dem Namen "HaushaltsHeld" oder wie du es genannt hast)

3. **Android-App hinzufügen**
   - Klicke auf das **Android-Symbol** (oder auf "Add app" → "Android")
   - **Package name eingeben**: `com.example.haushaltsheld`
     - ⚠️ **WICHTIG**: Dieser Name muss genau mit dem `applicationId` in `app/build.gradle.kts` übereinstimmen!
   - **App nickname** (optional): z.B. "HaushaltsHeld App"
   - **Debug signing certificate SHA-1** (optional): Kann leer gelassen werden für Entwicklung
   - Klicke auf **"Register app"**

4. **google-services.json herunterladen**
   - Nach dem Registrieren wird die Datei `google-services.json` angezeigt
   - Klicke auf **"Download google-services.json"**
   - Speichere die Datei

5. **Datei in das Projekt einfügen**
   - Kopiere die heruntergeladene `google-services.json` Datei
   - Füge sie in den Ordner `app/` ein (auf der gleichen Ebene wie `build.gradle.kts`)
   - Die Struktur sollte so aussehen:
     ```
     app/
     ├── build.gradle.kts
     ├── google-services.json  ← Hier!
     ├── src/
     └── ...
     ```

6. **In Android Studio aktualisieren**
   - Öffne Android Studio
   - Klicke auf **"Sync Project with Gradle Files"** (Elefanten-Symbol)
   - Warte bis der Sync abgeschlossen ist

✅ **Fertig!** Die App ist jetzt mit Firebase verbunden.

## Enable Firebase Services

### 1. Authentication
- Go to Authentication → Sign-in method
- Enable **Email/Password** provider

### 2. Firestore Database
- Go to Firestore Database
- Click "Create database"
- Start in **test mode** (for development)
- Choose a location (e.g., us-central1)

## Firestore Security Rules (for testing)

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```

**Note**: These rules allow any authenticated user to read/write. For production, implement proper security rules.

## Testing

After setup:
1. Build and run the app
2. Register a new user
3. Create a group
4. Share the invitation code with other users
5. Add tasks and test the calendar view

