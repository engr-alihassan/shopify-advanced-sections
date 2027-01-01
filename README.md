# Shopify Advanced Sections — Paid App Features, Free

Advanced Online Store 2.0 sections that replace features stores usually
pay monthly app subscriptions for. Copy a section into your theme, add it
in the theme editor, edit everything with schema settings — no app, no
monthly fee, no extra app scripts slowing the store.

Every section here is:

- **Responsive** — desktop and mobile layouts, tested breakpoints at 749px
- **Editable** — schema settings and blocks, presets included
- **Accessible** — keyboard support, aria labels, reduced-motion respect
- **Dependency-free** — vanilla JavaScript, no jQuery, no external requests
- **Cart-safe** — real Shopify Ajax Cart API (`/cart/add.js`, `/cart/change.js`, `/cart.js`)

Screenshots below are from my test store, desktop and mobile.

---

## 1. Bundle builder — `sections/bundle-builder.liquid`

![Bundle builder preview](docs/screenshots/bundle-builder.png)

Customer ticks products, sees running total and saving, adds everything
in **one** cart request. Minimum items, pre-selected items and accent
colour are theme-editor settings. Create the actual discount as an
automatic discount in Shopify admin.

## 2. Cart drawer + upsell — `sections/cart-drawer-upsell.liquid`

![Cart drawer preview](docs/screenshots/cart-drawer-upsell.png)

Slide-in cart with free-shipping progress bar, quantity controls and
one-click upsell products. State always re-reads from `/cart.js`, so it
never drifts from the real cart. Open it with any
`data-open-cart` button, close with overlay, ✕ or Escape.

## 3. Mega menu — `sections/mega-menu.liquid`

![Mega menu preview](docs/screenshots/mega-menu.png)

Full-width dropdown columns from your existing menus, optional promo
image, hover on desktop, tap accordion on mobile, Escape to close.

## 4. Quick view modal — `sections/quick-view.liquid`

![Quick view preview](docs/screenshots/quick-view.png)

Add `data-quick-view="product-handle"` to any collection-card button.
Product loads from `/products/{handle}.js`, variants selectable,
sold-out variants disabled, add-to-cart without leaving the page.

## 5. Shoppable video — `sections/shoppable-video.liquid`

![Shoppable video preview](docs/screenshots/shoppable-video.png)

UGC-style vertical video cards with tagged product chips. Videos play
muted only while on screen and pause off-screen, so the page stays fast.
Mobile becomes a swipeable snap row.

## 6. Product personalization — `sections/product-personalization.liquid`

![Personalization preview](docs/screenshots/product-personalization.png)

Live text preview on the product image, font style choices, character
limit — and the text is saved as a **line item property**, so it shows
in cart, checkout and the order admin for fulfilment.

## 7. Countdown + stock bar — `sections/countdown-stock-bar.liquid`

![Countdown preview](docs/screenshots/countdown-stock-bar.png)

Fixed-date or evergreen per-session timer, plus a stock bar reading
real variant inventory. No fake numbers.

## 8. Before / after slider — `sections/before-after-slider.liquid`

![Before after preview](docs/screenshots/before-after-slider.png)

Drag, touch and keyboard comparison slider. The accessible range input
is the real control; clip-path reveals the after image.

---

## Install

1. Copy the `.liquid` file(s) you want into your theme's `sections/` folder
   (Online Store → Themes → Edit code), or upload via Shopify CLI / GitHub theme integration.
2. In the theme editor, **Add section** and pick the section — every one
   ships with a preset.
3. Set products, menus, images, colours and text in the settings panel.
4. Quick view: add `data-quick-view="{{ product.handle }}"` to a button
   on your product card snippet.
5. Cart drawer: add `data-open-cart` to your header cart button.
6. Personalization: if the section sits outside the product form, set the
   **Product form ID** setting to your theme's product form id.

## Notes for developers

- Schema JSON in every section is validated; settings use native types
  (`product`, `link_list`, `image_picker`, `video`, `color`, `range`).
- Styles are scoped with `section.id`, so multiple copies on one page
  do not clash. Scripts guard against double-initialisation, which
  matters when the theme editor re-renders sections.
