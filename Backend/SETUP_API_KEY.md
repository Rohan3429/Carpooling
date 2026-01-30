# Quick Setup Guide: Google Maps API Key

## Current Status
Your API key line is **commented out** in `gradle.properties`. You need to uncomment it and add your actual key.

---

## Step 1: Get Your Google Maps API Key

### If you don't have one yet:
1. Go to: https://console.cloud.google.com/google/maps-apis
2. Sign in with Google account
3. **Create a project** (or select existing)
4. Click **"Get Started"** or **"Create API Key"**
5. Copy the API key (starts with `AIza...`)

### If you already have one:
- Find it in: https://console.cloud.google.com/apis/credentials
- Copy the key value

---

## Step 2: Add API Key to gradle.properties

### Open the file:
- Path: `carpooling/android/gradle.properties`
- Line 49 currently says: `# MAPS_API_KEY=YOUR_GOOGLE_MAPS_API_KEY_HERE`

### Change it to:
```properties
MAPS_API_KEY=AIzaSyD...your_actual_key_here
```

**Important:**
- Remove the `#` at the start (uncomment it)
- Replace `YOUR_GOOGLE_MAPS_API_KEY_HERE` with your actual key
- No spaces around `=`
- No quotes around the key

**Example:**
```properties
MAPS_API_KEY=AIzaSyD1234567890abcdefghijklmnopqrstuvwxyz
```

---

## Step 3: Enable Maps SDK for Android

1. Go to: https://console.cloud.google.com/apis/library
2. Search for: **"Maps SDK for Android"**
3. Click on it
4. Click **"ENABLE"** button
5. Wait for confirmation

**Verify it's enabled:**
- Go to: https://console.cloud.google.com/apis/dashboard
- Look for **"Maps SDK for Android"** in the list

---

## Step 4: Configure API Key Restrictions

### Go to Credentials:
1. Visit: https://console.cloud.google.com/apis/credentials
2. Click on your API key name

### Set Application Restrictions:
**Option A: No restrictions (Easier for testing)**
- Select **"None"** from "Application restrictions" dropdown
- ⚠️ Less secure, but works immediately

**Option B: Android apps (Recommended)**
- Select **"Android apps"**
- Click **"+ Add an item"**
- Package name: `com.carpooling`
- SHA-1 fingerprint: (Get from command below)

### Get SHA-1 Fingerprint:
Run this in PowerShell:
```powershell
cd carpooling/android
keytool -list -v -keystore app/debug.keystore -alias androiddebugkey -storepass android -keypass android
```

Copy the SHA-1 value (the long hex string) and paste it in Google Cloud Console.

### Set API Restrictions:
1. Scroll to **"API restrictions"**
2. Select **"Restrict key"**
3. Check these:
   - ✅ Maps SDK for Android
   - ✅ Maps SDK for iOS (if needed)
   - ✅ Directions API
   - ✅ Geocoding API
4. Click **"SAVE"**

---

## Step 5: Rebuild Your App

After adding the API key, rebuild:
```powershell
cd carpooling
npx react-native run-android
```

**Important:** You must rebuild, not just reload!

---

## Step 6: Verify It Works

1. Open your app
2. Navigate to "Post a Ride" or "Find a Ride"
3. The map should display (not black)
4. Check console for: `✅ Map is loaded`

---

## Troubleshooting

### Map still black?
1. ✅ Check `gradle.properties` - is `MAPS_API_KEY=...` uncommented?
2. ✅ Rebuild app (not just reload)
3. ✅ Check Google Cloud Console - is "Maps SDK for Android" enabled?
4. ✅ Check API restrictions - is "Maps SDK for Android" allowed?

### "API key not found" error?
- API key line is commented (has `#`)
- Has extra spaces: `MAPS_API_KEY = ...` (wrong)
- Should be: `MAPS_API_KEY=...` (correct)

### "API key not authorized" error?
- Maps SDK for Android not enabled
- API restrictions blocking it
- Application restrictions blocking your app

---

## Quick Test Command

Test if your API key works:
```powershell
$key = "YOUR_API_KEY_HERE"
Invoke-WebRequest -Uri "https://maps.googleapis.com/maps/api/geocode/json?address=Delhi&key=$key"
```

If you get JSON response → ✅ Key works!
If you get error → ❌ Check key and restrictions

