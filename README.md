# NIMCET Compass — Syllabus Tracker

A responsive, static website to track NIMCET preparation by subject, chapter and topic.

## Features
- Mathematics, Analytical Ability & Logical Reasoning, Computer Awareness, General English.
- Topic-level checkboxes for **Lecture**, **Question practice**, and **Revision**.
- Overall and subject-wise completion progress.
- Search topics and chapters.
- Auto-saves progress in the current browser using localStorage.
- Export and import a JSON backup.
- Installable as a Progressive Web App when hosted on HTTPS (e.g. GitHub Pages).

## Run on your computer
1. Extract the ZIP.
2. Open `index.html` in Chrome or Edge.
   - The tracker and local progress work in a normal browser tab.
   - PWA installation/offline app features require HTTPS hosting; use GitHub Pages below.

## Publish free with GitHub Pages
1. Sign in at https://github.com and create a **new public repository**, e.g. `nimcet-compass`.
2. Extract this ZIP on your computer.
3. In the new repository choose **Add file → Upload files**.
4. Upload `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`, and this README (upload the files inside the folder, not the ZIP itself).
5. Commit the files to the `main` branch.
6. Open **Settings → Pages**.
7. Under **Build and deployment**, choose **Deploy from a branch**.
8. Select branch `main`, folder `/ (root)`, then **Save**.
9. Wait for the published URL shown on the Pages screen. It will look like `https://YOUR-USERNAME.github.io/nimcet-compass/`.

## Add a desktop shortcut
### After publishing on GitHub Pages (recommended)
- Open your published website in Google Chrome or Microsoft Edge.
- Chrome: click the three-dot menu → **Cast, save, and share → Install page as app** (if shown), or **Create shortcut** and select **Open as window**.
- Edge: click the three-dot menu → **Apps → Install this site as an app**.
- The app/shortcut will appear in your Start menu; right-click it and choose **Pin to taskbar** or **Open file location → Send to → Desktop (create shortcut)** where available.
- On supported browsers, an **Install app** button may also appear inside the tracker.

### Quick local shortcut
- Right-click `index.html` → **Show more options → Create shortcut** (or create a Chrome shortcut pointing to the file).
- This local version only lives on that computer and is not hosted online.

## Important data note
Progress is saved only in the browser and device where you use the tracker. It does **not** automatically sync between different computers or browsers. Use **Backup progress** and **Restore backup** to move your progress or keep a safety copy. Clearing browser site data may erase locally saved progress.

## Syllabus note
Topics are organised from the official NIMCET 2026 revised syllabus (effective from 2026). The 2029 syllabus/pattern may change. Check the official NIMCET website and update the tracker if the official 2029 syllabus changes:
https://nimcet.admissions.nic.in/
