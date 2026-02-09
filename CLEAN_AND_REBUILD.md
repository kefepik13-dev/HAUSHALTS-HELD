# Force Clean Build - Step by Step

## Problem: App still shows "Hello Android" after rebuilds

Follow these steps EXACTLY:

### Step 1: Stop Android Studio
- Close Android Studio completely

### Step 2: Delete Build Folders (Terminal)
Open Terminal and run:
```bash
cd /Users/kursatefe/Desktop/HaushaltsHeld
rm -rf app/build
rm -rf .gradle
rm -rf build
```

### Step 3: Delete Android Studio Cache
```bash
rm -rf .idea/caches
rm -rf .idea/build
```

### Step 4: Open Android Studio
- Open the project again

### Step 5: Invalidate Caches
- File → Invalidate Caches...
- Check ALL boxes
- Click "Invalidate and Restart"
- Wait for Android Studio to restart

### Step 6: Sync Gradle
- Click "Sync Project with Gradle Files" (elephant icon)
- Wait until sync completes

### Step 7: Clean Build
- Build → Clean Project
- Wait until finished
- Build → Rebuild Project
- Wait until finished

### Step 8: Uninstall Old App
On your emulator/device:
- Settings → Apps → HaushaltsHeld → Uninstall
OR
- Long press app icon → Uninstall

### Step 9: Install Fresh
- Run → Run 'app'
- Make sure it installs fresh (not update)

### Step 10: Verify
The app should now show the LOGIN screen, not "Hello Android"

---

## If it STILL doesn't work:

1. Check Build Output (bottom of Android Studio)
   - Look for any errors or warnings
   - Check if LoginActivity compiles

2. Check Merged Manifest
   - Build → Analyze APK
   - Check AndroidManifest.xml inside APK
   - Verify LoginActivity is the launcher

3. Try different emulator/device
   - Create a fresh emulator
   - Or use a physical device

4. Check versionCode
   - Should be 2 (we incremented it)
   - In app/build.gradle.kts

