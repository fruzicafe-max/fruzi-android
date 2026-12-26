FRUZI APK - EASY CLOUD BUILD

This folder is prepared to build the FruZi Android APK automatically. You do NOT need Android Studio.

ONE-TIME STEPS:
1. On a computer, sign in to GitHub and create a NEW repository named fruzi-android. Choose Public or Private.
2. Extract this ZIP on your computer.
3. Open the new GitHub repository, choose Add file > Upload files, and upload the CONTENTS of this folder (including the hidden .github folder and android-app folder). Commit the upload to main.
4. Open the repository's Actions tab. Select 'Build FruZi APK'. Click 'Run workflow' if it has not started automatically.
5. Wait until the workflow shows a green check. Open that run, scroll to Artifacts, and download 'FruZi-Android-APK'.
6. Extract the downloaded artifact. It contains app-debug.apk. Send that APK to your Android phone and install it. Android may ask you to allow installation from that source.

IMPORTANT:
- This creates a debug APK for testing/sharing, not a Play Store release-signed APK.
- The app opens the FruZi website: https://silver-cannoli-bd59d0.netlify.app/
- GitHub account required. No password or payment details should be shared with anyone.
