# MindForge

**Read any book. Play every page.**

MindForge is a browser-based reading companion. Import your own PDF, EPUB, TXT, or Markdown files and turn them into a focused reading room with narration, progress tracking, and quick recall games.

## Features

- Import PDF, EPUB, TXT, and Markdown files
- PDF text extraction with PDF.js
- EPUB parsing with JSZip
- Browser text-to-speech with selectable voices and playback speed
- Sentence-level narration highlighting
- Reading progress and bookmarks
- Quick page-based recall games
- XP, reader levels, and daily streaks
- Day, sepia, and night themes
- Adjustable reading font size
- Local-first storage using IndexedDB and localStorage

## Run locally

No build step is required.

1. Clone this repository.
2. Open `index.html` in a modern browser, or serve the folder with any static web server.
3. Upload a book and start reading.

## Deploy on Vercel

1. Import this GitHub repository into Vercel.
2. Select **Other** as the framework preset if Vercel does not auto-detect the static site.
3. Leave the build command empty.
4. Set the output directory to `.` (project root) if prompted.
5. Deploy.

The site is a static frontend; it does not require environment variables or a server-side database.

## Privacy and storage

Book files and reading progress are stored in the current browser on the current device using IndexedDB and localStorage. There is no account system or cloud sync. Clearing browser site data can remove locally stored books and progress. Do not use a shared or public device for private books.

## Browser notes

- Text-to-speech voices depend on the browser and operating system.
- Scanned/image-only PDFs do not contain extractable text and need OCR before they can be read here.
- PDF.js and JSZip are loaded from public CDNs, so those services must be reachable.

## License

No license has been specified yet. All rights remain with the copyright holder until a license is added.
