# HARDLINE website

This repository is the whole website, and it is the live copy of
https://hardlinecleaning.co.uk. GitHub Pages publishes whatever is on the `main`
branch, usually within a minute of a commit.

## Pages
- index.html — home page
- quote.html — quote request page
- services/*.html — six service pages
- style.css — colours, fonts, spacing (one file for the whole site)
- work-floor.jpg, signature.png — images used on the pages
- robots.txt, sitemap.xml — for search engines, leave alone
- CNAME — the domain name the site answers on, leave alone

## Changing wording from your phone
1. Open the file you want (usually index.html).
2. Tap the pencil / Edit button.
3. Only change the words between `>` and `<`, e.g.
   `<h2>What we do</h2>` → `<h2>What we do in Southport</h2>`.
4. Commit the change to `main`. Pages publishes it about a minute later.

## Adding a new page
Copy an existing page in services/, rename it, change the words, then add its
address to sitemap.xml and link to it from index.html.

## Do not change
- Anything inside `<style>` or in style.css unless you mean to change how it looks.
- The footer block (phone, domain, email) exists on every page — change it on all
  pages or none.
- CNAME. It tells GitHub which domain to answer on.

## Hosting
GitHub Pages, free, no server, no database. If the domain ever changes, the
records are set at 123 Reg, not here.
