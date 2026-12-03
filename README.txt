DAILY HABIT TRACKER — ANDROID APK PROJECT

This is an Android Studio project for a simple offline Daily Habit Tracker.
The app runs the tracker locally in an Android WebView. Habit data is stored
on the device using browser local storage; it is not uploaded to a server.

BUILD A DEBUG APK WITHOUT INSTALLING ANDROID STUDIO:
1. Sign in to GitHub and create a NEW public repository named daily-habit-tracker-apk.
2. Upload the CONTENTS of this ZIP into the repository root (not the ZIP itself).
   Include the hidden .github folder and its workflows/build-apk.yml file.
3. Commit the files to the main branch.
4. Open the repository's Actions tab.
5. Select "Build Daily Habit Tracker APK" and tap "Run workflow" if it has not
   started automatically after your commit.
6. Wait for the workflow to finish successfully.
7. Open the completed workflow run and download the
   "Daily-Habit-Tracker-APK" artifact.
8. Extract the downloaded artifact ZIP. It contains app-debug.apk.
9. Open the APK on your Android phone and follow Android's installation prompt.
   Android may ask you to allow installation from your browser/file manager.
   Only install APKs you built from this project and trust.

NOTES:
- This produces a DEBUG APK for personal testing, not a Play Store release.
- GitHub Actions free usage depends on account limits and current GitHub policy.
- No hosting/domain is required for the installed app.
- The app needs no special permissions and does not send habit entries online.
- Keep the repository private if you prefer; GitHub Actions availability and
  free-minute limits depend on your account and repository settings.
