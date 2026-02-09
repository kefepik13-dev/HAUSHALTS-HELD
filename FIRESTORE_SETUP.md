# Firestore Database erstellen

## Schritt-für-Schritt Anleitung

### Schritt 1: Firebase Console öffnen
1. Gehe zu [Firebase Console](https://console.firebase.google.com/)
2. Wähle dein Projekt **"haushaltsheld-b1bc6"** aus

### Schritt 2: Firestore Database erstellen
1. Klicke links im Menü auf **"Firestore Database"** (oder "Build" → "Firestore Database")
2. Klicke auf **"Create database"** (grüner Button)

### Schritt 3: Sicherheitsregeln wählen
- Wähle **"Start in test mode"** (für Entwicklung)
  - ⚠️ **Wichtig**: Test-Modus erlaubt allen authentifizierten Usern zu lesen/schreiben
  - Für Produktion später ändern!

### Schritt 4: Location wählen
- Wähle eine Location (z.B. **us-central1** oder **europe-west1**)
- Klicke auf **"Enable"**

### Schritt 5: Warten
- Firestore wird jetzt erstellt (dauert 1-2 Minuten)
- Du siehst dann eine leere Datenbank

### Schritt 6: App testen
1. In Android Studio: **Build → Clean Project**
2. **Run → Run 'app'**
3. Versuche jetzt eine Gruppe zu erstellen
4. Es sollte funktionieren!

## ✅ Fertig!

Nach dem Erstellen von Firestore kannst du:
- Gruppen erstellen
- Gruppen beitreten
- Tasks erstellen
- Tasks im Dashboard sehen

## Sicherheitsregeln (später für Produktion)

Für jetzt ist Test-Modus OK. Später solltest du die Regeln ändern:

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

Diese Regel erlaubt allen authentifizierten Usern zu lesen/schreiben.

