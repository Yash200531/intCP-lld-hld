# intCP — HLD & LLD

intCP is a practice platform for coding, data structures and algorithms at intcp.online: problems with multiple views, better approaches, animated logic, collections, and saved work for logged-in learners. This draft turns the decisions already taken for intCP into a clean high-level design (HLD) and low-level design (LLD) that can be published safely. **Published as intCP's public design notes at `pages.intcp.online`, in this separate design repository. The running product at intcp.online is untouched.**

**Publishing rule (whole document):** architecture and trade-offs are public-safe; implementation secrets are not. This document deliberately omits server addresses, credentials, environment details, session/auth internals, compiler-sandbox internals, dependency versions, and internal endpoints.

## The decisions this design rests on

| Decision | Why |
|---|---|
| Manim animations render client-side in the visitor's browser | Serving saved video from the small hosted VM would cost bandwidth and storage |
| Java runs client-side on a heavy engine that loads only when needed, behind a loading state | Keeps code execution off the server; security prioritised over instant start |
| No WebSockets/webhooks in the main app — updates are polled | Simpler operations at current scale; realtime is added only if a feature proves it needs it |
| One hosted VM serves the app; cost and simplicity first | Right-sized for a/personal-scale platform; split services only when load signals demand it |
| Pilots graduate to default routes with redirects from pilot paths | One canonical URL per page; old links keep working |
| Playground is plain and reachable from the logged-in "Yours" space | A tracking-heavy flow was rolled back; the secure version is deferred, not forced |
| Each subject landing page (OS, CN, DBMS, Python) gets its own components and feel | Subjects are different worlds; one shared template would flatten them |
| Problem filters survive a round-trip to a problem page | Returning learners keep their place instead of re-filtering |

<svg viewBox="0 0 640 320" width="100%" role="img" aria-label="intCP system diagram" font-family="system-ui, sans-serif" font-size="13">
  <defs><marker id="a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#888"/></marker></defs>
  <rect x="10" y="120" width="130" height="64" rx="12" fill="none" stroke="#888" stroke-width="1.5"/>
  <text x="75" y="146" text-anchor="middle" fill="var(--foreground,#1c1c1c)">Learner</text>
  <text x="75" y="166" text-anchor="middle" fill="var(--muted-foreground,#666)">browser</text>
  <rect x="250" y="110" width="170" height="84" rx="12" fill="none" stroke="#888" stroke-width="1.5"/>
  <text x="335" y="136" text-anchor="middle" fill="var(--foreground,#1c1c1c)">intCP web app</text>
  <text x="335" y="156" text-anchor="middle" fill="var(--muted-foreground,#666)">pages · problems · collections</text>
  <text x="335" y="174" text-anchor="middle" fill="var(--muted-foreground,#666)">polled updates, no sockets</text>
  <rect x="250" y="220" width="170" height="56" rx="12" fill="none" stroke="#888" stroke-width="1.5"/>
  <text x="335" y="244" text-anchor="middle" fill="var(--foreground,#1c1c1c)">Content store</text>
  <text x="335" y="262" text-anchor="middle" fill="var(--muted-foreground,#666)">problems · views · subjects</text>
  <rect x="470" y="30" width="160" height="56" rx="12" fill="none" stroke="#888" stroke-width="1.5"/>
  <text x="550" y="54" text-anchor="middle" fill="var(--foreground,#1c1c1c)">Manim, rendered</text>
  <text x="550" y="72" text-anchor="middle" fill="var(--muted-foreground,#666)">in the browser</text>
  <rect x="470" y="120" width="160" height="56" rx="12" fill="none" stroke="#888" stroke-width="1.5"/>
  <text x="550" y="144" text-anchor="middle" fill="var(--foreground,#1c1c1c)">Java engine, lazy-loaded</text>
  <text x="550" y="162" text-anchor="middle" fill="var(--muted-foreground,#666)">runs client-side</text>
  <rect x="10" y="30" width="150" height="56" rx="12" fill="none" stroke="#888" stroke-width="1.5"/>
  <text x="85" y="54" text-anchor="middle" fill="var(--foreground,#1c1c1c)">Yours (logged-in)</text>
  <text x="85" y="72" text-anchor="middle" fill="var(--muted-foreground,#666)">saved work · playground</text>
  <path d="M140 152 L248 152" stroke="#888" stroke-width="1.5" marker-end="url(#a)"/>
  <path d="M335 194 L335 218" stroke="#888" stroke-width="1.5" marker-end="url(#a)"/>
  <path d="M420 130 L468 100" stroke="#888" stroke-width="1.5" marker-end="url(#a)"/>
  <path d="M420 156 L468 150" stroke="#888" stroke-width="1.5" marker-end="url(#a)"/>
  <path d="M160 58 L248 120" stroke="#888" stroke-width="1.5" marker-end="url(#a)"/>
</svg>


## HLD

### Goals

- Make practice feel guided: multiple views per problem, better approaches, and animated logic — not just a list of questions.
- Keep hosting cheap and operable by one person: offload heavy rendering/execution to the browser.
- Give each subject (Python, Data Visualisation, OS, CN, DBMS) a home that feels like itself, inside one Collections folder.
- Protect learner work: saved problems and Playground access live behind login, in **Yours**.

### Non-goals (for now)

