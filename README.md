# Monsoon Rush: Android build

Needs a computer with Node.js 22+ and the latest Android Studio.

1. Change `appId` in capacitor.config.json to your own (it can't change after publishing).
2. In this folder run:
   npm install
   npm run prepare-web
   npx cap add android
3. In android/app/src/main/AndroidManifest.xml, add to the <activity> tag:
   android:screenOrientation="sensorLandscape"
4. Run: npm run android
5. Test on a real phone. Replace the default app icon (right-click res > New > Image Asset).
6. Build > Generate Signed App Bundle. Back up the keystore file and password.
7. Upload the .aab to Play Console (closed testing first).

After changing src/game.html, run `npm run android` again.
