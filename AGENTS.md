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
| `404.html` | Page Netlify serves for unknown URLs |
| `styles.css` | Shared styles for every page |
| `netlify.toml` | Netlify build settings |
| `_headers` | Netlify response headers and caching |
| `logo.svg`, `favicon.ico` | Logo and icon |
| `og.png`, `og-organizations.png` | Social preview images (1200×630); the second is for `organizations.html` |
| `robots.txt`, `sitemap.xml` | Crawler rules and the list of public pages |

## Preview

```sh
python3 -m http.server 8000
```

Open http://localhost:8000. Check changed pages at desktop and phone widths (about 375px).

## Deploy

Pushing to `main` deploys to production through Netlify, usually within a minute. There is no staging step and no test suite, so preview first. Only push when the person you're working with has asked you to.

Netlify publishes the repo root. The build command in `netlify.toml`, `rm -f *.md`, keeps root-level Markdown off the site. **Assume any other file you add will be public at footprintreview.com.**

## Editing pages

- **Shared markup is copied, not included.** A change to the head, top bar or footer has to be made in every HTML page, including `404.html`. The nav button's label and target, and `aria-current`, differ by page on purpose.
- **Repeated facts must match.** Before changing a price, session count, duration, booking link or email address, `grep` for it across `*.html`, including the meta descriptions.
- **The sample ledger appears twice**, in full in `sample-brief.html` and shortened in `individuals.html`. Keep the rows and the totals in the text consistent.
- **Links between pages are relative** (`individuals.html`, not `/individuals`) so pages also work opened as local files. Netlify rewrites them to clean URLs (`/individuals`) when it deploys. Canonical URLs, `og:url` and `sitemap.xml` are absolute and always use the clean form, without `.html`. `404.html` is the exception: it can be served at any path, so its links and assets must start with `/`.
- **New pages** need a title, a description of 155 characters or less, a canonical URL, and Open Graph and Twitter tags. Copy an existing page's head and update every value, then add the page to `sitemap.xml`.

## Styles

- Use the color and font variables in `:root` at the top of `styles.css`, and reuse existing classes before adding new ones.
- Small labels have three shared styles near the top of the type section: section eyebrows and card labels (Newsreader italic), and notes and metadata (Manrope, 14px). Don't add all-caps or letter-spaced labels. IBM Plex Mono is only for data tables, and only pages with a table load it.
- Keep all text at 12px or larger, and nav and footer links at least 44px tall on phones.
- The career diagram on the home page has two versions: an SVG, and a list (`.net-stack`) shown under 640px. Change both together.
- Component styles sit in commented sections with their media queries alongside. Put new rules in the matching section.
- Keep the accessibility basics: skip link, visible focus styles, one `h1` per page, alt text, and labels on meaningful SVGs.
- PNG and SVG files are cached by browsers for a year. To change one, give it a new filename and update every reference.

## Copy

- Don't use em dashes or en dashes anywhere, including titles and meta tags. Rewrite the sentence, and write ranges with "to".
- Use curly quotes and apostrophes in visible text.
- Write plainly and specifically. Avoid hype and generic coaching language.
- "Private career strategy" is the category for the individual service. The Footprint Review is the method.
- A "footprint" is the evidence a career left behind. The "brief" is what the client receives. Don't use one for the other.
- Never invent clients, testimonials, results or credentials. Keep clients anonymous, and keep the sample brief clearly labeled as a composite.
- Prices, privacy and data-handling statements, and descriptions of what the service includes are commitments to customers. Change them only when explicitly asked.
