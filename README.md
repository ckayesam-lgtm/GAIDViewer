# GAID Viewer (Android)

A small Android app that reads the device's Google Advertising ID (GAID), displays it, and lets the user copy it. It does not collect, upload, or transmit the ID.

## Build the APK without Android Studio (using GitHub in your phone browser)

1. Sign in at https://github.com and create a **New repository** named `GAIDViewer`. Choose **Public** or **Private**, then create it.
2. Open the new empty repository. Choose **Add file > Upload files**.
3. Extract this ZIP on your phone, then upload the *contents* of the `GAIDViewer` folder to the repository root. Make sure the `.github` folder (and `workflows/build-apk.yml` inside it) is included. If your file picker hides dot-folders, create `.github/workflows/build-apk.yml` directly on GitHub using the file path and paste the workflow contents from that file.
4. Commit the uploaded files to the `main` branch.
5. Open the repository's **Actions** tab. Select **Build GAID Viewer APK** and tap **Run workflow** if it has not started automatically.
6. Wait for the workflow to finish successfully. Open the completed run, scroll to **Artifacts**, and download `GAID-Viewer-debug`.
7. Extract the downloaded artifact ZIP. Install `app-debug.apk` on your Android phone. Android may ask you to allow installs from your browser or file manager; only allow this for the APK you built from this project.

## Build locally
Open this folder in Android Studio and build with Gradle 8.9 and JDK 17 using `gradle assembleDebug`.

## Notes
- Uses Google Play services `AdvertisingIdClient` and reads the ID off the main UI thread.
- Google Play services must be available on the device.
- If the advertising ID has been deleted or disabled, Android may return zeros or no usable ID.
- The GAID can change if reset. It is not an IMEI, serial number, or Android ID.
- The app requests `com.google.android.gms.permission.AD_ID` and does not request location, contacts, or storage access.
