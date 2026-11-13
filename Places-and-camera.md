# Places, camera details and search

## Place and map pin

Put a pin on a photograph from its page: click the map, or search for a place to move it. A pin you set is never overwritten when the file is read again.

- **Show publicly as: Exact, Suburb or City.** You always see the exact pin. Share links and portfolios only receive the place as precisely as you chose here.
- **Where the map comes from.** Tiles and place search come from OpenStreetMap, through your server, and only when you open a map, so your browser never contacts it. The server sends an identifying User-Agent, as their usage policy asks, and searches are limited to one a second.
- Photoshoots keep a place name only, with no pin.
- Not tested against the real service from CI.

## Camera details

On a photograph's page: camera, lens, ISO, aperture, shutter speed, focal length, and film or digital (with a film stock, offered from the ones already in your library).

- They are read from the file where it has them. They are optional: nothing is ever required, and none of it fills the To do list.
- Anything you type is kept when the file is read again. A blank clears it.
- **Defaults** for a film camera and stock: set your own under *Settings, Your library, Camera & XMP* (for new photographs), or per photoshoot, which wins and reaches photographs already in it. A default only fills a blank, never replaces what the file says or you typed.
- The camera, lens, film or digital, film stock and the field of view (wide angle up to 35mm, regular up to 70mm, telephoto beyond) become tags, so they can be searched and used in compositions ("Sunsets on Kodak Gold"). A tag you remove is not put back unless its detail changes. These tags do not count as tagged for the To do list. The AI is also asked to suggest wide angle, regular or telephoto.

## Search

Press ⌘K (or Ctrl K). Search understands cameras, lenses, film stocks, apertures, shutter speeds, ISO, places and file names: `xt5` finds an X-T5, `dscf41` finds `DSCF4182.RAF`.

## Dates and seasons

Photographs get an editable date and a season for your hemisphere (*Settings, Your library, Profile*). Photoshoot dates can be changed and propagated to their photos without modifying the originals.

Location-aware searches such as **birds at Melbourne** combine a subject/tag term with the place. Shared named locations and nearby unnamed GPS positions can also produce [composition ideas](Composition-ideas).
