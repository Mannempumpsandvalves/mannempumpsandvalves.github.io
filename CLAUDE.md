# Mannem Pumps and Valves website — notes for Claude

This repository is the public website of **Mannem Pumps and Valves**, Tirupati (proprietor: Mannem Prasad).
It is hosted free on **GitHub Pages** at https://mannempumpsandvalves.github.io/ from the `main` branch, root folder.

## How the site is built
- Everything is in **one file: `index.html`**. No build step, no framework, no npm. Edit the file and commit; GitHub Pages republishes in about a minute.
- `.nojekyll` stops GitHub from running Jekyll. Keep it.
- All site content lives in one JSON block near the middle of the file:
  `<script id="data" type="application/json"> … </script>`
  The page renders the header, slider, product catalogue, categories, contact details and enquiry form from this JSON.

## The data block
```
{
  "details":  { "name", "business", "address", "wa", "email", "taxid" },
  "products": [ { "name", "cat", "desc", "details", "img" }, … ],   // ~150 items
  "slides":   [ { "tag", "title", "text", "cat", "art", "img" }, … ]
}
```
- `details.wa` is the WhatsApp/phone number as digits with country code, e.g. `919154250638`.
- `details.address` may contain `\n` line breaks.
- `products[].cat` is the category; the category menu is built from the distinct values, so spell a category exactly the same on every product.
- `products[].details` uses `\n` between lines, each written as `Label: value` (e.g. `Flow: up to 240 m³/h`, `Sizes: 20–160 mm OD`, `Joint: Socket fusion`). Cards show the name and the first 2 rows; the description and remaining rows appear under **Details**, so put the most important facts first. Keep `desc` to one short sentence.
- `img` is either `""` or a path to a picture file in `images/products/` (e.g. `images/products/pert-socket.jpg`). Product pictures are kept as separate JPEG files, about 600–900 px wide, so `index.html` stays small. **Keep `index.html` under 1 MB**: the Admin "Publish changes" button reads it through the GitHub API, which stops returning file contents above 1 MB. Do not put base64 images in the data block.
- `slides[].cat` links a slide to a product category; `slides[].art` picks the built-in drawing when `img` is empty.

## Rules when editing
1. **Change content only inside the data block** unless the owner asks for a design or layout change.
2. Keep the block valid JSON. Write every `<` inside it as `<`.
3. **Do not rename `id="data"` or change its `type`.** The on-site Admin panel finds and rewrites this exact block when the owner presses "Publish changes".
4. Keep the site a single `index.html` (inline CSS/JS) plus picture files in `images/`. Do not add a build system.
5. Do not put tokens, passwords or private information in the repository. The Admin panel stores the owner's GitHub token only in his own browser.
6. Business facts (phone, GSTIN, address, prices) come from the owner. Do not invent them.

## On-site Admin panel
In admin mode every product card has **Edit** and **Delete**, and an **Add / remove products** button at the end of the products section opens a list where products can be added, edited, or selected and deleted together. Pictures chosen in the Admin panel are resized in the browser and committed to `images/products/` straight away; the data change goes live when the owner presses **Publish changes**.
The **Admin** button (top right of the site) signs in with a GitHub fine-grained token that has *Contents: Read and write* on this repository. After signing in the owner can edit details, products and slides on the page and press **Publish changes**, which commits a new `index.html` to `main`.
Because Admin and Claude both commit to `index.html`, always pull/read the latest `main` before editing.

## Custom domain (optional)
To use a bought domain such as `mannempumpsandvalves.in`, add a file named `CNAME` containing only that domain, and set the domain's DNS as GitHub Pages instructs (Settings → Pages → Custom domain).
