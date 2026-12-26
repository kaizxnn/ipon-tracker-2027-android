IPON TRACKER 2027 — BUILD APK USING YOUR PHONE (GITHUB ACTIONS)

This project includes a GitHub Actions workflow so GitHub's cloud runner builds the APK. You do not need Android Studio, AndroidIDE, or Termux on your phone.

1. Create a NEW GitHub repository, for example: ipon-tracker-2027-android. Keep it separate from your working website repository.
2. Upload the CONTENTS of this project folder to the new repository's main branch. The .github folder is important; make sure .github/workflows/build-apk.yml is included. If using GitHub's web upload, enable showing hidden files if needed, or upload the workflow file separately.
3. In the repository, open Actions. If prompted, enable GitHub Actions.
4. Choose “Build Ipon Tracker APK” from the workflows list, tap “Run workflow”, and run it on main.
5. Wait for the workflow to finish with a green check.
6. Open the completed workflow run, scroll to Artifacts, and download “IponTracker2027-debug-apk”.
7. Extract the downloaded artifact ZIP. Tap app-debug.apk to install it. Android may ask you to allow installs from your browser or file manager.

IMPORTANT:
- This is a separate Android project. It does not change your existing website or Vercel deployment.
- The app bundles the website HTML locally. Website changes do not automatically update the APK; replace app/src/main/assets/index.html with your tested website index.html and run the workflow again.
- Keep a copy of your original working website project.
