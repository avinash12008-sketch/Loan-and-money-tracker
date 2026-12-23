# Loan and money tracker: tablet app

An installable web app (PWA) for tracking loans, EMIs, earnings and spending. It works offline after the first visit. Your data stays on the device and is never uploaded anywhere.

## Put it online (free, one time)

The tablet installs the app from an https link, so host this folder on GitHub Pages:

1. On github.com, create a new **public** repository, for example `money-app`. Free GitHub Pages needs a public repo. Only the app's code is public: your data never leaves the tablet.
2. In the repo, choose **Add file > Upload files** and drag in everything in this folder: `index.html`, `sw.js`, `manifest.webmanifest`, and the `icons` and `fonts` folders. Then commit.
3. Go to **Settings > Pages**. Under "Build and deployment", pick **Deploy from a branch**, then branch **main**, folder **/ (root)**, and save.
4. After a minute, the app is at `https://YOUR-USERNAME.github.io/money-app/`.

## Install on the tablet

- **Android (Chrome):** open the link, then tap **Install app** at the top, or use the menu (⋮) > **Install app** / **Add to Home screen**.
- **iPad (Safari):** open the link, tap **Share**, then **Add to Home Screen**.

The app opens full screen from its own icon, like any other app.

## Your data

- It is saved in the app on that tablet only. Uninstalling the app or clearing the browser's site data deletes it.
- Use **Backup > Save backup file** now and then, and keep the file in Google Drive or Files.
- To move data from the app in Claude: open it there, tap **Backup > Save backup file**, then on the tablet tap **Backup > Restore a backup** and pick that file. This works the other way round too.

## Updating

After you change the files, change `money-v1` in `sw.js` to `money-v2` (and so on) and upload again. The tablet picks up the new version the next time the app opens.
