# QR மெனு · QR Menu

A shop's menu, on its own link and its own QR. One page, phone-first, Tamil by default
with English, हिन्दी, ଓଡ଼ିଆ and বাংলা. No cart, no order, no payment — a menu, plus a
plain Call / WhatsApp button to the shop's own number.

- Landing page (price, demo shops): `/`
- A shop's menu: `/?shop=<slug>`  (e.g. `/?shop=velpaari`)
- A shop's menu already opened in a language: `/?shop=<slug>&lang=hi` (`ta`, `en`, `hi`, `or`, `bn`)

## The one price

`PRODUCT.price` near the top of `index.html`. It is the only place the price is written.
Change `399` there and the landing page shows the new amount.

## Where the menu lives

A Google Sheet on onlyfaryou@gmail.com: **QR Menu — shops and items**
https://docs.google.com/spreadsheets/d/1_6V58tu2HOG9kVkpjmMAo0Krv03uxzJeVM53CSGsfp0/edit

It is shared "anyone with the link — viewer" so the page can read it. Menu data is public
by nature (it is what customers scan to see). Only edit it from the account that owns it.

| Tab | What it holds |
| --- | --- |
| `shops` | one row per shop: `slug`, `name_ta`, `name_en`, `tagline_ta`, `tagline_en`, `address_ta`, `address_en`, `hours_ta`, `hours_en`, `phone`, `whatsapp`, `theme` (accent colour, `#RRGGBB`), `active` (`yes`/`no`), `demo` (`yes`/`no`) |
| `categories` | `shop`, `key`, `name_ta`, `name_en`, `name_hi`, `name_or`, `name_bn`, `sort` |
| `items` | `shop`, `category` (a category `key`), `item_ta`, `item_en`, `item_hi`, `item_or`, `item_bn`, `price`, `available` (`yes`/`no`), `note_ta`, `note_en`, `sort` |
| `settings` | `product_name_ta`, `product_name_en`, `contact_whatsapp`, `contact_name` |

### Change a price
Edit the `price` cell for that item in `items`. The page picks it up on the next load
(at most a few minutes of Google's own caching).

### Add a shop
1. `shops`: new row with a short `slug` (lowercase letters, no spaces — it becomes the link).
2. `categories`: that shop's categories, with a `key` each and a `sort` order.
3. `items`: its items, each pointing at a category `key`.
4. Share the shop's link `.../?shop=<slug>` and print its QR.

### Which shops appear on the home page
Only shops with `demo` = `yes` are listed on the home page, so a client's shop is never advertised
there. If no shop is marked `demo`, the home page lists every active shop.

### Hide an item or a shop
Set `available` / `active` to `no`. Nothing is deleted.

## Notes

- Missing translations fall back: the reader's language → English (for the four Indian
  languages) → Tamil. A shop with only Tamil and English still works; the language chips
  appear only for languages that have item names.
- The page keeps the last good copy of the menu in the phone's own storage, so a weak
  connection still shows the menu.
- No secrets in this page: it only reads a public sheet. There is no login and nothing to
  write back from the browser.
