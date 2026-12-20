SRK PAYROLL - GITHUB WEBSITE + PWA + ANDROID SOURCE
====================================================

FOLDERS
- index.html: final master application (existing payroll code preserved; logo fitting update).
- manifest.webmanifest + sw.js + icons/: installable website shortcut (PWA).
- android-project/: Android Studio WebView project (source code, not a compiled APK).
- .github/workflows/build-srk-apk.yml: GitHub Actions APK build workflow.

GITHUB PAGES SETUP
1. Open https://github.com/Srkpayroll/SRK-BOSS
2. Upload all files/folders from THIS package root (not the outer ZIP itself).
3. Commit changes to the branch configured for GitHub Pages (usually main).
4. Repository Settings > Pages > Build and deployment: Deploy from a branch.
5. Select main and /(root), then Save.
6. Wait for deployment, then open https://srkpayroll.github.io/SRK-BOSS/
7. On Android Chrome: open the website > menu ⋮ > Install app / Add to Home screen.
   This creates the website shortcut using icons/icon-192.png and icon-512.png.

APK BUILD VIA GITHUB
1. Upload the complete package root to the SRK-BOSS repository, including android-project and .github.
2. GitHub > Actions > Build SRK Payroll APK > Run workflow.
3. Wait for green success.
4. Open the workflow run > Artifacts > SRK-Payroll-Android-APK and download.
5. Extract the artifact ZIP; install app-debug.apk on Android (allow install from this source if prompted).

IMPORTANT
- Android project is source code, not a prebuilt APK. This environment has not compiled or device-tested an APK.
- The Android WebView app opens the live GitHub Pages URL. Normal use needs network unless the website's PWA cache has already been installed/loaded; the native wrapper is not a full offline database replica.
- Service worker caches only same-origin app shell files. It deliberately does NOT cache Supabase/API/auth calls or writes, to avoid stale payroll data and unsafe queued updates.
- Keep Supabase credentials/policies unchanged. Never publish service_role keys in HTML.
- Before replacing live index.html, keep a backup of the currently deployed file.

ADDITIONAL ANDROID ZIP FILES
- downloads/SRK_Payroll_Android_Project_Original.zip: earlier standalone Android project ZIP.
- downloads/SRK_Payroll_Android_Project_3D_Logo.zip: newer Android project ZIP with 3D circular logo assets.
Both are included in this master package in addition to the extracted android-project/ source folder.
