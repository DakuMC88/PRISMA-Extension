<div align="center">

# PRISMA

### Your Browser. Your Universe.

A customizable, glass-style new tab experience for Google Chrome.

[**Official Website**](https://dakumc88.github.io/PRISMA-Website/) ·
[**Download Extension**](https://github.com/DakuMC88/PRISMA-Extension/raw/refs/heads/main/PRISMA_EXTENSION.zip) ·
[**Report an Issue**](https://github.com/DakuMC88/PRISMA-Extension/issues)

</div>

---

## About PRISMA

PRISMA transforms Chrome's blank new tab into a personal dashboard. Add image or video wallpapers, organize favourite websites, play music from local files, use helpful widgets, and control built-in ad and tracker blocking from one customizable interface.

**Current website-listed version:** 2.0.0  
**Package:** `PRISMA_EXTENSION.zip`  
**Browser:** Google Chrome on desktop (Windows, macOS, and Linux)

## Features

### Live wallpapers
- Use JPG, PNG, WebP, and GIF images.
- Use looping MP4, WebM, and MOV videos.
- Import files from your computer or drag and drop them.
- Add a wallpaper from a web image or video link.
- Right-click an online picture to save it as a wallpaper.
- Preview saved wallpapers with thumbnails.

### Background music
- Add audio files using your computer's file picker.
- Create a playlist and play, pause, skip, seek, and adjust volume.
- Display embedded cover art for supported tagged MP3, M4A, and FLAC files.
- **Note:** Add your local music files again after restarting Chrome.

### Ad and tracker blocker
- Toggle blocking from the upper-right corner.
- Block a built-in list of ad and tracker domains.
- Add custom domains.
- Pause blocking for a site for 15 minutes or until you resume it.
- Hide common ad slots.
- **Note:** No ad blocker catches every ad. Site changes can affect blocking, including YouTube ad handling.

### Bookmarks and shortcuts
- Keep favourite websites in a side dock.
- Add, rename, and drag shortcuts to reorder them.
- Use a widget for Chrome bookmarks and most-visited sites.

### Settings and widgets
- Choose dark, light, or system theme.
- Adjust blur, transparency, and accent colour.
- Use clock, weather, focus timer, daily goals, and notes widgets.
- Back up settings to a file.

### Search and command palette
- Search with Google, DuckDuckGo, Bing, YouTube, GitHub, or your browser's default search provider.
- Press `Ctrl + K` to search tabs and bookmarks.

## Download

Download the ZIP package from this repository:

**[Download PRISMA_EXTENSION.zip](https://github.com/DakuMC88/PRISMA-Extension/raw/refs/heads/main/PRISMA_EXTENSION.zip)**

For screenshots, feature details, and the latest installation notes, visit the
[official PRISMA website](https://dakumc88.github.io/PRISMA-Website/).

## Installation (Load unpacked)

PRISMA is currently distributed from GitHub and is **not listed on the Chrome Web Store**. Install it manually:

1. Download `PRISMA_EXTENSION.zip` using the link above.
2. Extract the ZIP file. Keep the extracted folder somewhere permanent.
3. Open Google Chrome and visit `chrome://extensions`.
4. Turn on **Developer mode**.
5. Click **Load unpacked**.
6. Select the `glass-tab` folder inside the extracted files — the folder that contains `manifest.json`.
7. Open a new tab to use PRISMA.

### Updating PRISMA

1. Export a backup from PRISMA Options if you want to preserve your settings.
2. Download the latest ZIP and extract it.
3. Replace the files in the same extension folder.
4. Visit `chrome://extensions` and click the reload icon on PRISMA's card.

## Troubleshooting

**Chrome says `manifest.json` is missing**  
You may have selected the outer extracted folder. Click **Load unpacked** again and select the inner `glass-tab` folder containing `manifest.json`.

**My music does not appear after restarting Chrome**  
For local audio files, add the files again after restarting Chrome.

**Does PRISMA block every advertisement?**  
No. It blocks a built-in list and any domains you add, and hides common ad slots. Some ads may still appear.

## Privacy and external services

PRISMA uses some browser and network capabilities to provide its features:

- Shortcut and bookmark icons are retrieved through Google's favicon service.
- The weather widget sends the city you choose to Open-Meteo.
- Wallpapers added by URL are loaded from the URL you provide.
- The ad blocker needs website access to block requests and hide ad elements on pages you visit. Bookmark, tab, and most-visited features also use relevant Chrome data.

Only install PRISMA if you are comfortable with the permissions shown by Chrome. Review the extension's source files before installing if you want to inspect how it works.

## Links

- **Official website:** https://dakumc88.github.io/PRISMA-Website/
- **GitHub repository:** https://github.com/DakuMC88/PRISMA-Extension
- **Website repository:** https://github.com/DakuMC88/PRISMA-Website
- **Issues and feedback:** https://github.com/DakuMC88/PRISMA-Extension/issues

## Disclaimer

PRISMA is an independent project and is not affiliated with, endorsed by, or sponsored by Google. Chrome and Google are trademarks of Google LLC.
