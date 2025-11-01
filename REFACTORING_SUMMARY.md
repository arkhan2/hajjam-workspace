# Hajjaam Apps Refactoring Summary

## Overview
The single Hajjaam app has been successfully refactored into two separate apps with a shared core package.

## Structure

```
development/
├── hajjaam_core/          # Shared package
│   ├── lib/
│   │   ├── models/       # User, Appointment models
│   │   ├── services/     # AuthService, StorageService
│   │   └── utils/        # Constants
├── hajjaam_app/          # Customer App (renamed from original)
│   └── lib/
│       └── screens/      # Customer-specific screens
└── hajjaam_barber/       # Barber App (new)
    └── lib/
        └── screens/      # Barber-specific screens
```

## Customer App (`hajjaam_app`)

### Changes Made:
1. **Package Name**: Changed to `hajjaam_customer`
2. **App Name**: "Hajjaam Customer"
3. **Android Package**: `com.hajjaam.customer`
4. **iOS Bundle ID**: `com.hajjaam.customer`
5. **Removed Barber Logic**:
   - Signup screen no longer shows user type selection
   - Always creates users with `userType = 'user'`
6. **Shared Code**: Now imports from `hajjaam_core` package

### Features:
- Sign up / Log in (customer only)
- View and book barbers
- Manage bookings
- Update profile

## Barber App (`hajjaam_barber`)

### Changes Made:
1. **Package Name**: `hajjaam_barber`
2. **App Name**: "Hajjaam Barber"
3. **Android Package**: `com.hajjaam.barber`
4. **iOS Bundle ID**: `com.hajjaam.barber`
5. **Barber-Specific Logic**:
   - Signup screen always creates users with `userType = 'barber'`
   - Updated home screen with barber-focused messaging

### New Screens Added:
1. **AppointmentsManagementScreen**: View and manage all appointments
   - Filter by status (all, pending, confirmed, completed)
   - Update appointment status (confirm/cancel)
2. **AvailabilityScreen**: Manage working hours and schedule
   - Toggle availability by day
   - Set working hours (placeholder)
3. **ServicesManagementScreen**: Manage services and pricing
   - View all services
   - Add/edit services (placeholder UI)
4. **EarningsScreen**: View earnings summary
   - Total earnings
   - Monthly/weekly breakdown
   - Recent transactions

## Shared Core Package (`hajjaam_core`)

### Contents:
- **Models**:
  - `User`: User model with userType support
  - `Appointment`: Appointment model
  
- **Services**:
  - `AuthService`: Authentication (email, Google Sign-in)
  - `StorageService`: Firestore operations for appointments
  
- **Utils**:
  - `Constants`: Shared constants

### Usage:
Both apps import the core package:
```yaml
dependencies:
  hajjaam_core:
    path: ../hajjaam_core
```

## Firebase Configuration

### Current Setup:
- Both apps use the **same Firebase project** (`hajjam-firebase-project`)
- Same authentication and Firestore configuration

### Next Steps (Manual):
1. **Add Barber App to Firebase Console**:
   - Android: Add new app with package `com.hajjaam.barber`
     - Download new `google-services.json` for barber app
   - iOS: Add new app with bundle ID `com.hajjaam.barber`
     - Download new `GoogleService-Info.plist` for barber app
   - Web: Add new web app for barber (optional)

2. **Update Firebase Options**:
   - Run `flutterfire configure` in both apps after adding Firebase apps
   - Or manually update `firebase_options.dart` files

## Building and Testing

### Customer App:
```bash
cd hajjaam_app
flutter pub get
flutter run
```

### Barber App:
```bash
cd hajjaam_barber
flutter pub get
flutter run
```

### Core Package:
```bash
cd hajjaam_core
flutter pub get
```

## Notes

1. **User Type Separation**:
   - Customer app: Always creates `userType = 'user'`
   - Barber app: Always creates `userType = 'barber'`
   - Both share the same Firestore `users` collection

2. **Barber Screens**:
   - AppointmentsManagementScreen: Currently loads appointments by userId
   - May need adjustment based on data model (e.g., barberId field)
   - AvailabilityScreen and ServicesManagementScreen: Placeholder implementations

3. **Booking Screen**:
   - Currently exists in both apps
   - Customer app: For booking appointments
   - Barber app: May need to be removed or repurposed

4. **Data Model**:
   - Appointments currently track `userId` (customer)
   - May need to add `barberId` field for proper separation

## Deployment

### Customer App:
- Continue using existing Firebase Hosting or GitHub Pages setup
- Update build paths if needed

### Barber App:
- Set up separate hosting target
- Update GitHub Actions workflow if using CI/CD
- Configure separate Firebase Hosting site

