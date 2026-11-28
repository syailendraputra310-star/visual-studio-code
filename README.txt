CART3R DISPLAY LAB — ANDROID PROJECT

This is an Android Studio project that packages the English Display Lab
simulator into an Android application using a local WebView asset.

BUILD APK WITH ANDROID STUDIO
1. Install Android Studio and Android SDK Platform 35.
2. Open this project folder in Android Studio.
3. Allow Gradle sync to finish.
4. Select Build > Build Bundle(s) / APK(s) > Build APK(s).
5. The debug APK will be at:
   app/build/outputs/apk/debug/app-debug.apk

BUILD APK USING GITHUB ACTIONS
1. Create a GitHub repository and upload the contents of this folder.
2. Open the Actions tab.
3. Run "Build CART3R Display Lab APK" (or push to main).
4. Download the artifact named CART3R-Display-Lab-debug-apk.
5. Extract app-debug.apk and install it on your Android device.

APP DETAILS
- Package: com.cart3r.displaylab
- Minimum Android: 6.0 (API 23)
- Target SDK: 35
- No network permission or remote-control capability.
- All effects are visual simulations inside the app only.

NOTE
This environment does not have Android SDK/Gradle installed, so an APK
could not be compiled here. The project and automated build workflow are
provided so the APK can be built in Android Studio or GitHub Actions.
