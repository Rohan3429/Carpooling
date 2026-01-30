# Google Maps API Key Setup Guide

## Step 1: Verify API Key in gradle.properties

### Check if API key exists:
1. Open: `carpooling/android/gradle.properties`
2. Look for line: `MAPS_API_KEY=...`
3. If it's missing or commented out (starts with `#`), add it:

```properties
MAPS_API_KEY=YOUR_ACTUAL_API_KEY_HERE
```

### Verify API key format:
- ✅ Correct: `MAPS_API_KEY=AIzaSyD1234567890abcdefghijklmnopqrstuvwxyz`
- ❌ Wrong: `MAPS_API_KEY= AIzaSyD...` (has space after `=`)
- ❌ Wrong: `MAPS_API_KEY="AIzaSyD..."` (has quotes)
- ❌ Wrong: `# MAPS_API_KEY=...` (commented out)

**Action:** Open `carpooling/android/gradle.properties` and ensure the line looks exactly like:
```
MAPS_API_KEY=AIzaSyD...your_key_here
```
(No spaces, no quotes, not commented)

---

## Step 2: Enable "Maps SDK for Android" in Google Cloud Console

### Navigate to Google Cloud Console:
1. Go to: https://console.cloud.google.com/
2. Sign in with your Google account
3. Select your project (or create a new one)

### Enable Maps SDK for Android:
1. In the left sidebar, click **"APIs & Services"** → **"Library"**
2. In the search bar, type: **"Maps SDK for Android"**
3. Click on **"Maps SDK for Android"** from results
4. Click the blue **"ENABLE"** button
5. Wait for it to enable (you'll see a green checkmark)

### Verify it's enabled:
1. Go to **"APIs & Services"** → **"Enabled APIs"**
2. You should see **"Maps SDK for Android"** in the list
3. If not, repeat the enable steps above

---

## Step 3: Check API Key Restrictions

### Find your API key:
1. Go to **"APIs & Services"** → **"Credentials"**
2. Find your API key in the list (it starts with `AIza...`)
3. Click on the API key name to edit it

### Check Application Restrictions:
1. Scroll to **"Application restrictions"** section
2. You have two options:

#### Option A: No restrictions (Easier for testing)
- Select **"None"** from dropdown
- ⚠️ **Warning:** This allows any app to use your key (less secure)

#### Option B: Android apps (Recommended for production)
- Select **"Android apps"** from dropdown
- Click **"+ Add an item"**
- Enter:
  - **Package name:** `com.carpooling`
  - **SHA-1 certificate fingerprint:** (Get this from your keystore - see below)

### Get SHA-1 fingerprint for debug keystore:
Run this command in PowerShell (Windows):
```powershell
cd carpooling/android
keytool -list -v -keystore app/debug.keystore -alias androiddebugkey -storepass android -keypass android
```

Look for the line that says:
```
SHA1: XX:XX:XX:XX:XX:XX:XX:XX:XX:XX:XX:XX:XX:XX:XX:XX:XX:XX:XX:XX
```

Copy that SHA-1 value (without spaces) and paste it in Google Cloud Console.

### Check API Restrictions:
1. Scroll to **"API restrictions"** section
2. Select **"Restrict key"**
3. Check these boxes:
   - ✅ **Maps SDK for Android**
   - ✅ **Maps SDK for iOS** (if you plan to build iOS)
   - ✅ **Directions API** (for route calculations)
   - ✅ **Geocoding API** (for place suggestions)
4. Click **"SAVE"** at the bottom

---

## Step 4: Test Your API Key

### Test with curl (PowerShell):
```powershell
# Replace YOUR_API_KEY with your actual key
$apiKey = "YOUR_API_KEY"
Invoke-WebRequest -Uri "https://maps.googleapis.com/maps/api/geocode/json?address=Delhi&key=$apiKey"
```

If you get JSON response → ✅ API key works
If you get error → ❌ Check API key and restrictions

### Test in your app:
1. Rebuild your app:
   ```powershell
   cd carpooling
   npx react-native run-android
   ```
2. Open the app and navigate to "Post a Ride" or "Find a Ride"
3. Check the console/logcat for:
   - ✅ `✅ Map is loaded` = Success!
   - ❌ `API key not found` = Check gradle.properties
   - ❌ `This API key is not authorized` = Check API restrictions

---

## Quick Checklist

- [ ] API key added to `gradle.properties` (no spaces, no quotes)
- [ ] Maps SDK for Android enabled in Google Cloud Console
- [ ] API key restrictions set (either "None" or "Android apps" with package name `com.carpooling`)
- [ ] API restrictions include "Maps SDK for Android"
- [ ] App rebuilt after adding API key
- [ ] Map displays correctly (not black screen)

---

## Troubleshooting

### Map still black?
1. **Check gradle.properties:** Make sure `MAPS_API_KEY=...` is uncommented
2. **Rebuild app:** `npx react-native run-android` (don't just reload)
3. **Check logcat:** Look for API key errors
4. **Verify API key:** Test with curl command above
5. **Check restrictions:** Make sure "Maps SDK for Android" is enabled and allowed

### "API key not found" error?
- API key not in `gradle.properties`
- API key is commented out (starts with `#`)
- Has extra spaces or quotes

### "This API key is not authorized" error?
- Maps SDK for Android not enabled
- API restrictions don't include Maps SDK for Android
- Application restrictions blocking your app

### Need help?
Check the logcat output:
```powershell
cd carpooling
npx react-native log-android
```

Look for lines containing "Google Maps" or "API key"

