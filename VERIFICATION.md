# Verification

## Change class on a round — December 2, 2026

A round played on December 1 under the wrong class (0:36.355, Original, room 6BS6JP) was moved from Period 1 - Geo Honors to Period 2 - Geo Honors in the production database at the user's request. No other row changed.

Rounds can now be moved to another class of the same room from Round history. TypeScript checks, eleven rule tests, and the production build passed; lint shows no new findings compared with the previous commit. A local dev server on port 5190 with a throwaway SQLite database (never the production database) passed these checks: the server refuses a change while a round is in progress, with a wrong token, and to a class outside the room; a finished round moved to another class updates the history, shows "Changed from", and makes the pizza leader the new class; moving it back clears the note; a round started and ended from the page stores its token and offers Change class; the active round shows no Change class button; a browser without the stored token shows no buttons. At 375px the class picker fits without horizontal overflow. The local server was stopped and port 5190 verified free.

The full flow then passed on https://set-room.vercel.app with a synthetic room: in-progress, wrong-token, and outside-class changes were refused; after six real fixed-board claims, Change class in the page moved the round, showed "Changed from", and made the new class the pizza leader. The synthetic room and round were deleted afterward. The December 1 round now also carries the "Changed from Period 1 - Geo Honors" note. All 3 original rooms, 61 rounds (35 in 6BS6JP), and 2 saved-room bookmarks remain; Period 2 - Geo Honors leads Original all-time at 0:36.355. No schema migration was required. Runtime source: `fac61d7`; deployment: `dpl_HGrn2nU6AxsjQU9v3GCHKuFZXVfs`.

## Larger found-set receipts — October 15, 2026

The found-set sidebar is 380px on desktop and 320px at intermediate widths. Receipt cards are 52px tall with 34px symbols and 13px combination numbers; rows remain readable with six sets visible beside the board. Below 650px receipts use one column. The production build and muted local browser flow passed desktop, tablet, 600px, and 390px checks, including exact rendered sizes, no page overflow, score saving, Today/All time, and empty/reset states. The local server was stopped and port 5190 verified free. The staged stylesheet checks and the full public browser flow passed on https://set-room.vercel.app, including the exact larger rendered dimensions. All 29 preexisting rounds and both saved-room bookmarks were preserved; the synthetic production room and score were removed. Runtime source: `86bc6515ad34b5d5a7e5eb60b133944834389686`; deployment: `dpl_97xyf129NLQ6oGbG2yZmHqxTwHB7`.

## Found sets beside the board — October 15, 2026

The production build and local muted browser flow passed: found-set receipts appear beside the board, stay visible while scrolling at 1440px and 1024px, and show all six accepted triples. The leaderboard follows the playing area; Today/All time, automatic score saving, and reset/empty states still work. At 390px the board, found sets, and leaderboard follow that document order without horizontal overflow. Desktop, tablet, mobile, and populated leaderboard screenshots were reviewed. The layout scan found no structural warnings; the broader scan flags inherited style tokens plus the same incumbent heading/caption sizes reused by the new sidebar. These are advisory, and the established visual system is retained. The staged HTML/CSS checks and the full public browser flow passed on https://set-room.vercel.app. All 28 preexisting rounds and both saved-room bookmarks were preserved, and the synthetic production room/round was removed afterward. No backend or database changes were needed. Runtime source: `ba24382b0fd010f34b8c6120f386040aefc003db`; deployment: `dpl_GB6F5fFPsroDnvFkaEck8UtF4bNV`. The local test server was stopped and port 5190 verified free.

## Persistent leaderboard and daily reset — October 9, 2026

Original standings now span puzzle numbers. The production build, eleven rule tests, and muted local browser flow passed: the fastest class remains visible after dealing another numbered puzzle, score/history saving still works, and shared links, class switching, CSV, practice, and mobile layout remain functional. A simulated server-day rollover empties Today while keeping the same winner in All time; polling and visibility restoration refresh the authoritative server date. A local database fixture verified that a faster previous-day result and a slower current-day result both survive the server ranking query, with Today selecting the current-day winner. No records are deleted for daily resets. This supersedes the per-puzzle leaderboard behavior documented below. The staged API and full public browser flow passed on https://set-room.vercel.app, including retaining the winner after refresh and a simulated server-day rollover that clears Today while preserving All time. Synthetic remote rooms and rounds were removed; original rounds and bookmarks remained intact. No schema migration was required. Runtime source: `00b3afd49f75495944d0d70b9f59551637c8420d`; deployment: `dpl_8HznPSSbEL4Hg4bxR6AP2Uh73BPN`. Local server stopped and port 5190 verified free.

## Original board refresh — October 9, 2026

Eleven pure-logic tests and the production build passed. The screenshot board has exactly six sets: 1–8–11, 2–11–12, 3–10–12, 4–5–9, 4–6–7, and 7–9–11. Another 125 deterministic daily/numbered boards were checked for exactly six sets and twelve unique cards.

