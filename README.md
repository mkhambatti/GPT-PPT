# Folio

A slide editor you can send to someone as a single file. It runs in a browser, works offline, and opens and saves PowerPoint presentations. No install or account required.

**[Try Folio at mkhambatti.github.io/GPT-PPT](https://mkhambatti.github.io/GPT-PPT/)**

## The story

I gave ChatGPT the same prompt I gave Claude Code for [Deckle](https://github.com/mkhambatti/Opus56-PPT).

> build me powerpoint - fully featured - something i can give friends and family and they won't need to use powerpoint again.

ChatGPT called its version Folio. It put the editor, the slideshow player, and the sample photos into one HTML file, about 1.2 MB. I could send that file to a friend and they could make their own deck without signing up for anything.

Then I tried opening my first export in PowerPoint. It asked to repair the file.

### What it did

- Built an editor around a six-slide travel story called *Wild Horizons*. Double-click the title, swap a photo, or change the theme to make it yours.
- Added two shortcuts for starting from scratch. Paste an outline to turn sections into slides, or pick a batch of photos to make an album.
- Made it possible to send someone the editor, an editable deck, or just the finished show.

### How it did it

- **One file.** Plain JavaScript draws slides on a canvas. The same drawing code produces the thumbnails, slideshow, PNGs, and PDF pages.
- **PowerPoint support.** Folio reads and writes the XML and images inside a `.pptx` file. Text and common shapes stay editable.
- **A second round of testing.** After I reported the repair prompt, ChatGPT found a likely cause. The slide master and notes master shared a theme file. The exporter now gives each its own copy. We checked that all six slides, the notes, and both images in my test deck stayed byte-for-byte identical.

Folio could reopen its own export. It took opening the file in PowerPoint to catch the bug.

The revised build passed 72 automated checks, including editing, undo, saving, presenting, and exporting. Those tests simulated drawing, media playback, and browser storage. The revised export still needs a final check in desktop PowerPoint.

## Try it

Open **[Folio](https://mkhambatti.github.io/GPT-PPT/)** on a computer. On your first visit, double-click *Wild Horizons*, type a new title, and click **Present**. Use the arrow keys to move between slides and **Esc** to finish.

For your own deck, choose **File → New presentation**, **File → Slides from outline**, or drop a `.pptx` file onto the editor.

Folio processes your decks in your browser. It doesn't upload them to a server. Save an **Editable project** before switching devices or clearing browser data.

Found a bug? [Open an issue](https://github.com/mkhambatti/GPT-PPT/issues) with your browser, what you tried, and what happened. For PowerPoint issues, include the PowerPoint version if you know it.

## Giving it to someone

| What you want to share | What to send |
| --- | --- |
| The editor | [The live link](https://mkhambatti.github.io/GPT-PPT/) or **Export → Get the offline editor**. The download leaves out your work. |
| A deck someone can edit in Folio | **Export → Editable project**. They can open the `.folio` file in Folio. |
| A show someone can watch offline | **Export → Standalone slideshow**. It opens in a browser and leaves out hidden slides and speaker notes. |
| A deck for someone who uses PowerPoint | **Export → PowerPoint**. Keep a `.folio` copy for the features that don't transfer. |

If an email service blocks HTML attachments, send the link or put the file in a ZIP.

## What it does

- Six starting options including a blank deck, 12 layouts, and 10 themes
- Text, shapes, lines, freehand drawing, photos, audio, video, tables, and charts
- Slide sorting, grouping, alignment guides, layers, find and replace, undo and redo
- Transitions, click-to-reveal objects, timed playback, and looping
- Speaker notes, a separate presenter window with the next slide and a timer, a laser pointer, and a blackout key
- PowerPoint import and export, editable Folio projects, PDF, PNG, and standalone HTML slideshows

## What it doesn't do

- Live co-editing, comments, or cloud sync
- Older `.ppt` files, password-protected presentations, or macros
- Perfect PowerPoint round trips. Fonts and layouts can shift. Complex diagrams and animations may be lost. Charts, tables, and media become pictures on export.
- Selectable text in exported PDFs. Each page is a rendered slide.

## Building it

The entire app is in [`index.html`](./index.html). Open it directly in a modern browser. There are no dependencies to install or build steps to run.

To serve it locally from the repository folder, run `python3 -m http.server 8000` and open [localhost:8000](http://localhost:8000/).

GitHub Pages serves the root of `main`. Pushing an updated `index.html` there updates the [live editor](https://mkhambatti.github.io/GPT-PPT/).

PowerPoint is a Microsoft trademark. This project is independent of Microsoft.
