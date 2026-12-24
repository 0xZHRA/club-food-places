# club-food-places

Places to order event food from, with how to get the invoice.

The site has no build step: `index.html` (the app), `data.json` (the list), `map.json` (the map background) and `img/` (the pictures). The interface and the data are in Arabic. To run it locally, start `python3 -m http.server` in this folder and open http://localhost:8000.

## The list

Each entry in `data.json` is one place:

| Field | Meaning |
| --- | --- |
| `id`, `n`, `e`, `t` | Id, Arabic name, English name if known, type (حلويات، مخبوزات، مطاعم، مقاهي، عصائر، تمور ومكسرات، متاجر) |
| `c` | Food categories shown on HungerStation |
| `r` | Ways to order, one entry each |
| `r[].v` | `ninja`, `hs` (HungerStation) or `direct` |
| `r[].i` | Invoice: `yes`, `call` (if you ask), `ask` (not confirmed), `no` |
| `r[].m`, `c` | Note, and the city the company is based in when it is not local |
| `r[].h`, `k`, `a` | HungerStation restaurant number, `1` if it is listed for KFUPM, otherwise the area it is listed for |
| `r[].t`, `w`, `s`, `g`, `d` | Phone, WhatsApp, website, coordinates, distance from campus in km |
| `p` | Products on Ninja: name `n`, size `z`, product number `u`, kind `k` |
| `l`, `o` | Number of the logo and of the cover photo in the picture sheets |
| `p[].m` | Number of the product photo in the picture sheets |

Keep `i` at `ask` until someone has confirmed the invoice with the shop or received one.

## Pictures

Pictures are packed into sheets in `img/`: `p*.webp` has product photos (6 by 6 tiles), `l*.webp` logos (8 by 8) and `c*.webp` cover photos (4 across, 7 down). Tiles count from 0, left to right, then down, and continue into the next sheet. A place or product without a picture shows an icon for its type.

The pictures are the ones Ninja and HungerStation show for each item. They belong to those shops, so check with them before using the pictures anywhere else.

## Editing in the app

Changing invoice answers, notes and places inside the app needs the shared database that the Claude version of the page has. Hosted anywhere else, the page is read-only and changes are made in `data.json`.

## Sources

Ninja products (ananinja.com) and HungerStation listings were read from their public pages on 24 December 2026. Locations of HungerStation places come from HungerStation, a few company phone numbers from Google Maps, and most other phone numbers and locations from [Overture Maps](https://docs.overturemaps.org/attribution/) and have not been checked. The map background is drawn from OpenStreetMap data, © OpenStreetMap contributors.
