WAGETRACK PRO — COMMERCIAL ANDROID STUDIO PACKAGE
==================================================
This package contains a clean commercial version of your Daily Wage, Attendance & Loan Ledger app (with all private R&M 2026 worker records removed) ready to compile into a Google Play App Bundle (.aab).

1. OPEN IN ANDROID STUDIO (WINDOWS 11):
   - Open Android Studio -> New Project -> Empty Views Activity (Kotlin).
   - Set Package Name: com.payrollpro.dailywage (or your own unique domain) and Minimum SDK: API 24.
   - Notice: No KSP plugin is required in build.gradle.kts, avoiding KSP version mismatch errors.

2. COPY THE FILES INTO YOUR PROJECT:
   - Copy app/src/main/assets/index.html into your project's app/src/main/assets/ folder.
   - Replace MainActivity.kt, AndroidManifest.xml, activity_main.xml, strings.xml, themes.xml, backup_rules.xml, data_extraction_rules.xml, and app/build.gradle.kts with the files provided in this ZIP.
   - Click "Sync Now" in Gradle.

3. BUILD THE SIGNED .AAB FOR GOOGLE PLAY:
   - Go to Build -> Generate Signed App Bundle / APK -> Android App Bundle.
   - Create a new Keystore (.jks) and save the password safely (you need this exact keystore for every future app update).
   - Choose "release" build variant and click Create -> outputs app-release.aab.

4. UPLOAD TO GOOGLE PLAY CONSOLE:
   - Create a Paid app in Play Console, set your price, upload app-release.aab, add screenshots + a 512x512 icon + Privacy Policy URL, and submit.
