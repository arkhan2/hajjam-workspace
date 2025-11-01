# Firebase Setup Guide for Barber App - Detailed Steps

## Overview
You need to add the Barber app as a new app entry in your existing Firebase project. Each platform (Android, iOS) requires separate configuration files.

---

## Step 1: Add Android App for Barber

### 1.1 Navigate to Firebase Console
1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Select your project: **hajjam-firebase-project**

### 1.2 Add Android App
1. Click the **gear icon** (⚙️) next to "Project Overview"
2. Click **"Project settings"**
3. Scroll down to **"Your apps"** section
4. Click **"Add app"** button
5. Select the **Android** icon (🐻)

### 1.3 Configure Android App
You'll be prompted to enter:
- **Android package name**: `com.hajjaam.barber`
- **App nickname (optional)**: `Hajjaam Barber`
- **Debug signing certificate SHA-1** (optional, for now)

**Note**: The package name MUST match exactly: `com.hajjaam.barber` (as set in `android/app/build.gradle.kts`)

### 1.4 Download google-services.json
1. After registering the app, click **"Download google-services.json"**
2. **Replace** the existing file at:
   ```
   hajjaam_barber/android/app/google-services.json
   ```

---

## Step 2: Add iOS App for Barber

### 2.1 Add iOS App
1. Still in Firebase Console **Project settings**
2. In **"Your apps"** section, click **"Add app"** again
3. This time select the **iOS** icon (🍎)

### 2.2 Configure iOS App
Enter:
- **iOS bundle ID**: `com.hajjaam.barber`
- **App nickname (optional)**: `Hajjaam Barber`
- **App Store ID** (optional, leave blank for now)

**Note**: Bundle ID MUST match: `com.hajjaam.barber` (as set in iOS project.pbxproj)

### 2.3 Download GoogleService-Info.plist
1. Click **"Download GoogleService-Info.plist"**
2. **Replace** the existing file at:
   ```
   hajjaam_barber/ios/Runner/GoogleService-Info.plist
   ```

### 2.4 Additional iOS Setup (if needed)
If prompted, you may need to:
- Add the plist file to Xcode project (usually already done if file is in correct location)
- Enable Push Notifications capability in Xcode if using FCM

---

## Step 3: Update firebase_options.dart

You have two options:

### Option A: Use FlutterFire CLI (Recommended - Easiest)

1. **Install FlutterFire CLI** (if not already installed):
   ```bash
   dart pub global activate flutterfire_cli
   ```

2. **Navigate to barber app directory**:
   ```bash
   cd /Users/ar/development/hajjaam_barber
   ```

3. **Run configuration**:
   ```bash
   flutterfire configure
   ```

4. **Follow the prompts**:
   - Select your Firebase project: `hajjam-firebase-project`
   - Select platforms: Choose Android, iOS, Web (if needed), macOS (if needed)
   - For each platform, select the corresponding app you just created
   - It will automatically update `lib/firebase_options.dart`

### Option B: Manual Update (Alternative)

If you prefer to manually update `firebase_options.dart`, you'll need to:

1. **Get the new configuration values** from Firebase Console:
   - Go to Project Settings → Your apps
   - Click on each app (Android Barber, iOS Barber)
   - Copy the configuration values shown

2. **Update the file**:
   ```
   hajjaam_barber/lib/firebase_options.dart
   ```

3. **Add new platform configurations**:
   ```dart
   static const FirebaseOptions androidBarber = FirebaseOptions(
     apiKey: 'YOUR_NEW_ANDROID_API_KEY',
     appId: '1:834677698431:android:YOUR_NEW_APP_ID',
     messagingSenderId: '834677698431',
     projectId: 'hajjam-firebase-project',
     storageBucket: 'hajjam-firebase-project.firebasestorage.app',
   );

   static const FirebaseOptions iosBarber = FirebaseOptions(
     apiKey: 'YOUR_NEW_IOS_API_KEY',
     appId: '1:834677698431:ios:YOUR_NEW_IOS_APP_ID',
     messagingSenderId: '834677698431',
     projectId: 'hajjam-firebase-project',
     storageBucket: 'hajjam-firebase-project.firebasestorage.app',
     iosBundleId: 'com.hajjaam.barber',
   );
   ```

