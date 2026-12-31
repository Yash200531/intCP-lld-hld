# intCP — HLD & LLD

intCP is a practice platform for coding, data structures and algorithms: problems with multiple views, better approaches, animated logic, collections, and saved work for logged-in learners.

## Technical stack

| Part | How it works | Why |
|---|---|---|
| Pages | Web pages served to the browser: home, problems, problem, manim, collections, yours. | One web app, nothing to install. |
| Problem views | The same problem in multiple views, with alternate approaches, on the problem page. | Guided practice, not just a list of questions. |
| Manim animations | Rendered client-side in the visitor's browser. | No saved video files to serve or store. |
| Java execution | Client-side Java engine, lazy-loaded only when code is run, behind a loading state. Learner code does not run on the server. | Execution stays in the browser. |
| Collections / subjects | One Collections folder holds Problems, Python, Data Visualisation, OS, CN and DBMS. A subject page leads to its problems. | Every subject has its place, inside one folder. |
| Saved work | Logged-in learners save problems to Yours. Guests are routed to login. | Saved work belongs to the learner. |
| Updates | Polling. No realtime sockets in the main app. | Simple, and enough at current scale. |

System shape: the app serves pages, problems and collections. Animation rendering and code execution happen in the learner's browser.

## How it works

### Main flows

1. **Solve:** problems list (filters persist when you return from a problem) → problem page → alternate views / better approaches → Manim animation rendered in-browser → Java run via the lazily loaded client engine → save to Yours.
2. **Explore a subject:** Collections → subject page → its problems.
3. **Return:** Yours shows your saved problems.

### Actors

- **Visitor** — browses problems, views animations, runs code in the browser.
- **Learner (logged-in)** — saved problems in Yours.

### Goals

- Guided practice: multiple views per problem, better approaches, animated logic.
- Keep the heavy work — rendering and code execution — in the browser, so serving pages stays light.
- Saved work sits behind login, in Yours.

## LLD

### Routes

| Route | Purpose |
|---|---|
| `/` | Home |
| `/problems` | Problem list. Filters persist when you return from a problem page. |
| problem page | One problem in multiple views, with alternate approaches. |
| `/manim` | Animated logic, rendered in the browser. |
| `/collections` | Collections folder: Problems, Python, Data Visualisation, OS, CN, DBMS. |
| subject page | A subject's page, leading to its problems. |
| `/yours` | Saved problems, for logged-in learners. |

### Components

- **ProblemFilters** — the problem list keeps its filters when you come back from a problem page.
- **ProblemViews** — the same problem in several views, with better approaches.
- **ManimPlayer** — renders the animation client-side in the browser.
- **CodeRunner** — lazy-loads the Java engine on demand, behind a loading state, and runs code in the browser.
- **Collections / subject pages** — subjects sit in the Collections folder; a subject page leads to its problems.
- **YoursShelf** — saved problems for logged-in learners; guests are routed to login.

### Data concepts

- **Problem** — statement, views, approaches, animation, collection / subject.
- **Collection / Subject** — a grouping of problems.
- **SavedItem** — a learner linked to a saved problem (Yours).

## Build

Static site at the repo root, no build step. `wrangler.jsonc` serves `.` as static assets. Cloudflare Git builds: build command empty, deploy command `npx wrangler deploy`.
