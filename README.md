# Enzuo Animal Islands

A cartoon music game in one web page. It works offline once loaded and can be installed on Android as an app.

## What's in this folder

- `index.html`: the whole game, with all sounds built in
- `manifest.webmanifest`: app name, icon and colors, so Android can install it
- `sw.js`: makes the game work offline after the first visit
- `icons/`: app icons (192, 512 and maskable 512)
- `CREDITS.md`: sound credits (required by the sound licenses)

## Step 1: put it online with GitHub Pages (free)

1. Create a new **public** repository on GitHub, for example `animal-islands`.
2. Upload every file and the `icons` folder to the repository's main branch, keeping the same layout.
3. In the repository, open **Settings > Pages**. Under "Build and deployment", choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then Save.
4. After a minute the game is live at `https://YOUR-USERNAME.github.io/animal-islands/`.

## Step 2: install on the Android tablet (no APK needed)

1. Open that address in **Chrome** on the tablet.
2. Tap the menu (three dots) and choose **Install app** (or **Add to Home screen**).
3. Animal Islands now opens full screen from its own icon and works offline.

## Step 3 (optional): make a real APK file

1. On a computer, go to https://www.pwabuilder.com and enter the GitHub Pages address.
2. Choose **Package for stores > Android**, keep the defaults, and download the package.
3. The download has an `.apk` file. Copy it to the tablet and open it. Android will ask you to allow installing apps from that source.
4. Keep the signing key file that PWABuilder gives you. You need it to publish updates.

## Prompt you can give an AI assistant

> I have a zip of a static web game (index.html, manifest.webmanifest, sw.js, icons/). Help me publish it on GitHub Pages from a new public repository, then package it as an Android APK with PWABuilder so I can sideload it on my Android tablet. Walk me through each click, and don't change the game files except to fix a problem.
