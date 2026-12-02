# THE DECEMBER SHOW
One codebase: `www/index.html` (HTML/CSS/JS, no dependencies).

## Try it right now
Open `www/index.html` in any browser. It works offline.

## Windows .exe (on a Windows PC with Node.js)
    npm install
    npm run dist:win
The portable .exe appears in `dist/`. (`npm start` to test first.)

## Android .apk (needs Node.js + Android Studio)
    npm install @capacitor/core @capacitor/cli @capacitor/android
    npx cap add android
    npx cap sync
    npx cap open android      # Build > Build APK(s)
Copy the .apk to the phone and allow "install unknown apps".

## Where data is saved
All data (goals, completion state, Friday Recaps) is stored as JSON in the app's
localStorage under the key `decemberShow.v1`, inside the app's own profile on the
device. It survives closing the app, needs no server, and is not shared between
devices. XP is calculated from that data: +10 per completed goal, +5 per saved Friday Recap.
