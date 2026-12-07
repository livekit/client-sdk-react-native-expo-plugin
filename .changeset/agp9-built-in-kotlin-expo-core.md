---
"@livekit/react-native-expo-plugin": patch
---

fix(android): build with AGP 9 built-in Kotlin. Run `applyKotlinExpoModulesCorePlugin()` after com.android.library and only when the Kotlin Gradle plugin is in use (AGP 9 rejects kotlin-android applied before com.android.library), and only configure `kotlinOptions` when the Kotlin Gradle plugin provides it.
