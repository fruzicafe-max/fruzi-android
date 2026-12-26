# FruZi Android app project

This is an Android Studio project that wraps the published FruZi website in a simple Android WebView app. It loads:

https://silver-cannoli-bd59d0.netlify.app/

## Build the APK
1. Install Android Studio (current stable) and Android SDK Platform 35.
2. Open this `android-app` folder in Android Studio.
3. Allow Gradle sync and install any prompted Android build components.
4. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. Android Studio creates the APK under `app/build/outputs/apk/debug/app-debug.apk`.

For a Play Store release, create a signed app bundle via **Build > Generate Signed Bundle / APK** and use a release signing key you control.

The app requires internet access and displays the live website. Payment status remains subject to the website's manual UPI verification flow.
