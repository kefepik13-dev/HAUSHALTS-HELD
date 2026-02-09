# Firebase Authentication Fehler beheben

## Fehler: "internal error configuration_not_found"

Dieser Fehler bedeutet, dass **Firebase Authentication nicht aktiviert** ist.

## Lösung: Firebase Authentication aktivieren

### Schritt 1: Firebase Console öffnen
1. Gehe zu [Firebase Console](https://console.firebase.google.com/)
2. Wähle dein Projekt "haushaltsheld-b1bc6" aus

### Schritt 2: Authentication aktivieren
1. Klicke links im Menü auf **"Authentication"** (oder "Build" → "Authentication")
2. Klicke auf **"Get started"** (falls noch nicht aktiviert)
3. Gehe zum Tab **"Sign-in method"** (oben)
4. Klicke auf **"Email/Password"**
5. Aktiviere **"Enable"** (oben)
6. Klicke auf **"Save"**

### Schritt 3: App neu bauen
1. In Android Studio: **Build → Clean Project**
2. Warten bis fertig
3. **Run → Run 'app'**

### Schritt 4: Testen
- Versuche dich jetzt zu registrieren
- Es sollte funktionieren!

## Zusätzlich: Firestore aktivieren (für später)

1. In Firebase Console: **Firestore Database**
2. Klicke **"Create database"**
3. Wähle **"Start in test mode"** (für Entwicklung)
4. Wähle eine Location (z.B. us-central1)
5. Klicke **"Enable"**

## Wichtig

- **Email/Password** muss aktiviert sein, sonst funktioniert die Registrierung nicht
- Nach dem Aktivieren: App neu bauen und testen

