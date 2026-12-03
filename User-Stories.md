# User Stories, Acceptance Criteria and Prioritisation

**App:** UniLeeds Timetable & Campus Finder
**Sprint goal:** a working timetable and building lookup app running from local CSV files that works on mobile.
**Personas:** see Persona 1, Persona 2 and Persona 3 (Marcus). Stories 3, 6 and 7 come from Marcus's goals.
**Sizing scale:** XS=1, S=2, M=3, L=5, XL=8

## Summary

| # | Story | MoSCoW | Size | Points | Code owner |
|---|---|---|---|---|---|
| 1 | See my timetable and filter it by day | **Must** | M | 3 | Xavier (happy path), Ahmad (unhappy paths) |
| 2 | View building details | **Must** | M | 3 | Karim (happy path), Ahmad (unhappy paths) |
| 3 | See clashes between teaching and sport | Should | L | 5 | |
| 4 | Friendly error pages | Should | S | 2 | Ahmad |
| 5 | Search the timetable and filter by type | Should | S | 2 | |
| 6 | "Next up" reminder banner | Could | M | 3 | |
| 7 | Add a personal event | Could | L | 5 | |

Must-Haves: 2 of 7 stories (29%), 6 of 23 points (26%). Both are under 50%, and together they are the sprint goal.

**Won't have this time:** push or email reminders, syncing with the real university timetable, a live campus map, and user accounts. These need login, a database or external services, which the brief rules out.

---

## Story 1: See my timetable and filter it by day (Must, M)

**As a** student, **I want** to see my lectures, labs and sport sessions in one timetable and filter it by day, **so that** I can check where I need to be without switching between apps.

**Acceptance criteria**

1. **Given** I open the home page, **when** it loads, **then** I see every session from `timetable.csv`, grouped by day and ordered by start time.
2. **Given** I am on the home page, **when** I choose `day=Monday`, **then** I see only Monday's sessions.
3. **Given** I choose a day with no sessions (for example `day=Saturday`), **when** the page loads, **then** I see a "No sessions found on Saturday" message with a link to clear the filter, and the page returns status 200.
4. **Given** the URL contains an invalid day such as `day=Funday`, **when** the page loads, **then** I see a warning that "Funday" is not a valid day, the filter is ignored, and all sessions are shown.
5. **Given** `timetable.csv` contains a broken row, **when** the page loads, **then** that row is skipped and every valid session is still shown.

## Story 2: View building details (Must, M)

**As a** student heading to a class, **I want** to open a page for a campus building, **so that** I can see what it is, where it is and when it is open.

**Acceptance criteria**

1. **Given** I select a building, **when** its page loads, **then** I see its name, type, location, opening hours, description and a locally stored image.
2. **Given** a building has no image in the data, **when** I open its page, **then** I see the placeholder image, not a broken one.
3. **Given** I open `/item/9999`, **when** no building has that id, **then** I see a styled 404 page saying it was not found, with a link back.
4. **Given** I open `/item/abc` or an id with unsafe characters, **when** the page loads, **then** I see a styled error page and the data is never searched.

## Story 3: See clashes between teaching and sport (Should, L)

**As a** student athlete, **I want** clashes between teaching and my sport flagged in advance, **so that** I can ask to swap a lab group early instead of missing assessed work.

**Acceptance criteria**

1. **Given** the timetable has overlapping sessions on the same day, **when** I open the home page, **then** I see a clash panel listing each pair with the day and both session names.
2. **Given** one session ends at 13:00 and another starts at 13:00 on the same day, **when** clashes are calculated, **then** that pair is not listed as a clash.
3. **Given** two sessions only partly overlap (16:00 to 18:00 and 17:00 to 19:00), **when** clashes are calculated, **then** that pair is listed as a clash.
4. **Given** there are no clashes, **when** I open the home page, **then** the panel says "No clashes this week" rather than being blank or hidden.

## Story 4: Friendly error pages (Should, S)

**As a** student checking my timetable in a hurry, **I want** a clear error page with a way back, **so that** a broken link does not leave me stranded.

**Acceptance criteria**

1. **Given** I open a URL that does not exist, such as `/nope`, **when** the page loads, **then** I see a Bulma-styled 404 page with a "Back to timetable" button.
2. **Given** something unexpected fails on the server, **when** the page loads, **then** I see a styled 500 page with a plain-English message and no stack trace or file paths.
3. **Given** an error message includes text I typed, **when** the page loads, **then** that text is shown as plain text and never run as HTML.
4. **Given** I am on any error page on a phone-sized screen, **when** I view it, **then** the message and button fit the screen with no horizontal scrolling.

## Story 5: Search the timetable and filter by type (Should, S)

**As a** student, **I want** to search sessions by name or module code and filter by type, **so that** I can find one session quickly.

**Acceptance criteria**

1. **Given** I am on the home page, **when** I search for "software" or choose `type=Lab`, **then** I see only the sessions that match.
2. **Given** my search matches nothing, **when** the page loads, **then** I see a "No sessions found" message that repeats my search, with a link to clear it.
3. **Given** the URL contains `type=disco`, **when** the page loads, **then** I see a warning that the type is not valid and that filter is ignored.
4. **Given** I search with more than 50 characters or with HTML such as `<script>`, **when** the page loads, **then** the text is cut to 50 characters and shown as plain text, and the page does not crash.

## Story 6: "Next up" reminder banner (Could, M)

**As a** student on a busy day, **I want** the home page to show my next session and how soon it starts, **so that** I turn up on time even when training has run over.

**Acceptance criteria**

1. **Given** my next session today starts in 25 minutes, **when** I open the home page, **then** a banner shows its name, building and "starts in 25 minutes".
2. **Given** my next session starts in 30 minutes or less, **when** I open the home page, **then** the banner is highlighted.
3. **Given** I have no more sessions today, **when** I open the home page, **then** the banner shows the first session of my next day.

## Story 7: Add a personal event (Could, L)

**As a** student athlete, **I want** to add a training session or match to my timetable, **so that** new fixtures appear alongside my teaching.

**Acceptance criteria**

1. **Given** I am on the "Add event" page, **when** I submit a name, day, start time and end time, **then** the event is saved and appears in the timetable.
2. **Given** I leave the name blank or enter an end time that is not after the start time, **when** I submit, **then** the form is shown again with my other values kept and a message next to the field that is wrong.
3. **Given** the new event overlaps a teaching session, **when** it is saved, **then** I see a warning naming the session it clashes with.

---

## Kanban task breakdown (Must-Have stories)

Columns: `To Do`, `In Progress`, `Testing`, `Done`. One card per task, labelled with its story number and assigned to its owner.

**Story 1: Timetable and day filter**
- Data model and CSV reader (Xavier)
- `GET /` timetable view and day filter (Xavier)
- Tests for the parser and main page (Xavier)
- Timetable dataset with edge cases, 18 rows (Ahmad)
- `InputValidator`: day, type, id and search checks (Ahmad)
- `InputValidator`: CSV row checks so broken rows are skipped (Ahmad)
- No-results message partial (Ahmad)
- Tests for bad inputs, empty results and broken CSV rows (Ahmad)

**Story 2: Building details**
- Shared responsive Bulma navbar and layout (Karim)
- `GET /item/{id}` building details route and template (Karim)
- Local campus images (Karim)
- Tests for the building detail route (Karim)
- Buildings dataset CSV (Ahmad)
- Styled 404, 400 and 500 pages in `StatusPages.kt` (Ahmad)
- Tests for the error pages (Ahmad)
