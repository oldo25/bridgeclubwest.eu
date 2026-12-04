# Reference sites

Use these for what a page should contain. The visual design of this site stays the one in `src/css/site.css`. Do not copy their wording, photos, or markup.

A news item on these sites is one post the club can correct later: a typo, an added photo, a final table. Our articles work the same way. One record per article, opened again to change it. How these sites store a post is not a model for us. The store is the Article record section of `docs/architecture.md`.

## bkpraha.cz

https://www.bkpraha.cz/

This is the club-shaped reference. The home page is a news list. A competition description says who it is for, when it starts, and what it costs to enter. A result is a short report, the names of the winners, and either a small table or a link to the scoring site that club used.

Ideas to borrow in a later phase, after Phase 1 is in use: a partner-search note, a page for an interesting rozdanie, and a written rule for withdrawing from an event or postponing a match.

The site is built on Webnode. Ignore that implementation.

## czechbridge.cz

https://www.czechbridge.cz/

This is the Czech federation. Its home page shows news, a season calendar, and articles with photos. Rankings and the player list live in a separate system, the matrika: https://www.matrikacbs.cz/

Use it as a map of what a bridge reader looks for. A ranking on our site is a link to the matrika when the club wants one. The site itself is an old ASP.NET application. Ignore that implementation.

## bridgeclub.sk

https://www.bridgeclub.sk/

This is the Slovak federation, Slovenský bridžový zväz. It is the authority for the national calendar, the league (SBL), contacts, documents, and teaching notes, including the article "Ako učiť bridž". The national database is https://databaza.bridgeclub.sk/

Link to the federation from the Linky page. Do not copy the database, and do not treat the federation site as the pattern for this club site. It is an old WordPress theme, and it is a weak reference for layout or for how we build.

## Links, not templates

These belong on the Linky page once that page is filled:

- Slovak federation: https://www.bridgeclub.sk/
- European Bridge League: https://www.eurobridge.org/
- World Bridge Federation: https://www.worldbridge.org/

Add the Czech matrika, or a scoring site, when the club actually uses it.
