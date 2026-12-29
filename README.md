# Digital Exhibits Index

The landing page for Texas A&M University Libraries' online exhibits at `exhibits.library.tamu.edu`. It is a single static page with one card per exhibit, styled with [Aggie UX](https://aux.tamu.edu/) (AUX) to match our Canopy exhibits.

There is no build step and nothing to install.

## Preview locally

```bash
python3 -m http.server 8765 --bind 127.0.0.1
```

Then open <http://127.0.0.1:8765/>. Exhibit links won't work locally, because they point to paths that exist only on the live site.

## Add an exhibit

In `index.html`, find `<ul class="exhibits__grid">` and add a block like this one. Cards appear in the order they are listed.

```html
<li>
  <a class="card" href="/exhibit-path/">
    <img src="https://example.org/iiif/2/IMAGE_ID/full/!800,800/0/default.jpg" alt="" loading="lazy">
    <div class="card__body">
      <h3 class="card__title">Exhibit Title</h3>
      <p class="card__description">One to three sentences about the exhibit.</p>
    </div>
  </a>
</li>
```

- **Link:** use the path on `exhibits.library.tamu.edu`, starting with `/`.
- **Image:** a IIIF image URL or a file in `assets/`. It is cropped to 4:3, so landscape images work best. Leave `alt` empty, since the title already names the link.
- **Description:** keep it short. Cards in a row share a height, so one long description leaves gaps in the others.
- **Label (optional):** add `<p class="card__meta">Interactive Map</p>` inside `card__body` to show the type of exhibit.
- **Special characters:** write `&` as `&amp;`.

If there's no image, replace the `<img>` with `<div class="card__placeholder" aria-hidden="true">150</div>`, using a few characters of your own as the text.

The filter box searches all the text on each card and needs no changes when you add one. It is hidden when there is only one exhibit.

To change the featured exhibit at the top of the page, edit the link, image and caption in `<a class="hero__feature">`.

## Files

| Path | Purpose |
| --- | --- |
| `index.html` | All page content, plus the filter and mobile menu script |
| `assets/exhibits.css` | Styles for the hero, cards, filter and footer. Make style changes here. |
| `assets/aux-chrome.css` | Generated AUX styles for the header. Don't edit by hand. |
| `assets/icons/` | Local copies of AUX icons |
| `assets/askus_white.png`, `assets/favicon.ico` | Footer and browser tab images |

## Publish

Upload `index.html` and the whole `assets/` folder to the root of `exhibits.library.tamu.edu`. The exhibit links are root-relative, so they only work when the page is served from that domain.

## Maintenance notes

- **AUX icons are stored locally.** `aux.tamu.edu` blocks other sites from loading its icon files. The header icons are inlined in `index.html`, and the rest are in `assets/icons/`. If you regenerate `aux-chrome.css`, point its icon `url()`s back to `icons/`.
- **External dependencies:** `aux.js` 2.1.1 (header dropdowns and mobile menu) from `aux.tamu.edu`, Font Awesome 6.5.0 from cdnjs, Google Fonts, and the card images from their IIIF servers.
- **The header and footer are copies.** They were adapted from the Canopy exhibits, so changes made there need to be made here too.
