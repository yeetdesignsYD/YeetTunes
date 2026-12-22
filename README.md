# YeetTunes Android

Capacitor 7 Android app wrapping https://music.yeetdesigns.cc (remote WebView, so site updates apply instantly, no app update needed).
- App name: YeetTunes
- Package: cc.yeetdesigns.yeettunes
- Icon/splash: YeetTunes vinyl logo, dark #0a0a0f

## Install
Download YeetTunes-debug.apk, allow install from browser/files, tap to install. Debug-signed (not Play Store).

## Build yourself
Requires JDK 21 + Android SDK 35.
```
npm install
npx cap sync android
cd android && ./gradlew assembleDebug
```
APK: android/app/build/outputs/apk/debug/app-debug.apk

## Notes
- Background audio: WebView audio + Media Session from site; Android may pause WebView when app fully closed. Keep app in recents for background playback. A native foreground-service player is the next step if needed.
- Login/OAuth opens in WebView; cookies persist in app.
