TELUGU SWARACHAKRA - BUILD FIX

IMPORTANT:
1. Extract this ZIP to a NEW folder.
2. In Android Studio choose File > Open and select the folder named
   Telugu_Swarachakra_FIXED_MINSDK23 (the folder containing settings.gradle).
3. Do NOT open the older Telugu_Swarachakra_Fixed folder.
4. Confirm app/build.gradle contains: minSdk 23
5. Use JDK 17. Allow Gradle Sync to finish before opening Build > Rebuild Project.

The screenshot's "current min is 1" is an Android Studio model/configuration issue
for the old project folder, not a Java compile error. This project explicitly sets
minSdk 23, which covers the Android APIs listed in that screenshot.
