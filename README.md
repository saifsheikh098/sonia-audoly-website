# Sonia Audoly · Architect & Journalist

A single-page static site. No framework, no build step, no dependencies to install.
Open `index.html` in any browser, or upload the folder as-is.

```
index.html
assets/css/style.css
assets/js/site.js        ← all the words, numbers and links live here
assets/img/              ← every photograph
README.md
```

## Rebrand it in one place

Open `assets/js/site.js`. The `SITE` object at the top holds:

| Field | What it changes |
|---|---|
| `name` | masthead, footer, copyright, menu |
| `role` | hero label, footer legal line |
| `city` | hero label, contact rows, footer |
| `tagline` | the line under the hero |
| `phone`, `phoneHref` | contact row and footer (phoneHref is the `tel:` version) |
| `email`, `mailto` | contact row and footer |
| `press` | the "Published in" list |
| `photoCredit` | the credit line in the footer |

Change a value, save, reload. Every place that shows it updates.

## Swapping the photographs

Drop new files into `assets/img/` using the same filenames. Nothing else changes.

| File | Used for | Best shape |
|---|---|---|
| `hero.jpg` | the big card in the hero | square crop, 1600px or wider |
| `work-colour.jpg` | project 1 (and the first phone tile) | landscape, 1400 × 1050 |
| `work-kitchen.jpg` | project 2 (and the second phone tile) | landscape, 1400 × 1050 |
| `work-bathroom.jpg` | project 3 (and the third phone tile) | landscape, 1400 × 1050 |
| `work-interiors.jpg` | project 4 | landscape, 1400 × 1050 |

The five images shipped now are **placeholders** from Unsplash, warmed to one palette so the
grid reads as one studio's work. They are not Sonia's projects and the captions are not her
project names. Replace both together.

When her own photographs go in, set `photoCredit` in `site.js` to:

```js
photoCredit: 'Photography: Andrea Francolini'
```

## Still to come from Sonia

1. Real project photographs plus the captions she wants under each (and confirmation of the Andrea Francolini credit).
2. The new domain name (the old one expired).
3. Confirmation that `sonia@sonia-audoly.com` is live, or the address to use instead.
4. Instagram / LinkedIn URLs, if she wants them in the footer.
5. A logo or headshot, if she has one, to replace the `SA` mark.

## Structure

Desktop: brown hero band with the photo card centred and two pills either side, a brown tab
hanging under it into the cream, the tagline, three brown service cards, the studio block with
a hairline rule at the right, the four-item strip, a 2 × 2 project grid with the caption bar
under each image, three contact rows, dark brown footer.

Phone: the same pieces stacked. Cream nav row, hero image, three tiles, three service cards,
studio block, the four-item strip as a 2 × 2 card grid, projects one per row, contact rows,
dark brown footer.

## Deploying

Any static host: drag the folder into Netlify Drop or Cloudflare Pages, or commit it to a
GitHub Pages branch. There is nothing to compile.
