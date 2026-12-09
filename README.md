# తెలుగు స్వరచక్రం — Android Studio Project

## Keyboard layout
- One continuous vertically scrollable keyboard.
- Sections appear in this order: అచ్చులు, హల్లులు, చిహ్నాలు, ప్రత్యేక అక్షరాలు, సంఖ్యలు.
- Tap a key to insert it.
- Press and hold a consonant for about 380 ms to open the chakra. Keep your finger down, slide to a vowel sign, and release.
- Copy, Share, Backspace, Space, and Newline controls are included.
- App launcher icon is included in the mipmap folders.

## Build
1. Extract the ZIP and open the `Telugu_Swarachakra_Fixed` folder in Android Studio.
2. Use JDK 17 and install Android SDK Platform 35.
3. Allow Gradle Sync to finish.
4. Select Build > Rebuild Project.
5. If the build succeeds, select Build > Build Bundle(s) / APK(s) > Build APK(s).
6. Debug APK: `app/build/outputs/apk/debug/app-debug.apk`.

## Validation note
The Java source has been checked for the previously reported `Path.arcTo` overload error and now uses the explicit `RectF` overload with `forceMoveTo=false`. Project XML/Gradle files and ZIP contents have been checked. A full Android Gradle build and physical-device touch test still need to be run in Android Studio with Android SDK Platform 35 installed.