The muted local production-browser flow passed checks for the refresh button above the cards, cancelling/confirming refresh, restarting the timer and clearing progress, preserving the ended attempt, completing all six fixed-board sets, rejecting repeated triples, immediate leaderboard updates, separate standings for each numbered puzzle, shared puzzle links, changing classes, CSV puzzle labels, practice hints without saved attempts, and 390px mobile layout. Desktop and mobile captures were reviewed. The staged production API checks passed all six fixed-board claims, duplicate rejection, safe retries, official time/history saving, and separated puzzle standings. After promotion, the full browser flow also passed on https://set-room.vercel.app, including the visible refresh control, cancelled/confirmed restart, six-set completion, immediate leaderboard updates, class switching, shared puzzle links, history/CSV, practice, and mobile layout. Synthetic remote rooms/rounds were removed, and all original rounds and saved bookmarks were preserved. Runtime source: `90cb18edffff150158bd18995cb5488ab622f1fb`; deployment: `dpl_APXHrLPpdtyReH5YoQxcKAAncAVe`. The local test server was stopped and port 5190 verified free.

## Original classroom mode — October 9, 2026

Nine pure-logic tests and the Next.js production build passed. A muted browser test of the local production build verified exactly six sets on an unchanged board, rejection of duplicate triples in either selection order, shared-card sets, idempotent claim retries, rejection of Original refreshes, class switching with both cancelled and accepted confirmation, preserved ended-round history, legacy requests defaulting to Refill, five-refresh enforcement and retry behavior, separate Original/Refill leaderboard records, CSV mode labels, and all six practice hints completing without saved attempts. Desktop and 390px mobile screenshots were reviewed; there were no page errors or horizontal page overflow.

The additive migration preserved all 13 existing production rounds and the existing account bookmark. Old records default to Refill; Original scores are ranked separately. The staged production deployment passed six actual fixed-board claims, duplicate and refresh rejection, idempotent retries, and automatic official time/history saving. The same full browser flow then passed on the public Vercel URL after promotion, including confirmed/cancelled class switching, separate leaderboards, history/CSV, six practice hints without database writes, and mobile layout. Synthetic production rooms and rounds were removed afterward. The published runtime source is commit `d8a77eda437daaf8b1668f6e5c872c522dd52404`; the remaining commit only records this verification.

## Vercel migration status — October 8, 2026

Canonical live URL: [Set Room](https://set-room.vercel.app).

The application has been ported to conventional Next.js on Vercel, with durable Turso storage and Better Auth email/password accounts. The migration preserved the existing room and its three rounds; the source contained no saved bookmarks. `npm run db:migrate` loads `.env.local` and applies the checked-in game and account migrations.

Current Vercel checks passed: the production Next.js build and TypeScript checks; six pure SET-rule tests; live account creation, room creation, saving, and loading through authenticated Vercel access; and the migrated room history containing all three original rounds. Synthetic live check data was removed afterward.

A muted local production-browser test passed account creation, sign-in in a separate browser context, private saved-room isolation, rejection of forged Sites identity headers, saving/reopening a room, sign-out, six actual card matches with automatic result/history saving, and a 390px mobile viewport without horizontal overflow. Local testing uses `http://localhost:5190` to match Next.js's request origin.

After production promotion, the public URL was tested without a Vercel account. The same full browser flow passed on the actual Vercel site, including account creation, cross-session sign-in, saving/reopening, six actual matches and history, sign-out, account isolation, and the mobile viewport. Synthetic live accounts, room, and score were then removed; the three original rounds remain. Email verification and password recovery are not implemented. Claim/refresh retry and multi-page export checks below belong to the earlier Sites build and have not been rerun against Vercel.

## Historical local verification — original Sites version

Reported locally on October 8, 2026, before the Vercel migration:

- Six pure-logic tests: feature rules; deterministic daily board; repeated combinations; New York date; the user’s valid 4–8–5 example; 250 successive refill boards preserving nine unmatched slots and at least one available set.
- Server flow: class-room creation, same starting board, per-set validation, exact screenshot match, refill behavior, safe claim retries, manual refresh preserving progress, stable refresh retry, sixth-set automatic class/date/time save, rejection of completed-round refresh, concurrent claims incrementing once, invalid card rejection.
- Repeated-combination regression reproduced in a local authoritative board state: the same triple on a later board increments from one to two.
- Browser flow: keyboard 4–8–5; six live claims; manual refresh during a ranked round; completion; saved ranking after reload; practice hints and refresh; mobile rules.
- 1440px desktop and 390px mobile captures reviewed; no page errors; 390px viewport equaled 390px document width. Settled rules dialog opacity confirmed 1.
- Type check and the former Sites/Vinext production build passed. Independent design/correctness review reported no material blockers.

WebMCP was feature-detected and exposed `read_class_standings` when supported. The test browser did not provide `document.modelContext`, so native WebMCP runtime validation was unavailable. It is optional and has no effect on gameplay.

The historical QA leagues, synthetic race times, and test screenshots were local only. Publication checks through Sites applied to the former hosted deployment, not to the current Vercel app.

## Historical saved-room and history checks

These checks used the original Sites account and D1 storage setup:

- Account save was idempotent; sign-in was required. Reopening in a fresh signed-in browser session showed the same saved room. Removing the shortcut left the room and scores intact.
- A 56-round local fixture spanned completed, ended, and unfinished rounds. History paging returned 56 unique records, and the exported CSV contained all 56.
- New round write tokens were required for claims, refreshes, and end. Missing/wrong tokens were rejected; history never exposed the token. Claim and refresh retries stayed idempotent.
- Actual browser play completed all six sets and saved the official result without a manual refresh. Five refreshes succeeded; the sixth was rejected. An ended round rejected more refreshes.
- Independent API/security review found no remaining blockers in that version. Type check, six pure-rule tests, and the former production build passed. Desktop and 390px mobile showed no page errors or horizontal page overflow.
