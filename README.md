![Online Courses: The home page with the instructor's introduction and a card for each published course.](.github/online-courses.png)

# Online Courses

An open source online course site for an instructor who sells video courses, with card checkout, lesson videos with notes, progress tracking and live student questions. Use the online course site as it is, or ask an AI agent such as Claude Code for each change your teaching business needs.

**[Run the online course site on your machine](https://elements.dev/apps/online-courses)**

The app's code is open source and MIT licensed. You pay for the Elements tooling, and a free trial gets you started. Need help? Write to hello@elements.dev.

## Features

- **Course catalog.** Visitors browse the published courses with a cover image, level and price.
- **Card checkout.** A student buys a course by card through Stripe, and the course opens for that student after payment.
- **Lesson videos.** Each lesson shows its video, its written notes and a list of the course's lessons.
- **Progress.** A student marks lessons complete and sees how many lessons of the course are done.
- **Student questions.** A student asks a question under a lesson. The instructor replies from the studio and the reply appears on the lesson.
- **Studio.** The instructor sees revenue, students, average completion and recent sales, and edits courses, lessons, covers and videos.

## Elements

You continue building the online course site with your own AI agent and the Elements tooling.

Elements is a build server, full stack framework, Postgres database and deployment, engineered as one system. This online course site is built with these parts of Elements:

- **Sign-in and sessions.** Student and instructor accounts, with the studio open only to the instructor.
- **Live tables.** Student questions and the instructor's replies appear on every open lesson and studio page.
- **RPC functions.** The browser calls server functions directly to buy a course, mark a lesson complete and save a course.
- **File uploads.** The instructor uploads cover images and lesson videos from the studio.
- **Migrations.** SQL files define the tables and the sample courses, and the build applies each file.

The build server checks the agent's work as the agent builds: it type checks the server and browser code, applies migrations and reports each error to the agent. A security mistake, such as calling a server-only function from the browser, is a compile error. The agent reads the report and fixes its own mistakes before it tells you a feature is done. The same checks run on every feature you ask for next.
