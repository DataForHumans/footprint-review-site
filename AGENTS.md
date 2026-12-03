# Contributing to footprintreview.com

Static marketing site for The Footprint Review, a Data for Humans service. Plain HTML and one stylesheet: no framework, package manager, build tooling or JavaScript. Keep it that way unless asked.

## This repo is public

Anyone can read every file and the full git history. Don't commit internal notes, unapproved pricing, client names or materials, or credentials. The same goes for HTML comments and commit messages.

## Files

| File | Purpose |
|---|---|
| `index.html` | Home page; sends visitors to one of the two services |
| `individuals.html` | Private career strategy, for individuals |
| `organizations.html` | Internal mobility research, for organizations |
| `sample-brief.html` | Illustrative brief for a composite client |
| `styles.css` | Shared styles for every page |
| `_headers` | Netlify response headers and caching |
| `logo.svg`, `favicon.ico`, `og.png` | Logo, icon and social preview image (1200×630) |
| `robots.txt` | Crawler rules |

## Preview

```sh
python3 -m http.server 8000
```

Open http://localhost:8000. Check changed pages at desktop and phone widths (about 375px).

## Deploy

Pushing to `main` deploys to production through Netlify, usually within a minute. There is no staging step and no test suite, so preview first. Only push when the person you're working with has asked you to.

Netlify publishes the repo root. Its build command, set in the Netlify dashboard, is `rm -f *.md`, which keeps root-level Markdown off the site. **Assume any other file you add will be public at footprintreview.com.**

## Editing pages

- **Shared markup is copied, not included.** A change to the head, top bar or footer has to be made in all four pages. The nav button's label and target, and `aria-current`, differ by page on purpose.
- **Repeated facts must match.** Before changing a price, session count, duration, booking link or email address, `grep` for it across `*.html`, including the meta descriptions.
- **The sample ledger appears twice**, in full in `sample-brief.html` and shortened in `individuals.html`. Keep the rows and the totals in the text consistent.
- **Links between pages are relative** (`individuals.html`, not `/individuals`) so pages also work opened as local files. Canonical and Open Graph URLs are absolute.
- **New pages** need a title, description, canonical URL and Open Graph tags. Copy an existing page's head and update every value.

## Styles

- Use the color and font variables in `:root` at the top of `styles.css`, and reuse existing classes before adding new ones.
- Component styles sit in commented sections with their media queries alongside. Put new rules in the matching section.
- Keep the accessibility basics: skip link, visible focus styles, one `h1` per page, alt text, and labels on meaningful SVGs.
- PNG and SVG files are cached by browsers for a year. To change one, give it a new filename and update every reference.

## Copy

- Write plainly and specifically. Avoid hype and generic coaching language.
- "Private career strategy" is the category for the individual service. The Footprint Review is the method.
- A "footprint" is the evidence a career left behind. The "brief" is what the client receives. Don't use one for the other.
- Never invent clients, testimonials, results or credentials. Keep clients anonymous, and keep the sample brief clearly labeled as a composite.
- Prices, privacy and data-handling statements, and descriptions of what the service includes are commitments to customers. Change them only when explicitly asked.
