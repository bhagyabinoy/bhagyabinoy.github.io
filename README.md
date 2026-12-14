# bhagyabinoy.github.io

Personal portfolio of B. Bhagya Binoy, Software Engineer (Python backends, Odoo 18/19, LLM integrations).

Live site: https://bhagyabinoy.github.io/

## What's here

- `index.html`: the whole site in one page (inline CSS and JS, no build step)
- `bhagya-portrait.webp`: the portrait in the hero (800×800, circle cut out)
- `og-image.png`, `favicon.svg`: link preview image and browser icon
- `robots.txt`, `sitemap.xml`: search engine files
- `bhagya_portfolio.html`: old address, now redirects to the home page

The site is served by GitHub Pages from the `production` branch.

## Editing the case studies

The five case studies in `#work` each have a dashed "Result to add" box, hidden for now by the `.case-big.todo { display: none; }` line in the CSS. To add a result, put the real number in that box (and delete the `<!-- TODO -->` comment above it), then remove the `todo` class from it so it shows.

Colours live in the `:root` block at the top of the `<style>`: change `--accent` (navy), `--sand-deep`, `--paper` and `--ink` to restyle the whole page. The favicon (`favicon.svg`) and the `theme-color` meta tag use the navy too.

## Contact form

The form works without a server. While `data-endpoint` on `#contact-form` is empty, Send opens the visitor's email app with the message filled in. To receive messages directly, create a form at a static form service (for example Formspree) and paste its endpoint into `data-endpoint`.

Projects shown on the site are client and company work, so their source code isn't public.
