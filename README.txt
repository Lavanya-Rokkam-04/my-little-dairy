# My Little Diary ♡

A small lavender-themed planner with Daily, Weekly and Monthly lists.

## What works
- Add, complete and delete tasks in each section.
- Tasks are saved in this browser on this device using local storage.
- Choose two reminder times (morning and evening).
- Installable as a PWA on Android when hosted over HTTPS.

## Important reminder limitation
The included reminders use browser notifications and timers while the diary is open. Android/Chrome may pause timers when the app is closed or the phone is in battery-saving mode. Reliable exact-time reminders while fully closed require a push-notification service or a native Android app. This starter version does not include a push server.

## Install on Android
1. Put these files on an HTTPS website (for example, GitHub Pages).
2. Open the website in Chrome on your Android phone.
3. Open Chrome's menu (⋮) and choose **Install app** or **Add to Home screen**.
4. Allow notifications when prompted, then set your reminder times inside the app.

## Publish free with GitHub Pages
1. Sign in to GitHub and create a new public repository.
2. Upload `index.html`, `manifest.webmanifest`, `sw.js`, and `icon.svg` to the repository root.
3. In the repository, open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish. Open the shown HTTPS address on your Android phone in Chrome and install it.

All tasks stay in the browser storage on the device. Clearing browser/site data can erase them, so keep a separate backup if the tasks are important.
