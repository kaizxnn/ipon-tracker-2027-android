IPON TRACKER 2027 - ANDROID PROJECT

This project wraps the existing working website HTML in an Android WebView.
The HTML is bundled inside the app, so the tracker can open without an internet connection.
The existing browser localStorage is retained inside the app's WebView storage. App data remains on the device unless the app is uninstalled or its storage is cleared.

BUILD APK WITH ANDROID STUDIO
1. Install Android Studio on a computer.
2. Open this folder (IponTracker2027-Android) in Android Studio.
3. Allow Gradle sync and install any requested Android SDK platform/build tools.
4. Select Build > Build Bundle(s) / APK(s) > Build APK(s).
5. When complete, choose Locate. The APK is normally at app/build/outputs/apk/debug/app-debug.apk.
6. Transfer the APK to your Android phone and install it. You may need to allow installation from that file manager.

The project contains the original index.html copied from the working version. If you later update the website, replace app/src/main/assets/index.html with the tested working index.html, then build a new APK.