- No realtime collaboration transport in the main app; polling covers current needs.
- No server-side code execution.
- No public Community Models posting — that section stays a preview with posting disabled.

### Actors

- **Visitor** — browses problems, views animations, runs code client-side.
- **Learner (logged-in)** — saved problems in Yours, Playground, support threads with opt-in notifications.
- **Maintainer** — publishes problems/subjects, curates announcements (one pinned Welcome + feature banners).

### Main flows

1. **Solve:** problems list (filters persist) → problem page (shared template) → alternate views/approaches → Manim animation rendered in-browser → Java run via lazily loaded client engine → save to Yours.
2. **Explore a subject:** Collections folder → subject landing page (unique design per subject; OS is an animated desktop-like experience) → its problems.
3. **Return:** Yours shows saved problems; Playground opens plain from there. Header announcements are navigable by click/hover.

### Trade-offs accepted

| Choice | Gain | Cost accepted |
|---|---|---|
| Client-side Manim | No video storage/bandwidth on the VM | Rendering quality/compat varies by device |
| Client-side Java | No server execution surface; cheap to run | Heavy first load — mitigated with a loading state |
| Polling, no sockets | Simple, robust at small scale | Updates are near-real-time, not instant |
| Single VM | Minimal cost/ops | Scaling ceiling — split only on measured need |
| Pilot → default promotion | Clean canonical routes | Redirects must be maintained |

## LLD

### Route & page map (canonical routes; pilot paths redirect to defaults)

| Route | Purpose |
|---|---|
| `/` | Home (graduated pilot) with the shared pill header |
| `/problems` | Problem list with persistent filters |
| problem page | One template for all problems; multiple views per problem |
| `/manim` | Animated-logic gallery |
| `/collections` | One folder of collections incl. Problems, Python, CN, OS, DBMS |
| subject landing pages | Unique design per subject — not in the main menu |
| `/yours` | Logged-in saved work; entry to Playground |
| `/playground` | Plain playground (tracking flow deferred to a secure window) |
| login / signup, error & unauthorised pages | New UI with the pill header; no legacy header/footer |

### Components

- **PillHeader** — the one shared header across home, problems, manim, collections, yours, auth and error pages. Old headers/banners removed from the new UI.
- **AnnouncementBox** — 1 pinned Welcome message + 2 feature banners (Manim, Playground), navigable by click and hover, plus a custom slot.
- **ProblemFilters** — state survives navigation away and back.
- **ProblemViews** — the same problem in several representations; one approved problem-page theme applied across all problem pages.
- **ManimPlayer** — renders animation client-side; failed renders degrade to text/diagram explanation rather than a broken embed.
- **CodeRunner** — loads the heavy Java engine on demand behind a loading animation; if loading fails, show a retryable message and never fall back to server execution.
- **SubjectLandings** — OS: animated desktop-like page; CN, DBMS, Python: distinct components/backgrounds/animations each.
- **YoursShelf** — saved problems for logged-in users only; guest visits route to login.
- **SupportThread** — notifications opt-in per issue (off by default; resolved mail always sent); a resolved thread becomes rating-only and its rating locks once given.

### Data concepts (conceptual, not a schema)

- **Problem** — statement, multiple views, approaches, animation reference, subject/collection membership.
- **Collection / Subject** — folder structure; subjects own landing-page configuration.
- **SavedItem (Yours)** — learner ↔ problem link.
- **Announcement** — pinned welcome or feature banner.
- **SupportThread** — issue thread, notification opt-in flag, resolution + rating state.

### Security & privacy (public-safe summary)

| Threat | Mitigation at design level |
|---|---|
| Malicious learner code | Execution happens in the visitor's browser client-side; the server does not run learner code |
| Account / saved-work abuse | Yours and Playground sit behind login; guests are routed to sign-in |
| Spam / low-quality community content | Community Models is preview-only, posting disabled |
| Cost amplification (downloads, rendering) | Static-heavy, client-rendered design keeps the VM's bandwidth/storage near zero for media |
| Information disclosure via design docs | This publication excludes addresses, keys, auth/session internals, sandbox details, versions and internal endpoints — architecture only |

### Evolution path

1. Publish this design at the `pages.intcp.online` from a separate design repository (static hosting; the product app is untouched).
2. Auth backend build follows the planned learning sequence (authentication/authorization basics first) — designs stay at intent level until then.
3. The tracked Yours/Playground flow returns only in a dedicated secure window.
4. Subjects expand (Python, Data Visualisation, OS, CN, DBMS) inside Collections, each with its own landing design.

## Decisions recorded

- Repository: `intcp-lld-hld` — design docs only; product code stays in its own home.
- Publication: `pages.intcp.online` via Cloudflare Pages — a static site, separate from the running app.
- The SupportThread/inbox design lives in this document.
- The auth backend is shown as planned until its learning sequence finishes.

## Publishing (Cloudflare Pages)

This repo is a static site: `index.html` at the root, no build step.

1. Cloudflare dashboard -> Workers & Pages -> Create -> Pages -> Connect to Git (GitHub) -> select `intcp-lld-hld`.
2. Build settings: framework preset None, build command empty, output directory `/` (root).
3. Custom domain: `pages.intcp.online`. Add the custom domain in the Pages project; if DNS for intcp.online lives outside Cloudflare, Cloudflare gives a `*.pages.dev` target — add that as the CNAME for `pages` at the registrar/DNS host.
