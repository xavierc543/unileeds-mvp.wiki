# UniLeeds Timetable & Campus Finder

A lightweight web app for University of Leeds students to check weekly classes and view campus buildings, designed to load fast on older phones and slow connections.

- **Stack:** Kotlin, Ktor, Amper, Pebble, Bulma CSS, CSV
- **Sprint Goal:** Build a working timetable from local CSV files with day, search, and type filters, plus session detail pages and placeholder links for future campus map features.

## Team Roles

### Xavier Cunningham
- Set up the GitHub repo, Wiki, and project diagrams.
- Built the initial Ktor, Pebble, and Bulma app setup (`main.kt`, `Pebble.kt`, `base.html`).
- Built the `ClassSession` model, CSV reader, and day/time sorting (`timetable.kt`).
- Built the main timetable page with day, search, and type filters, building image matching, and blank-room checks (`Routing.kt`, `pebble-index.html`).
- Updated `detail.html` for timetable sessions, added venue photos, and wrote parser/main-page tests (`ServerTest.kt`).

### Karim
- Built the detail route and route tests (`DetailRoutes.kt`, `DetailRoutesTest.kt`).
- Styled the responsive navbar and added local campus building images.
- Created the paper/Figma wireframes and colour/font choices on the Wiki.

### Ahmad
- Created `timetable.csv` and `buildings.csv` plus dataset validation tests (`BuildingsDataTest.kt`).
- Built custom 404/error pages and validation/edge-case tests (`StatusPages.kt`, `error.html`, `StatusPagesTest.kt`).
- Managed the GitHub Kanban board and wrote user stories, acceptance criteria, and MoSCoW estimates.