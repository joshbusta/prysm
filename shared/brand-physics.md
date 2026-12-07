# PrYSM brand on the web

How the site applies PrYSM Brand Kit v3.0 (October 2, 2026). The kit itself stays with PrYSM and is not in this repo; ask them for it. Colors and sizes live as `--prysm-*` tokens at the top of [css/styles.css](../css/styles.css). Open [brand.html](../brand.html) to see them in use.

## Colors

| Token | Value | Use |
|---|---|---|
| `--prysm-purple-900` | `#281247` | Text, default buttons, dark panels |
| `--prysm-cream` | `#FFF8E8` | Page background, text on purple |
| `--prysm-yellow-500` | `#FFD600` | Buttons and links on purple, focus ring |
| `--prysm-magenta-500` | `#C4147D` | Links, Donate button |
| `--prysm-purple-100` | `#DCCEF0` | Lavender support panels, quiet text on purple |
| `--prysm-text-muted` | `#64556F` | Secondary text |
| `--prysm-border-strong` | `#8C7D99` | Form field borders |

Hover and pressed shades (`-600`, `-700`, `-950`) come from the kit. Don't mix new colors.

Avoid yellow text on cream and magenta text on purple. Both fail contrast.

Success, warning and error colors (`--prysm-success`, `--prysm-warning`, `--prysm-error` and their `-bg` pairs) are only for form messages. Always pair them with words.

## The mesh and glass look

The site keeps the gradient mesh, frosted glass and grain from the original proposal, drawn only in brand colors.

- **One color per page.** The `<body>` class sets `--page-hue`:
  - **Purple (default):** home, Our Story, Our Campaigns, Announcements, Know Your Rights, the Lao toolkit, and any page without a page class.
  - **Magenta:** `page-community`, `page-rice`, `page-ice`.
  - **Yellow:** `page-networks`, `page-oc`, `page-pass`.
- **Don't layer yellow over magenta.** Where translucent yellow overlaps magenta, they blend into the retired coral.
- **Login and portal** (`theme-secure`) are solid dark purple with no mesh. Buttons there are yellow.
- **Know Your Rights pages** (`theme-kyr`) use plain white cards with a visible border and no hover lift.

## Type

| Role | Font | Size |
|---|---|---|
| H1 | Averia Serif Libre Bold | 36–64px |
| H2 | Averia Serif Libre Bold | 30–48px |
| H3 | Averia Serif Libre Bold | 24–32px |
| Body | DM Sans Regular | 18px, line height 1.6 |
| Buttons, labels, nav | DM Sans Bold | 16px |
| Captions | DM Sans Regular | 14px |

Both fonts are served from `fonts/` with their licenses. Use sentence case and normal letter spacing; no all-caps labels. Keep reading width to about 65 characters.

Neither font covers Lao, Khmer or Thai. Text in those scripts needs a companion font and a `lang` attribute before it's published.

## Logo

- **768px and wider:** the full horizontal logo, 360px wide. The files are in `images/brand/`, purple and magenta for light headers and yellow for purple ones.
- **Phones:** the peace, heart and fist symbols only, cropped from the same artwork (`symbols-*.svg`). This is a stopgap until PrYSM supplies an official small logo.
- **Don't type "PrYSM" in a font as a logo.** The wordmark is hand-lettered artwork.
- **The linked elephants need room.** Use them in a hero, footer or banner, not the header.
- **Browser icon:** the yellow fist on purple (`favicon.*` at the site root).

## Components

- **Buttons:** solid, 4px corners, at least 44px tall.
  - `.btn` is purple with cream text.
  - `.btn-donate` is magenta with cream text.
  - On purple surfaces (home hero, donate band, login and portal), every button is yellow with purple text.
- **Links:** underlined magenta, darker magenta on hover, purple once visited. On purple: yellow, with lavender once visited.
- **Forms:**
  - **Labels:** bold, above the field, with "(required)" or "(optional)" beside the label.
  - **Fields:** white, with a 2px `#8C7D99` border, at least 44px tall.
  - **Errors:** empty required fields get a red border and `aria-invalid`, and the message above the form says what to fix.
- **Focus:** a 3px yellow outline with a purple inner ring, on every link, button and field.
- **States:** never show a state by fading alone. Muted channels and full shifts use a dashed border and their own words ("Muted", "Full").

## Motion

Subtle fades and gradient shifts. No bounce and no scale-up on hover. With reduced motion turned on, the home photo cycle stops and section fades are skipped.

## People in the brand

Photographs are the focus; color and glass are the light around them. Don't place tints or patterns over faces.

## Waiting on PrYSM

- An official small logo for phone headers.
- A working `favicon.ico`. The one in the kit is empty, so the site uses one rebuilt from the kit's PNGs.
- Home page headline, now that the typed "PrYSM" heading has to go.
- Which languages the site publishes in.
- Whether and where to use the lotus artwork.
- Untinted hero photos (the current ones have an orange cast in the image files).
