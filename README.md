# club-food-places

Places to order event food from, with how to get the invoice.

The site is two files with no build step: `index.html` (the app) and `data.json` (the list). To run it locally, start `python3 -m http.server` in this folder and open http://localhost:8000.

## The list

Each entry in `data.json` is one place:

| Field | Meaning |
| --- | --- |
| `id`, `n`, `ar`, `t` | Id, name, Arabic name, type (Sweets, Bakery, Meals, Drinks, Snacks) |
| `r` | Ways to order, one entry each |
| `r[].v` | `ninja`, `hs` (HungerStation) or `direct` |
| `r[].i` | Invoice: `yes`, `call` (if you ask), `ask` (not confirmed), `no` |
| `r[].m` | Note about the invoice |
| `r[].u`, `k`, `a` | HungerStation page, `1` if it is listed for KFUPM, otherwise the area it is listed for |
| `r[].t`, `w`, `s`, `g`, `d` | Phone, WhatsApp, website, coordinates, distance from campus in km |
| `p` | Products on Ninja: name `n`, size `z`, page `u`, kind `k` |

Keep `i` at `ask` until someone has confirmed the invoice with the shop or received one.

## Editing in the app

Changing invoice answers, notes and places inside the app needs the shared database that the Claude version of the page has. Hosted anywhere else, the page is read-only and changes are made in `data.json`.

## Sources

Ninja products (ananinja.com) and HungerStation listings were read from their public pages on 24 December 2026. Most phone numbers and locations come from [Overture Maps](https://docs.overturemaps.org/attribution/) and have not been checked.
