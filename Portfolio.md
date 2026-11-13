# Public portfolio

Settings, Portfolio turns one composition into a public website (your name, tagline, social links, theme toggle, masonry gallery, full-size viewer and a "My Gear" page). It is the same site that used to be built by GitHub Actions, now served by Frames, so you add photos from a photo's page (**Add to portfolio**) instead of pushing to git.

- **It is public on purpose, so it is narrow.** Only photos in the chosen composition can be reached, through a fixed set of addresses, and visitors never see places, notes, file paths or other photos.
- **What visitors get when they open a photo** is your choice: a resized copy with all camera data removed (the default), the original file (which can contain camera details and the place it was taken, so Frames warns you), or nothing extra. RAW and TIFF originals always get the resized copy.
- **Its own address.** At `/portfolio/` on this server, or give it a hostname (for example `photography.example.com`). Point a tunnel or reverse proxy at Frames and that hostname shows **only** the portfolio: every other address, including the app, share links and the API, returns "not found" on it. That is what makes it safe to expose.
- It stays public even when sign-in is required for the rest of Frames.

- **Buttons on the site.** Under Settings, Portfolio, *Buttons on the site*: up to 8 links shown in the portfolio's header, each with a short name (an emoji or up to 4 letters, used where space is tight), a full name and a link (`https://` or `mailto:`), in the order you set. A portfolio that had the old Instagram, X and Behance links gets them as buttons.
- **Original files need the server's say-so.** *The original file* is only an option when an administrator has switched on *Let portfolios offer original files* under Settings, Photo folders (off by default). Switching it off again stops every portfolio offering originals.

## Management shortcuts and manually added photos

The owner sees **Edit Portfolio** and **Edit Gear** as text links when their sign-in is available on that address; other visitors do not. A separate hostname needs the app public URL and an owner session available there. Manually added portfolio photos are managed under **Settings → Your library → Portfolio → Added by hand**. The automatic backing list is hidden from Compositions; an ordinary composition deliberately selected for the portfolio remains visible.
