# Tillwick (Android playtest build)

A cozy farming game: hand garden, tractor-worked fields, and the small town of Tillwick.
The whole game is one offline HTML file (`app/src/main/assets/index.html`) shown in a WebView.
Source of the game lives in the project files under `farmgame/src/` (build with `python3 farmgame/src/build.py`).

`.github/workflows/tillwick-apk.yml` builds the APK on every push to a `claude/**` branch that touches this folder
and commits it to `tillwick-android/dist/Tillwick.apk`. The playtest key is fixed so new builds install over old ones.
