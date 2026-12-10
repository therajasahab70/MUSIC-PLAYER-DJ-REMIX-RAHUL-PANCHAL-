DJ REMIX RAHUL PANCHAL — VERCEL WEBSITE

This package contains your uploaded, full-featured music-player page as the website homepage.
The original design, visualizer, song library, bass controls, treble, slow mode, reverb,
3D room/stereo orbit, playlist, profile and theme controls are retained.

DEPLOY TO VERCEL
1. Extract this ZIP on your phone or computer.
2. Put the extracted files in a GitHub repository (index.html, vercel.json, README-VERCEL.txt).
3. Open https://vercel.com/new and sign in.
4. Choose "Import Git Repository" and select that repository.
5. Framework Preset: Other.
6. Build Command: leave empty.
7. Output Directory: leave empty (or use "." if the screen requires a value).
8. Click Deploy.

After deployment, open the generated Vercel URL in Chrome.

PHONE MUSIC LIBRARY
- Tap Songs > Select All Songs, or Select Folder.
- Browse to Internal Storage or SD Card and select audio files/folder.
- A website cannot silently scan the whole phone/SD card. The user must select files/folders in the browser picker.
- Files are processed locally in the browser; this static website does not upload your music to Vercel.

BROWSER LIMITS
- Use an up-to-date Chrome browser and allow the browser's file picker.
- Supported audio formats depend on the browser/device codecs.
- Background playback and lock-screen controls depend on Android/Chrome power and media-session behavior; a website cannot guarantee uninterrupted playback if the browser is stopped by the OS.
- Bass boost / EQ / reverb / 3D stereo effects use Web Audio and may require pressing Play once to activate audio.
- Use moderate bass levels and safe listening volume.

TECHNICAL CHECK
The embedded JavaScript was syntax-checked. Vercel serves this as a static site; no server, API key, or build step is required.


UPDATE: Fixed the missing control symbols for the theme/voice buttons, visualizer navigation, shuffle, previous/play/next, repeat, and mini-player controls. Playback icons now switch between Play and Pause.
