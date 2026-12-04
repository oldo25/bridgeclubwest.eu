# Architecture

The public site stays on GitHub Pages. GitHub Actions builds it on every push to `main` (`.github/workflows/deploy.yml`). GitHub Pages serves files. It cannot run a server, a database, or a Scala process, and GitHub Actions is a build runner with the same limit. There is no GitHub product to host Phase 2.

## Phases

### Phase 1 — articles and calendar as files

This is the next build. It stays on Pages and adds no database and no editor GUI. A developer adds and later corrects an article by editing its file, through the same branch flow as code. That is temporary. The GUI the project will provide is specified under Article record and is built with the service in Phase 2.

Checklist:

1. Articles as `src/sk/clanky/<slug>.md`. A directory data file sets the tag `clanok`. The existing permalink rule serves them at `/clanky/<slug>/`.
2. A partial `src/_includes/result-table.njk`. The article layout renders it when `results` is present.
3. Uploads in `src/img/uploads/`. Pass that directory through like the rest of `src/img`.
4. `src/_data/events.yaml` as a list. A page `src/sk/kalendar.md` renders all events. The home page shows the latest articles and the next events.
5. Menu items for the new pages in `src/_data/i18n/sk.yaml`.
6. Empty states. Home and calendar render with zero articles and zero events.

Article front matter:

```yaml
title: Bavlnka 1. 12.
date: 2026-12-01
summary: Pár Avsar — Falis vyhral.
cover: /img/uploads/bavlnka.jpg   # optional
results:                          # optional
  - place: 1
    names: Ahmet Avsar — Jiří Falis
    score: "62.4 %"
    note: ""
```

The body is ordinary Markdown. The partial owns the table. The result list is data in the front matter, so a later form can show it as fields.

One event:

```yaml
- title: Bavlnka
  date: 2026-12-08
  time: "18:00"
  place: klub
  kind: tournament   # tournament | lesson | social | other
  note: ""
```

A correction changes that same file. A typo or a later addition is not a second article. Real address, fees, officers, and results come from the club. Ship the empty states before inventing any of them.

### Article record

One article has one stable slug for its whole life. Whatever edits it, a developer or the future GUI, loads that article and saves back over it.

In Phase 1 the article is the Markdown file above. The slug is the filename. The picture files it names live in `src/img/uploads/`. Git keeps the history. Eleventy reads the files when GitHub Actions builds the site. This is the usual store for a static site, and it is enough while a developer is the only author.

The GUI is a set of HTML pages served by the Scala service, for people with the editor role. It lists articles, opens one by slug, and saves the form back onto that same article. The fields on the form are the front matter, the body, and the result rows.

When that GUI is introduced, PostgreSQL is the only database. One row per article: the slug as its key, title, date, summary, the body as `text`, a published flag, and the result rows as `jsonb`. A Markdown article is a few kilobytes of text, and `text` is variable length, so the size of the document is not a reason to add another store. Accounts, comments, and sign-ups are rows that point at an article or a user, and one database can do that with a foreign key. A key-value store would keep the body and push every list, filter, and relation into application code, or into a second database beside it. Each existing `src/sk/clanky/<slug>.md` is imported once into a row with that slug. After the import, nobody hand-edits those files.

Image bytes do not go in the database. The row stores the path. Phase 1 keeps the files in the repository. After the move, the form uploads them to disk on the service, and the Pages build copies the files the published articles use.

The public site stays on GitHub Pages. The Pages build asks the service for the published rows, writes them into the Phase 1 file shape, and Eleventy renders that. Those generated files are a build output. The row is what the GUI loads next time. The build uses a read-only credential stored in Actions secrets. Calendar events stay in `src/_data/events.yaml` until a screen for them is added, and that screen then follows the same rule: one record, opened again to change it.

### Phase 2 — article editor, accounts, comments, sign-ups

Start when the user asks. The host is already chosen: one Hetzner Cloud VPS in Falkenstein or Helsinki, the smallest current instance with at least 4 GB of RAM. Postgres and a JVM share that machine. Buy it at the start of this phase.

On the box, Docker Compose runs three processes: the Scala service, PostgreSQL, and Caddy for TLS. DNS is a subdomain, `clen.bridgeclubwest.eu`, as an A record to the VPS. The apex domain stays on Pages.

