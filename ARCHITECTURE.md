# Architecture map

Static HTML, CSS and JavaScript. There is no build step and no shared templates: every page carries its own copy of the header and footer.

## Modules

| Where | Responsible for |
|---|---|
| `*.html` (root) | One file per page. The `<body>` class picks the page's color (`page-*`) or theme (`theme-*`). |
| `css/styles.css` | Brand tokens, mesh background, header, buttons, forms, footer, and the `u-*` page components. Loads first. |
| `css/proposal.css` | Login and portal theme (`theme-secure`), sign-up wizard, channels, shift cards. Loads second. |
| `js/site.js` | Menus, home photo cycle, film player, accordions, header height and scroll state. |
| `js/rail.js` | Card rows that pin and scroll sideways on wide screens. |
| `js/proposal.js` | Prototype forms and portal actions. Nothing is sent to a server. |
| `images/brand/`, `fonts/` | Client brand files the site serves. The rest of the brand kit stays out of git. |
| `scripts/` | One-off page edits and a check that page content hasn't changed. |

## Main flows

- **Color:** `--prysm-*` tokens → `--page-hue` set by the body class → mesh, washes and glows.
- **Theme:** base component rule → `theme-secure` or `theme-kyr` override.
- **Header height:** `site.js` measures it → `--header-h` → hero height, anchor offsets, pinned rows.
- **Logo:** `<picture>` in each header → three symbols below 768px, full horizontal logo above. The linked elephants (`.footer-mark`) open every footer.
- **Share preview:** Open Graph / Twitter tags in each public page's `<head>` → `images/brand/square-logo-background.png` by absolute URL. Portal pages (`noindex`) have none.
- **Forms:** submit → `proposal.js` → empty required fields get `aria-invalid` (red border) → status message read out by screen readers → a preview of the data.

## Key decisions

- Brand Kit v3.0 supplies the colors and fonts; the mesh and glass look is kept in those colors.
- Each page leads with one hue, because yellow over magenta blends into the retired coral.
- The header is always light (dark on login and portal pages) so the logo stays readable.
- Phones show the symbols alone until the client supplies a small logo.
- The elephants sit in the footer, not the header: the guide says they need room (hero, footer or banner).
- Share tags point at `https://prysm-rho.vercel.app` (preview) until launch; then find-and-replace it with `https://prysm.us`, since static HTML can't switch hosts.
- Lotus art is used once (small lotus, Our Story opening card), as supplied: the guide allows one supporting motif at a time, smaller than the elephants.
- The home hero h1 is the organization's name in Averia, never a typed "PrYSM": the logo is artwork, and the guide forbids retyping it.
- Home hero photos show as frosted white silhouettes (one CSS filter on `.hero-image`) until photos without the baked-in orange tint arrive: no new files, and removing the filter restores them.
