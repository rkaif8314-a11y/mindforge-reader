# MindForge

**A book-like reading space for learning, focus, and remembering.**

MindForge is a browser-based reading companion. Import PDF, EPUB, TXT, or Markdown files and read them in a calm, immersive interface.

## Reading experience

- **Jump to any page** using the page-number field.
- **Swipe to turn pages** on touch screens; use left/right arrow keys on a keyboard.
- Animated page transitions for a more book-like feel.
- **Focus mode** hides surrounding controls so the page becomes the centre of attention.
- Adjustable font size, day/sepia/night themes, and automatic reading progress.
- Page bookmarks you can toggle as you read.

## Study tools

- Select a passage to **highlight** it, mark it **Important**, or attach a personal note.
- Review saved highlights, important passages, and notes from the reader.
- Erase individual marks when they are no longer useful.
- Search for a word or phrase across the current book and jump directly to a matching page.
- Search selected text on the web in a new tab.
- Text-to-speech narration with selectable browser voices and playback speed.

## Import formats

- PDF text extraction with PDF.js
- EPUB parsing with JSZip
- TXT and Markdown files
- Scanned/image-only PDFs need OCR before their text can be searched or narrated.

## Run locally

No build step is required.

1. Clone this repository.
2. Open `index.html` in a modern browser, or serve the folder with any static web server.
3. Import a book and start reading.

## Deploy on Vercel

1. Import this GitHub repository into Vercel.
2. Select **Other** as the framework preset if Vercel does not auto-detect the static site.
3. Leave the build command empty.
4. Set the output directory to `.` (project root) if prompted.
5. Deploy.

This is a static frontend; it does not require environment variables or a server-side database.

## Privacy and storage

Book files, progress, bookmarks, highlights, and notes are stored in the current browser on the current device using IndexedDB and localStorage. There is no account system or cloud sync. Clearing browser site data can remove locally stored books and reading data. Avoid using a shared or public device for private books.

## Browser notes

- Text-to-speech voices depend on the browser and operating system.
- Web search opens a new Google Search tab and requires an internet connection.
- PDF.js and JSZip are loaded from public CDNs, so those services must be reachable.

## License

No license has been specified yet. All rights remain with the copyright holder until a license is added.
