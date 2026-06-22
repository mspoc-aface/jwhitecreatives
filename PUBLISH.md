# How to publish a new letter

No HTML editing needed. Open `essays.json` and add a new entry at the top of the array.

## Template

```json
{
  "slug": "dear-something",
  "title": "Your essay title here",
  "recipient": "Dear Something,",
  "date": "2025-07-01",
  "dateDisplay": "July 2025",
  "excerpt": "One sentence that captures the letter — shown in the list view.",
  "tags": ["tag1", "tag2"],
  "featured": false,
  "content": [
    { "type": "opening", "text": "Dear Something," },
    { "type": "p", "text": "Your first paragraph here." },
    { "type": "p", "text": "Another paragraph." },
    { "type": "signature", "text": "— J" }
  ]
}
```

## Rules

- `slug`: lowercase, hyphens only, no spaces — used in the URL (e.g. `dear-time`, `on-leaving`)
- `featured`: set to `true` on the one you want shown on the home page. Only one at a time.
- `content` block types: `opening` (styled in dark green italic), `p` (normal paragraph), `signature` (muted italic, spaced above)
- Add the new entry **at the top** of the `[...]` array so it's the newest

## Deploy

```bash
git add essays.json
git commit -m "publish: <letter title>"
git push
```

GitHub Pages will update within ~1 minute.

## File structure

```
jwhitecreatives/
  index.html          ← home page
  publications.html   ← all essays list
  essay.html          ← single essay reader (shared, reads from JSON)
  about.html          ← about page
  essays.json         ← ALL essay data lives here ← edit this to publish
  styles.css          ← visual styles
  PUBLISH.md          ← this file
```