- Money is formatted from cents with the cart currency; server-rendered
  prices use Shopify's `money` filter so Markets formatting stays right.
I use these in client stores and keep improving them as I go. If you
spot a bug or want a variation, open an issue.

— Ali Hassan, Shopify & e-commerce developer since 2018.
[LinkedIn](https://www.linkedin.com/in/ali-hassan-shopify-developer/)
## 9. Sticky add to cart - `sections/sticky-add-to-cart.liquid`

A fixed buy bar for long product pages. It appears after the shopper scrolls
past the main buy button and keeps the price, variant picker, optional
quantity and add-to-cart button one tap away. Top or bottom position,
scroll distance, colours and mobile-only mode are theme-editor settings.
Adds to cart with the Ajax Cart API and falls back to a normal form post if
that request fails, so the sale is never lost.






## 10. Recently viewed — `sections/recently-viewed.liquid`

Products the visitor has looked at, newest first, with no app and no
tracking service — the history lives in the visitor's own browser
(localStorage) and never leaves the device. Add the section to the
product template so it records each product viewed, then add it to the
homepage, collection or cart template to show the row. The product
being viewed is left out of its own row, sold-out items get a badge,
compare-at prices show struck through, and the section stays hidden
until there is history to show. Heading, number of products, desktop
columns, image shape, price display and an optional "Clear history"
button are theme-editor settings.


## 11. Wishlist — `sections/wishlist.liquid`

A wishlist with no app and no customer account. Add a heart button anywhere with `data-wishlist-toggle="{{ product.handle }}"`; saved handles live in the visitor's browser (localStorage) and this section renders them as a product grid with prices, compare-at strikethrough, sold-out label, remove buttons and an optional clear-all. Handles for deleted products clean themselves up. Heading, empty-state text/link, desktop columns, image ratio, accent colour and padding are theme-editor settings.

## 12. Size guide — `sections/size-guide.liquid`

A size-chart modal for product templates, replacing the usual size-guide app. Rows are theme-editor blocks, so measurements are edited without touching code. Values are entered in centimetres and the built-in cm/inch toggle converts them in the browser; size labels (S, M, L) stay as written. Closes on the button, the overlay, or Escape, and returns focus to the button that opened it.


## 13. FAQ accordion — `sections/faq-accordion.liquid`

Searchable FAQ with questions as theme-editor blocks and rich-text answers. Optional live search filter, open-first and close-others settings, accessible toggle buttons. Replaces a paid FAQ app.


## 14. Free shipping bar — `sections/free-shipping-bar.liquid`

A standalone free-shipping progress bar you can drop on the cart page, a drawer host page or an announcement area. It shows how close the cart total is to your free-shipping threshold, how much is left to spend, and a success message once the threshold is reached. Threshold (default 75, in your store currency), empty-cart, progress and success messages — the progress message uses `[amount]` for the remaining amount — plus background, text, track and fill colours are theme-editor settings. The bar is server-rendered from the real cart first, then re-reads `/cart.js` whenever the cart changes (`cart:updated` / `cart:refresh` events), so it updates without a page reload and never drifts from the real cart total. The track is a proper `progressbar` with `aria-valuenow`, and the message is announced politely to screen readers.


## 15. Back in stock notify — `sections/back-in-stock-notify.liquid`

An email capture form shown when the selected variant is sold out, so shoppers can ask to be notified instead of leaving. It uses Shopify's built-in contact form — no app needed — and includes the product and variant in the message body, so each request arrives with exactly what the shopper wants. Enabled on product templates.

Settings: product, heading, text, email placeholder, button label, success message, always show (show even when in stock), and color scheme are theme-editor settings.


## 16. Recently viewed products — `sections/recently-viewed-products.liquid`

A lightweight recently-viewed row for product, homepage and collection templates. It records viewed products in the visitor's own browser (localStorage), excludes the product currently being viewed, and renders the rest as cards with image, title and price. Heading, maximum products to show, and top/bottom padding are theme-editor settings. The section stays hidden until there is history to show, so first-time visitors never see an empty block.
