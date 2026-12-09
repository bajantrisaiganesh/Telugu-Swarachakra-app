TELUGU SWARACHAKRA - KEYBOARD DISPLAY FIX

This update is based on the Telugu_Swarachakra_FIXED_MINSDK23 project.

Changes in this revision:
- The keyboard custom View now explicitly measures its full scrollable content height.
- The ScrollView uses a MATCH_PARENT x WRAP_CONTENT child and fillViewport.
- The keyboard view explicitly enables drawing and invalidates after size changes.
- The keyboard remains one continuous vertical layout in this order:
  1. అచ్చులు
  2. హల్లులు
  3. చిహ్నాలు
  4. ప్రత్యేక అక్షరాలు
  5. సంఖ్యలు
- Existing touch and long-press chakra logic is retained.

Build: Open this folder in Android Studio, Sync Gradle, then Build > Rebuild Project.
This source update has not been compiled with an Android SDK in this environment.
