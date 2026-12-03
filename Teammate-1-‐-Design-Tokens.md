# Design tokens

## Colour palette (Coolors)
Coolors palette: https://coolors.co/f7f5f0-14110f-00594f-f2a900

| Role | Hex | Used for |
|---|---|---|
| Off-white | `#F7F5F0` | Page background |
| Near-black | `#14110F` | Text, navbar, footer |
| Accent 1 (deep green) | `#00594F` | Active nav item, place-type tags, links |
| Accent 2 (amber) | `#F2A900` | Buttons, focus outlines, footer links |

### Why these colours
- Off-white and near-black give very high contrast for reading timetables and details on a phone outdoors.
- The two accents are used for different jobs so they are never confused: green means "where you are or what this is", amber means "do something".
- Colour is never the only signal. Active links are also highlighted by a filled background, and every icon has a text label beside it.

### Contrast checks (WCAG AA needs at least 4.5:1 for normal text)
| Pair | Ratio |
|---|---|
| Near-black text on off-white | 17.3:1 |
| Off-white text on near-black (navbar) | 17.3:1 |
| White text on accent 1 | 8.3:1 |
| Near-black text on accent 2 (buttons) | 9.4:1 |
| Accent 1 links on off-white | 7.6:1 |

If you change a hex code, recheck these.

## Fonts (Google Fonts)
- **Inter**, weights 400, 600 and 700, for all text. It is designed for screens and stays clear at small sizes on a phone.

## Icons (Google Icons)
- **Material Symbols Outlined**: school (logo), location_on (where), schedule (opening hours).
- Icons are decorative (`aria-hidden`) and always sit next to a text label.

## Images
All images are stored locally in `resources/static/images/`. Nothing is hotlinked.

| File | What it shows | Source and licence |
|---|---|---|
| `placeholder.svg` | Generic building icon, used when a record has no image | Drawn for this project |
| `edward-boyle-library.jpg` | Edward Boyle Library exterior | Photo by Mtaylor848, Wikimedia Commons, CC BY-SA 4.0. [Source](https://commons.wikimedia.org/wiki/File:Edward_Boyle_Library,_University_of_Leeds_(14th_November_2018)_001.jpg). Resized to 1920 px wide. |
| `parkinson-building.jpg` | Parkinson Building exterior | Photo by Chemical Engineer, Wikimedia Commons, CC BY-SA 4.0. [Source](https://commons.wikimedia.org/wiki/File:Parkinson_Leeds_Uni_3_27_August_2017.jpg). Resized to 1920 px wide. |

## Responsive layout
- Built with Bulma 1.0.4. Navbar collapses to a burger menu on narrow screens, and the detail page stacks the image above the text.
- Designed mobile-first for a 375 px wide phone screen.

## Figma
Digital wireframe flow (view only): https://www.figma.com/design/0tmlf3hQgwosAd74XheG0q/UniLeeds-wireframes--Teammate-1-

The Figma screens use the same Bulma components as the code: dark navbar with burger, buttons, tags, breadcrumb and boxes.