4. **Update the `currentPlatform` getter** to use the correct configuration based on app type (this is trickier and requires additional logic).

---

## Step 4: Verify File Locations

After setup, verify these files exist and are correct:

### Android:
```
hajjaam_barber/android/app/google-services.json
```
- Should contain package name: `com.hajjaam.barber`
- File should be synced by Gradle automatically

### iOS:
```
hajjaam_barber/ios/Runner/GoogleService-Info.plist
```
- Should contain bundle ID: `com.hajjaam.barber`
- Should be added to Xcode project

### Firebase Options:
```
hajjaam_barber/lib/firebase_options.dart
```
- Should contain configurations for barber app platforms

---

## Step 5: Update Customer App Firebase Config (Optional but Recommended)

Since you changed the customer app package name from `com.example.hajjaam_app` to `com.hajjaam.customer`, you should also:

1. **Add a new Android app** in Firebase Console with package: `com.hajjaam.customer`
2. **Add a new iOS app** with bundle ID: `com.hajjaam.customer`
3. **Update customer app's Firebase configs** using the same process

OR keep using the existing app if it still works (Firebase allows multiple package names in some cases, but it's better to have separate apps).

---

## Step 6: Test the Setup

1. **Build the barber app**:
   ```bash
   cd hajjaam_barber
   flutter clean
   flutter pub get
   flutter run
   ```

2. **Test Firebase Authentication**:
   - Try signing up as a barber
   - Check Firebase Console → Authentication → Users to verify user was created
   - Verify user document in Firestore has `userType: 'barber'`

3. **Check for errors**:
   - Look for any Firebase initialization errors in console
   - Verify app can connect to Firestore

---

## Troubleshooting

### Issue: "FirebaseApp named '[DEFAULT]' already exists"
- **Solution**: This means Firebase is initialized twice. Check `main.dart` - should only initialize once.

### Issue: "Default Firebase app is not initialized"
- **Solution**: Make sure `firebase_options.dart` has correct configurations for all platforms you're using.

### Issue: Android build fails with Google Services error
- **Solution**: 
  - Verify `google-services.json` is in `android/app/` directory
  - Check `android/build.gradle.kts` has Google Services plugin
  - Run `flutter clean` and rebuild

### Issue: iOS build fails
- **Solution**:
  - Verify `GoogleService-Info.plist` is in `ios/Runner/` directory
  - Open Xcode and verify file is added to target
  - Check bundle identifier matches Firebase app bundle ID

---

## Quick Reference: Package/Bundle IDs

| App | Android Package | iOS Bundle ID |
|-----|----------------|---------------|
| Customer | `com.hajjaam.customer` | `com.hajjaam.customer` |
| Barber | `com.hajjaam.barber` | `com.hajjaam.barber` |

---

## Next Steps After Firebase Setup

1. **Test authentication** in both apps
2. **Verify Firestore access** works correctly
3. **Set up Firebase Security Rules** (if needed) to ensure users can only access their own data
4. **Configure push notifications** (if needed) for both apps
5. **Set up separate hosting** for barber app if deploying web versions

---

## Important Notes

- **Same Firebase Project**: Both apps use the same Firebase project, which is correct. They share:
  - Same Authentication (users can log in to either app)
  - Same Firestore database
  - Same project settings
  
- **Different App Entries**: Each app has its own entry in Firebase (Android/iOS) for:
  - Package/Bundle identification
  - Platform-specific configurations
  - OAuth client IDs (for Google Sign-In)

- **User Type Separation**: The `userType` field in Firestore (`'user'` vs `'barber'`) is what distinguishes customer accounts from barber accounts, not the app itself.

