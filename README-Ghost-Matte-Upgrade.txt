TikTok Ghost — Ghost Matte global theme upgrade

Replace these files in the repository, preserving their exact paths:
- patches/src/main/kotlin/app/morphe/patches/tiktok/misc/theme/AccentColorPatch.kt
- patches/src/main/kotlin/app/morphe/patches/tiktok/misc/theme/AmoledThemePatch.kt
- patches/src/test/kotlin/app/morphe/patches/tiktok/misc/theme/AccentColorItemsTest.kt

What changed:
- Added global TikTok accent presets: Sage (#718675) and Deep sage (#536B58).
- Added dark-theme background presets: Ghost Matte graphite (#292E2B) and Deep graphite (#202522).
- Clarified that the dark palette patch affects native, Compose and web dark surfaces, while light mode is unchanged.
- Updated the palette test for the new accent presets.

Important:
- These are source files for the Morphe patch project, not an APK or .mpp.
- After replacing them, commit the files and run the existing GitHub Actions workflow.
- In Morphe's patch options, choose Accent color > Sage (or Deep sage), and AMOLED dark theme > Ghost Matte graphite.
- The settings UI's own palette remains separate from TikTok's global app palette.
- Local Gradle tests could not be run in this environment because the Gradle distribution host was unreachable. Let GitHub Actions verify compilation/tests before installing.
