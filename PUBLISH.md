# How to publish a new letter

No HTML editing needed. Open `essays.js` and add a new entry at the top of the list (just after `window.ESSAYS = [`). Entries are separated by commas.

## Template: letter published on Substack (the site links to it)

```json
{
  "slug": "dear-something",
  "title": "Your essay title here",
  "recipient": "Dear Something",
  "date": "2027-01-15",
  "dateDisplay": "January 2027",
  "excerpt": "One sentence that captures the letter, shown in the list view.",
  "tags": [],
  "featured": true,
  "url": "https://jwhitecreatives.substack.com/p/your-post-slug"
}
```

## Template: letter read on this site (full text in essays.js)

Leave out `url` and add a `content` array:

```json
{
  "slug": "dear-something",
  "title": "Your essay title here",
  "recipient": "Dear Something",
  "date": "2027-01-15",
  "dateDisplay": "January 2027",
  "excerpt": "One sentence that captures the letter.",
  "tags": ["tag1", "tag2"],
  "featured": true,
  "content": [
    { "type": "opening", "text": "Dear Something," },
    { "type": "p", "text": "Your first paragraph here." },
    { "type": "p", "text": "Another paragraph." },
    { "type": "signature", "text": "— J" }
  ]
}
```

## Rules

- `slug`: lowercase, hyphens only, no spaces (e.g. `dear-time`, `on-leaving`).
- `recipient`: no comma ("Dear Irene"). The comma belongs in the `opening` block.
- `content`: if present, the letter is read on this site. If a letter has only `url` (no `content`), the site links out to Substack instead. A letter can have both: it is read here and `url` is just a record of the Substack post.
- `subtitle` (optional): shown under the title, e.g. "A letter to Irene".
- `image` and `imageAlt` (optional): a photo shown under the header. Put the file in `images/` and describe it in `imageAlt`.
- `featured`: `true` on the one letter shown on the home page. Only one at a time; set the previous one to `false`.
- `tags`: optional. The tag filter on the Letters page only appears once at least one letter has tags.
- `content` block types: `opening` (script, deep fir), `p` (normal paragraph), `signature` (script, muted).
- Put the new entry **at the top** of the `[...]` array. The list sorts by `date`, so `date` must be `YYYY-MM-DD`.

## Deploy

```bash
git add .
git commit -m "publish: <letter title>"
git push
```

GitHub Pages updates within about a minute.

## File structure

```
jwhitecreatives/
  index.html          home page
  publications.html  all letters
  essay.html          single letter reader (reads essays.js)
  about.html          about page
  essays.js           ALL letter data lives here (edit this to publish)
  styles.css          visual styles (palette and fonts are at the top)
  assets/             monogram SVGs (jw-monogram.svg, jw-monogram-light.svg)
  images/             photos used in letters
  fonts/              Inter and Playwrite US Modern (self-hosted)
  PUBLISH.md          this file
```
