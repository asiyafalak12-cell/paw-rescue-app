# Paw Rescue — Android app starter

This package wraps your existing `index.html` in an Android app using Capacitor.

## Before you start
Install:
- Node.js LTS
- Visual Studio Code
- Android Studio (with Android SDK)

## Create the Android project
1. Extract this ZIP.
2. Open the extracted `paw-rescue-android` folder in VS Code.
3. Open **Terminal → New Terminal**.
4. Run:

   ```bash
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android
   ```

5. Android Studio opens. Wait for Gradle sync to finish.
6. To test, connect an Android phone with USB debugging enabled, or create an emulator, then press **Run**.
7. To make an APK, in Android Studio choose **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
   Android Studio will show the APK location when it finishes.

## Important: the current form is in demo mode
Your original HTML has `DEMO_MODE = true`. In this mode the app validates the form and displays a success screen, but it does **not** send the rescue request to any shelter.

To send real requests, you need a working backend/API endpoint and confirmed shelter contact/consent. Then:
- change `DEMO_MODE` to `false`
- replace `API_URL` with your real HTTPS backend URL
- make sure the backend accepts `photo`, `location`, `description`, and `shelters` as multipart form fields.

Do not publish the app as if requests are being delivered until this backend is implemented and tested.

## App permissions
The app asks Android/WebView for camera/photo access and location when those features are used. Test these on a real phone. If Android Studio prompts for SDK setup, accept the recommended SDK components.

## Updating your HTML
Edit `www/index.html` in VS Code, then run:

```bash
npx cap sync android
```

Rebuild the APK in Android Studio.
