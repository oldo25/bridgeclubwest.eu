# Bridge Club West

Public website of Bridge Club West, served at bridgeclubwest.eu. Slovak is the site language. An English edition can be added later under `/en/` with its own `en.yaml`. Pages under `src/sk/` are served from the site root.

## Commands

```sh
npm install      # once
npm start        # http://localhost:8080
npm run build    # writes _site/
```

## Where the decisions live

The project decisions live in `docs/`. They win over a guess:

- `docs/architecture.md` — phases, content model, editor, database, hosting
- `docs/bridge.md` — terms, contracts, scoring, bonken, teaching order
- `docs/sites.md` — what to learn from other club and federation sites

Read `docs/architecture.md` before adding a feature, a dependency, or a host.

## Rules that apply to every change

- The public site is Eleventy, built by GitHub Actions, hosted on GitHub Pages. Leave `CNAME` as `bridgeclubwest.eu`.
- Until a task is Phase 2 or Phase 3, change only this Eleventy site. Accounts, comments, sign-ups, and teaching tools are those later phases.
- Phase 2 runs on one Hetzner Cloud VPS in the EU. GitHub does not host that service. The setup is in `docs/architecture.md`.
- Auth, comments, and the article editor are not a JavaScript or TypeScript application. Browser code we write ourselves is TypeScript, and the only planned page for it is the Phase 3 card table. The Browser code section of `docs/architecture.md` is the detail.
- UI strings live in `src/_data/i18n/sk.yaml`. The menu is that data. The layout stays a header, a left menu, and a content panel, using the variables in `src/css/site.css`.
- Club facts (address, fees, people, results, meeting time) come from the club. Leave a gap rather than inventing one.
- A member's name goes on a public page only when the club wants that page to be public. Emails and phone numbers stay off the public site.
- Do not copy text or photos from other sites.
- A new page is `src/sk/<slug>.md` with a Slovak `title`, plus a menu item in `src/_data/i18n/sk.yaml`. `src/sk/sk.11tydata.js` serves it at `/<slug>/`.
- For a visible change, `npm run build` succeeds, and the page works at full width and under 40em.
- Code and Phase 1 articles use `feature/*` into `develop`, then a release PR into `main`, then a version tag.
