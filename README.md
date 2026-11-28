# kollektivkrogen-jamforelse

A Swedish page comparing Kollektivkrogen's current website, <https://www.kollektivkrogen.se>, with its static rebuild at <https://kollektivkrogen-menu.vercel.app/>: first-screen screenshots of the home page and the menu at phone and desktop widths, and Lighthouse measurements of both. Live at <https://hugoforte.github.io/kollektivkrogen-jamforelse/>.

- `index.html`: the page. No build step and no scripts.
- `bilder/`: the screenshots, at 390 px (2x, with a phone's user agent, so Wix serves its mobile site) and 1440 px.
- `robots.txt`: disallows every crawler. The page also carries `<meta name="robots" content="noindex, nofollow">`.

The numbers are Lighthouse 12.8.2 medians of three runs per page, measured on 2026-11-28; the page's small print gives the settings. Changing a number means measuring again the same way.
