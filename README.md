# Bloom — personal workout app

Bloom is a beginner-friendly, at-home workout Progressive Web App (PWA).

## What's included
- Weekly workout schedule
- Beginner exercise library with instructions and modifications
- Exercise check-offs
- Workout history and minutes logged
- Personal fitness notes
- Local progress storage in the browser
- PWA manifest and service worker for home-screen installation/offline shell
- Export progress backup as JSON

## Important about saved progress
This first version saves data in the browser's local storage on the device where it is used. It does **not** automatically sync between your iPhone and computer yet. Use the Export button in Progress to back up your data. Cloud sync can be added later with a backend such as Supabase.

## Publish for free with GitHub Pages
1. On your computer, create or sign in to a GitHub account at https://github.com.
2. Create a new repository named `bloom-workout`.
3. Upload all four files from this folder (`index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`) to the repository's main branch.
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Choose branch **main** and folder **/(root)**, then Save.
7. Wait for GitHub Pages to publish. Your website address will look like `https://YOUR-USERNAME.github.io/bloom-workout/`.

## Add Bloom to your iPhone
1. Open the published GitHub Pages address in Safari.
2. Tap the Share icon.
3. Choose **Add to Home Screen**.
4. Edit the name to Bloom if needed, then tap Add.

## Use it on your computer
Open the same published website address in your browser and bookmark it.

## Editing
Edit `index.html` to change workouts, wording, colors, or features. Upload the updated file to GitHub to publish the changes.