GitHub Actions deploys it over SSH after the service's tests pass. The SSH key and the database password live in Actions secrets. A nightly `pg_dump` and a copy of the upload directory are stored off the machine; a Hetzner Storage Box is enough. Restoring both is part of finishing the phase.

The service is Scala 3 and returns HTML. Interactions use htmx. Choose Play with Twirl, or http4s with a template engine, at the start of the work and record the choice in this file. The code lives in this repository under `services/`, as described in Repository and IDEs.

The first screen of this phase is the article GUI described under Article record, including the import of the Phase 1 files and the Pages build reading published rows. Member accounts, comments on articles, and signing up to or withdrawing from an event follow on the same service. The article page on Pages may embed the comment thread from the subdomain. Keep that embed to one HTML fragment. Leave the rest of the public site on Pages.

Another application host (a platform that runs the container for us) replaces the VPS only if operating the machine becomes the problem. Do not reopen the search while Phase 2 is unstarted.

Safety requirements for this service:

- TLS, and session cookies marked HttpOnly, Secure, and SameSite.
- CSRF protection on every form.
- Passwords hashed with argon2 or bcrypt.
- Two roles, member and editor.
- Comments are plain text, or a Markdown subset with the HTML stripped.
- Rate limits on sign-in and on comments.
- Image uploads accept jpeg, png, and webp, with a size cap. SVG uploads are refused.
- Publish a member's name only when the club has decided the page is public. Email and phone stay private.
- Do not import personal data from bridgeclub.sk or the Czech matrika.

### Phase 3 — teaching tools

Start when the user asks. Bridge rules live in a Scala module with no web framework and with tests: following suit, which card wins a trick, and whether a call is legal. Build the pages in that order, then a full hand. A particular bidding system comes after legal calls.

The playable card table is its own page. It is the browser program described under Browser code. The other teaching pages are HTML from the Scala service.

Bonken gets a scorer only from a written rule sheet the club has accepted. The game is described in `docs/bridge.md`.

## Browser code

Auth, comments, sign-ups, and the article editor are not a JavaScript or TypeScript application, so there is no frontend language to pick for them.

- The article GUI, accounts, comments, event sign-up, and the quiz-style teaching pages are HTML returned by the Scala service. Where a page has to update without a full reload, it uses htmx, included as one library script. The code we maintain for those features is Scala.
- Browser code we write ourselves is TypeScript. The only page planned for that is the Phase 3 card table, in its own directory, opened in WebStorm. Start that code in TypeScript. Scala.js may replace that one page; choose when Phase 3 starts and record it here.
- `eleventy.config.js` and `src/sk/sk.11tydata.js` stay JavaScript. They configure the static build. Leave `src/js/app.js` empty, and add no browser logic to it.

## Repository and IDEs

One Git repository. The Eleventy site and the later Scala service share history, reviews, and GitHub Actions. A second workflow deploys `services/` when that directory changes. The Pages workflow stays as it is.

Layout once Phase 2 starts:

```
services/
  build.sbt          # sbt multi-project; IntelliJ IDEA opens this directory
  club/              # the web service
  bridge-rules/      # Phase 3, pure Scala, added when that phase starts
```

WebStorm opens the repository root. That is the Eleventy project, the styles, and the pages. In Phase 3 it is also the TypeScript card table from the Browser code section. The Eleventy config stays the small JavaScript file it is today.

IntelliJ IDEA opens `services/`, not the repository root. The Scala plugin imports `build.sbt` from there. Git still sees the parent repository, so a commit made in IDEA can include a site change from the same branch.

The two IDEs keep separate project files. WebStorm uses the `.idea` directory at the repository root. IDEA uses `services/.idea`. Opening the root in both IDEs makes them overwrite each other's project files.

Day to day, one IDE is enough. Site copy, layout, articles, and the calendar are WebStorm. Accounts, comments, and bridge rules are IDEA. A change that touches both, such as the article page embedding the comment thread, uses both windows and one commit.

Locally the site and the service run side by side: `npm start` on port 8080, the Scala service on its own port. The embed on an article page points at the local service during development and at `clen.bridgeclubwest.eu` in the Pages build.

## What this site stores

The club's own news, its own result write-ups, its calendar, and its photos. A national registry, a ranking list, and a duplicate-scoring engine stay on the tools that already do them. Link out. `docs/sites.md` names those tools.
