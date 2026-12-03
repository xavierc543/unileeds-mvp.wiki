# Paper wireframes and peer walkthrough

## Screens sketched (paper, before any code)
1. Home / find a place (search box, type filter, list of results)
2. Place detail (`/item/{id}`): breadcrumb, image, type tag, details, Back button
3. Place not found
4. Mobile menu open (burger turns into X)
5. Timetable (placeholder, "Coming soon")

### The paper sketches (photos)
![Sketches 1 and 2: Home / find a place, and Place detail](https://raw.githubusercontent.com/xavierc543/unileeds-mvp/fbb8cc745396db05919a9e2c72b4c67cfa55ac42/docs/sketches/sketch-1-home-and-2-detail.jpg)

![Sketches 3 and 4: Place not found, and Mobile menu open](https://raw.githubusercontent.com/xavierc543/unileeds-mvp/fbb8cc745396db05919a9e2c72b4c67cfa55ac42/docs/sketches/sketch-3-not-found-and-4-menu.jpg)

![Sketch 5: Timetable placeholder](https://raw.githubusercontent.com/xavierc543/unileeds-mvp/fbb8cc745396db05919a9e2c72b4c67cfa55ac42/docs/sketches/sketch-5-timetable.jpg)

The sketch of screen 3 is the version before the peer test (only a Back button). The updated version is in the Figma frame.

Digital wireframes (Figma, view only): https://www.figma.com/design/0tmlf3hQgwosAd74XheG0q/UniLeeds-wireframes--Teammate-1-

The Figma screens follow the Bulma components used in the code (dark navbar with burger, buttons, tags, breadcrumb, boxes) and the colour palette on the Teammate 1 Design Tokens page.

## Peer walkthrough (paper prototype)
- Peer: a friend (classmate)
- Date: 3 December 2026
- Method: I played the app by swapping the paper sketches as my peer pointed at what they would tap. I timed each step and wrote down what they did and said.

| Task | What the peer did | Time | Problem or comment |
|---|---|---|---|
| Find a library and read about it | Went to the search box, typed the library name, opened it and read the details | 3s to find search, 5s to type, 10s reading | None. The flow was clear without help. |
| Search with a misspelled building name | Typed the name wrongly, hesitated on the not-found screen, then opened the menu, chose Find a place and typed it correctly | 7s before acting | The screen only said "Place not found". It gave no reason and no way to retry, so they did not use the Back button. |
| Get to the timetable from the menu | Opened the menu and tapped Timetable | 2s | None. The menu was easy to understand. |

## Summary of feedback
- **What worked:** the main search-and-read flow and the burger menu needed no explanation.
- **What confused them:** the "Place not found" screen did not say what to do next.
- **Change made after the test:** the not-found screen now has the line "Check the spelling and try again" and a "Find a place" button next to Back. This is built in the real page (commit "Not-found page: add spelling hint and Find a place button (from peer test)", with a matching Ktor test) and is shown in the Figma wireframe, frame 3.

## Limits of this test
One participant, paper prototype only. The 7 second hesitation is a single observation, so I treated it as a prompt to improve the screen, not as proof of a general problem.
