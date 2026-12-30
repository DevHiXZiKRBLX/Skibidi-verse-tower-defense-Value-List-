PET FARMS VALUE LIST — PROJECT

CONTENTS
- index.html: site UI, pet value list, and trade calculator
- config/site.js: site name, logo URL, currency name, tagline, and default appearance
- config/units.js: all pet entries and their values
- config/items.js: item entries (currently empty)
- assets/units/: the 11 pet images supplied for Pet Farms
- assets/items/: folder for item images (see assets/items/README.txt)
- assets/placeholder.svg: fallback pet/item/logo image
- assets/discord.png: Discord icon used in the floating button
- CREDITSTROLL.webp: creator avatar shown on the Credits page

EDITING THE SITE
- Change branding, the logo URL, currency name, tagline, or default theme in config/site.js.
- Add/rename pets and update values in config/units.js.
- Add items in config/items.js.
- The site loads these JavaScript config files directly, so it can still be opened by double-clicking index.html (no local web server required).

UNIT FIELDS
- name: exact in-game display name.
- img: image path relative to index.html. Put your images in assets/units/.
- rarity: displayed rarity text.
- base: Normal value in Gems (the site displays it at 1,000x).
- valueNote: keep as "O/C" while the Normal value is open/being calculated; remove it when entering a number.
- signedValue: Signed value in Gems (the site displays it at 1,000x).
- signedValueNote: keep as "O/C" while the Signed value is open/being calculated; remove it when entering a number.
- demand: number or "N/A".
- stability: "Rising", "Stable", "Falling", or "Unrated".

ITEM FIELDS
- name, img, rarity, base, valueNote, demand, stability.
- Put item pictures in assets/items/.
- Items do not use the Normal/Signed selector.

THEMES
- Classic: original animated purple/blue/green gradient brightness with glass surfaces.
- Midnight: darkened shared animated gradient.
- Slate: slightly darkened shared animated gradient.
- Light: brightened shared animated gradient.

DISPLAY SCALE
- All numeric unit/item values, value notes, picker values, and trade totals are displayed at 1,000x.
- Keep entering the original source values in config/units.js and config/items.js; the display and trade calculator apply the multiplier automatically.
