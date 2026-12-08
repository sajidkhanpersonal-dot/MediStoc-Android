# MediStock Android Project (mobile-only build route)

This is the Android wrapper project for the MediStock medical-store app. It packages the current MediStock web interface inside an installable Android application and provides a GitHub Actions workflow that builds a debug APK in the cloud. No laptop is required for the build workflow, but a GitHub account and internet access are required.

## Current configuration
- Single-user app
- PKR currency
- English / Urdu interface
- Medicine inventory and company field (where entered in medicine details)
- Multi-item bills and percentage discount
- Automatic stock deduction and sale undo
- Bill receipt print action routed to Android's system print dialog
- Receipt print layout configured for 58mm paper
- Local browser-style storage inside the app WebView

## Build the APK using only an Android phone
1. Download and extract the project ZIP on your Android phone.
2. Open https://github.com in Chrome and sign in or create a GitHub account.
3. Create a new repository named `MediStock-Android`.
4. Upload all files and folders from this extracted project into the repository root. Make sure `.github/workflows/build-apk.yml` is uploaded too. GitHub's mobile website may require Chrome's **Desktop site** mode for folder/file uploads; uploading a ZIP as one file is not enough.
5. Open the repository's **Actions** tab. Select **Build MediStock APK** and tap **Run workflow**. If prompted, allow Actions for the repository.
6. Wait for the workflow to finish successfully. Open that workflow run, scroll to **Artifacts**, and download `MediStock-debug-APK`.
7. Extract the downloaded artifact ZIP and tap `app-debug.apk` to install. Android may ask you to allow Chrome or Files to install unknown apps. Only enable this for the app you intentionally downloaded.
8. Open MediStock from your app drawer.

## Developer credit
- Developer name: M.Sajid Khan
- Developer mobile: 03003525886
- Displayed in the in-app About section; not printed on customer receipts.

## Printing
The bill's Print / Save PDF button opens Android's print dialog. Select **Save as PDF** to save/share a PDF. A compatible 58mm printer service may appear in the Android print dialog if one is installed. Direct Bluetooth thermal printing has not yet been implemented or tested; this first build targets PDF/system printing and a 58mm receipt layout.

## Important data and backup notes
- The app currently stores data locally on this phone. Do not clear app data or uninstall before exporting/backing up your records.
- Cloud backup is not yet configured in this Android package. Firebase project credentials, database rules and an in-app sync test are still required before claiming cloud backup works.
- This is an initial test APK build, not a regulated pharmacy/POS product. Verify stock, invoice calculations, printer output and backups with test records before using it for live business.
- The workflow produces a debug APK for personal testing. A Play Store / distributable release requires a properly signed release build and further testing.
