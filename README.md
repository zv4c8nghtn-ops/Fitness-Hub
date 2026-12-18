# Fitness HQ

A mobile-first installable web app (PWA) for manually tracking workouts, strength exercises, running and bodyweight.

## Included
- Starting weight 97 kg and target 85 kg
- Running and general workout log
- Strength exercise names, sets and reps
- Weight history and trend
- Weekly activity dashboard
- JSON export/import backup
- Browser-local storage; no account, analytics or Apple Health integration
- Offline app shell after first successful load

## Publish it
This folder must be hosted on an HTTPS website before iPhone installation works. A simple option is GitHub Pages:
1. Create a GitHub repository.
2. Upload all files in this folder to the repository root.
3. In repository Settings → Pages, choose deploy from a branch and select `main` / root.
4. Wait for the published HTTPS URL.
5. Open that URL in Safari on your iPhone.
6. Tap Share → Add to Home Screen → Add.

You can also use another static HTTPS host. Do not open `index.html` as a local file and expect PWA installation/offline features to work.

## Data and privacy
Records are saved in localStorage in the browser profile on that device. They are not synced to a server. Clearing Safari website data can delete them. Use Export backup regularly and keep the JSON file somewhere safe. Import restores a previously exported backup.
