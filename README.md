# Quire — a single-file AI PDF reader

Quire is a distraction-free PDF reader for close reading. Highlight by sentence
role, define a word in place, or have a passage explained in a movable notepad —
then collect everything in a searchable library, see it as a concept map, and
export your marks back into the PDF.

It is **one self-contained HTML file**. No build step, no server, no install.
Open it in a browser, or drop it on GitHub Pages.

## Features

- Open any PDF (drag-and-drop or file picker), continuous scroll, zoom
- Three-colour highlighting by sentence role — **Argument / Key word / Evidence**
- **Define**: select a word or phrase to get a concise, context-aware definition;
  defined terms become clickable keyword marks in the page
- **Explain**: a movable notepad that breaks a passage down — keyword definitions,
  a chunked "reading it" walkthrough, and a one-line bottom line; explained
  passages get a margin bracket you can click to reopen
- Library drawer: search, per-document scoping, import/export
- Concept map + outline generated from your highlights
- Export the PDF with your highlights added back as **real annotation objects**
  (incremental update — fast and editable in Acrobat/Preview), with a redraw
  fallback
- Light / dark notepad, local persistence

## Running it

Just open `quire-pdf-reader-public.html` in a modern browser, **or** host the
repo with GitHub Pages and visit the file. Everything runs client-side.

## AI features need your own Anthropic API key

The reader, highlighting, library, and export all work with **no key**.

The AI features (Define, Explain, concept map) call the Anthropic API directly
from your browser using a key **you** provide. The key is stored only in your
browser's `localStorage` and sent directly to Anthropic — there is no backend
and no bundled key. You can paste or remove it anytime from the in-app prompt.

Get a key at <https://console.anthropic.com>. Usage is billed to your own account.

## What this public version does *not* include

This is an open, shareable build. The detailed prompt engineering behind the
Explain / Define / map features is **intentionally replaced with minimal generic
prompts** (look for the `PUBLIC BUILD` comments in the source). The AI features
work, but the output style is basic — tuning the prompts is left to you.

## Tech

Plain HTML/CSS/JS. [PDF.js](https://mozilla.github.io/pdf.js/) for rendering and
[pdf-lib](https://pdf-lib.js.org/) for export, both loaded from a CDN at runtime.

## License

Add your license of choice here (e.g. MIT).
