**UniLeeds Timetable & Campus Finder**

A fast, low data web app for University of Leeds students to check their daily classes and find campus buildings, designed to load quickly on older phones and slow connections.

- Stack: Kotlin, Ktor, JetBrains Amper, Pebble templates, Bulma CSS, and local .csv files. 
- Sprint Goal: Get a working timetable and building lookup app running from local CSV files that works on mobile devices seamlessly.

Team Roles, and contributions:

Xavier Cunningham:
- Created the GitHub repository, configured collaborator access, and set up the GitHub Wiki.
- Built the initial Ktor + JetBrains Amper web app skeleton, configured Pebble HTML templating, and integrated the Bulma CSS.
- Build the data models and CSV file reader.
- Implement the main timetable view and day filter.
- Write unit and route tests for the parser and main page.
- Team contributions page, Sprint Goal, initial Persona & core timetable User Story, and the UML class and sequence diagrams.

Karim: 
- Build the building details page.
- Set up the shared responsive Bulma navbar and save local campus images.
- Write automated tests for the building detail route.
- Paper wireframes, Figma wireframes, and our colour/font choices.

Ahmad:
- Put together realistic timetable and building CSV data.
- Handle 404 errors and invalid or empty search filters.
- Write tests for bad inputs, empty results, and broken CSV rows.
- Set up and track the GitHub Projects Kanban board.
- Expand the user stories, acceptance criteria, and MoSCoW T-shirt estimates.

