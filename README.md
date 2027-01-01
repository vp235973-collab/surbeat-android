# SurBeat — Android APK (GitHub Actions)

## Mobile thi APK banavvani steps:
1. Aa `.zip` file ne phone ma extract (unzip) karo.
2. Chrome browser ma **GitHub.com** kholo ane ek **New Repository** banavo (e.g., `surbeat-app`).
3. Badhi files (`www/index.html`, `index.html`, `package.json`, `capacitor.config.json`, ane `.github/workflows/android-apk.yml`) repository ni **`main` branch** ma upload kari do.
4. Upload thata j **Actions** tab ma **Build SurBeat Android APK** workflow automatic start thai jase.
5. 3–5 minute ma green tick (`Success`) aave etle workflow par click karo ane niche **Artifacts → surbeat-debug-apk** download kari lo.
6. Zip unzip kari ne `app-debug.apk` phone ma install karo!

## Features Included:
- Spotify-style Dark UI (Mobile + Desktop responsive)
- Language & Favorite Singer Picker (`Taste` / `My Mix`)
- Real Hindi, Gujarati, Punjabi & English song search (iTunes IN 30s previews + Audius full-length open tracks)
- Instant Search Suggestions & Unlimited Autoplay Radio
- Local MP3 Upload (`+ MP3`) & Direct Stream URL (`+ URL`)
- Full-Screen Player: Lyrics, Sleep Timer, Playback Speed, Equalizer, Queue, Share
- Liked Songs, Custom Playlists & Recently Played saved locally
- Media Session API for lockscreen/notification controls on Direct Audio/MP3 tracks
