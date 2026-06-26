GridRef UK Android app prototype

This is a native Android app project, not just a web page.

What it does:
- Requests Android location permission
- Reads GPS location from the phone
- Converts latitude/longitude to British National Grid / OS grid reference
- Shows 10-figure grid reference, GPS accuracy, fix age, and latitude/longitude
- Copy and share buttons

How to build an APK:
1. Install Android Studio.
2. Open this folder: GridRefUKAndroid
3. Let Android Studio download/sync Gradle.
4. Press Run to install it on your phone, or choose Build > Build App Bundle(s) / APK(s) > Build APK(s).

Note:
This uses a standard WGS84 to OSGB36 Helmert conversion. A production emergency-grade version should use Ordnance Survey OSTN15/OSGM15 grid shift data for maximum accuracy.
