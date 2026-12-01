# Mountain Ready

A mobile-friendly, offline-capable progressive web app (PWA) for snowboarding conditioning, strength, endurance, mobility and recovery. Designed to support variable riding and snow clinic schedules.

## Features

- Adaptive weekly workouts based on selected snowboarding days, including consecutive clinics and recovery days.
- Foot, ankle, lower-body, upper-body, balance, endurance and abdominal/core exercises.
- Exercise photographs, instructions, sets, repetitions and rest guidance.
- Scheduled and optional endurance sessions, extra exercises and a browsable exercise library.
- Equipment filtering and daily workout checklists.
- Individual dumbbell weight tracking, starting at 3 lb per dumbbell, with session history and progression recommendations.
- Exercise and rest timers with an audible three-buzz alarm, sound controls and vibration on supported devices.
- Offline access and app update notifications.

## Getting started

Open the deployed GitHub Pages URL in your browser. No account or backend is required.

### Install on your phone

**iPhone:** Open the site in Safari, tap Share, select Add to Home Screen, and confirm. Depending on your iOS version, you may need to enable Open as Web App.

**Android:** Open the site in Chrome, open the browser menu, and choose Install app or Add to Home screen, depending on your browser.

Open the app online initially to allow its service worker to cache the exercise assets for offline use.

## Using the app

1. Select your snowboarding or clinic days for the current week. Saturday is the default until you change the selection.
2. Choose a daily workout or a dedicated warm-up, cooldown, recovery or core workout.
3. Follow the exercise instructions, check off completed exercises and use the timer for holds and rest periods.
4. If you feel recovered, choose optional endurance or extra exercises. These are not required to finish your scheduled workout.
5. For dumbbell exercises, save your current weight and record your actual performance and readiness. Increase weight gradually only when comfortable and recovered; recommendations do not automatically change your weight.
6. Use the sound test to check your timer alarm before exercising.

The scheduler prioritizes recovery over meeting every weekly training target. It does not measure actual soreness or clinic intensity. Avoid exercising through pain, and reduce training when fatigued. This app is a general conditioning aid, not medical advice.

## Local development

The app uses plain HTML, CSS and JavaScript, with no build step or external runtime dependencies. From the repository root, run:

```bash
python -m http.server 8000
```

Open `http://localhost:8000` in a browser. Use a local server rather than opening `index.html` directly to test service worker functionality.

## Deploy with GitHub Pages

1. Push the project files to the `main` branch of your GitHub repository.
2. In the repository, open **Settings → Pages**.
3. Under Build and deployment, select **Deploy from a branch**.
4. Select `main` and `/ (root)`, then save.
5. Open the URL provided by GitHub Pages once deployment finishes.

For subsequent updates, commit and push the changed files. For changes to cached app assets, update the service worker cache version and asset list as needed. When the app offers an update, apply it to load the new version.

## Project structure

```text
.
├── index.html          # Interface, scheduling, tracking and timers
├── data.js             # Exercise data and workout definitions
├── manifest.json       # PWA installation metadata
├── sw.js               # Offline caching and update handling
├── icon-192.png        # App icon
├── icon-512.png        # App icon
├── photos/             # Exercise photographs
├── PHOTO-SOURCES.txt   # Image provenance
├── PHOTO-LICENSE.txt   # License text for applicable photo assets
└── README.md           # Project documentation
```

## Data and limitations

Workout progress, weekly riding preferences, weights and session history are stored locally in the browser. They are not synchronized across devices. Clearing site data may erase saved progress. Offline access depends on successful initial caching. Timer sound and vibration depend on device and browser support; keep the app open during timers, as background or locked-screen alarms are not guaranteed.

## Image credits and licensing

See `PHOTO-SOURCES.txt` for individual image sources and `PHOTO-LICENSE.txt` for the applicable public-domain license text. Some user-supplied photographs have unverified original licenses. Verify permission before publicly distributing those images. The photo license does not establish a license for the entire app; no separate app-wide license is specified here.

## Current version

v4.9 — includes audible timer alarms and sound controls.
