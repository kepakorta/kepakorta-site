# kepakorta.com

Personal academic website of Kepa Korta. Plain HTML and CSS, with no build step. Vercel serves the files as they are.

## Files

- `index.html`: Home (intro, contact, books)
- `about-me.html`: Vita
- `selected-publications.html`: Publications (with a live filter)
- `misc.html`: Newspaper columns
- `style.css`: All styling (colours are at the top of the file)
- `uploads/…`: PDFs and images, kept at the same paths as on the old Weebly site so existing links keep working

## Editing

Open any `.html` file in a text editor, change the text, save, then commit and push to GitHub. Vercel publishes the change automatically within a minute.

To add a publication, copy an existing `<li>…</li>` line in `selected-publications.html` and edit it. To add a PDF, put it in `uploads/1/2/4/8/12487758/` and link to it the same way the others are linked.
