# HARDLINE Cleaning & Maintenance website

This repository is the whole website. You own it. Nothing here depends on anyone else.

## Where the site is

- Live site: https://hardlinecleaning.co.uk (domain stays at 123 Reg)
- Test copy hosted by GitHub Pages: https://123prancans-prog.github.io/Hardline-website/

## Editing

**Editor (recommended):** open `admin/` on the site (for example
https://hardlinecleaning.co.uk/admin/) and log in with your Decap Turbo account.
Everything you can change there is plain text: headings, paragraphs, the "What's
included" lists, the recent work photo, the areas we cover, the service cards.

**Without the editor:** tap any file in GitHub, press the pencil, change the words,
commit. GitHub Pages rebuilds in about a minute.

## How the files fit together

| File | What it is |
|---|---|
| `index.html` | Home page. Text lives in the block at the top between the `---` lines. |
| `quote.html` | Quote page. Same idea. |
| `services/*.html` | One file per service page, same front-matter block. |
| `_data/services.yml` | The service cards used on the home page and service pages. |
| `_layouts/` | Page structure (header, footer, hero). Rarely needs changing. |
| `_includes/` | Header, footer and icon snippets. |
| `style.css` | All the styling and colours. |
| `uploads/` | Images added through the editor. |
| `work-floor.jpg`, `signature.png` | Existing images. |
| `sitemap.xml`, `robots.txt` | Search engine files. Leave alone unless you know why. |

## Adding a new page

1. In the editor, open **Service pages** and press **New Service page**.
2. Fill in the heading and text. The file name becomes the web address
   (`services/your-name.html`).
3. To show it as a card on the home page too, add it to **Site settings → Service cards**
   with the same file name in `key`.
4. Add the new address to `sitemap.xml` so Google finds it.

## Turning on the real domain

GitHub Pages needs these records at 123 Reg, and only after the test link has been
checked:

```
A     @      185.199.108.153
A     @      185.199.109.153
A     @      185.199.110.153
A     @      185.199.111.153
CNAME www    123prancans-prog.github.io
```

Then add a file called `CNAME` at the top of the repo containing one line:
`hardlinecleaning.co.uk`

## Business details used across the site

- Phone: 07477 787229
- Email: info@hardlinecleaning.co.uk
- Instagram: @hardline_cleaning
- Waste carrier registration: CBDL675289 (lower tier)
