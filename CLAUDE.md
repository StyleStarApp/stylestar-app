# Style Star — Project Notes

Style Star is a personal style-quiz web app ("Align your style. Shine your light.").
A user takes a quiz (and/or uploads a photo), gets an AI-generated personal style
write-up, can chat with an AI stylist, see outfit/shopping ideas, and save results
by email.

---

## 🗂️🗂️ THE MASTER TO-DO LIST — EVERYTHING, INCLUDING THE LOOSE ENDS (built 2026-09-08 at her request)
▶▶ **HER ASK, VERBATIM:** *"I will need to see a full list of to-do's not just these current things but
everything including loose ends so I can get organized and momentum going."*
⚠️ **NOTHING HERE IS INVENTED. Every item traces to a section further down this file or to a decision she
made.** ▶ **KEEP THIS UPDATED AND NEVER ARCHIVE IT** — it is the answer to her standing ask that Claude
*"keep PUSHING her on the to-do list and keep her ON TRACK / focused each session."*
🚨 **THE ONE-LINE TRUTH ABOUT THE AFFILIATE CEILING, AND IT IS STILL TRUE: the thing standing between
Style Star and a mid-market feed is USERS, not code and not craft.**
⚠️⚠️ **BUT READ THE NEXT LINE BEFORE SAYING IT TO HER, BECAUSE IT STOPPED BEING AN ACTION ON 2026-09-09:
SHE HAS ALREADY SHARED THE APP — *"I have already asked many friends and put it out on Instagram."***
▶▶ **SO "you need users" IS A FACT ABOUT AFFILIATES, NOT A THING SHE STILL HAS TO DO.** Claude repeated
it several times that day as if it were her next step, and it was not: **she had already taken it.**
✅ **CLOSED 2026-09-11 (second session): SHE AND CLAUDE HAVE ALREADY BEEN OVER WHAT CAME BACK, IN
DETAIL, IN A PRIOR CONVERSATION.** ⚠️ **DO NOT ASK HER THIS AGAIN.** She'll surface more feedback as she
gathers it going forward — that's an open, ongoing thing, not a one-time question waiting on an answer.

### ⭐ THE BOARD — ALL FOUR CLOSED, AND THAT IS WHY THE NEXT MOVE IS A QUESTION, NOT A BUILD
| # | What | Who | State |
|---|---|---|---|
| 1 | ~~Hand the store brief to ChatGPT~~ ✅ **CLOSED 2026-09-08 — she sent her own roster instead. 122 shops, and she is DONE adding for now.** | — | ✅ done |
| 2 | ~~Re-run her three chat messages~~ ✅ **CLOSED 2026-09-09 — she tested the live build herself, twice, and her verdict is *"The chat is now working with scrollable photo options!!!"*** | — | ✅ done |
| 3 | ~~Shop your Style — wire the finder into it~~ ✅ **BUILT 2026-09-09, BOTH FORKS ANSWERED BY HER FIRST.** Real products lead, her six stay below; the default view searches too. `ssfind` **52** checks. | — | ✅ done |
| 4 | ~~A save heart on `_findCard`~~ ✅ **BUILT 2026-09-09 — every card the finder shows now carries the EXISTING `_wlSaveBtn`, and a saved piece keeps its photograph.** | — | ✅ done |
| 5 | ~~Homework 7 — first testers~~ ✅ **CLOSED 2026-09-09 BY HER: *"I have already asked many friends and put it out on Instagram."*** | — | ✅ done |
| 6 | ~~Three Edit pieces + the Edit's order~~ ✅ **BUILT AND LIVE 2026-09-10 — her Simkhai tote, Simkhai sandal and Zoe Lev necklace, all Olivela and all EARNING; the shops that pay her now LEAD. ⚠️ **The Edit was 35 that day, 33 after two Amazon pieces moved to `/finds`, and is 30 now** — she also removed the J. Reneé Soncino sandal, the Felina bra and the Good American jeans.** | — | ✅ done |
| 7 | ~~The Edit strip could not see one of her photos~~ ✅ **HER CATCH, FIXED 2026-09-10 — and it turned up a latent bug that would have shipped a broken card when the Star rotation moved on.** | — | ✅ done |
| 8 | ~~The strip cropped her photos and showed the Star twice~~ ✅ **HER THREE CATCHES OFF ONE SCREENSHOT, ALL FIXED AND LIVE 2026-09-10. The strip now CROPS NOTHING, renders a `px2` stack as a stack, and can no longer duplicate the Star.** | — | ✅ done |
| 9 | ~~The whisper promised "the same pieces waiting" and a resume searched again~~ ✅ **HER CATCH, FIXED AND LIVE 2026-09-10 — and the check that was supposed to guard it had been a FALSE GREEN for a day.** | — | ✅ done |
| 10 | ~~The stylist says "belted" and searches "dress"~~ ✅ **HER RULING, BUILT AND LIVE 2026-09-10: *"I want the stylist to deliver exactly what she is promising."*** | — | ✅ done |
| 16 | ~~The Wardrobe list saw only her 9 affiliate shops~~ ✅✅ **HER DECISION, BUILT AND LIVE 2026-09-10 — ALL THREE SHOPPING SURFACES NOW SEARCH HER SHOPS PLUS ALL 132.** She chose the layout by LOOKING at both rendered at phone size, and ruled the apologising line off. | — | ✅ done |
| 17 | ~~Every search was a cold 4-12s search, even a repeat~~ ✅ **LIVE 2026-09-10 — the app remembers what it has already paid for. ⚠️ IN HER BROWSER, NOT THE DATABASE; the shared version was written and THROWN AWAY on security grounds. See the ledger.** | — | ✅ done |
| 18 | 🚨 **"COULDN'T LOAD OPTIONS RIGHT NOW"** — she photographed it on Shop your Style. **The stylist call failing, NOT the search. Cause still unknown.** 🚨 **CHECKED LIVE 2026-09-15, AND THE 2026-09-13 SERPAPI LEAD IS RULED OUT.** Two real external checks, not assumed: (a) **Anthropic's own status page — `style-ai.js` calls `claude-sonnet-4-6`, which is healthy; this week's only Anthropic incidents (Sep 10 latency, Sep 15 error spikes) either resolved same-day or hit different models (Mythos/Fable), never hers.** So an Anthropic-side outage did not cause this. (b) **SerpApi's Sep 10-11 outage (the old lead) is itself RESOLVED** — but SerpApi now has a SEPARATE, CURRENT incident, live as of today: "higher error rates and response times" starting Sep 14, still `Investigating`. ⚠️ **THIS NEW SERPAPI INCIDENT IS NOT ROW 18'S CAUSE EITHER** — row 18's error comes from the `style-ai.js` catch block (`_ssFind`'s stylist call), a different function from `product-find.js` (which is what SerpApi powers). It only matters for a DIFFERENT, related symptom: real product cards missing or thin on Shop your Style/Wardrobe/chat while it lasts — and needs no code fix, since a failed search already degrades honestly (nothing invented). ▶ **SO ROW 18 ITSELF WAS STILL GENUINELY UNEXPLAINED — no lead stood.** The two remaining candidates lived in the code itself (`index.html` ~7640): the 32KB `MAX_TEXT_CHARS` hard cap in `style-ai.js` (style-ai REFUSES over-cap messages outright, no truncation — the exact fault shape) despite the `_PROMPT_SAFE` ladder meant to prevent it, or a model reply that still fails `_aiJSON`'s forgiving parse.
🚨🚨 **BOTH NOW LIVE-TESTED, SAME SESSION, AND BOTH CLEAR.** **(a)** `scratchpad/promptcap.mjs` re-run against today's full 133-store table: the worst case is still under the 32KB cap **with real margin** (`>=2000` chars, not the old 104-char coin toss), and the ladder correctly fires before it would ever be hit. **(b)** **`scratchpad/row18-live.mjs`, NEW THIS SESSION** — captures the REAL prompt the live app builds (via the `promptcap.mjs` route-intercept pattern, not a guess), for her exact four original 2026-08-25 failing asks (*"skinny jeans"*, *"a baby gift"*, *"girls shoes size 3"*, *"ribbed tank top"*), POSTS each straight to the LIVE `stylestar.app` style-ai function (not a fixture), and runs the REAL `_aiJSON` extractor on the real reply. **8 live calls (each ask twice), 8/8 clean — `_aiJSON` extracted valid JSON every time, on the exact phrases that broke it before the fix.**
⚠️ **SO AS OF 2026-09-15, EVERY LEAD CHASED IS RULED OUT: not Anthropic, not SerpApi, not the prompt cap, not the JSON-parse gap.** The honest read: this was very likely a ONE-OFF TRANSIENT FAILURE — a dropped connection or a momentary 5xx from Anthropic's side, which `if(!r.ok)throw 0` in `index.html` catches exactly the same as a structural bug, with the same message. **Nothing wrong was found to fix, because four real, live-tested checks came back clean.** ▶ **IF IT HAPPENS AGAIN: the next useful thing is the exact time and her phone's ask, so a Netlify function log for that minute could be pulled from her dashboard** — that is the one diagnostic this session could not reach from here. | Claude | ✅ **CLOSED FOR NOW — every live-testable cause ruled out 2026-09-15; reopen only with a fresh, timestamped occurrence** |
| 20 | ~~Her two failed searches: "vacation dress" and "white jeans"~~ ✅ **BUILT AND LIVE 2026-09-10.** *White jeans WORKED* — Google's half was flapping (0 results one minute, 23 the next) and her own shelf carried it. *Vacation dress* found nothing because the word went INTO the search. | — | ✅ done |
| 21 | ~~Five of the app's own nine suggested prompts were things it could not do~~ ✅ **HER CATCH 2026-09-10 — three occasions now translate, and the two PRICE prompts came off, her ruling.** | — | ✅ done |
| 22 | ~~💰 A PRICE FILTER — THE SEARCH HAS NO PRICE FIELD AT ALL.~~ ✅ **BUILT AND LIVE 2026-09-13 — THIS ROW WAS STALE AND SAID OPEN UNTIL CAUGHT AND FIXED 2026-09-15 BY CHECKING THE CODE, NOT THE FILE.** `price` is a real field now (`product-find.js`'s `body.price`/`request.price`, a plain number with no dollar sign, only when SHE states an actual figure — never a guess, never a vibe), it passes through as a `max_price` to the live search, `verifyPrice` in `find-products.js` CONFIRMS/REJECTS against it, and it stays honest when a store doesn't publish price (UNKNOWN, never a silent pass). `Try: tops under $100` and `Try: white jeans under $150` are both back in `_ASK_RING`, exactly as this row asked. ⚠️ **IT ONLY FIRES WHEN SHE NAMES A PRICE.** An ordinary ask with no budget stated still has no ceiling — see the 2026-09-15 Heather/$8,900-dress thread in "WHERE WE LEFT OFF": a real, unconfirmed report that a Mytheresa dress (very plausibly genuinely priced, not a parsing bug) got recommended with nothing to flag or cap how far outside an ordinary budget it sat. **That is a different, still-open gap — a default ceiling for an UNSTATED price, not the stated one this row was about.** | — | ✅ done (the stated-price case); the unstated-price case is a new, separate open thread |
| 19 | ⭐⭐⭐ **APPLY TO THE 41 BRANDS THAT PUBLISH CATALOGUES** — Everlane · Boden · Tuckernuck · Universal Standard · Cuyana · Alo Yoga · Summersalt · Good American · Veronica Beard and more. ✅ **CJ account is active and she's applied broadly (2026-09-13) — Cashmere Boutique approved, Belk/Macy's/TJ Maxx/Marshalls/Talbots/Lands' End PENDING, worth watching.** | **HERS, and worth more than anything Claude can build** | ⏳ **OPEN — watch the pending queue** |
| 11 | ✅✅ ~~THE FINDER HAS NEVER BEEN SHOWN HER STYLE PROFILE~~ **GREENLIT AND CLOSED 2026-09-13 — AND IT TURNED OUT TO ALREADY BE BUILT.** Her original complaint: *"I like fitted clothing and many of them were shapeless."* ▶▶ **INVESTIGATED BEFORE BUILDING, PER HER OWN STANDING RULE, AND THE BUILD WASN'T NEEDED:** her fitted lean (0.70, from `_herDims()`) already feeds `_storeFit`, which is already wired into BOTH pickers — `curatedPicks()`'s Gate 2 (Wardrobe feed, filters out below-median stores) and `_findByHerShops` (the live finder's "nicer shops first" order, her 2026-09-10 ruling). **A fitted/relaxed *text* filter was considered and rejected — her own stylist correction: fitted dresses rarely say "fitted," so it's not a usable search word; STORE CHOICE is the real signal** (her examples: Express/Revolve/Alice + Olivia run fitted, Talbots/J.Jill/Gap run relaxed). ⚠️ **CHECKING HER OWN NAMED STORES AGAINST THE REAL TABLE FOUND ONE STALE SCORE:** Talbots sat at a neutral 6 relaxed/6 fitted, not grouped with J.Jill/Gap as she just described. **CORRECTED to 8 relaxed/3 fitted, her instruction** — moves her `_storeFit` score from 13.25 to 11.75, now correctly below the fitted cluster and beside Gap. **SHE CONFIRMED: keep browsing wide** (reorder only, never filter, on the live finder) — so nothing else changed there. `storepool.js` 49/49, verified with a direct `_storeFit` computation against her real profile. | — | ✅ done |
| 23 | 🛍️ **IMPROVE THE WISHLIST PAGE — HER ASK, 2026-09-10, ANSWERED 2026-09-12: THE FITTING ROOM.** She confirmed it's for comparison — fit, price, does it work with what she owns, is it worth the money — and greenlit building it the same session. **BUILT AND LIVE: a List View/Fitting Room toggle, same list, no second thing to save into.** Full build story (the reload-survival bug it caught, the three upstream photo gaps it fixed, the 24-check suite) is in `CLAUDE-archive.md`'s 2026-09-12 (second session) entry. ⭐ **A follow-up round the same session, also merged live:** the toggle's tappable-arrow indicator was rebuilt to match Wardrobe's real tabs after her first version came out wrong (arrow beside the label instead of stacked below it, per her catch), and "List" became "List View" so the pairing with "Fitting Room" reads as two views of one list. | — | ✅ done |
| 24 | ~~🔗 THE EDIT AS A SHAREABLE LINK~~ ✅ **BUILT AND LIVE — see row 24b right below. This row used to say OPEN and that was stale; corrected 2026-09-14 after a session almost re-offered it to her as unbuilt. `stylestar.app/edit` has worked since 2026-09-10.** | — | ✅ done |
| 25 | ~~🛒 AN AMAZON FINDS PAGE~~ ✅ **BUILT AND LIVE — see row 25b right below. This row used to say OPEN and that was stale, same shape as the row-24 correction; caught and fixed 2026-09-15. `stylestar.app/finds` has worked since 2026-09-10, 65 pieces in 10 categories, indexed.** | — | ✅ done |
| 24b | ✅✅ **THE EDIT IS A SHAREABLE LINK — BUILT AND LIVE 2026-09-10: `stylestar.app/edit`.** ▶ **SIX edits, not the three the routing note promised**, because sharing needs more than a route: the `netlify.toml` rewrite (200) · an `[[edge_functions]]` registration · `PAGES['/edit']` in `page-titles.js` · `_ROUTES` · `_PAGE_META` · an `_openRoute` branch · **and the sitemap entry (priority 0.9)**. 🚨🚨 **THE TRAP IT NEARLY SHIPPED WITH, AND IT WAS MEASURED: `_openRoute` MUST CALL `showDream()`.** Planting a bare `show('s-dream')` rendered **17 links on merchants she IS approved for completely UNWRAPPED** — earning nothing, on the one page she actually sends to people, **with every card looking perfectly normal.** ▶ **`scratchpad/editshare.js`, 26 checks, built around that money check and PROVEN TO BITE.** ⚠️ **The title and description live in TWO files that cannot import from each other; §4 of the suite asserts they match word for word.** ✅ **Verified on the SERVED file, not the deploy badge.** | — | ✅ done |
| 25b | ✅✅ **AMAZON FINDS IS BUILT AND LIVE — `stylestar.app/finds`, 2026-09-10. ⭐⭐ HER FIRST PIECES LANDED 2026-09-11 AND IT IS IN THE SITEMAP NOW (priority 0.9).** Her ask: *"let's go ahead and move the Amazon pieces that are currently on the Edit over the Finds page now"* — **the Badu stacking bangles $16.99 and the PRETTYGARDEN maxi $46.99, MOVED not copied, so the Edit went 35 → 33 and holds no Amazon piece at all.** ⚠️ **THE BANGLES STAY IN `WEEK_STARS` ON PURPOSE — her own *"I want to also feature some of them on Star of the week"*. That table was NOT touched.** ✅ **IN THE APP'S NAV SINCE 2026-09-11, HER CALL: *"let's go ahead and put it in"*** — the MENU's Shop group, directly beneath Style Star Edit, calling `openFinds`. ▶ **It was kept out of the sitemap while it was empty — a crawler that meets an empty page first tends to keep believing it is empty.** 🚨 **THE NAMING DECISION, AND IT IS THE PART THAT MATTERS: THE HEADING SAYS *AMAZON FINDS* AND THE PATH SAYS `/finds`, DELIBERATELY DIFFERENT.** Her words: *"I want it to be Amazon Finds or something with Amazon in it FOR NOW. If later we get Target or kohls approved maybe could change."* ▶▶ **A HEADING IS FREE TO CHANGE; A PATH CAN NEVER MOVE ONCE SHARED (her own standing rule). Separating them is what makes her "maybe change later" actually possible.** ⚠️ **RENAME THE HEADING FREELY. NEVER RENAME THE PATH.** | — | ✅ live, **65 pieces in 10 categories** (2026-09-12: +2 In My Kit pieces, then 25 title renames + 11 store-column brand clears; **2026-09-13: +12 new pieces, two new categories (Travel, More Favorites), two moves (3-Piece Luggage Set and 15X Lighted Magnifying Mirror, In My Kit → Travel — the 2-in-1 Handheld Travel Steamer stayed, her explicit call) and three price fixes** — the Steamer 42.99→43.99, the Straw Tote 7.99→8.99, the Lacoste Classic Polo 78.41→70.57 — all applied via the CSV batch importer, matched by ASIN, verified with `findscsv.js` 50/50, `findspage.js` 102/102 and `linkwatch.js` 27/27), indexed. **UPDATED
2026-09-22: 73 pieces now** (Kitten Heel Mules joined Shoes, a Freestanding Pull Up Bar joined Fitness &
Active Things — same CSV-importer pattern, same three suites still green). ⭐⭐ **AND A SEARCH BAR WAS
BUILT AND SHIPPED THE SAME DAY — her ask, prompted by a real user catch: her friend Carrie wanted shoes
and gave up scrolling before she found them.** 🚨 **THE LOAD-BEARING DESIGN CHOICE: THE SEARCH MATCHES
THE CATEGORY HEADING, NOT JUST THE ITEM TEXT.** Measured before building: NOT ONE Shoes-category item
name or note contains the literal word "shoe" (mules, sandals, boots, sneakers, espadrilles) — so a
plain text-only search for "shoes" (Carrie's own real word) would have found NOTHING, the exact failure
this was built to fix. Scoped to `#s-finds` only, hand-written outside the `FINDS:ITEMS` markers so the
CSV importer never overwrites it. Resets on every `openFinds()` so a returning woman never lands on her
last visit's filter. `scratchpad/findsearch.mjs`, 20 checks, real Chromium against the real page.
🎉 **A SECOND REAL, EXTERNAL TESTER, SAME DAY — RELAYED BY A FRIEND, NOT CATH HERSELF.** Her friend told a
coworker about Style Star; the coworker went through it and sent feedback back through the friend. She
independently hit the EXACT SAME scroll-to-find-Shoes problem as Carrie, and asked for *"add photos and
categories to top of Amazon."* ▶▶ **THE CATEGORIES HALF IS BUILT AND LIVE THE SAME SESSION — a
quick-jump pill nav** right under the search bar, one pill per real `.dc-cat` heading (rendered from the
live DOM, never hardcoded, so it can never drift when the CSV adds/renames a category), scrolls with
clearance below the fixed MENU chip, and clears any active search first so a jump never lands on a
filtered, empty-looking section. `scratchpad/findscatnav.mjs`, 8 checks. **Two independent real users
hitting the identical complaint on the same page, same day, is a strong signal — worth remembering as a
case study the next time "is this really a problem" comes up.**
✅✅ **THE PHOTOS HALF ISN'T BUILT YET, BUT HER OWN RULE AGAINST IT IS GONE — SAME SESSION, HER WORDS:
*"I don't want to keep that as a rule. If we could use Amazon photos that would be amazing."*** ▶ **See
the AMAZON section above for the full detail** — the gate is real and unmoved (Amazon's Creators API,
10 qualifying sales in a trailing 30 days, and she has to check Associates Central herself for a "Join"
button before anything can be built). **Two independent testers wanting this the same day is exactly
the kind of real feedback that changed her mind — worth remembering as a case study for how her rules
get revisited, not just set once and left.**
⭐ **AND THE SCROLL-HINT FOLLOW-UP, SAME SESSION: she asked whether the category pill row needs an arrow
so a woman knows it scrolls sideways.** Built a soft right-edge fade instead of a literal arrow icon (an
arrow reads as a tappable button, the wrong invitation for a sideways swipe) — matches the same "edge
peek" affordance her Wardrobe/Trending carousels already use, just reinforced since a text pill's peek
is a subtler cue than a photo card's. Live, not static: clears itself once she has actually scrolled to
the last pill, verified with real before/after screenshots of the pill row.
▶ **THE OTHER TWO PIECES OF THIS SAME FEEDBACK, NEITHER STARTED, BOTH NEED HER INPUT BEFORE ANYTHING IS
BUILT:** (a) *"will it learn her style after a while?"* — a real, unbuilt personalization idea (an
adaptive profile that updates from what she saves/does over time), a genuinely large feature, not a
quick add — flag it, do not scope it without her. (b) *"After quiz no personalized findings"* — too
vague to diagnose blind (which screen, what did she expect to see, what did she actually see) — same
shape as the still-unconfirmed Heather/$8,900-dress thread: **chase the specific detail before building
anything**, do not guess at a fix for a secondhand, one-line report. |
| 12 | ~~The wall arrives in Google's order, not hers~~ ✅ **HER DECISION, BUILT AND LIVE 2026-09-10 — her ten dimensions order the browse row. Measured: Google sent `Old Navy > Nordstrom > Kohl's > Talbots`, she sees `Nordstrom > Talbots > Old Navy > Kohl's`.** | — | ✅ done |
| 13 | ~~The app promises before it knows it can deliver~~ ✅ **HER DECISION, BUILT AND LIVE 2026-09-10 — the stylist's sentence is HELD until there are cards to keep it with. Retires a FAMILY of faults, not one.** | — | ✅ done |
| 14 | ~~Affiliate shops should appear "somewhere in there"~~ ✅ **POSITION was already built (`_findSpread`, 2026-09-09). ⚠️ Her ruling was in NEITHER file; it is in the ledger now.** | — | ✅ done |
| 15 | ~~Her affiliate shops never appear at all~~ ✅✅ **HER CATCH AND HER DECISION, BUILT AND LIVE 2026-09-10 — the finder now searches HER OWN NIGHTLY FEED beside Google. Google will not surface her small luxury shops (0 of 120, then 0 of 33), so this was PRESENCE, not position, and no sort could ever have fixed it.** | — | ✅ done |
| 26 | ~~Wardrobe List showed her Ideas as 2 stacked rows, and a hoodie reached "Tops"~~ ✅ **HER CATCH 2026-09-13, BUILT AND LIVE SAME SESSION.** Her words: *"I don't want the search to come up with 2 different rows. I like how we set it up in chat where she gets one very long row to scroll through."* `_wdrMergeFindRow` now folds the live finder's cards into the SAME `.shop-grid.hscroll` her compare cards sit in, the moment the search resolves — one physical scroller, tested 9/9. ⭐ **Side effect that fixes her OTHER complaint on this same screen:** a dead search used to print "My search didn't come back..." even in `quiet` mode, because `quiet` was only ever read inside `_findBlockHtml`, never by the `search-failed` branch above it — the merge function deletes the wrap regardless of what it holds, so a dead search on Wardrobe is silent now, same as it should have been. **Separately:** a Coperni zip-up hoodie reached "Tops in your favorite colors" — same shape as the already-documented sweater bug, just never extended to hoodies/sweatshirts. Fixed on both halves: `data/slot-rules.json`'s `not` lists (to1–to5) and `_WDR_IDEA_EXCLUDE`'s to1/to2/to3 (added `to8`), verified against `scripts/test_slot_match.py` (1087/1087) and a direct hoodie-vs-tee check. | — | ✅ done |
| 27 | ~~A kids item on a women's shelf, and "White tops" came back with lots of colors and prints~~ ✅ **HER SECOND ROUND OF SCREENSHOTS, SAME SESSION, BOTH FIXED AND LIVE.** A "VERSACE KIDS Mini Polo" — fixed with a new `_KIDS_NAME` name-fallback guard in `scripts/rakuten_feed.py`'s `keep_row()`, mirroring the existing `_MENS_NAME` guard (12 new checks, `test_rakuten_feed.py` PART 7b), hand-dispatched the same session rather than waiting for the nightly ingest. The colour leak — `_wardrobeFindName` sent the whole compound label ("White tops") as `item` with the colour word never split into `req.colour`, so nothing was ever verified or rejected on colour — fixed with `_WDR_FIND_OVERRIDE` splitting the five colour-named rows into real `{item,colour}` requests, proven live against a captured network request (`wdrcolor.mjs`, 9/9). | — | ✅ done |
| 28 | 🚨 **"A FULL LOOK AT THE WARDROBE LIST SEARCHES" — HER ASK, SAME SESSION.** ✅✅ **ITEMS 1-3 BUILT, LIVE:** a permanent test (`scripts/test_slot_match.py`'s sibling-contamination sweep) that catches the WHOLE hoodie-bug shape rather than one instance of it, which found and let her fix two more real leaks (`ac5`/`ac6`/`ac7` workout tanks/tees/long-sleeves with zero separation; `fo5` lingerie terms leaking onto `to6` dressy tops; `fo4` specialty bras leaking onto `fo1`) — plus four more overlaps found and DELIBERATELY left alone, split into genuine design (to3's catch-all, a sundress also being casual, lace underwear also being comfortable) vs. a real measured structural gap in the matcher itself (recorded, not silently patched — see "WHAT IS OPEN FOR CLAUDE"). Two occasion-named rows (`dr3` "Work-appropriate dresses", `to6` "Dressy or going-out tops") now send a real shop search phrase instead of the whole sentence. ⏸️ **ITEM 4 KEPT ON THE LIST, HER OWN CALL:** *"yes please go ahead and build 1-3 and let's keep 4 on our list"* — the three-tier card-quality question (can she tell a verified feed card from an AI guess from a partial live-search result?) is deliberately still open, not built. | Claude built 1-3; item 4 is hers to green-light | ✅ 1-3 done, ⏸️ 4 parked |
🚨🚨 **THE BOARD IS NO LONGER CLEAR — SHE TESTED THE LIVE APP ON 2026-09-10 AND FOUND THREE THINGS.
Two are fixed and live; ROWS 11 AND 12 ARE HER OWN WORDS AND NEITHER IS STARTED.** ⚠️ **SHE ASKED FOR
THEM ONE AT A TIME — *"Ok let's go slow here one at a time"* — so do NOT bundle them, and do not start
either without her.** ▶ **Read the block below before
offering her anything else; the belted fork is the most valuable question on this page.**
▶▶ *The note that stood while rows 1-9 were all closed, kept because its advice is still right the next
time the board empties:* **EVERY ROW IS DONE. There is no approved next build.** ⭐ **The next session's job is to ASK — what her
testers said, and what a fitting room means to her — and let her answers set the work. See "WHAT CLAUDE
BUILDS NEXT" below, which is deliberately a list of UNAPPROVED options rather than a queue.**
⭐⭐ **AND 2026-09-10 FOUND THE ANSWER TO "WHAT DO WE DO WHEN THERE IS NO APPROVED BUILD": SHE BROUGHT
CONTENT.** Three Edit pieces in one sitting, each verified against the shop's own data before it shipped.
▶ **That is the highest-value thing she can do that needs no approval from anyone — her curation is the
moat, and it is the one half of this app Claude may never do for her.** **Offer it whenever the board is
clear.**

### 🏛️ BUSINESS & LEGAL
✅ **THE WHOLE LEGAL CHAIN IS NOW DONE:** LLC · EIN · trademark filed · **business bank account, credit
and debit cards** (confirmed by her 2026-09-08). ▶ **The 2026-06-28 sequencing decision — "legal chain
first, THEN affiliates" — is satisfied. Nothing legal blocks the money path any more.**
- ▶ **CLOSE THE SOLE PROPRIETORSHIP** — see its own section below for the full detail and the wording.
  Three parts: **(a)** loose-ends check (bank/PayPal/insurance/domain/social/client agreements still in
  the old name) · **(b)** close the Orange County business tax receipt — **BY EMAIL OR MAIL, NOT IN
  PERSON** · **(c)** cancel the fictitious name on Sunbiz, form CR4E001 **section 4 only**, mailed.
- ⏳ **DO NOT PAY the Your Fashion Friend renewal notice that just arrived.** The FL business tax year
  turns over **October 1**. ▶ **This is the only genuinely time-sensitive item on this whole page.**
- ▶ **GET A BUSINESS TAX RECEIPT FOR STYLE STAR LLC.** Call **407-246-2204** and ask three things:
  am I inside Orlando city limits · do I need the Home Occupation Application (one-time $50) · **should
  I apply before or after October 1** so I do not pay twice.
- ▶ **TELL HER ACCOUNTANT ONE DATE:** the day she stopped operating as Your Fashion Friend. It splits
  the year between a final Schedule C and everything under the LLC. **And ask about startup expenses** —
  the LLC is running at a loss and that is the tax-relevant part this year, not the $27.
- 🚨🚨 **INDIE LAW — A REAL, DOCUMENTED PATTERN OF FIVE ERRORS, PLUS A BROKEN PROMISE ON COMMUNICATION.
  UPDATED 2026-09-28, LIVE OPERATIONAL STATUS, NEVER ARCHIVES.** The 2026-08-05 "unresolved, nobody
  knows" framing above is STALE — replaced with the full, current picture:
  1. **The original Articles of Organization (filed July 27, 2026) misspelled her middle name** —
     "Catherine Bail Ellspermann" instead of "Bailey," in Articles III and IV, though both signature
     lines correctly read Bailey.
  2. **The EIN was issued August 4, 2026, but she wasn't told until August 17** — she found out
     incidentally, despite being told her account was being monitored closely.
  3. **Class 045 (personal stylist services) was missing from BOTH trademark applications**, despite
     being requested June 25, confirmed in writing June 30, and paid for July 2 ($2,100 for 3 classes
     × 2 marks). The drafts sent for her signature August 17 only carried 2 classes, $700 each — **she
     caught it herself by dividing the quote by the unit price** ($2,100 ÷ $350 = six filings, the
     drafts covered four) and refused to sign, since a class can never be ADDED to a TM application
     after filing, only removed. Corrected 3-class applications arrived within 24 hours; both filed
     2026-08-20 with all three classes (035/042/045), serials 50060992 (word) and 50060998 (logo).
  4. **The Operating Agreement was first delivered with an unfilled template placeholder**
     (`#Registered Agent Name#`) still in §1.2, in place of the registered agent's name. (Later
     completed and signed 2026-08-18 — this specific document is now clean.)
  5. **The Statement of Correction (Bail → Bailey), filed 2026-08-25, only fixed HALF the typo.**
     ✅ **VERIFIED DIRECTLY ON SUNBIZ, 2026-09-28**: the Registered Agent line now correctly reads
     "Ellspermann, Catherine Bailey," but the Authorized Member (AMBR) listing still reads "Catherine
     Bail" — the same underlying typo, left standing in one of its two spots in the filed record.
  ▶ **EVERY ONE OF THESE FIVE WAS CAUGHT BY HER, NOT REPORTED TO HER BY THE FIRM.** That consistency,
  not any single filing, is the real problem.
  🚨 **A SIXTH, SEPARATE ISSUE — COMMUNICATION, NOT A DOCUMENT — AND IT WAS ALREADY ESCALATED ONCE
  BEFORE.** On 2026-08-25 an email signed only "Warmly, Indie Client Care Team" (no name) directly
  contradicted one Almira had sent the day before, and separately contradicted what Amber had told her
  by phone (that Almira personally was handling her file). Cath sent a firmer email 2026-08-28 asking
  for named, signed updates going forward; Almira replied in writing: *"All communications will be
  coming from me."* **That has not held** — the Sept 28 Sunbiz discovery (item 5 above) is the same
  "found it myself" pattern continuing, a month after that promise.
  ⚠️ **HER SON (a 2nd-year law student) said this pattern could rise to a state-bar complaint — logged,
  never acted on by Claude.** Whether it's bar-complaint-worthy is a real legal judgment for her or an
  independent attorney, never Claude's to weigh in on.
  ✅✅ **SHE SENT A FULL, DOCUMENTED EMAIL TO AMBER AND ALMIRA, 2026-09-28**, naming all five errors plus
  the communication breakdown, and asking for: (1) the Member-listing correction filed, with written
  confirmation and a copy of the filed document; (2) an explanation of what's changing to prevent
  further errors; (3) consistently signed, named updates going forward, as already promised once; (4) a
  **$500 service credit** for the repeated mistakes and her own time spent catching them.
  ▶ **NEXT SESSION: ask whether Indie Law replied, and to what.** A written, specific reply (the
  correction actually filed, a real explanation, consistently signed updates from here) is a real fix.
  Another vague or unsigned reply, or silence, is the same pattern continuing — at that point it's worth
  revisiting the "switch firms" question plainly with her, not deciding it for her.
  ⚠️ **Total paid to Indie Law to date: $6,229** ($3,999 TM Max service fee + $130 FL LLC filing +
  $2,100 USPTO filing fees) — none of the five errors actually cost her money in the end (all caught
  before real harm), which is why the $500 ask is framed as compensation for her time and the repeated
  pattern, not a specific dollar loss.
  ▶ **Banks often want the operating agreement, and she now HAS the bank account — so ask whether they
  accepted it as-is, which tells us how urgent the fix is.**
- ▶ **WATCH FOR THE TRADEMARK "FINAL ACTION STEPS" EMAIL.** It will need her signature/declaration and
  **it is REAL** — ⚠️ **distinguish it from the scam wave**, which is still live: any LLC-related ask for
  money that is not from Almira, the State of Florida directly, or the IRS is junk.
- ▶ **SOMEDAY, ZERO URGENCY: a registered-agent service (~$100/yr)** would keep her home address off
  FUTURE public filings. She is her own registered agent today, which is why the scrapers found her.

### 💰 THE MONEY PATH — live status
💵 **EARNINGS TO DATE: $27 in the Rakuten dashboard. Everything else has been an expense.** (Her figure,
2026-09-08.) ▶ **Recorded because it is live operational status, and because it is the honest baseline
that makes any future number mean something.**
- 🚨 **A NEW SCAM PATTERN, 2026-09-18 — SAME FAMILY AS THE LLC SCRAPER WAVE, NOW TARGETING THE AFFILIATE
  SIDE.** An email claiming to be from DVF's "Director, Digital Marketing" arrived asking her to update
  Rakuten text-link IDs to new `dvf.com` collection URLs. ⚠️ **IT ARRIVED AT HER PERSONAL EMAIL, NOT HER
  RAKUTEN-REGISTERED ONE.** Checked against her real Rakuten dashboard: **nothing there matches it.**
  ▶ **TREATED AS NOT LEGITIMATE. NOT ACTED ON.** Her public affiliate relationships (which stores she
  carries) are visible on stylestar.app, which makes a real partner name a plausible impersonation
  target — same mechanism as the Sunbiz-scraped LLC junk mail. ⚠️ **STANDING RULE, EXTENDED: any
  affiliate-partner email is verified against the actual network dashboard (Rakuten/CJ/AWIN) before
  anything in it is acted on — never the email alone.** ▶ **Nothing in the app's build uses Rakuten's
  named marketing text-link kit anyway** — her DVF placement is one specific product page (the Jeanne
  Silk Jersey Wrap Dress, Star of the Week), wired through `_affMid`/`_affUrl`, not a collection banner
  — so even a legitimate version of this email would need her curation call, not a code change.
- ⭐⭐ **OPEN THREAD, 2026-09-14: AN AMAZON STOREFRONT + PINTEREST, ENTIRELY OFF THE APP.** Her own
  idea, sharpened into a plan — a free Amazon Storefront (`amazon.com/shop/...`) fed by Pinterest, kept
  structurally separate from Style Star so the app never reads as "an Amazon shop" while still cashing
  in on the Associates relationship. Full build-order plan published as an artifact, **"Storefront &
  Pins"**: https://claude.ai/code/artifact/fc215634-9e09-4e2d-b93e-fd144312d6c9 — she said *"I
  definitely want to do this... let's explore this in detail."* ⚠️ **This is hers to execute** (Associate
  Central + Pinterest, no app code), with Claude drafting Collection names/captions when asked, same
  "Claude organizes, she picks" rule as the Edit.
  🚨 **CORRECTED, SAME DAY, BY CHECKING HER REAL DASHBOARD RATHER THAN ASSUMING: STOREFRONT IS NOT PART
  OF A STANDARD ASSOCIATES ACCOUNT.** She screenshotted her actual Associates dashboard (`stylestar01-20`)
  — no Storefront under Tools (SiteStripe, Link Checker, Product Advertising API, Manage Your Tracking
  IDs, CreatorsAPI) or Account (password, profile, tracking IDs, payment/tax). **Storefront belongs to
  Amazon's separate INFLUENCER PROGRAM**, unlocked by linking a public social account (Instagram is the
  fit for her) and getting approved on it — not something Associates approval grants automatically. The
  artifact is updated to reflect this: step 1 is now *apply to the Influencer Program*
  (`amazon.com/amazoninfluencerprogram`), not *build the Storefront directly*. ⚠️ **Amazon does not
  publish an exact eligibility bar — the application itself is how she'd find out.** Pinterest and the
  rest of the plan are UNCHANGED; only the Storefront's own first step moved.
  ⏸️ **SHE SAID "I need to think on this" — PAUSED, NOT DECLINED.** Do not push it forward on her behalf.
  🚨🚨 **UPDATED 2026-09-21 — THE FIRST STEP DISAPPEARED, CONFIRMED ON HER REAL DASHBOARD, NOT ASSUMED.**
  She received Amazon's own approval email, which told her plainly to "Set up your Storefront" — directly
  contradicting the 2026-09-14 finding. Rather than trust either source blind, she screenshotted her live
  Associates dashboard: a banner reads **"NEW FOR YOU — Associates now have Storefronts,"** with a
  **"Set up now"** link. ▶▶ **AMAZON HAS ROLLED STOREFRONTS OUT TO REGULAR ASSOCIATES SINCE THE 09-14
  CHECK. That finding was correct when it was made — this is a genuine platform change, not a stale
  note.** ⚠️ **So the Influencer Program step is GONE — she can set up her Storefront directly from her
  own account today, no separate application.** The plan artifact is updated to match:
  **https://claude.ai/artifact/Y8nANywZfPbbN35CZmhAyN** (same document, new link — step 1 now reads "Set
  up your Storefront directly").
  ✅✅ **UPDATED 2026-09-22 — SHE HAS STARTED, FOR REAL.** Her words: *"I have added lots of things to
  amazon storefront and also pinned them on pinterest."* ▶▶ **THE PLAN MOVES FROM "NOT STARTED" TO
  "UNDERWAY."** Steps 1 (Storefront setup), 2 (Collections/items) and 5 (pins) are in motion, her own
  pace, unprompted. **TWO THINGS WORTH CONFIRMING WITH HER NEXT, since they're easy to skip and matter:**
  (a) the required Associates disclosure sentence on the Storefront bio AND on every pin description
  (step 6) — Amazon and Pinterest both require it, not just this plan; (b) cross-linking the bios
  (step 7) — Pinterest bio → Storefront, Instagram bio → Storefront — since that's what turns two
  isolated posts into an actual funnel. ▶ **Ask her directly rather than assuming either is done.**
  ⚠️ **HOW THE PINS ACTUALLY GOT MADE, CORRECTED 2026-09-22 SO IT ISN'T MISREAD LATER: she made
  collages INSIDE the Amazon Storefront tools, then used Storefront's own built-in share-to-Pinterest
  tool to post them** — not a separate Pinterest-side creation step. ▶ **So Storefront and Pinterest are
  more tightly linked in her real workflow than the plan artifact's step-by-step implied** (it reads as
  two separate builds); worth knowing before rewriting that document again.
  🚨 **NEW OPEN QUESTION, 2026-09-22: SHOULD STYLE STAR ITSELF LINK OUT TO HER AMAZON STOREFRONT?** She
  asked directly. ⚠️ **THIS IS IN REAL TENSION WITH THE PLAN'S OWN FOUNDING REASON, WRITTEN ABOVE IN THIS
  SAME THREAD: "kept structurally separate from Style Star so the app never reads as 'an Amazon shop.'"**
  A link from the app's main nav/menu would cut directly against that. ▶ **A NARROWER MIDDLE GROUND,
  OFFERED NOT BUILT: a link from `/finds` only** — that page is already fully Amazon-branded and
  disclosed, so a Storefront link there widens an already-Amazon page rather than making the REST of the
  app (home, quiz, chat) read as one. **Not started. Her call, and she should be told plainly this
  reverses part of a decision she made deliberately, not just "sure, easy add."**
  ▶ **SEPARATELY, WORTH HER OWN CHECK: pins made through Storefront's own share-to-Pinterest tool likely
  already carry the Storefront as their OWN destination link** (that is normally how a shopping
  platform's native share button works) — if so, the "cross-link the bios" ask (step 7) is really about
  the PROFILE-level bio link, not the individual pins, which may already point where they should. **Ask
  her to tap "Visit site" on one of her new pins and say where it lands, before assuming step 7 is still
  fully open.**
  ✅ **DECIDED, 2026-09-22: YES — LINK, SCOPED TO `/finds` ONLY.** She asked to decide it; the narrower
  middle ground above is the call, confirmed.
  ✅✅ **BUILT AND LIVE, 2026-09-22 — SHE SENT THE REAL URL.** She shared her actual share link
  (`a.co/d/0bZozPdX`), which resolved to the canonical `amazon.com/shop/stylestar01` — confirmed by
  its redirect, not guessed. ⚠️ **HER SHARE LINK'S OWN `tag=` PARAM WAS NOT HER REAL `_AMZ_TAG`** (it
  carried a different auto-generated social-share tag, `onamzstyl0e7f-20`) — stripped along with the
  rest of the share-specific tracking (`ref=`, `social_share=`, `language=`), keeping only the bare
  `amazon.com/shop/stylestar01` path as the source. ▶ **A new `<a id="findsStorefrontLink">` sits in
  `/finds`'s closing section**, after the existing Edit and Trending crosslinks, reusing `.dc-trend-link`'s
  teal style rather than new CSS: *"See more of my Amazon picks in my Storefront →."* **The href stays
  RAW in markup** (same pattern as `_wlDecorateEdit()`'s Edit items) — `openFinds()` runs it through
  `_affUrl()` at runtime so it always carries her CURRENT `_AMZ_TAG`, never a value frozen at build time,
  and `_affUrl` never double-tags so reopening the page is safe. **`scratchpad/storefrontlink.mjs`, 9/9**,
  proves the live tag, the `rel="sponsored noopener"`, the wording, no double-tag on reopen, and that the
  existing two crosslinks were untouched. ⚠️ **A GENUINE "PIN THE RULE, NEVER THE STRING" HIT WHILE
  BUILDING THIS:** `findspage.js` asserted the Finds/Edit closing section carries EXACTLY 2 welded arrows
  — true before this link, and legitimately 3 on `/finds` now that it has a third crosslink. Rewritten to
  assert every crosslink has a welded arrow, whatever the count, rather than a number she is now free to
  grow — **102/102 clean after the fix.** Sitemap restamped (`sitemap-lastmod.js --write`) for the
  content change. ⚠️ **SCOPED TO `/finds` ONLY, PER HER DECISION** — the app's main nav still never
  mentions the Storefront, so the rest of Style Star does not read as "an Amazon shop."
  🚨🚨 **THE DESIGN WENT THROUGH FOUR ROUNDS THE SAME DAY BEFORE SHE APPROVED IT — MERGED LIVE
  2026-09-22.** Final state, both the small top copy (right under the search/category controls) and
  the big bottom copy: a FILLED pill, background `#ECBD83` (her page's own exact tan, `html.finds-
  velvet`'s bleed colour), dark text `#4a463e` (already used for `.dc-xlink` on this same page, 5.44:1
  on this tan), and a real stroke-based SVG arrow icon (the same one `.mall-go` already uses,
  `stroke="currentColor"` so it always matches the button's own colour). **What each round actually
  fixed, so the reasoning isn't lost:**
  1. First build: gold `#C8971E` outline, text-glyph arrow welded to the last word via `.nb`. She
     said the arrow was too small/low.
  2. Enlarged the arrow with `vertical-align:middle` — **still wrong on her real phone.** Root cause:
     `text-transform:uppercase` doesn't change a font's actual x-height, so `vertical-align:middle`
     was centering against the wrong reference box for what LOOKS like cap-height text.
  3. Rebuilt the arrow as its own flex child so the button's `align-items:center` would center it by
     a real box instead — **still wrong.** Root cause, only found here: the Unicode `→` GLYPH ITSELF
     sits low in its own em-box in this font, invisible at normal text size, obvious once enlarged.
     No amount of container-level alignment can fix a font's own glyph placement.
  4. Swapped the text arrow for a real SVG icon (reusing `.mall-go`'s exact path) — an SVG's viewBox
     is genuinely symmetric, so flex centering finally had a real shape to center, not a font's guess.
  ⚠️ **THE COLOUR WENT THROUGH ITS OWN TWO ROUNDS, SEPARATELY:** she asked for the exact page tan as a
  thin outline/text colour first — flagged to her before building that this exact tan measures 1.73:1
  on white, under this file's own 4.5:1 text floor, but built and rendered anyway so she could judge it
  herself rather than being blocked on a rule she might have overridden anyway. She then asked to
  darken it (which incidentally also fixed the contrast problem, to `#A8681A`, 4.51:1) — but at that
  outline weight it read "greenish brown" to her, muddy despite passing contrast on paper. **Her own
  fix, and the right one: FILL the pill with the light, true page tan instead of using it as thin
  ink**, and put dark text on top for contrast rather than fighting a pale colour at text-weight.
  ⭐ **THE GENERAL LESSON, worth keeping for any future colour-as-text decision:** a colour that reads
  fine as a big flat fill can read muddy or washed out as thin text/outline at the same hex value —
  contrast math alone doesn't capture that, only rendering and looking does.
  `scratchpad/storefrontlink.mjs`, 21/21, covers the final state: real fill colour, real text colour,
  pill shape, both copies present and identically tagged, no double-tagging on reopen, existing
  crosslinks untouched.
  ⭐ **A FIFTH, SMALLER ROUND THE SAME DAY: she asked to enlarge the TOP copy specifically** (the small
  one under the search/category controls, for a woman who never scrolls) — *"Let's make the Amazon tan
  button slightly larger."* `.is-top` went from 8/16px padding, 10px text, 14px arrow to 10/20px, 11px,
  16px; still genuinely smaller than the bottom pill (11px vs 12px), so the size hierarchy holds. Shown
  as a full-page render (her ask, after a zoomed-in crop wasn't enough to judge it) before going live.
  `storefrontlink.mjs` 21/21, `findspage.js` 102/102. **MERGED LIVE 2026-09-22.**
  📱📱 **SHE POSTED THE STOREFRONT LINK TO INSTAGRAM, 2026-09-22 — LIVE OPERATIONAL STATUS, NEVER
  ARCHIVES.** ▶ **One real cleanup question came up first and is worth keeping as a general note for any
  future share link she generates from the Amazon app: a link copied via Amazon's own "Share" button
  carries a one-time `ccs_id=` tracking token bolted onto her real, permanent `tag=stylestar01-20` — same
  family as the `onamzstyl0e7f-20` share-tag substitution caught 2026-09-22 earlier the same day.** The
  `ccs_id` isn't harmful, it just isn't hers to keep; she was told to always post the clean
  `https://www.amazon.com/shop/stylestar01?tag=stylestar01-20` (identical to what the app's own button
  uses) rather than whatever a fresh share action generates. **This is now real, live promotion of the
  Storefront — the first time it's been pushed to her actual audience, separate from her own in-app
  building of it.**
- 🚨 **AWIN — CHECKED BY HER 2026-09-15: UNDER ARMOUR DECLINED, Jackie Mack Designs and TERI JON still
  PENDING.** ⚠️ **NONE of the three would have fixed the price problem anyway** — activewear, jewellery
  and eveningwear respectively (her own correction, and the measurement upheld it) — so this decline
  costs the app nothing strategically, same shape as the Pura Cashmere CJ decline.
  ✅ **SHE APPLIED TO A BATCH OF NEW AWIN ADVERTISERS THE SAME SESSION, 2026-09-15 — CONFIRMED SENT:**
  Marks & Spencer US · Vuori · lululemon (already one of her 133 scored stores, just not earning yet —
  the strongest of the batch) · Southern Tide · The Noli Shop · Ripley Rader · Mestiza New York ·
  Stella & Dot · Victoria Beckham · Yellow The Label · Dress The Population (genuinely accessible-luxury
  priced, a real fit for the affordability gap). **All PENDING, no replies yet as of end of session.**
  ✅ **CONFIRMED 2026-09-18: UNTUCKit and Torrid also went out.** All 13 of the 2026-09-15 AWIN
  batch are now confirmed applied. Torrid is still the one worth watching closest: plus-size (10-30),
  affordable, a real gap in her feed.
  🚨 **CHECKED WITH HER 2026-09-18: SHE HAS CHECKED EVERY AWIN AND CJ DASHBOARD HERSELF — NOTHING HAS
  MOVED.** Her words: *"I have checked dashboards on all - and nothing more. No acceptions or
  rejections. Applications just sitting there."* ⚠️ **THIS IS STILL NORMAL, NOT A BAD SIGN** — only 3
  days since the AWIN batch (09-15) and 5 since the CJ batch (09-13); advertiser review commonly runs
  1-4 weeks on both networks. **Nothing here suggests a problem. Re-check again in another week or two
  rather than every session** — a dashboard that hasn't moved in 3-5 days is not new information.
  🚨 **BOOHOO WAS CAUGHT AND SKIPPED, NOT APPLIED TO** — it is fast fashion (their own overview: "hundreds
  of new pieces added every week"), the same category as Shein/Temu/Cider/Princess Polly/Meshki/
  Peppermayo/Cotton On, all of which she explicitly excluded 2026-07-27. **A real example of the
  store-pool exclusion rule catching a live case before it wasted an application — the rule worked.**
- ✅✅ **CJ — ACCOUNT ACTIVE (2026-09-12), FIRST ADVERTISER APPROVED (2026-09-13): Cashmere Boutique**,
  added to `STORES` AND NOW EARNING (2026-09-13, same session — she supplied a real CJ link and
  link-wrapping is live, see "THE MALL NOW HAS ALL EIGHT..."). ⏳ **A broad set of other applications are
  PENDING — Belk, Macy's, TJ Maxx, Marshalls, Talbots and Lands' End are the ones worth watching** (real
  mid-market/department-store names, unlike the rest of the luxury-adjacent queue) — each just needs its
  own real link pasted the same way the moment it approves.
  🚨 **CHECKED WITH HER 2026-09-15: STILL NO REPLY FROM ANY OTHER ADVERTISER.** Her words: *"I have not
  gotten any emails back from CJ. I applied to a lot of their stores. The only one we got back right
  away was Cashmere Boutique. The rest are no reply."* ⚠️ **THIS IS NORMAL, NOT A BAD SIGN — only 2 days
  since she applied (2026-09-13), and Cashmere Boutique replying same-day was the fast exception, not
  the standard.** Advertiser review on CJ commonly runs 1-4 weeks, and **many advertisers never send an
  email either way** — approval and decline both often show up ONLY as a status change inside CJ's own
  dashboard (the Advertiser Relationships / My Advertisers screen), never as a message to her inbox.
  ▶ **THE ACTIONABLE ADVICE: check that dashboard screen directly for each pending program's real status
  (Pending/Approved/Declined) rather than waiting on email — email silence proves nothing either way.**
  This session has no CJ login and cannot check it for her. ⚠️ **DO NOT read "no reply" as a decline or
  tell her anything is wrong** — nothing here suggests a problem yet; re-check in a week or two if the
  dashboard itself still shows Pending.
  🚨 **SHE CHECKED THE DASHBOARD HERSELF, SAME SESSION 2026-09-15, EXACTLY AS ADVISED — 2 OF HER
  APPLICATIONS SHOW DECLINED, THE REST STILL PENDING.** Screenshotted from her own CJ Advertisers screen
  filtered to "Declined Applications": **Ashley Stewart** (7866290, women's, "Manual application
  review") and **Pura Cashmere** (7992973, women's, "Manual application review"). ⚠️ **CJ shows no
  decline REASON on this screen — not guessed at.** ▶ **WORTH SAYING PLAINLY: Ashley Stewart is a real
  loss for the specific thing this file keeps flagging as missing (a genuine mid-market, plus-size-
  focused women's retailer) — Pura Cashmere is a small luxury cashmere label, closer in kind to shops
  she already has, so that decline costs the app much less.** Same likely cause as her other declines
  this file already tracks (Impact, Bloomingdale's, Shopbop) — traffic, not the app or the policy pages
  — though CJ gave no stated reason so this is the pattern, not a confirmed fact. ▶ **BOTH ARE
  REAPPLYABLE FROM A STRONGER POSITION LATER, COSTS NOTHING** — same standing advice as the other
  single-advertiser declines. ⚠️ **Everything else she applied to on CJ is still genuinely Pending, not
  silently declined** — the dashboard check answered exactly the question it was meant to.
- ▶ **NORDSTROM CREATORS** (`nordstromcreators.com`) — door 2 for Nordstrom, when her follower count is
  not the weakest thing she brings.
- ▶ **REAPPLY to Impact, Bloomingdale's and Shopbop** from a stronger position. All three declined for
  **TRAFFIC**, not for the app. Costs nothing.
- 🚨 **AMAZON LAST.** 3 qualifying sales within 180 days **of APPROVAL**. Applying with no users burns
  the window for nothing.
- ⚠️ **WHAT ACTUALLY FIXES THE PRICES: a mid-market GENERALIST or a department store.** Every fed store
  is `$$$`/`$$$$` (dress median $398). **That is users, not an application.**

### 🛠️ THE APP — things Claude can build
- ✅✅ **Shop your Style — BUILT 2026-09-09**, both forks answered by her first. **Its spec is in the
  STANDING REFERENCE section below; the build story is in `CLAUDE-archive.md`.**
- ▶ **A SPEND CAP + CACHING for SerpApi.** ⭐ **THE CACHING HALF LANDED WITH SHOP YOUR STYLE** — a repeat
  of the same question on that screen now costs nothing (`_FIND_CACHE`, opt-in, that screen only). ⚠️ **A
  cap is still unbuilt, and her stance on it has not moved: WARN, NEVER BLOCK.** ~15¢ per shopping question and it is the app's **first
  per-user cost**. Her stance is VALUE FIRST and is not to be re-litigated. Caching first (repeat
  questions cost nothing), then a warning before the month runs out — **NOT a block.**
- ▶ **FIX THE FLAKY `curated.js` CHECK PROPERLY** — *"never ruffles" removes the ruffled item* reports
  64/1 and is **time/state dependent, NOT a regression** (proven against `097585b`). 🚨 **Fix it with an
  isolated context, NEVER by loosening the assertion:** it guards the never-wear list, which exists
  because of a box of shift dresses, and a test that cries wolf on THAT rule teaches the next session to
  wave it through.
- ✅✅ **DONE 2026-09-08 — "STORE-POOL ELIGIBILITY" NOW HAS A REAL TEST: `scratchpad/storepool.js`, 47
  checks.** ▶▶ **AND THE PREDICTION THIS LINE CARRIED CAME TRUE ON SCHEDULE.** It said the row *"becomes
  load-bearing the moment an eighth merchant is wired in"* — **COUTR was approved that morning and is
  the eighth.** The suite asserts every ingested merchant resolves to a real `STORES` key, carries her
  ten dimensions in range, has a price tier and archetype; that her three business-model exclusions
  (boxes, rentals, fast fashion) are absent by name; that every store has an https search url; and that
  every feed merchant known to sell menswear is scoped to women. **A knowingly untabled merchant now
  needs a named reason in `KNOWN_UNTABLED`, so an exception is a decision on the record, not a gap.**
- ✅✅ **DONE 2026-09-08 — THE WATCHDOG NOW WATCHES THE SURFACES SHE MAINTAINS.** She asked for it the
  moment it was offered: *"yes let's do the watchdog next. great idea, thank you for suggesting it."*
  ▶ **`scripts/check-product-urls.js` now reads all THREE surfaces**, via `scripts/lib/curation-links.js`
  (parsers kept separate so they can be tested with no network): the **Star of the Week queue**, the
  **Style Star Edit**, and the frozen catalog. **`scratchpad/linkwatch.js`, 27 checks.**
  🚨🚨 **FOUR SURFACES FROM 2026-09-11 — AMAZON FINDS JOINED, AND THE WAY IT JOINED IS THE LESSON.**
  `collectEdit` split the WHOLE source on `<div class="dc-item">`, which was correct while one screen
  used that markup. **The Finds page uses the same blocks, so the moment her first two pieces landed,
  her Finds pieces were filed under *"THE STYLE STAR EDIT"* — in a report whose only job is telling her
  which page to go and fix.** ▶ **Both parsers are SCOPED BY SCREEN now (`s-dream` / `s-finds`),
  `SURFACE` has a `finds` row, and the report loop and `--only` know it.** ⚠️ **A THIRD CURATED SCREEN
  WILL DO THIS AGAIN: with no slice and no `SURFACE` row, its pieces vanish from the report with NO
  error.** ✅ **So `linkwatch` now asserts the two screens' counts ADD UP to every `.dc-item` in the
  file — an unwatched screen fails the suite instead of going quiet.** ⭐ **The failure that started it
  was the good kind: `collected 33 of 35`.**
  ⏰ **IT RUNS ITSELF — `.github/workflows/curation-links.yml`, SATURDAYS 14:00 UTC.** ⭐ **Saturday is
  measured, not picked: the Star rotates on a SUNDAY boundary, so a dead piece is caught while it is
  still NEXT week's Star** — she gets a day to swap it, instead of finding out after a woman has seen it.
  **The job FAILS on a death in the Star or the Edit (which is what makes GitHub email her) and
  deliberately does NOT fail on the frozen catalog**, because she stopped maintaining that list on
  purpose and a quiet death there is an accepted cost, not a task.
  🚨🚨 **AND THE MEASUREMENT THAT SHAPED THE JUDGEMENT, BECAUSE IT CORRECTED AN ASSUMPTION.** The
  sold-out Serpui and the in-stock Saint Laurent were compared as real pages:
  | page | JSON-LD OutOfStock / InStock | prose "sold out" |
  |---|---|---|
  | Serpui (dead) | **1 / 0** | 4 |
  | Saint Laurent (**healthy**) | 0 / 1 | **2** |
  ▶▶ **THE HEALTHY PAGE SAYS "SOLD OUT" TWICE** — stores print it on size rows and on recommended
  products. **So prose is noise, and the original script's rule of sending prose to NEEDS HER EYE and
  never to BROKEN was right and is kept.** ▶ **Only `schema.org` availability — a product-level,
  machine-readable claim by the retailer — may condemn a piece on its own.** Both signals present means
  variants differ, which is her eye, not ours.
  ⚠️⚠️ **AND ONE MORE THING THE FIRST REAL RUN CAUGHT: AN AUTHORITATIVE *POSITIVE* MUST OUTRANK THE
  PROSE.** The live Saint Laurent Star was being demoted to NEEDS HER EYE on a page whose own data says
  `InStock`. ▶ **A report that flags healthy pieces is a report she stops reading — which is how a
  sold-out Star survived on screen in the first place.**
  ✅ **PROVEN AGAINST THE REAL PAGES: the Serpui reads OUT, the Saint Laurent reads IN.** It would have
  caught what she caught.
  ⚠️ **THE HONEST LIMIT, SAY IT PLAINLY: it can only judge what a retailer lets a script read.** On the
  first full run **9 of 31 Edit pieces and 3 of 9 Stars were readable**; the rest are bot-walled (403,
  or a 200 challenge) or render client-side. **That is the NEEDS HER EYE bucket working as designed, not
  a fault** — but it means the watchdog is a safety net under her eye, never a replacement for it.
  ▶ **FOUND ON THE FIRST RUN, both in the FROZEN catalog so neither is a task:** `p100` Universal
  Standard Dune Linen Blend Shirtdress is **sold out**, `p016` AllSaints Frances Long Sleeve Fitted
  Shirt is a **404**. **Nothing dead on the Star or the Edit.**
- ▶ **DRAFT THE TWELVE RAKUTEN MERCHANT ENTRIES** with `scripts/store-draft.js`, show her the
  neighbours, she corrects. Her standing ask: *"I want to be able to get approved for more affiliates and
  be able to add them without having to go through all."*
- ▶ **COUNT HOW MANY OF HER 108 RUN ON SHOPIFY.** Free, unmeasured, nobody has done it. Shopify stores
  publish a public product file with **exact variant size + stock** — real width/size truth for the DTC
  half of her list.
- ✅✅ **THE FOUNDER STORY ON THE HOME PAGE IS BUILT — THIS LINE SAID "STILL NOT BUILT" AND THAT WAS
  FALSE, CAUGHT BY CATH 2026-09-09.** ▶ It is live in `s-wel`, in her own first person: *"Hi, I'm
  **Catherine**, a personal stylist helping women feel confident in what they wear for over 20 years.
  Style Star is an app guided by my real expertise, not a faceless algorithm. I created this with all my
  love & intention ♥"* — and **"Catherine" IS the link to My Story** (`.hm-founder .fnm`, Dancing Script
  with a gold underline, `onclick="showStory()"`), so the *"Read my story →"* this line kept asking for
  is already there **as a signature rather than a button.**
  🚨 **THE LESSON IS THIS FILE'S OWN, FOR THE THIRD TIME: A STALE NOTE WAS READ BACK TO HER AS FACT.**
  Same family as the Zara row that nearly cost her scores. ▶ **When a line here says something still
  needs doing, GREP THE CODE BEFORE SAYING IT OUT LOUD.**
  ▶ **THE ONE THING GENUINELY STILL OPEN, and it is HER EYE not a measurement:** a gold-underlined name
  is a *subtle* affordance, and her mum's 2026-07-26 test is the warning (grey text read as disabled; she
  never found the tab). **Whether a stranger knows Catherine is tappable is a judgement call — offer to
  render it both ways, do not add chrome to the hero unilaterally.**
- ⏸️ **THE FITTING ROOM / SAVED-ITEMS LIST — PARKED BY HER, 2026-09-09, AND SHE ASKED FOR THE THINKING
  TO BE KEPT.** Her words: ***"Let's talk more about the wishlist fitting room thing later please save
  all of those thoughts."*** ▶ **So this is an OPEN THREAD, not a build. Do not start it; do resurface
  it.** Her framing: ***"like a fitting room holding area sort of but not sure how to differentiate it
  from the wishlist."***
  🚨🚨 **FIRST, THE STALE NOTE THAT USED TO SIT HERE, BECAUSE IT WAS WRONG AND SHE NEARLY GOT A SECOND
  LIST BUILT ON IT.** This line said *"hearts save CATEGORIES, she described saving a SPECIFIC card"*.
  **FALSE — checked in the code 2026-09-09.** `wishToggle()` already stores a SPECIFIC piece:
  `{id, name, store, search, url, price}`, and `_wlSaveBtn` is already on the shop rows, the shop cards,
  the wardrobe shelves and the Star of the Week. ▶▶ **SHE ALREADY HAS THE FITTING ROOM. IT IS CALLED THE
  WISHLIST.**
  ✅✅ **THE REAL GAP IS CLOSED — BUILT 2026-09-09.** `_findCard` carries the **EXISTING** `_wlSaveBtn`
  now, on every card of the row, checked and browse alike, and the wishlist entry carries `image`. ▶ **So
  the piece the fitting-room view was waiting on exists: saved pieces now have photographs.** Nothing
  renders them yet, on purpose — that IS the parked view, and it is still hers to start.
  🚨 **AND ONE HONESTY DECISION INSIDE IT THAT MUST NOT BE "TIDIED" AWAY:** a CHECKED card saves as
  `exact` (real product page → the row keeps its price and says *"Shop it"*); a BROWSE card saves as the
  ordinary kind (store + search term → the row rebuilds the search, says *"Find it"*, shows NO price).
  **Saving both the same way would have put a price and "Shop it" on a row that lands on a results
  page**, which is exactly the *"generic store search dressed as a find"* she banned on 2026-09-06.
  ▶ **The card never claimed it, so the saved row may not either.** Pinned by `chatfallback` section 15,
  and the two checks were **proven to bite** by putting the wrong version back.
  ⭐ **THE RECOMMENDATION, WITH THE REASONING SO SHE CAN OVERRULE IT: DO NOT BUILD A SECOND LIST.**
  The instinct behind "fitting room" is real but it is **not a second list, it is a second VIEW.** A
  wishlist is *things I want someday*, in a vertical column of rows. A fitting room is *things I am
  choosing between right now*, seen **side by side as photographs**. ▶ **The difference she is feeling is
  COMPARISON, not category.**
  ⚠️ **AND TWO LISTS WOULD ADD RESISTANCE, WHICH IS THE THING SHE RULED AGAINST 2026-09-08** (*"my focus
  is on making the app as good as it can be, not adding resistance"*): every save becomes a small
  decision — *is this a wishlist thing or a fitting-room thing?* — and most women will not make it.
  ▶ **SO: ONE LIST, TWO WAYS TO LOOK AT IT.** The row view she has · plus a **fitting-room view**, her
  saved pieces as a GRID OF PHOTOS big enough to judge. ⚠️ **That view only became possible on
  2026-09-09** — before the browse wall the app had almost no product photography to show.
  💡 **AND THE ONE THING A FITTING ROOM DOES THAT A WISHLIST NEVER DOES: IT EMPTIES.** A wishlist
  accumulates forever and quietly becomes a graveyard she stops opening. **A gentle "still thinking about
  these?" on older saves does the fitting-room job with no second list to maintain.**
  ▶ **IT CONNECTS THREE THINGS ALREADY ON HER BOARD** — the parked *"email me my wishlist"*, the planned
  Wardrobe email capture, and product images — **and it is still the only mechanism the app has for
  making a woman COME BACK.**

### 🤔 SMALL DECISIONS ONLY SHE CAN MAKE (quick, and they unblock code)
- ▶ **TAXONOMY GAPS, none invented:** mini skirts · jumpsuits/rompers · gloves · clogs · wellingtons ·
  bags named only "Bag".
- ▶ **FOUR DEFAULTS SET FOR HER AND CONFESSED — confirm or change:** a plain "Sandal" → Flat sandals ·
  "Boot" → Ankle boots · "Hat" → Sun hats · "Skirt" → Flowy skirt.
- ▶ **TWO ROWS THAT ARE HONESTLY EMPTY:** `ac11` Matching athletic sets · `sl2` Nightgowns.
- ✅ **KOHL'S IS IN, 2026-09-08** — added as a yes/no row (name + search url, `w:1`), because
  `untagged.js` proved a store needs nothing more than that to be FOUND. Her ten scores are what make a
  shop RECOMMENDABLE, not findable, and they can come whenever. **+28 results, in 8 of 10 test searches
  — the biggest single coverage win available.**
  🚨🚨 **AND ZARA WAS ALREADY IN, FULLY SCORED BY HER — THIS LINE USED TO SAY OTHERWISE AND IT NEARLY
  COST HER THE SCORES.** Acting on the stale note, a second bare `'Zara'` key was written into `STORES`;
  being LATER in the object literal it would have **silently overwritten** her `$$` / Trendsetter /
  ten-number entry with nothing. **No error, no warning — the app would simply have forgotten what she
  told it.** ▶ Caught only because a store count came out one short, which is luck, not a check.
  ✅ **`storepool` now asserts there are no duplicate keys**, counted in the SOURCE TEXT — a duplicate is
  already gone by the time the table is parsed, so it cannot be seen any other way. **Proven against a
  planted duplicate.**
  ⚠️ **THE LESSON IS ABOUT THIS FILE, NOT THE CODE: A STALE NOTE SENT SOMEONE TO ADD A STORE THAT WAS
  ALREADY THERE.** Same family as the `n/a` that goes stale in the ledger. **When a line here says
  something still needs doing, check the code before doing it.**
  ✅ **KOHL'S SEARCH URL IS VERIFIED — SHE PASTED A REAL ONE THE SAME DAY.** kohls.com 403s every
  automated request, real term and gibberish alike, so it could never be checked from here; her address
  bar settled it, the same method that fixed J.Crew, Sézane and Madewell.
  ▶ **Her live link:** `…/search.jsp?submit-search=web-regular&search=white+dress&kls_sbp=5399…`
  ⚠️ **`kls_sbp` STRIPPED** — a session/tracking token, and outbound links carry none: they go stale,
  they make links fragile, and once affiliate links are live an extra tracking param can interfere with
  commission attribution. ▶ **`submit-search=web-regular` KEPT** — it is the form's own submit value and
  may be load-bearing; it costs nothing, and the lesson here is to read the WHOLE url she pasted rather
  than only the parameter that looks interesting.
- ▶ **WALMART — still hers to rule on.** Left out as a quality call, not a rule.
- ▶ **BREADTH vs FIT** — Nordstrom tops 20 of 28 archetypes because it is strong on both sides of every
  pair. **Deliberately left alone: a stylist judgment, not an engineering one.**

### 📝 CONTENT — only she can do these
- ▶ **MORE "WHAT'S TRENDING" ITEMS.** Claude drafts in her voice, **she approves/cuts/rewrites** — she is
  the trend authority. Re-sort seasonally; every addition relights the New pill automatically.
- ✅✅ **MORE STYLE STAR EDIT ITEMS — SHE ADDED THREE ON 2026-09-10, A FOURTH ON 2026-09-12, A FIFTH ON
  2026-09-13, ALL LIVE.** Simkhai Devon Suede Tote $695 · Simkhai Stella Suede Block Heel Sandal $445 ·
  Zoe Lev Diamond & 14k Gold Bezel Pendant Necklace $825 (all Olivela) · Stella McCartney Falabella Mini
  Embellished Bag $1,595 (Mytheresa), added 2026-09-12 and also seated in Star of the Week rotation the
  same day · **Cashmere & Silk Pashmina $219 (Cashmere Boutique), added 2026-09-13 — her first EDIT
  PIECE FROM A CJ-APPROVED STORE (not Rakuten), and also seated in Star of the Week rotation the same
  day. Pink is her favorite colorway, and the closing line of the note is hers verbatim (lightly
  smoothed into one sentence): "A must have for travel. Adds both style and warmth and goes with
  everything from jeans to an evening dress."** ⚠️ **RENAMED THE SAME DAY** from "Cashmere Boutique
  Pashmina and Silk Wrap" to "Cashmere & Silk Pashmina" — applied to all three load-bearing spots (the
  Edit markup, `WEEK_STARS`, and the exact name string in `WEEK_STAR_PHOTO_ORDER`, which resolves by
  name and would have silently dropped the item from rotation had the rename missed that third spot).
  ⚠️ **ADDING IT FOUND A REAL, PREVIOUSLY-LATENT BUG: the Star of the Week photo gate (`_wkStarPxSrc`)
  only ever checked `_affMid()`, which is RAKUTEN-ONLY — a CJ-earning piece's photo would have silently
  rendered NOTHING the week it came up, the exact "gate never told" shape this file keeps paying for.**
  **FIXED:** a new `_pxLicensed(u)` helper covers Rakuten OR CJ (deliberately never Amazon, per her
  standing "no Amazon product photos, ever" rule — this must never become `_mallEarns()`, which says yes
  for Amazon). Both governing comment blocks above `_wkStarPxSrc` were rewritten so a future session
  greps `_pxLicensed`, not `_AFF_MID` alone. **VERIFIED, NOT ASSUMED:** `scratchpad/starpx.js`'s harness
  had gone stale (it never picked up `_wkStarPxSrc` being pulled out of `_wkStarPxTag` in an earlier
  session, so it silently tested nothing about the licensing gate at all) — fixed the harness and added
  4 new checks proving the CJ item's photo now resolves, an Amazon url still resolves to no photo, and
  an unapproved store still resolves to no photo. **32/32 clean.** `affwrap` 35/35 and `linkwatch` 27/27
  re-run clean; both `index.html` `<script>` blocks parse; `s-dream` now carries 19 `.dc-item`s, `s-finds`
  still 53, totals add up (72) with no cross-screen leak.
  ▶ **THE EDIT IS 21 ITEMS AS OF 2026-09-28 — RE-MEASURED FROM THE CODE, and 20 of the 21 carry a
  photograph** (the one without is her Etsy Open Heart Necklace). ⚠️ **The 21 come from TEN shops and
  EVERY ONE EARNS** — measured from `_AFF_MID` (9 Rakuten domains, Etsy and Mytheresa included) plus
  `_CJ_AID` (Cashmere Boutique): Mytheresa 6 · Olivela 3 (+1 Jane Win · Olivela) · DVF 2 · Marissa
  Collections 2 · Etsy 2 · FARM Rio 1 · Vilebrequin 1 · Fleur du Mal 1 · COUTR 1 · Cashmere Boutique 1.
  🚨 **A PIECE WITHOUT A PHOTOGRAPH NOW COSTS MORE THAN IT USED TO: since 2026-09-28 the quiz-results
  panel is photo-gated, so a photoless piece is invisible there as well as unearning.** ▶ *The history* (35 → 33 when two Amazon pieces moved to `/finds` → 30 when she removed the
  Soncino sandal, the Felina bra and the Good American jeans → 28 when she removed the Lucky Brand
  espadrille wedge and the Align Pant → 18 on 2026-09-12, when she had eleven non-earning, no-photo
  items deleted outright — her own explicit call, *"yes just delete all of them"* — after the Stella
  McCartney bag went in). 🚨🚨 **EVERY ITEM ON THE EDIT NOW EARNS.** The deleted eleven (MZ Wallace tote,
  Gucci sunglasses, Express trouser, Miss Bunny robe, a 14K gold name necklace, a Retreat linen pant,
  L'AGENCE blouse, Cinq à Sept blazer, Seafolly bikini top, a Gilded Romance claw clip, Tommy Hilfiger
  sandal) were the last non-affiliate, no-photo pieces on the page — their `WEEK_STARS` library entries
  were left untouched, her instruction, since Star of the Week is photo-gated and Edit-gated separately.
  Ordered her way since 2026-09-10: **the shops that pay her lead, the text cards follow.** ⚠️ **CLAUDE MUST
  NEVER PICK THE PRODUCTS** — the disclosure says every piece is personally selected by the founder.
  **Protect that.** ⭐ **The working pattern that produced three in one sitting: she sends a link, a
  price and her note; Claude verifies the price and stock against the shop's own data, strips the
  tracking, picks or renders the photo choices, and shows her the card before it ships.**
- ⭐ **HOMEWORK 6 — THE REAL QUALITY GATE, still IN PROGRESS and still the highest-value thing she can
  do:** tap through 10-15 suggestions across Shop your style, Wardrobe Ideas and Complete the Look and
  say **where the searches land wrong.** Claude can prove a link returns results; **only she can judge
  whether the search term was the right one.**
- ▶ **PICK A PEDRO PIECE FOR THE EDIT — HER OWN TO-DO, ADDED 2026-10-15** (*"i need to add to my list to pick an
  edit item from them"*). Pedro earns from today; a Pedro Edit piece would also be her first `$$` Edit pick with a
  licensed photo. Same working pattern: she sends link + price + note, Claude verifies and shows the card first.
- ▶ **HOMEWORK 4 — SPOT-VERIFY THE UNVERIFIED STORES** with the address-bar trick. Outstanding: Talbots ·
  Kendra Scott · SKIMS · Lane Bryant · Dia&Co · Sam Edelman · Lacoste · Tory Burch · Belk · Bergdorf
  Goodman · TJ Maxx · Sunglass Hut · Warby Parker · Dillard's. **Only worth doing for stores she would
  actually send a client to.**
- ✅✅✅ **HOMEWORK 7 IS DONE — SHE HAS SHARED IT, 2026-09-09. HER WORDS: *"I have already asked many
  friends and put it out on Instagram."*** 🚨🚨 **THIS IS LIVE OPERATIONAL STATUS AND IT NEVER ARCHIVES.**
  ▶▶ **SHE WENT FURTHER THAN THE 5-10 WARM TESTERS THIS FILE KEPT RECOMMENDING — INSTAGRAM IS A PUBLIC
  POST, NOT A HAND-PICKED CIRCLE.** ⚠️ **SO THE SOFT-LAUNCH POSTURE RECORDED SINCE 2026-07-14 HAS BEEN
  RETIRED BY HER, and the file must stop protecting a caution she has already set aside.**
  🚨🚨 **AND STOP TELLING HER SHE NEEDS TESTERS. SHE HAS ASKED.** Claude said "the answer is users" many
  times across 2026-09-09 — correct as an affiliate fact, and **wrong as a next action, because she had
  already taken it.** ▶ **THE OPEN THREAD IS NO LONGER OUTREACH, IT IS WHAT COMES BACK: has anyone used
  it, and what did they say?** **ASK HER THAT — do not re-propose finding testers.**
  ⚠️ **WHAT IS WORTH OFFERING INSTEAD, and only if she wants it: there is NO analytics answer to "did
  anyone use it" in this file.** 🚨🚨 **CORRECTED 2026-09-28: THIS IS NOT A BUILD, IT IS A LOGIN. PLAUSIBLE ANALYTICS IS INSTALLED AND
LIVE IN THE APP** (`plausible.io`, in `index.html`'s head — found when a render harness tried to load
it). ▶▶ **The data has been collecting all along in a hosted dashboard she can open.** Ask whether she
can get into that account, then read the numbers with her — it answers "did anyone use it" and "is
there enough traffic for the Amazon clock" with no code written. *The original line, kept because the QUESTION is still the right one:* `track()` exists; nobody has looked. **If she wants to know whether the
  Instagram post produced real sessions, that is a real, small, unstarted piece of work.**

### 🔒 BLOCKED UNTIL AFFILIATE APPROVALS LAND (surface at money-path step 7)
- ▶ **More swim stores + a proper swim section in the Mall** (her own ask).
- ▶ **Deep PRODUCT links instead of store searches** — the whole app still uses `getStoreUrl()` search
  links, which convert far worse.
- ▶ **Audit every outbound link for her tag:** Mall · Edit · Complete the Look · Wardrobe Ideas · Shop
  your style.
- ▶ **PRODUCT IMAGES** on the Edit, Mall and Wardrobe — turns them into real lookbooks, **and it is the
  answer to the Build hub feeling small.** She asked to be reminded of that connection at this moment.
- ▶ **AMAZON'S REQUIRED SENTENCE, exact wording, the moment the first Amazon link goes live:**
  *"As an Amazon Associate I earn from qualifying purchases."* **The edit list is the SIX disclosure
  places** already catalogued below.
- ▶ **Confirm final FTC disclosure wording/placement with Almira.**

### ⚖️ LOW PRIORITY, FLAGGED NOT FIXED
- ▶ **The privacy policy does not name its sub-processors** (Supabase, MailerLite, Anthropic) and has
  **no California/CCPA section.** Neither blocks affiliate approval. **Worth asking Almira when the
  trademarks are done.**
- ⚠️ **Shopbop and Bloomingdale's are still shown as stores and both rejected her** — those taps earn
  $0. **NOT A BUG**: commission data stays out of the app on purpose. Recorded so nobody "fixes" it.

---

## ▶▶▶ SESSION TWENTY-TWO, 2026-10-13 — AMAZON FINDS REBUILT (165 pieces, 15 sections), LIVE
🛍️ **Her full rebuild, from a Cowork plan + CSV (`data/amazon-finds.csv`, wave 1).** Replaced the 73-piece page
whole. Built on branch `claude/finds-rebuild`, merged to `main`. **Every rule below is HERS, chosen by looking at
rendered options; none is to be "tidied" back.**
- **ORDER = HER AMAZON STOREFRONT, exactly** (*"I would like for our page to mirror what is on the storefront"*). No
  notes-first sort. ▶ **A piece in two Storefront lists shows ONCE on Style Star** (her call, redundancy). ⚠️ **Do NOT
  read her Storefront by script on a schedule** — Amazon's Associates agreement bars automated access; it was read
  ONCE this session (lists show only the first 20; sale items carry `amzn1.asin.X:amzn1.deal…`, which a strict regex
  misses). ▶ **Updates: she tells us, or sends a fresh CSV in Storefront order; the importer diffs it.**
- **SECTION LAYOUT (four options rendered):** 2 cards side by side · "SWIPE FOR N MORE →" · ONE swipe row of the rest,
  cards EXACTLY the grid cards' width (*her catch: narrower = "skinnier photos"*) · **"SHOW N MORE" (option 2: soft
  cream `#F5EFE2` pill, Jost 700, down chevron that flips for "Show less")** turns the row into a grid in place —
  *"I feel like she is going to miss it."* `SECTION_CAP=2` in `scripts/finds-from-csv.js`.
  🚨 **Switching the row to a grid needs a forced redraw** (`display:none` → reflow → `''`) in `_findsWire` AND in
  `findsSearch`: without it Chromium drew only each noted card's note. `findsearch.mjs` §9 catches it, proven to bite.
- **CARD:** square Amazon photo (tan square + her gold star when Amazon has none) · store line WITHOUT "Amazon" (*"I
  don't think we need to put the word Amazon on all these"* — HIDDEN via `.dc-store-amz`, never deleted: the wishlist
  id is name+store) · name · **price with "♡ Save" on the same line** (inside the photo covered the product; one save
  control only, the labelled pill) · note = complete first sentence + inline "more" (never cut mid-thought; blank
  note = no note) · "Shop this item" LAST (her note sells first; buttons align). Drawn SVG arrows, never "→".
- **HEADINGS (Option 1):** black Jost 800 caps 21px, NO gold bar, "See the whole list on Amazon" (her Storefront list,
  tagged at runtime, `data/amazon-finds-lists.json`) tight underneath. ⚠️ **This REPLACES the 2026-09-11 rule that a
  heading stays smaller than product names** — her later call; `findspage` updated. Finds only; the Edit keeps its bar.
- **NO PHOTO-LESS PIECE UP FRONT** (*"I don't want them in one of the first 8"*): `scripts/finds-photo-check.js
  --write` → `data/amazon-finds-nophoto.json` → those go to the END of their section. Re-run it after any batch.
- **Names:** colour only to tell a same-name pair apart, Amazon's own colour names from her screenshots (Bare
  Raspberry/Bare Peony, Banquette/Blue Note, Pink Sugar/Cherry, Black Suede/Nude Nappa, Natural Tan Raffia/Black,
  Beige Braid/White/Leopard, Universe Blue/Black, Hustler White/So Surreal, Dylan Black/White).
- **Sold out → `data/amazon-finds-held.csv`** (row + date + why), restored in one step: Hustler Light Wash, Jo Malone
  Orange Blossom lotion. Toolbar: "Search…" + "Jump to…" dropdown (same sections as the pills). Tip line removed from
  Finds only. Prices: ceiling + tilde, now with thousands commas.
- 🚨 **FOUND ON THE LIVE PAGE RIGHT AFTER LAUNCH, FIXED SAME HOUR:** with 17 photo batches, Amazon throttling ONE
  came back empty and the page cached it as "no photo" for 12h (ten tan squares). Now `amazon-images` returns
  `why:'upstream'|'error'` when Amazon didn't really answer; the Finds loader and `_wkStarAmzLoad` cache NOTHING then,
  and Finds re-asks a throttled batch once after 1.5s. `amzphotos.mjs` throttled-batch checks, proven to bite.
- **OPEN, hers:** notes for the 14 front cards with none (she'll write later — Claude never writes her notes);
  Storefront Denim still lists the sold-out wash; 3 pieces Amazon gives no photo for (trench, Reef, crystal bracelets).
- 📐 **Same day, her ask: top Storefront pill slightly larger (12px, 12/24 padding) with the top tightened, and each
  "Show N more" pulled up against its cards (`margin:0 auto 14px`). Live.**
- ⏳ **STILL OWED FROM BEFORE: the ShopMy partnerships email, the verbatim-archive pass of the 10-03 block.**

## ▶▶▶ HOME STRIP ROTATES DAILY — LIVE 2026-10-31, HER ASK (sister Ellen's catch: the DVF scarf always led)
"More from the Edit" on Welcome Back now starts at a different card each day: `_editTeaserRotate`, 3 places a day,
same order for everyone that day, day 1 = 2026-10-31 (her "put the front ones at the end"). ⚠️ **The Edit PAGE keeps
her order** (paying shops first) — only the home strip rotates. Her words: *"let's do it daily and see how we like
it"* — weekly was offered and is the fallback if daily feels too busy. `scratchpad/editrotate.mjs` 7/7.

## ▶▶▶ WHAT'S TRENDING PHOTO ROWS — LIVE 2026-10-13, HER YES (*"let's go live and then we can look at it more closely"*)
Every trend card opens with a swipe row of photos (`_trendStrips`, data/trend-photos.json, weekly job Mondays).
🚨 **HER CURATION IS ONE FILE, `data/trend-rules.json`, READ BY BOTH HALVES** — the weekly job
(`scripts/lib/trend-rules.js`) and the page (`_trendKeep`, which also filters the live Amazon cards).
`scratchpad/trendrules.mjs` asserts they agree, proven to bite. ▶ **A rule change: edit the JSON, then
`node scripts/trend-photos.js --refilter` (no searches) or `--only="Name,Name"` (re-searches just those).**
- **Her rulings in it:** *"I would not recommend Birkenstocks either. No matter what color"* (`neverBrands`) ·
  *"velvet and evening sandals can stay"* (sandals deliberately NOT in `offSeason`; espadrilles, slides, swim,
  beach are) · *"Farm Rio has fall florals"* (Fall Florals searches FARM Rio first, drops linen/sleeveless/tropical).
- **Her second round, same day (live):** Belted Shirt Dresses must actually say belted/buckle/tie waist (*"remove
  the first dress bc not belted"*) · the Ruslan Baginskiy faux fur hat is hidden by name (`hide`, *"just bc it is
  ugly"* — one piece, not a rule about hats) · `neverWords` keeps the rows womenswear (a girls' coat, girls' jeans
  and a men's trench had slipped in), with `brandOk` for Madden Girl, a women's brand the word list would catch.
- **Round 3, same day (live, `hide`):** the sleeveless FARM Rio Emily midi dress (*"looks too springy"*), the
  Isabel Marant Felsa "loafers" (*"boots not loafers"*), and Blundstone on Suede (*"ugly"*, all 8 colourways).
- **Round 4, 2026-10-14 (live):** Velvet rows were full of the BRAND "Velvet by Graham & Spencer" (linen shorts, a
  linen romper, cotton pants) — `mustNot` drops linen/cotton/twill/Graham & Spencer on Velvet, and watch it each
  Monday · L'orsobruno (kids) in `neverBrands` · Belts can no longer show pants · hidden by name: Simone Rocha
  Ghillie glitter flats, Sebago boat shoes and Church's loafers on Loafers, the kids' hook-and-loop sneakers on Burgundy.
- **Round 5, 2026-10-14 (live, `hide`):** the Cole Haan Danby loafer and The Row Roana suede bomber on Suede
  (*"they look too masculine"*). ▶ **Her eye leans away from masculine-reading pieces — worth noticing on future rows.**
- **Colour trends must NAME their colour and never another** (`must`/`mustNot`) and search by garment
  (`queries`): a bare "Chocolate Brown" brought back a burgundy top and Birkenstocks. ⚠️ **Name-matching is the
  only lever because the page re-sorts each row by her store scores — so whatever passes may lead.**
- The job deals feed and Google pieces in turn (her feed alone filled whole rows with Mytheresa), and skips a
  photo link that is 404/410; the trend rows also remove a card whose photo fails to load (scoped to these rows:
  the live finder rows are fresh, and their test fixtures use fake image urls).
- ⚠️ **Known, for her eye:** a piece whose listing omits "sleeveless" can still lead Fall Florals (the Nordstrom
  FARM Rio Emily dress did); Butter Yellow is thin (~9) because the colour rule is strict. Cost ~33 searches/week.

## ▶▶▶ SESSION TWENTY-ONE CLOSED 2026-10-06 — READ THIS FIRST, THEN THE 10-03 BLOCK BELOW
🚪 **She closed to open a fresh chat. Everything is merged to `main` and VERIFIED ON THE SERVED FILE at
stylestar.app (the rule itself in the live `styles.css`, and the live cache stamp matching the repo's) —
nothing half-finished, nothing unpushed, working tree clean.**
**WHAT HAPPENED, all of it already written into the live sections below rather than kept here:**
- ✅ **Her laptop button bug — FIXED AND LIVE.** The closing invitation's pill was `inline-block`, so her
  sentence flowed around it and stranded *"clients."* beside the button. See the STANDING DON'T,
  *"A PHONE-FIRST APP STILL HAS TO BE LOOKED AT ON A LAPTOP"*.
- ✅ **Indie Law approved the $500 as a REFUND** — her full ask, granted. ✅ **LANDED — confirmed in her bank by her, 2026-10-31.**
- ✅ **City of Orlando confirmed Your Fashion Friend closed.** ✅✅ **AND THE COUNTY CONFIRMED 2026-10-06** —
  Hala Hanna, Tax Specialist II, Orange County Tax Collector (hhanna@octaxcol.com): *"This account closed"*
  (BTR 0598950). ▶ **YOUR FASHION FRIEND'S TAX RECEIPTS ARE BOTH CLOSED. Keep both emails.** Her one-line
  reply did not restate the effective date or "nothing owed 2026-27" — a closed account is not billed, so
  only worth chasing if a renewal notice ever arrives.
- 🛍️ **ShopMy researched in full and all of it saved** — see its own section. **Claude still owes her the
  partnerships email; she said yes and it is not written.**
- 📱 **Instagram:** the Stories-evaporate diagnosis. ✅ **2026-10-06, same day, HER WORDS: *"I fixed the
  Amazon button on and the insta post went out so that is done."*** The drawn button is now a real link
  sticker, and the post is up. (Highlights + Star of the Week in the feed are still worth asking about.)
- ✅✅ **INDIE LAW NAMED HER POINT OF CONTACT, 2026-10-06: ROSE** (Client Care), *"your point of contact
  for both trademark applications."* Legal reviews any Office Action, Rose relays guidance. *"There's
  nothing you need to do at this time."* ▶ **The named-contact ask from 08-28 is finally answered in
  writing. Nothing open with Indie Law except the refund landing (~Oct 19).**
- 📸 **CONTACT PAGE HAS HER PHOTO — LIVE 2026-10-06, HER PICK AFTER THREE ROUNDS.** Her real home photo
  (black silk blouse, Valentino belt, gold cuffs), `/catherine.jpg`, `.cc-px`: a 150px RECTANGLE under the
  "Contact" title, cropped just under the cuffs. Her rulings: the 260px first draft was *"too large… I
  want it to look more subtle"*; the round crop she did not like. ⚠️ **HER FIRST PHOTO HAD AN AI-GENERATED
  BOUTIQUE BACKGROUND (her words) and was deliberately NOT used — on the page that says "I read every
  message myself", the photo must be real.** ▶ **OPEN: MY STORY HAS NO PHOTO.** She agrees a different
  photo of her AT WORK would be best there and does not have one yet — ask for it, do not reuse this one
  without asking.
- 💬 **CONTACT PAGE INVITES HER INSTAGRAM — LIVE 2026-10-06, HER WORDING PICK: *"Come say hi on Instagram"***
  (`.cc-ig`, under the email cards, above the signature; gold underline, and a drawn SVG arrow — her ask, *"I think it needs the arrow"*). ⚠️ **She ruled OFF "See
  what I'm loving this week" — no weekly promise.** A reply-time line was offered and NOT added.
- 🖼️ **WHAT'S TRENDING SHOULD OPEN WITH PHOTOS — HER ASK 2026-10-06, PLAN AGREED, NOT BUILT YET.** Today all
  23 trend cards are text; photos only appear after a tap and a 5-8s live search. **Her picks: a WEEKLY
  pre-built search per trend (so photos are there instantly for every woman) + a SWIPEABLE ROW of 3-4 or
  more photos on each card.** Sources: *"lean on the ones that pay, but not if they don't have the right item
  to feature… case by case."* ⚠️ **Her sentence about AMAZON was cut off mid-thought ("they usually have
  something that will fit every single trend, but i dn…") — ask her to finish it before deciding Amazon's
  share.** ⚠️ Store photo URLs (hotlinks) only, never copies of retailers' images on our server.
  ✅ **HER AMAZON ANSWER: *"I don't want Style Star to be like a totally Amazon thing… let's give it 2-3 seats for
  now and once we look at how it all looks maybe we pull back on it."*** ▶ **BUILT AS:** `scripts/trend-photos.js`
  + `.github/workflows/trend-photos.yml` (Mondays 12:00 UTC + on demand) → `data/trend-photos.json` → the page's
  `_trendStrips()` renders one quiet `_findBlockHtml` row per card. Finder `lean:true` = 1 search, 0 look-ups.
  Amazon fetched LIVE per card as it scrolls into view (Amazon's data-retention terms), its usual 3 seats.
  Prices DROPPED from the weekly cards (a week-old price can be dearer). ✅ **LIVE 2026-10-13 (see the What's Trending block at the top).** ~~THE PAGE CODE IS ON THE WORKING
  BRANCH ONLY, NOT LIVE — she has not seen the mock-up yet.**
  🚨🚨 **SERPAPI PARTIAL OUTAGE 2026-10-06 (from 15:51 UTC, their status page).** The first job run got 504s on
  22 of 23 trends, spent **41 searches** (budget 228 → 187) and — a save bug, now fixed — wrote nothing. The job
  now stops after 3 failures in a row. ✅✅ **THE LIVE-FINDER 504 IS FIXED — her "option 2", 2026-10-06, commit
  "Finder: one clock per request".** TWO causes, both proven in a simulated hung-SerpApi harness: **(1)**
  `settledBy([])` NEVER resolved (no promise to finish it, and the soft deadline needs ≥1 result), so EVERY
  `lean` request — 0 look-ups, i.e. the weekly trend job — hung until Netlify killed it. 🚨 **So at least some of
  that run's 22 failures were OURS, not SerpApi's.** **(2)** the per-call ceilings STACKED (budget 4 + search 9 +
  dearer search 9 + look-ups 6 + AI read 12 ≈ 40s vs the host's ~26s). Now one 20s clock per request: dearer
  search skipped after 8s and hard-capped at 5s, look-ups skipped after 11s, the AI read gets only what is left
  (skipped under 3s → `judge()` fallback). **No per-call ceiling raised.** Measured: dead Google 9.0s with her
  feed kept · slow Google 12.9s · AI hang 18.5s · lean 6.5s — all 200. ▶ **Not yet re-verified LIVE; wait for
  SerpApi's status page to go green, then one live call + re-run the trend job** (~23 searches; 187 left).
  ⏳ **Checked 20:55 and 23:56 UTC 2026-10-06: SerpApi still "partial outage" / Google degraded. Auto check-ins
  STOPPED (no more re-arms). Next session: re-check status first, then do the live call + trend run + mockup.**
- ⭐ **2026-10-10, HER CALL: the Jane Win Love Hearts Find Me Pendant SOLD OUT** — removed from the Edit (now
  **20 items**), from `RES_EDIT_PICKS` and from `WEEK_STAR_PHOTO_ORDER` (18 → 17); its `WEEK_STARS` entry stays,
  inert. **Star schedule now: Oct 11 Open Heart Necklace (her pick) · Oct 18 Valentino Square Oversized Sunglasses
  · Oct 25 DVF Jeanne · Nov 1 Simkhai sandal … Dec 20 VLOGO belt (all unchanged) · Dec 27 Isabella Celini bracelet**
  (Oct 18 and Dec 27 swapped at her ask, same day), then repeats.
  Verified with `_weekStarIndex` and on the served file. ⚠️ `affq` 40/42 — the 2 fails are the Contact page's second
  Instagram link (pre-existing, identical without this change); the check needs updating, not the page.
- 📸 **2026-10-11, HER CATCH: the Open Heart Necklace's Star card cut the silver heart in half.** Fixed and live: the
  Star now uses the SAME crop as its Edit card (her 2026-08-30 call, gold heart centred) via a new, optional,
  whitelisted `pxZoom`/`pxZoomAt` on a `WEEK_STARS` entry (wrapper `.wks-px.is-zoom` + transform). `starpx` 32/32.
  ⚠️ `bootstar.mjs` reads `fonts.css` from an OLD session's scratchpad path — test debt, repoint when next touched.
- ⏳ **SerpApi still "partial outage" on 10-07, 10-08 and 10-10** (cause "identified" 10-07, not resolved).
- ✅✅ **THE WEEKLY TREND-PHOTO JOB RAN CLEAN ON ITS OWN, Mon 2026-10-12 20:37 UTC** (commit "Weekly What's
  Trending photos", by the photos bot): **21 of 23 trends now carry photos, 472 pieces** in `data/trend-photos.json`.
  ▶ So SerpApi recovered enough to work. ⚠️ **The PAGE code that shows them is still on the working branch only and
  she has NOT seen the mock-up — next session: render the What's Trending mock-up from this real data, show her,
  merge only on her yes.**
- 🚪 **Session closed 2026-10-13 at her ask ("let's save and then I will open new session"). Everything merged to
  `main`, nothing unpushed.** ⚠️ **The verbatim-archive pass of the 10-03 block is STILL owed — do it at the START
  of the next session.**
▶ **NOTHING HERE HAS A HARD DATE EXCEPT CR4E001 (~Oct 29).**

## ▶▶▶ WHERE WE LEFT OFF — 2026-10-03 (twentieth session).
🚪 **She closed this session on 2026-10-03 to open a fresh chat — *"let's save everything here and I will
open new chat"*. Closed for CONTEXT ROOM, not because work stopped.** ▶ **Everything built is merged to
`main` and verified live on the SERVED files at stylestar.app. Nothing is half-finished or unpushed.**
🚨 **THIS BLOCK IS THE CURRENT TRUTH. If a line further down contradicts it, THIS ONE WINS.**
📁 **The nineteenth-session block (2026-09-28 → 10-02) moved to `CLAUDE-archive.md` VERBATIM in this commit,
under "ARCHIVED 2026-10-03". Nothing deleted.** Every open thread in it is carried forward below, and every
design ruling in it is lifted into "SESSION-19/20 DESIGN RULINGS" below and/or the rule ledger.

### ⭐ WHERE TO START — ASK, DO NOT LAUNCH
1. ✅ **Indie Law refund — APPROVED 2026-10-05, SHE WON THE FULL ASK.** Rose: *"our management team has
   approved the $500 refund to your original payment method"*, 5-10 business days. ✅ **RECEIVED — her bank
   shows it, confirmed by her 2026-10-31. Nothing left open with Indie Law on the refund.** She replied the same day thanking them
   and asking who her named point of contact is for the trademark final action steps.
2. **City of Orlando paperwork** — Style Star LLC's own city BTR (OpenCounter) + Home Occupation Application
   ($50, floor-plan sketch) + its own county BTR. Then Sunbiz fictitious-name cancellation **CR4E001 §4 by
   ~Oct 29**.
3. **Her fall Edit batch** — her own active ask, the highest-value thing she brings.
4. **What she sees on the live finder rows now that Amazon cards are in** — her eye is the quality gate.
5. **ShopMy** — see its own section below. Two concrete next moves: the referral sign-up, and the
   partnerships email about in-app use, **which Claude owes her and has not written yet.**
6. ⚠️ **ARCHIVING IS OWED.** The 2026-10-03 block below was NOT archived on 10-05; this session's notes
   were written into the live sections instead, while she was mid-work. ▶ **Do the verbatim-archive pass
   at the START of a session, per this file's own rule, not at the end of one.**

### 🛒🛒 WHAT WAS BUILT THIS SESSION AND THE ONE BEFORE (2026-10-02 → 10-03), ALL LIVE
**AMAZON — THE PHOTO GATE OPENED 2026-10-02 (retest: ELIGIBLE).** ⚠️ **Access must be KEPT: 10 qualifying
sales in a trailing 30 days, or it lapses.** Keys live ONLY in Netlify env vars `AMAZON_CREATORS_ID` +
`AMAZON_CREATORS_SECRET` (secret-marked, Functions scope) — never in any file. *Optional: she may rotate the
secret, since it once appeared in a screenshot.*
- **`netlify/functions/amazon-images.js`** (GET `?asins=` ≤10, token cached, CDN 12h only on a real 200,
  Amazon-hosted URLs only) → **`/finds` photos** via `findsPhotosLoad()`, runtime only, never in markup/CSV.
  **66 of 73 pieces get a photo; 7 are `ItemNotAccessible` per Amazon and stay text cards** (Woven Straw
  Sunglasses Case, Straw Tote, Quilted Belt Bag, Smocked Maxi Sundress, Flowy Maxi Dress, Arch Support Flip
  Flops, Lucky Espadrille Wedge). `scratchpad/amzphotos.mjs` 32/32.
- **`netlify/functions/amazon-search.js`** + shared **`lib/amazon-creators.js`** (getToken, isAllowed,
  rateLimited, PARTNER_TAG). Creators API `searchItems`: searchIndex Fashion, minReviewsRating 4, condition
  New, availability Available, prices in CENTS, price at `offersV2.listings[0].price.money`. Results are
  on-target, $6-$65, nearly all Amazon house brands; "silk" usually means polyester satin.
- **Amazon cards in EVERY finder row** — chat, Shop your Style, Wardrobe list, What's Trending (one
  `_findFetch`, one `_findBlockHtml`). ⚠️ **Complete the Look is NOT wired to Amazon yet** (open).
  `_findFetch` attaches `amazon` to a COPY so Amazon data never enters the 24h browser cache (memory only,
  12h, `_AMZ_MEM`). **THREE per row (`_AMZ_PER_ROW`, her "3"), at WHOLE-ROW seats 3/6/9 (`_seatAmz`), never
  first.** Never-wear list applies. Google's own copies of Amazon listings drop out when Amazon's are present.
  Names tidied by `_amzTidy` (anchored on the garment word; brand shown in the store line, "Sidefeel · Amazon").
  Amazon receives only the garment part of a row name ("Tops in your favorite colors" → "Tops").
  **`_AMZ_NEVER_BRANDS` is EMPTY — she has no brands to ban yet; add lower-case names as she spots them.**
  **A $25 price floor was TESTED and changed nothing about quality, so none is set.**
  `scratchpad/amzrow.mjs` 11/11 · `sslive.mjs` (live Amazon, cards at 3/6/9) · `wdrlive.mjs` (live).
- **Star of the Week, Sun Oct 4: her Pointed Toe Mid Calf Boots — the first Amazon Star.** New `amz:` ASIN
  field on a `WEEK_STARS` entry; photo from `amazon-images` at runtime (`_wkStarAmzLoad`); the pool admits
  `px` OR `amz`; Amazon's required sentence appears in `.wks-disc` only on an Amazon week (`_wksAmzDisc`).
  Inserted before the bracelet, so **every later date moved ONE week** (bracelet Oct 11 … pashmina Dec 6,
  Zoe Lev Dec 13, Saint Laurent Jan 10), verified with the real `_weekStar()`. `bootstar.mjs` 10/10.
  ⚠️ `_pxLicensed` deliberately still excludes Amazon. ⚠️ If Amazon access lapses, that week shows a
  photoless card.
- **Second results panel, "From My Amazon Finds"** (`#resFindsGallery`), her own line *"Mixing high and low
  is how I dress my clients."*, directly after "From My Edit", NEVER merged (her truth-difference rule).
  Both panels share ONE card builder, `_resGalleryHtml()`. **Her ten picks each, her order:**
  `RES_FINDS_PICKS` (by ASIN) and `RES_EDIT_PICKS` (by product URL) — empty a list to fall back.

**DUPLICATES — HER CATCH ("Anthropologie is showing duplicates").** Google Shopping lists one piece several
times (per colour/seller/size). `_once` in `_findBlockHtml` drops a repeat by store + `_feedName(name)` OR
by photo, across exact, browse and Amazon cards; first copy wins. `_feedName` now strips mid-title
`Size: X`, shoe sizes like `M9/W10.5`, and a trailing `at <store>` — which also enforces her never-name-
her-size rule on the card. `feedname` 14/14. ⚠️ **A piece in two colours under the same name now shows once.**

**SHOP YOUR STYLE DEFAULT VIEW — HER RULING (see ledger).** With nothing typed, `_ssMixFind` searches up to
THREE of her own six picks (`_SS_MIX_MAX`, one per category), `_findFetchMany` folds them into ONE quiet
row — no "I chose…" lead, no near-miss sentence. Typed asks unchanged. ⚠️ Cost: up to 3 searches per
default open (each cached 24h in her browser) — she was told. `ssfind` 98/99 (the 1 is the pre-existing
UNSCORED-shop check, reproduced on old code).

**WARDROBE + WHAT'S TRENDING (one code path) — HER RULINGS (see ledger).** The 5-8s wait is a card-sized
slot (`.wdr-find-slot`) at the FRONT of the same scroller; found photo cards replace it; if she has already
swiped, the card she is looking at is held still. ⚠️ The slot NEEDS `min-width:0;max-width:150px;
overflow:hidden` — a flex item's default min-width widened it for one instant and broke the anchor.
"+ See more ideas" REMOVED ("— refresh" at the top stays; `_wdrMoreIdeas` left in place, unused).
`wdrmerge` 14/14.

**RESULTS-SCREEN HEADINGS — HER PICK, OPTION 2 OF 3, then *"I think for all the headings"*.** Every heading
on `#s-res` (Your Style Portrait, Your Style Signature, Your Style Star Card, both shopping panels) is large
black DM Serif Display, mixed case, 28px, no gold side rules. **One exception, size only: "Your Style
Portrait" is 20px when her name sits under it** (same font twice read as one headline said twice; told to
her, hers to overrule) — and returns to 28px when no name is saved, because the line under it is now EMPTY
rather than repeating "Your style portrait". Analyze an Outfit (`#s-photo-res`) was NOT changed. A `px2`
stacked photo (the Saint Laurent glasses) renders as a stack on the results panel too (one shared
`is-stack` rule). Panel buttons use the closing-pill design, coloured by where they go.

### 🎨 SESSION-19/20 DESIGN RULINGS — LIFTED FROM THE ARCHIVED BLOCK, STILL GOVERNING
- **A pill wears the colour of WHERE IT GOES, never of the page it sits on.** Her words: *"The Amazon button
  is supposed to be tan."* Edit = pink `#EC4899` · Amazon (Finds or Storefront) = tan `#ECBD83` · What's
  Trending = teal `#0FA6B6`.
- **The tan is a FILL, never a ring** (her 2026-09-22 ruling): fill `#ECBD83`, ink `#4a463e`.
- **Her pill design:** *"Make the button white but framed pink and teal with silver edged mirror around the
  button. Black writing and same size arrow as on Amazon button. Make all of the pills the same size and same
  font and same look to the arrow."* Settled: white · 5px FLAT silver `#9AA0A6` outer edge · 4px colour inset
  ring · black `#1a1a1a` writing · all `278 × 77` · 13px Jost 700 uppercase `.06em` · 18px stroke SVG arrow,
  8px gap. Every pill shares ONE 4px border box (a tan pill paints its border tan) — equal BY CONSTRUCTION.
  The small top Storefront pill on `/finds` stays smaller (`230 × 36`, her 2026-09-22 round 5).
- **THE SILVER IS FLAT, NEVER A GRADIENT:** ***"I don't want the silver to be gradient."***
- **Spacing:** *"Make the spacing between buttons even."* — the whole closing run is 16px.
  *"the pink and silver border and teal and silver border frame should be thicker."*
- **NEVER go back to a text arrow** — the Unicode glyph sits low in its em-box; only the SVG centres.
- **Equal height comes from `min-height`, NEVER from shortening her words.**
- **Results panel "From My Edit":** placement after the Style Signature, BEFORE the Style Star Card (the
  card's share ask now comes after she has seen something beautiful). Copy *"From My Edit"* / *"What I am
  recommending to my clients right now"* — DO NOT warm it up or make it sound personalised. Her words on the
  personalisation fault: *"I don't like implying that the AI stylist chose this based on her quiz answers."*
  Store repetition there: *"I'm not concerned about store repetition here"*. `RES_EDIT_MAX` is hers to raise.
- ▶ **OFFERED, NOT BUILT:** give the tan Amazon pill the same flat silver outer edge (a solid fill reads
  heavier than an outlined pill at the same box). Her call.
- 🚨 She was certain the pills had been designed once before; searched exhaustively, they had not. She
  accepted it — **do not re-litigate.**

### 🏛️ BUSINESS & LEGAL — CURRENT STATE
- **Indie Law:** reply from **Rose Martha Delos Angeles, Client Care Officer** granted all four asks; Sunbiz
  VERIFIED by her 2026-09-30 — Registered Agent AND Authorized Person both "ELLSPERMANN, CATHERINE BAILEY".
  The original 07/27 Articles PDF still says "BAIL" and always will (filed images are never edited; not an
  error). She replied 2026-09-30 asking for the **$500 as a REFUND, not a credit**; Rose escalated 10-02.
  ✅✅ **APPROVED 2026-10-05 — ALL FOUR OF HER ASKS ARE NOW GRANTED, INCLUDING THE REFUND IN THE FORM SHE
  ASKED FOR.** Rose's words: *"our management team has approved the $500 refund to your original payment
  method"*, 5-10 business days. ✅ **RECEIVED, CONFIRMED BY HER 2026-10-31.**
  ⚠️ **THE SIGNATURE WAS "Rose / Indie Client Care Team" FROM `clients@indielaw.com`, NOT A FULL NAME FROM A
  NAMED ADDRESS** — better than the unsigned 2026-08-25 email that started this, but not quite the "named,
  signed updates" she was promised. **DELIBERATELY NOT RAISED AS A COMPLAINT** on a good-news email;
  instead her reply asks who her point of contact is for the trademark final action steps, which produces a
  named person as a FORWARD question rather than a backward grievance. ▶ **The relationship is repaired as
  of this date. Treat it as such.** ⚠️ Do NOT write "the third change" to them — stick to dated facts. Do
  not re-open "switch firms" unless the pattern resumes. **Total paid to date $6,229** (the $500 refund came back 2026-10-31, so **net $5,729**). Full five-error history is in BUSINESS & LEGAL above.
- **Annual report** (first one, adds her EIN to Sunbiz): **Jan 1 – May 1, 2027, $400 late fee.** Any other
  "annual report" solicitation is the scam wave.
- **Your Fashion Friend closure:** county closure email SENT 2026-09-29 + Notice of Business Closure form
  sent 2026-09-30 (out-of-business **Sept 29, 2026** — the date her accountant needs; BTR 0598950). City
  closure email SENT 2026-09-30 (BUS-0004264 / COU-1051980) — **do NOT pay the $225.52 + $15 city renewal.**
  ✅✅ **THE CITY IS CONFIRMED CLOSED, 2026-10-05** — written confirmation from **Lanre Onagoruwa, Business
  Tax Team, City of Orlando Economic Development**: *"The case has been closed."* Keep that email.
  🚨 **THE COUNTY HAS NEVER CONFIRMED.** City and county are SEPARATE receipts; only the city has answered.
  ▶ **She should chase a written county confirmation for BTR 0598950** (btpc@octaxcol.com / 407-434-0312) —
  an unconfirmed county closure can still generate a renewal bill or a delinquency notice.
  1559 Harston Ave is **inside Orlando city limits** (Property Appraiser: Municipality ORLANDO).
- **Still to do:** Style Star LLC city BTR via OpenCounter (orlando.opencounter.com/permits/business-tax-
  receipt, Sunbiz + EIN) + Home Occupation Application ($50; site address, home sq ft, office sq ft ≤25% of a
  floor and ≤500, trips/day, employees, description, hand floor-plan sketch with dimensions, HOA check,
  signature; send both + Sunbiz proof to businesstax@orlando.gov) · Style Star county BTR (octaxcol.com) ·
  Sunbiz CR4E001 §4 (mailed) by ~Oct 29 · tell her accountant Sept 29 and ask about startup expenses.

### 💰 MONEY PATH — CURRENT STATE
- **Amazon dashboard table** (AFFILIATE STATUS section) — last row Sep 30: $8.18 · 11 shipped · 28 ordered ·
  347 clicks · 8.07%. **ADD A ROW, never replace.** Ask for a fresh reading.
- **CJ / AWIN pending queues** — re-check in a week or two, not every session.
- **Amazon Storefront + Pinterest:** two confirmations still never asked — the Associates disclosure on the
  Storefront bio AND every pin; and bio cross-links (tap "Visit site" on a pin to see where it lands).
- **Plausible analytics is live** — a login, not a build. Ask whether she can get in, then read it with her.

### 🎨 CONTENT / MARKETING
- 👩‍🎓 **CAROLINE, SOCIAL MEDIA ASSISTANT/INTERN — HIRED 2026-12-21.** College student; proposed start **Jan 11, 2027**, 16
  weeks (the semester). She has her own growth ideas. ▶ **BRAND KIT built for her the same day, from the LIVE `styles.css`
  (fonts, hexes) and the repo's logo files:** https://claude.ai/artifact/6k92Pc7pWwwyXZrQNTdJK9 — private to Cath until she
  shares it. Fonts: DM Serif Display · Jost · DM Sans · Lora · Dancing Script (signature only). ⚠️ **Update the kit if a
  brand colour or font ever changes.** Caroline's exact font question was not yet relayed — ask.
  ▶ **HER EDITS TO THE KIT, SAME DAY:** removed "real photos only" and "no AI backgrounds" (Claude had generalised them from
  ONE Contact-page call — never her rule); quote now ends *"I created this with all my love and intention"*. ⭐ **SOCIAL
  POSTS NOW AIM AT WOMEN 35 TO 55 — Caroline's suggestion, Cath agreed. THIS IS A MARKETING FOCUS ONLY: the app stays open
  to every woman 18 to 80+, and is never to be narrowed or to ask a woman's age because of it.**
- **Fiverr:** two off-brand rounds; she asked them ONLY to fix two spellings ("Analize", "quizz"), then done.
  Claude built 6 replacement posts in her brand (sent in-session, not committed). **She posted "A stylist in
  your pocket" 2026-10-02; five unposted** (Ask your stylist · Star of the Week DVF Jeanne · quiz sliders ·
  Analyze your outfit · "You don't follow the rules of style. You quietly write your own.").
- **Pinterest:** business account `StyleStarbyCatherine` live, first pin on "Personal Style"; canvas
  https://claude.ai/artifact/WXN4HwP4PaH2SFssKGpVaS (export 2000×3000). Instagram templates parked:
  https://claude.ai/artifact/CW7xEo5a1aLm5bf3n8hWYb.

### 🛍️🛍️ SHOPMY + INSTAGRAM — HER LOOSE ENDS FROM 2026-10-05, SAVED AT HER ASK
▶ **Her words: *"Everything you mentioned above I definitely want to get to…please save all those loose
ends to revisit."*** ⚠️ **NONE OF THIS IS STARTED. It is hers to execute; Claude drafts.**
**SHOPMY — the first lever that may get round her traffic ceiling.** Checked live 2026-10-05, not recalled.
Curated application (`shopmy.us/apply`, 3-5 business days), **no stated follower minimum** — they review a
public social presence that consistently features products. **47,000+ brands at 10-30%, including
Nordstrom, Anthropologie and Revolve** — Nordstrom being the one store still blocking her Edit, and one
that declined her via Impact for TRAFFIC. ▶ **That is the whole argument: ShopMy gates on taste and
content, not audience size.**
- ⭐ **A REFERRAL LINK SKIPS THE APPLICATION QUEUE ENTIRELY** — which sidesteps the exact weakness she
  named (*"right now my instagram is not reading as product recs other than when i post star of the
  week"*). She has seen creators give these out on YouTube. ⚠️ **THE REFERRER EARNS 10% OF HER
  COMMISSIONS AND BRAND-COLLAB EARNINGS FOR HER FIRST 6 MONTHS.** Third-party write-ups say ShopMy pays
  that, not her (*"no additional cost… not from a separate fee charged to you"*) — **NOT CONFIRMED IN
  SHOPMY'S OWN WORDS; she should ask them directly before clicking.** ▶ Suggested she look for a stylist
  peer already on it rather than a stranger: same cost either way, and the relationship is worth more.
- 🚨 **IN-APP SHOPMY LINKS ARE A PARTNER CONVERSATION, NEVER A QUIET BUILD.** Their ToS **§14** needs
  explicit written consent to develop "software, applications, or browser extensions that interact with"
  their services; **§8** bars routing their tracking/attribution through "APIs, software tools." And
  their developer docs say the API is **for brands only** (*"at this time there is no API Key for
  Creators"*), with a separate OAuth path marked *"for external partners"*, access *"not yet publicly
  available"*. ▶▶ **So Style Star would have to ask to be a partner. Claude offered to draft that email
  (what Style Star is, the integration, her real 6-8% conversion); SHE SAID YES AND IT IS NOT WRITTEN
  YET.** ⚠️ Do not write a line of ShopMy integration code before they answer.
- ✅ **HER OWN ANSWER ON SCOPE, 2026-10-05: she wants BOTH** — *"I think a storefront would be good to
  have, but also using inside the app would be good too if that is possible."* ▶ **Order: referral
  sign-up → build the ShopMy shop (unblocked) → Instagram toward product recs → the partner email.**
- ⚠️ **KEEP HER DIRECT RELATIONSHIPS DIRECT.** ShopMy layers on top of Rakuten/Impact/CJ for part of its
  catalogue, so for her nine already-earning shops it is only a middleman. **ShopMy is for brands she
  CANNOT get directly.** 🚨 **AND AMAZON STAYS AMAZON** — her Creators API photo access needs 10
  qualifying sales in a trailing 30 days, and 66 of 73 `/finds` photos depend on it.
**INSTAGRAM — THE DIAGNOSIS, AND IT MAY BE THE WHOLE EXPLANATION.** She posts Star of the Week **as a
STORY**, which is gone in 24 hours. ▶▶ **So her profile shows no product recommendations the next day —
which is exactly what ShopMy reviews, and exactly the gap she named.** Three fixes, all small, none done:
**(a)** save Stories to a **Highlight** (*Star of the Week*, *Shop My Amazon*) so they stop evaporating;
**(b)** put Star of the Week in the **FEED** as well as the Story — the photo and the words already
exist, and it is 52 permanent product recommendations a year; **(c)** the **Storefront link in her bio**.
⚠️ **FTC disclosure belongs in the caption, near the START** — her app carries it on eleven screens and
Instagram is the one place the habit is not built. ShopMy's §12 will want the same.
▶ **A FEED-POST CAPTION FOR THE BOOTS IS WRITTEN AND SHE APPROVED IT** (*"I like that a lot as a post.
The words you wrote are great"*) — long and short versions, built on her own note (*"I have them in brown,
black and red"*, which is the most persuasive line on the card). ✅ **POSTED 2026-10-06 (her words: "the insta post went out").** ⚠️ `#styleoverfifty`
was deliberately LEFT OUT and flagged to her: it performs, but it cuts against her own *"literally any
woman, 18 to 80+"*. Her call, not swept.
▶ **HER STOREFRONT STORY GRAPHIC went through two rounds and is good** (dressing-room backdrop, the phone
enlarged until it reads as clothes rather than UI — she solved the "interface is chrome" objection by
SCALING UP rather than removing, and it worked). ✅ **FIXED BY HER 2026-10-06 — the drawn button is now a real link sticker.** *Original note:* **the gold "SHOP MY
AMAZON" on it is a DRAWN button, not tappable.** Delete it, leave the space, drop Instagram's real link
sticker there (`https://www.amazon.com/shop/stylestar01?tag=stylestar01-20`, sticker text SHOP MY AMAZON).
⚠️ **One link sticker per slide** — two slides for two links.
**✅ DECIDED 2026-10-05, DO NOT RE-OPEN: `/finds` ITEM LINKS KEEP POINTING AT THE ITEM.** She asked
whether every Amazon Finds card should land on the Storefront instead, so a woman sees everything.
▶ **No, on three grounds: it would put a price and a photo on a card that lands on a BROWSE page (her own
2026-09-06 "generic store search dressed as a find" ban); it would spend her 8.07% conversion, which is
high precisely because the click lands on the thing she just chose; and lengthening the path to purchase
risks the 10-sales-in-30-days Amazon photo access she only got on 10-02.** ⚠️ **The browse surface
already exists — `/finds` IS it (73 pieces, 10 categories, search, pill nav), and the tan Storefront pill
is already on it twice, top and bottom.** ▶ **Her instinct was right about the GAP, wrong about the
place: the woman with nowhere to go is the one who sees a boots POST and does not want boots. That is an
Instagram caption fix, not a code change.**
⚠️ **AND THE CATEGORY-CROSSLINK IDEA IS ANSWERED AND CLOSED: her Storefront's main list is 67 items
against `/finds`'s 73** (read off her own screenshot) — near-duplicates, so per-category links would send
a woman in a circle. ▶ **The clean split, which she is already doing instinctively: the STOREFRONT is
where Instagram traffic lands, `/finds` is where app traffic lands. One curation, two front doors, no
second catalogue to feed.**

### 🚨 STILL OPEN, CARRIED FORWARD
- **Heather / $8,900 dress** — unconfirmed; no default ceiling for an UNSTATED price. Three options (default
  ceiling · honest outlier label · accept it), none decided. Chase detail before building.
- **Her three priorities** (searches · traffic · affiliates) — still unsequenced; she wanted to organise her
  own thoughts. Do not launch unprompted.
- **App:** Edit CSV importer (the Edit has none; Finds does — photos will still need her eye) · Complete the
  Look → Amazon · `RES_EDIT_MAX` past 10 · SerpApi spend cap (warn, never block) · flaky `curated.js`
  never-wear check (isolated context, never a loosened assertion) · the second tester's two unscoped asks
  ("will it learn her style?", "after quiz no personalized findings") · twelve Rakuten draft entries.
- **Homework only she can do:** 4 (spot-verify stores) and 6 (the real quality gate).
- **Small decisions:** taxonomy gaps and the four confessed defaults.
- ⚠️ **Known test debt, not regressions:** `trending.js` 17 failures on old AND new code (stale "all 15
  cards" counts) · `ssfind` UNSCORED-shop check · `wksbig.js` needs a missing `/tmp/stub.png` ·
  `scratchpad/fromedit.mjs` reads `urls.txt` from an OLD session's scratchpad path — repoint when next touched.
▶ **NOTHING HERE HAS A HARD DATE EXCEPT CR4E001 (~Oct 29) AND THE 2027 ANNUAL REPORT.**
## 📌📌 STANDING REFERENCE — WHAT IS STILL TRUE (compacted from 2026-09-06 through 2026-09-11)
🚨 **THE SESSION BLOCKS BEHIND THIS SECTION WERE ARCHIVED IN WAVES AND NOTHING WAS DELETED** — they are
in `CLAUDE-archive.md` under *"ARCHIVED 2026-09-10"* and *"ARCHIVED 2026-09-11 (second session)"*, in
full, and git holds every version. The 2026-09-11 wave alone was **written straight into this section
without ever being compacted** and had pushed the whole file back to ~68,000 tokens — the same failure
mode this file was cut back from twice before, now fixed the same way both times.
▶▶ **EVERY PARAGRAPH WAS PUT THROUGH HER OWN TEST FIRST — *is this what HAPPENED, or is this what is
TRUE RIGHT NOW?*** Everything in the second category is rewritten below. **The blow-by-blow of how each
was found and built is in the archive; read it for how something came to be.**

### 🏬🏬 HER STORE ROSTER — **133 SHOPS**, HER LIST
🚨🚨 **THE LIST IS CLOSED. HER WORDS, 2026-09-08:** ***"the list i gave you is complete for now. I don't
want to add any more. Of course if we get more affilates approved, we will add them, but for now I don't
want to add any more stores."*** ▶▶ **SO DO NOT ASK HER FOR STORE NAMES, and do not re-propose the
~200 goal** — she reviewed the field herself and stopped. **THE ONLY TRIGGER FOR ADDING A SHOP IS AN
AFFILIATE APPROVAL.**
▶ **She reopened it once, on 2026-09-09, and only because Claude brought her EVIDENCE**: a gap list
built from sellers Google was already returning and discarding across 13 real searches. She picked ten
— **Gap Factory · Moda Operandi · Merlette · ViX Swimwear · ASTR the Label · Pact · PacSun · Tommy
Hilfiger · Aeropostale · FWRD**. ⚠️ **That is the ONLY way to bring her more shops: she chooses from
evidence, she does not do homework.** **Measured gain: 243 → 273 usable products across the same 13
searches, 47% → 53%.**
▶ **She also ruled ETSY back IN** (*"They are great for jewelry especially"*) and flagged **Saks OFF
5th as closed down**. **Kohl's and Zara are both IN and Zara carries her full scores.**
🚨🚨 **133 IN `STORES`, ZERO UNSCORED — CLOSED 2026-09-13.** She caught that "unscored is fine" was the
wrong framing for stores already on her list; the median-of-neighbors draft tool did the work, she
corrected 13 and approved the other 20 as drafted (full story in "WHERE WE LEFT OFF" and the ledger's
own entry above). **`docs/current-stores.txt` holds the live list; generated allowlist in sync.**
⚠️ **AN UNSCORED SHOP WAS FINDABLE, NOT RECOMMENDABLE** — it sat at the end of the store ranking and the
stylist wouldn't describe it. **That gap no longer exists.** ▶ **The old rule still holds for any FUTURE
store an affiliate approval brings: a shop needs a NAME and a SEARCH URL to be found, and THAT IS ALL SHE
OWES TO START** — but do not let it become an excuse to leave a new one half-tagged indefinitely; close
the gap the same way, with a drafted review she corrects, once there's more than one or two to batch.
⚠️ **MANY SEARCH URLS ARE UNVERIFIED** (bot-walled, or results render client-side so a real term and
gibberish come back identical) and are marked `// ⚠️ url unverified`. **This does NOT affect whether
her products are found — the finder matches by DOMAIN.** It only shapes an outbound "find this at X"
link. **Fix one opportunistically from her address bar if a link lands wrong; do not ask her for
fifteen.** ⚠️ **AERIE AND AMERICAN EAGLE SHARE `ae.com` ON PURPOSE.**
⚠️ **SIX OF HER 107 CATALOG PICKS ARE DEACTIVATED because their shop is gone** (`p001` `p015` `p057`
`p064` `p089` `p104` — Madewell, COS, Marine Layer). **101 active.**

### ▶ THE PRODUCT FINDER — WHAT IS BUILT AND WHAT IT KNOWS
▶ **THE FILES:** `netlify/functions/product-find.js` (server, holds the key) · `netlify/functions/lib/
find-products.js` (the finder) · `netlify/functions/lib/store-domains.js` (**generated**) ·
`scripts/build-store-domains.js` · `scripts/lib/stores.js` (the ONE `STORES` reader) ·
`scratchpad/findprod.js` **63** · `scratchpad/chatfind.js` **63** · `scratchpad/ssfind.js` **96** ·
`scratchpad/findlive.js` (live bench).
⭐ **IT SERVES ALL THREE SHOPPING SURFACES** — the stylist chat, Shop your Style and the Wardrobe rows
— through the ONE `_findBlockHtml` builder, the ONE `_ssFindPaint` painter and the ONE `_findFetch`,
so there is exactly one `product-find` call site in the app. **A second card loop is how the `<<FIND>>`
marker leaked and how the two-row regression happened.**
⚠️ **THE FINDER FINDS; THE PAGE CHOOSES.** `find-products.js` holds NO copy of her brief and never
ranks for style. **`curatedPicks()` and `filterNeverWear()` remain the ONE picker** — adding her rules
to the finder would make it the fourth copy, which is the bug this project paid for four times in one
day.
**HER RULE IS STRUCTURAL: three verdicts, never two** — `CONFIRMED` · `REJECTED` · `UNKNOWN`, and
**UNKNOWN IS NEVER A PASS.** A product is an exact match only when every requirement she stated is
CONFIRMED. **Everything she KEEPS must be CONFIRMED; only what she RELEASED may be unknown.**
⚠️ **`size` AND `width` ARE DELIBERATELY SOFT, AND THIS IS NOT A LOOSENING — READ BEFORE "RESTORING"
IT.** Her saved size comes from her profile, not her sentence, and most retailer offers do not publish
size — so an UNKNOWN on size was demoting every dress and the app was honestly reporting nothing exact
about products that matched every word she typed. **An unknown on size/width no longer blocks
exactness; an unknown on anything SHE SAID still does, and a REJECTED on anything still does.**
**THE FOUR TRAPS, ENCODED AND PINNED BY TESTS BUILT ON REAL CAPTURED PRODUCTS:**
1. **A print is not a colour** — "Palace Tiger Pink" must never confirm blush.
2. **Satin is a weave, silk is a fibre** — `95% polyester` REJECTS silk outright.
3. **Faux-wrap is not a wrap** — and only the retailer's own title said so; Google's tidy title passed it.
4. **Wide calf is not wide width, and "W 7" is a women's 7** — an explicit non-wide width beats any
   marketing phrase. ⚠️ **One real DSW boot contradicted ITSELF** across its title and its variant.
**FIVE MEASURED CORRECTIONS THAT MUST NOT BE UNDONE:**
- **Queries are POOLED, never replaced.** Broadening CHANGES the pool rather than enlarging it — the
  broad query lost the DVF that the narrow one found.
- **Size and width stay OUT of the search words** (in the words scored **8/40** against **30/40**, by
  pushing Google toward eBay and Poshmark).
- **COLOUR, FABRIC and CUT must appear in HER OWN SENTENCE or they are dropped** (`_findKeepHerWords`,
  and it is **WORD-LEVEL** — `"fitted midi"` where only *midi* was hers becomes `"midi"`).
  **ITEM may still be inferred; SIZE/WIDTH come from her saved prefs.**
  🚨 **THIS IS A CODE RULE BECAUSE THE PROMPT RULE FAILED HER.** The prompt already said "never invent
  a requirement she did not give"; the model recommended a jewel tone, then searched for one as if she
  had asked. **A rule checked in code before it can reach a card is the fix. That is the Stitch Fix
  lesson.**
- **A REQUEST WITH AN ITEM ALWAYS PRODUCES AT LEAST ONE QUERY.** `buildQueries` once excluded the bare
  `women's <item>`, built ZERO queries, searched for nothing, and reported *"I could not find that in
  your shops"* — ▶ **the most convincing way possible to be wrong.**
- **`matchStore` ANCHORS ON LEADING TOKENS, NEVER ON A SHORTER LENGTH GUARD.** Its old `k.length > 4`
  rule silently threw away **thirteen** of her shops (Belk · Saks · Zara · Etsy · IZOD · NYDJ · Soma ·
  LOFT · Quay · ASOS · H&M · Gap · DSW) because Google almost never writes a bare name. ⚠️ **Dropping
  the guard to `>3` would let "saks" match INSIDE a name.** The longest prefix is tried first so
  *"Nordstrom Rack"* never resolves to Nordstrom. **Knowingly accepted: "Saks OFF 5TH" → Saks and "Gap
  Factory" → Gap.**
**HOW CHAT TRIGGERS IT:** the stylist emits ONE marker as the FIRST thing in her reply —
`<<FIND item=dress; colour=blush; fabric=silk; cut=wrap>>` — then answers normally. ▶▶ **FIRST ON
PURPOSE: the reply streams ~16-20s and a search takes ~5-8s, so firing on the marker runs them TOGETHER
and the wait is the LONGER of the two, never the sum.** ⚠️ **She never sees it** — stripped in
`addChatMsg`, the ONE choke point every bot bubble passes through.
⚠️ **`filterNeverWear` MUST BE HANDED HER WHOLE REQUEST** (`item + colour + fabric + cut`), not just
the noun. `_SEARCH_VETO` contains "wrap", so passing only `"dress"` made the app **silently delete
every wrap dress from her own answer to "blush silk WRAP dress."**
⚠️ **THE BROWSE WALL LANDS ON A STORE SEARCH FOR THE EXACT TITLE, NOT ON THE PRODUCT PAGE — AND THAT
IS HER APPROVED DESIGN, NOT A DOWNGRADE.** Her sketch was *spend a look-up when she taps*; she was told
why it was built differently and said ***"ok let's try this it sounds good, let's see how we like
it."*** **The verified cards keep their exact product links, and feed cards carry the product's own
url.** ⚠️ **iOS blocks a link opened after an `await` as a pop-up**, which is why a look-up-on-tap
would silently do nothing for some women. ▶ **If she ever wants the exact landing it is about four
lines.**
⚠️ **`?debug=1` ON THE URL** shows a panel BELOW the cards naming what was searched, searches fired,
products in her shops, look-ups spent, exact/near-miss/browse counts, timings and searches left.
**Read ONCE at boot** so there is nothing to leave switched on. ▶ **It has paid for itself twice**;
`search time` pinned exactly at the ceiling beside `products in your shops 0` is a HUNG request and
nothing else.
⚠️ **Caps: 4 searches + 6 product look-ups per request, 8 requests/minute per IP, 9-second per-call
ceiling, 30-minute warm-instance cache, plus a 24-hour per-browser cache.**

### 💰🚨 SERPAPI — HOW IT IS BUDGETED, AND WHAT MUST NEVER BE DONE TO IT
▶▶ **ONE SHOPPING QUESTION IS NOT ONE SEARCH.** It is up to **4 searches + 6 product look-ups = TEN
calls**, and SerpApi counts every one. **So a 250/month plan is really 25–60 shopping questions a
month, across all users.**
▶ **THE STANDING RULE THAT CAME OUT OF THAT: BUILD AGAINST CAPTURED FIXTURES, NEVER HER LIVE
ALLOWANCE.** `scratchpad/findprod.js` works this way — real product data captured once, tested forever,
no network. **~141 of her searches were burned in one afternoon of testing against the live endpoint.**
✅ **THE SEATBELT IS BUILT:** the finder asks SerpApi how many searches remain **before spending one**
(the account endpoint is free and exact) and stops with `why:'budget'` below `SERPAPI_RESERVE`
(default **20**, settable in Netlify). ⚠️ **It fails OPEN on purpose** — refusing to shop because a
diagnostic call broke would take the feature down to protect a budget.
⚠️⚠️ **DO NOT RAISE THE PER-CALL CEILING.** It was 10s, raised to 20s on the reasoning that successes
land at 6.6–8.7s — **and the next failure pinned at exactly `20001ms`.** ▶ **A request pinned to the
millisecond on the ceiling is HUNG, not slow, and a bigger ceiling only makes a woman wait longer for
the same honest sentence.** **It sits at 9s today, chosen from real successes.**
⚠️ **A MEASUREMENT FROM THIS SANDBOX IS NOT EVIDENCE ABOUT THE OUTSIDE WORLD UNTIL IT REPEATS.** The
sandbox cannot reach retail sites at all, and its own egress proxy drops connections; a single timeout
from it proves nothing. **Her Netlify function is the only instrument that measures her app.**
▶ **THE RUNNER-UP IF SERPAPI DISAPPOINTS: SearchApi — same $25, ~10× the searches.** ⚠️ **SerpApi's
legal shield does NOT cover the $25/$75 tiers — confirm that with them before paying.** ▶ **The
litigation: Google sued SerpApi; in July 2026 the court GRANTED SerpApi's motion to dismiss. Product
listings are facts — the strongest side of a ruling that already went against Google.** **Mitigation:
keep the integration behind ONE small swappable piece.**
🔒 **`SERPAPI_KEY` is set in Netlify. If she regenerates it, Netlify must be updated or the app quietly
loses its product cards — no error, just advice.**

### ▶▶ THE AGREED SHOPPING EXPERIENCE — **CLAUDE'S SUMMARY OF A FLOW SHE APPROVED. NOT HER WORDS.**
🚨🚨 **THIS USED TO BE HEADED "IN HER WORDS" AND THAT WAS FALSE. Corrected 2026-09-08 when she read
step 4 and said: *"this is not my voice. I did not say this."* She was right** — not one of the six
steps carries this file's marker for her words, while everything genuinely hers below does. ⚠️ **AND
THE DAMAGE WAS REAL: it was quoted back to her as evidence that SHE had been clear, when it was Claude
quoting Claude.** ▶ **APPROVAL IS REAL AND STILL STANDS. It is the AUTHORSHIP that was misstated —
never call these her words again.**
1. The AI reads her sentence into a checklist (item · colour · material · size · width). **It invents nothing.**
2. **The service FINDS** real products.
3. **Her store allowlist throws away everything else** — it already excludes fast fashion, rentals and
   subscription boxes, because those were never in the table.
4. **Each product is CHECKED against the checklist — comparing facts, never guessing.** No tick without evidence.
5. **`curatedPicks()` runs — the SAME picker**, never a copy.
6. **Her sliders and her store dimensions order the results.**
🚨 **NOTE WHAT THAT MEANS: her rule says never CLAIM a requirement is verified unless it can be. IT
SAYS NOTHING ABOUT HOW TO VERIFY.** The mechanism was always Claude's choice — so the 8-word `CUT`
lookup table was Claude's error alone, and flagging the fork was Claude's job alone.

**🚨🚨 HER RULES INSIDE IT, ALL VERBATIM AND ALL STILL LOAD-BEARING:**
▶ **A THIN RESULT SET.** Offered "show the one", "pad the screen" or "show the one and offer to widen",
she chose the third: ***"If there is only one true match, I would rather confidently show her the one
true match than fill the screen with things that aren't what she asked for. Then I would offer to widen
the search."***
▶▶ **AND THE PART SHE ADDED, WHICH IS BETTER THAN ANYTHING OFFERED: THE WOMAN CHOOSES *WHICH
REQUIREMENT* TO RELEASE, ONE AT A TIME.** ***"maybe she wants to keep silk but is open to another shade
of pink, or maybe blush matters most and she is open to satin. That feels much more like how I would
work with a client."*** ⚠️ **So "widen" is not one button, and the app never decides for her which of
her own words mattered least.**
▶ **WHEN A REQUIREMENT CANNOT BE VERIFIED — not hide it, not show it silently (THAT IS THE SHIFT-DRESS
BOX) — show it, labelled honestly, confirmed ones first.** Her stylist voice: *"These three I can
confirm in your width. These two are worth a call to check."*
🚨 **HER RULE, VERBATIM: *never imply that a specific size, width, colour, material or other requirement
is confirmed unless we can actually verify it.*** ⚠️ **She gave it while NOTHING was built** — for once
a rule existed before the picker it governs.
▶ **WHAT CHAT SAYS WHEN IT FINDS NOTHING — HER CALL, and the second sentence is standing:** ***"If
Style Star genuinely looked and there is nothing that meets her requirements, I want it to tell her that
clearly and then help her widen the search. I do not want it falling back to an invented product or
making a generic store search look like something Style Star actually found."*** And: ***"I would
rather show nothing exact than recommend something that isn't what she asked for."*** Her own copy:
***"I couldn't find an exact match today. Would you like me to keep the blush and look at satin, or
keep the silk and look at other shades of pink?"*** Her framing: ***"I don't think finding nothing
exact is a failure if we handle it like a good stylist would."***
🚨🚨 **THIS CHANGED THE APP'S DOCUMENTED FLOOR, ON CHAT ONLY, AND IT IS DELIBERATE. READ BEFORE
"RESTORING" ANYTHING.** Tier 3 — the AI names a plausible piece and opens a store SEARCH — **is removed
in chat and replaced with honesty. Wardrobe Ideas and Shop your Style keep it.** A future session
finding "chat sometimes returns no products" must NOT treat it as a regression.
▶ **HOW A NEAR MISS IS SHOWN — HER SENTENCE, VERBATIM, AND IT BEAT ALL FIVE DRAFTED FOR HER:**
***"I couldn't find exactly what you asked for. This is the closest I could come up with."***
⚠️ **DO NOT PARAPHRASE IT BLANDER AND DO NOT RE-ADD A QUESTION TO IT.** ⭐ **WHY IT IS BETTER, and it
generalises: IT STATES THE TRUTH AND STOPS.**
▶ **AND SHOW THE CLOSEST, DO NOT ASK FIRST — her call:** *"simplify with the closest thing and just let
her know. Simplest answer."* ▶▶ **SHOWING DOES NOT TAKE HER CHOICE AWAY; ASKING WOULD HAVE DELAYED IT**
— it makes her commit to a trade-off before she has seen a single dress, and it costs a second search.
⚠️⚠️ **THE ONE THING THAT MUST HOLD: THE GROUP LABELS.** *"Right colour"* over one set, *"Right fabric
and style"* over another. **If those are dropped or blurred it really does become the app choosing for
her.** ▶ **They appear only when there is more than one group** — one group is nothing to choose
between; two are.
▶ **WHEN CHAT SEARCHES — the stylist JUDGES it, not a button and not a keyword.** ***"I want the
conversation to feel natural, like she is talking to a personal stylist, not operating a shopping
search tool."*** **The case she named:** *"I have a wedding in Napa in October and nothing to wear"*
MUST trigger a search. ⚠️ **And her limit, which is the harder half:** ***"I don't want it searching
just because a product or shopping topic comes up in conversation. It should search when finding real
products is actually NEEDED TO ANSWER what she is asking."*** ▶ **The trigger is NEED, not TOPIC.**
▶ **HOW THE WAIT FEELS — she combined two options into a better one: a warm reply FIRST, a quiet status
line underneath while it works, cards below.** ***"when there is a long time to wait she could think
broken and click out, if she gets a reassurance the search is on, that is much better than just looking
at the screen, I also like the conversational approach of B."*** ⭐ **THE STATUS LINE IS IN HER VOICE,
NOT THE MACHINE'S** — because it tells a woman something no competitor can say: she is watching a
stylist do what a stylist would do. **THE WAIT BECOMES THE PROOF.**
⚠️ **THREE THINGS THAT TURN IT INTO A LOADING SCREEN: (a) the line must REPLACE ITSELF, never stack ·
(b) NOTHING MAY JUMP — cards appear BELOW what she is reading · (c) if the answer is fast the line must
NOT APPEAR AT ALL rather than flash.**
▶ **COST — HER STANCE, RECORDED SO IT IS NOT RE-LITIGATED:** ***"The cost difference does not change my
answer right now. I would rather make the experience excellent first and then understand and control
the cost once we see how women actually use it."*** ▶ **HER CORRECTION 2026-09-08:** ***"at this point
my focus is on making the app as good as it can be, not adding resistance."*** ⚠️⚠️ **SO: WARN, NEVER
BLOCK.** 🚨 **A phrase Claude coined — *"the cap is the seatbelt"* — was quoted back to her twice as
hers and used to justify a cap she never asked for. Only her actual words go in triple-asterisk
italics.**
✅ **THE AFFILIATE TIE-BREAK — ASKED AND ANSWERED: "A", NO EXCEPTION. The app NEVER knows which shops
pay her. Fit and price decide, full stop — even when two options are exactly equally good.** ⚠️ **CLOSED.
Do not re-open it, and do not propose a "tie-break only" softening later — that WAS the option offered
and she declined it.** ▶ **The argument generalises: a tie-break's failure mode is SILENT. No test can
prove a tie was genuine.** 💰 **She was told plainly she will earn less than she could, and chose it.**

### ⭐⭐⭐ HER DECISION: SHOW HER LOTS TO SCROLL THROUGH — BROWSING IS THE POINT
▶▶ ***"yes yes yes the more options she can browse, the better, even if they're not all perfect
matches, even if they are close, if she can scroll through a lot of visuals, that makes it more fun."***
⭐⭐ **AND THE FOUNDER PRINCIPLE UNDERNEATH IT, WHICH REFRAMES THE WHOLE FEATURE:** ***"a stylist loves
to show the client as many options as possible. This is what is great about online shopping. You can
browse sooo many more options than live shopping or than a stylist can physically present to her so the
big browse (even if not a perfect search) is fun, easy and clients love eye candy of swiping photos and
seeing more."***
▶▶ **SO "NOT A PERFECT MATCH" IS NOT A FAILURE ON THIS SURFACE — IT IS THE POINT.** This is the answer
to every future instinct to trim, cap or tidy the row. ⚠️ **It does NOT loosen her honesty rule: it
governs how MANY she sees, never what the app CLAIMS.**
🚨 **NO STORE CAP ON THE PRODUCT ROW — HER EXPLICIT DECISION, and Claude nearly built one by
misreading her:** ***"I don't mind if multiple cards for one store show up. For example if I ask for a
red dress and there are 5 of them at Bloomingdale's I want to see all 5 of them, plus 5 more from
Nordstrom plus whatever mytheresa or Marissa or farm Rio has too. I want to show as many cards for her
to swipe as possible. Not limited."*** ⚠️ **The max-two rule still stands in the Wardrobe compare
carousel and `_shopRules`. This is a recorded EXCEPTION, not a reversal.** ⚠️ **Separate the two things:
the same STORE twice is her design; the same DRESS twice is noise.**
✅✅ **AND IT IS AFFORDABLE, WHICH IS WHY IT CHANGES THE BUILD.** A **search** (~2.5¢) returns up to 60
products already carrying title, store, price and photo; a **look-up** (~2.5¢) checks ONE product and
is what earns a tick — and is **the only way to get a link that reaches the shop and can earn** (every
raw search link points at `google.com/search`). ▶▶ **MORE CARDS: FREE. MORE SEARCHES: 2.5¢ EACH. A
TICK: 2.5¢ EACH.**
✅✅ **CORRECTED 2026-09-19 — THIS ROW USED TO SAY "STILL NOT BUILT" AND THAT WAS STALE, CAUGHT BEFORE A
SESSION ALMOST RE-BUILT IT FROM SCRATCH.** `MAX_VERIFY` dropped from 6 to 4 back on 2026-09-08, and the
browse wall (built 2026-09-08 through 09-10) already spends **zero** look-ups on any card: instead of
verifying a browse card, the page links it straight to that store's own search for the exact product
title — instant, still affiliate-wrapped so it still earns, and immune to the iOS pop-up-blocker problem
a tap-triggered look-up would hit (nothing has to `await` before the tap). **THE CODE'S OWN COMMENT SAYS
THE "lazy look-up on tap" SKETCH WAS CONSIDERED AND DELIBERATELY REJECTED FOR EXACTLY THAT REASON before
this was built** — so a future session proposing it is proposing the road already tried and left. ⚠️ **The
4 look-ups still spent every request are not waste** — they verify the cards that LEAD the row, the ones
the app calls "confirmed," and that promise cannot be made lazy without breaking her own never-claim-
unverified rule. ▶ **THE ONE GENUINE GAP LEFT, small and not yet built:** the whole row — including the
free browse cards that need no verification — waits behind the paid look-ups and the AI judge call before
anything paints. Browse cards could paint the moment the search itself returns, with the verified leads
filling in a beat later. **No cost change, no card-count change — purely a perceived-speed improvement.**
Not started; ask her before building it, since it's a real (if small) change to how the wait feels, and
her rules about the wait (the status line replaces itself, nothing jumps, a fast answer skips it) apply.
▶ **THE OTHER UNSTARTED LEVER, HERS TO SAY YES TO: her belted-dress question fired only 1 of the 4
searches `MAX_QUERIES` allows.** Three or four would multiply the pool for about 5-7¢ a question.

### ▶ HER TWELVE SLIDER POSITIONS — ⚠️ **NEVER ARCHIVE THIS**
✅ **Recorded 2026-09-08 from her own Style Signature screenshot, read off the pixels, not estimated:**
the track spans x=368..1040 and **every one of the twelve knobs lands within 0.025 of a whole stop.**
```
answers = [8, 7, 6, 9, 7, 6, 7, 7, 8, 10, 7, 9]
```
| # | Slider | Her value |
|---|---|---|
| 0 | Style direction · Classic→Trendy | **8** leaning trendy |
| 1 | Overall vibe · Natural→Glam | **7** slightly glam |
| 2 | Style flavor · Preppy→Edgy | **6** a mix of both |
| 3 | Outfit complexity · Simple→Detailed | **9** mostly detailed |
| 4 | Dress level · Casual→Dressy | **7** slightly dressy |
| 5 | Lifestyle · Sporty→Professional | **6** a blend of both |
| 6 | Color preference · Neutral→Colorful | **7** slightly colorful |
| 7 | Pattern preference · Solids→Prints | **7** slightly print-forward |
| 8 | Fit preference · Relaxed→Fitted | **8** leaning fitted |
| 9 | Style priority · Comfort→Style | **10** very style-driven |
| 10 | Modesty level · Modest→Alluring | **7** slightly alluring |
| 11 | Presence · Understated→Statement | **9** strong presence |
▶ **Her derived matching profile, through the app's own `_herDims()`: alluring 6.40 · trendy 0.70 ·
dressy 0.60 · fitted 0.70 · color 0.60.** ⭐ **THIS IS THE PROFILE TO MEASURE ANY STORE RANKING
AGAINST.** ⚠️ **It is a fact she supplied, not a build that happened, and it was asked for twice before
because nobody wrote it down. Re-ask only if she says she has retaken the quiz.**

### ⭐⭐ STAR OF THE WEEK — HOW IT WORKS
🚨🚨 **THE STAR'S OWN GOLD WAS BROWNISH TOO, AND IT'S FIXED — 2026-09-22.** She caught one washed-out
gold star on the Amazon Finds page and asked for a bright yellow fix; checking the code found the exact
same gradient (`FDF0B8→CE9A26`) copy-pasted into **8 places**, including the twin stars this section
governs (both the Welcome Back card and the Discovery page). ▶▶ **THIS OVERTURNS A NAMED PRIOR
DECISION — "her pick B2", 2026-08-25, which chose this gradient OVER a flatter gold (`#E0B84C`) — and
that pick turned out to be the same washed-out problem session seventeen already fixed on the raster
star art, just never swept into this inline SVG copy.** All 8 now use flat `#FFD500`, matching the
already-established correct fix. `scratchpad/wksbig.js` (the test protecting the 2026-08-25 pick) is
updated to assert the corrected color, not the old gradient — the gradient itself was the bug. ▶ **If
this ever looks wrong on a real phone, that is the thing to check now, not the position/spacing math
the rest of this section covers.**
🚨 **HER RULE, 2026-09-11: *"star of the week is only for items we have photos of."*** Two tables, not
the same thing: `WEEK_STARS` (35 entries) is the LIBRARY — being there does nothing on its own.
`WEEK_STAR_PHOTO_ORDER` (16 names) is the WHITELIST, and the only thing that rotates. A photo is only
ours to show when `_affMid()` resolves — an affiliate approval with that retailer licenses it, never the
fact that the image is fetchable. ⚠️⚠️ **SO THE STAR CAN ONLY EVER SHOW PIECES FROM HER NINE APPROVED
SHOPS, ALL LUXURY — that is why every Star is $45+, and no curation changes it.** 19 of the 35 have no
photo and can never rotate today.
🚨🚨 **THE TRAP: THE PLAY ORDER IS NOT LIST ORDER.** The star is
`pool[floor(days-since-anchor/7) mod pool.length]` — the array is ROTATED relative to what a woman sees,
so entries at the top are reached LAST, after the wrap. **"Append at the end" is NOT safe** — it can shove
earlier entries weeks later (caught only by computing the whole schedule before and after committing).
**The list's LENGTH is the modulus**, so adding or removing even one piece re-maps every week.
⚠️⚠️ **NEVER EDIT THIS LIST WITHOUT RE-RUNNING THE SCHEDULE, WEEK BY WEEK.** The anchor (`2026-08-09`) is
load-bearing; reorder the list instead of moving it. ⭐ **Use the instrument, not hand math:** call the
app's own `_weekStar(date)` in Playwright for each Sunday.
▶ **THE LIVE SCHEDULE AS OF 2026-09-13 — 17 weeks, then repeats from 3 Jan** (re-measure rather than
trusting this — every list edit moves it; this run re-computed with a faithful re-implementation of
`_weekStarIndex`, not by hand):
| Sun | Piece | Store | Price |
|---|---|---|---|
| Sep 6 | Saint Laurent SL M136 Sunglasses | COUTR | $363 |
| Sep 13 | Vilebrequin Long Mesh Cover-Up Dress | Vilebrequin | $405 |
| Sep 20 | Veronica Beard Crosbie Jean | Marissa Collections | $248 |
| Sep 27 | Simkhai Stella Suede Block Heel Sandal | Olivela | $445 |
| Oct 4 | Isabella Celini Stackable Love Bracelet | Etsy | ~$50 |
| Oct 11 | Love Hearts Find Me Pendant Necklace | Jane Win · Olivela | $278 |
| Oct 18 | DVF Jeanne Silk Jersey Wrap Dress | Diane von Furstenberg | $678 |
| Oct 25 | Valentino Garavani Rockstud Medium Suede Pouch | Mytheresa | $790 |
| Nov 1 | Gucci GG Canvas Mini Shoulder Bag | Mytheresa | $1,100 |
| Nov 8 | Simkhai Devon Suede Tote | Olivela | $695 |
| Nov 15 | Fleur du Mal Sculpt Molded Sports Bra | Fleur du Mal | $98 |
| Nov 22 | Stella McCartney Falabella Mini Embellished Bag | Mytheresa | $1,595 |
| Nov 29 | Cashmere & Silk Pashmina | Cashmere Boutique | $219 |
| Dec 6 | Zoe Lev Diamond & 14k Gold Bezel Pendant Necklace | Olivela | $825 |
| Dec 13 | Valentino Garavani VLOGO Reversible Belt | Mytheresa | $570 |
| Dec 20 | Open Heart Necklace | Etsy | ~$45 |
| Dec 27 | Valentino Square Oversized Sunglasses | Marissa Collections | $465 |
🚨 **ADDING THE STELLA MCCARTNEY BAG 2026-09-12 PROVED THE TRAP AGAIN:** appending it at the END of
`WEEK_STAR_PHOTO_ORDER` (16th name) left every date through Nov 15 untouched and pushed Nov 22 onward
one week later — exactly the mechanism this section warns about, verified week-by-week with `_weekStar()`
before committing, not assumed.
🚨 **THE SAME TRAP PROVED ITSELF AGAIN 2026-09-13 WITH THE CASHMERE BOUTIQUE WRAP:** appending it (17th
name) left every date through Nov 22 untouched and pushed Dec 6 onward one week later. ⚠️ **AND THIS ONE
ALSO NEEDED A CODE FIX FIRST, NOT JUST A LIST EDIT** — see `_pxLicensed()` in "MORE STYLE STAR EDIT
ITEMS" above: the photo gate only ever recognised Rakuten, so a CJ-approved piece's photo would have
rendered nothing the week it came up, silently, with no error. Fixed before this entry was added, not
after — verified with a genuine re-implementation of `_weekStarIndex`, checked Nov 29 through 2027-09-26,
not assumed.
▶ **Retired-not-deleted, both deliberate:** the sold-out Serpui bag and the FARM Rio maxi (a TIMING call
about one dress, not a rule about FARM Rio) — both keep their `WEEK_STARS` entries because each carries
a `pxPos` crop `starpx` uses as a worked example. ⚠️ **The Star queue is NOT a mirror of the Edit** — a
piece removed from the Edit (the bangles, the Soncino, the Good American jeans, and now the eleven
non-earning items removed 2026-09-12) stays in the Star library. Photo-gated, not Edit-gated.

### 🎨 THE FINDS PAGE — HER SETTLED DESIGN, AND WHY
The Finds page shares the Edit's own frame (`dream-mirror` toggle, not a copy), hides the shared logo,
and its two hearts tilt toward each other. 🚨 **HER COLOUR: the lightest tan, `#ECBD83`** (Amazon's own
header colour) as the page **BLEED ONLY** — the separation from the card comes from the card's own black
8px frame and silver inset, never from the bleed depth, so it may never be darkened.
🚨🚨 **THERE IS NO TAN ACCENT — CLOSED BY HER.** A tan accent set (tagline, rule, bag, invitation) was
built and shown to her; she ruled it off: *"I think I want HAND SELECTED BY CATHERINE to be in the same
teal color as it is written on the edit page."* ▶▶ **EVERYTHING INSIDE THE FRAME IS THE EDIT'S, BYTE FOR
BYTE** — teal tagline, gold rule, teal bag, teal invitation, all deleted as per-page overrides rather than
recoloured, so the day she changes the Edit's teal this page follows on its own. **Do not re-add a
per-page accent.** ⚠️ **The tan is a background and may never be text — 1.73:1 on white, well under the
4.5:1 floor.**
⚠️ **NO LINEN BACKGROUND ON THIS PAGE ONLY** (her ask — *"take out the background linen... make the whole
page all white"*). The linen is painted by the SHELL (`.ss.dream-mirror`), not the screen, which is why
"make the screen white" alone couldn't touch it; it's overridden via the `finds-velvet` html class,
scoped so the Edit keeps its linen untouched (she said "this page," not "everywhere").
⚠️ **Category headings are 16px** (were 11.5px — a real hierarchy inversion she caught: smaller than her
own note text), with RELATIONAL spacing, never a fixed pixel value — 38px after a card, 20px after the
first heading (which follows the disclosure and has nothing to separate from).
⚠️ **Footer links use TALL tap targets (13px block padding) instead of more gap between them** — two
slim strips with a gap between is a miss-zone, not a bigger target; the padding IS the target.
⚠️ **Each page's closing invitation names the OTHER page** (never itself — a copy-paste risk, asserted
crosswise) in the app's pink `#EC4899` (Edit→Finds; 3.53:1, an improvement on the teal it replaced at
2.94:1, both bold+underlined); the trending link on both stays teal. The invitation is a structural
`display:block` (not dependent on how long the link text happens to be) — selector must be
`.dc-xlink>span`, never `.dc-xlink span` (the nested `.nb` weld breaks otherwise), and the child needs its
own `text-wrap:wrap` since `balance` inherits from the parent sentence.
⚠️ **Both curated subtitles keep a period before the closing heart** ("...I hope you'll love them too.
♥" / "...I hope you love these great finds... ♥") — her deliberate, narrow exception to the app's usual
"no period before a heart" pattern, scoped to exactly those two lines. Don't unify them with the other
nine hearts in the app.
⚠️ **A text widow (the heart orphaning alone) is fixed with `text-wrap:balance` + an `.nb` weld — never
by shortening her copy.** Both curated subtitles carry both, since either could orphan.
🚨🚨 **A CSS CHANGE CAN REACH A RETURNING BROWSER A DAY LATE WITH NO ERROR, EVEN WITH CORRECT
CACHE-CONTROL HEADERS AND NO SERVICE WORKER** — a browser can hold an in-memory copy of the old
stylesheet regardless. The fix is a content-hash query string: `/styles.css?v=<sha256 prefix>`
(`scripts/css-version.js --write`, restamp after every CSS edit — `copy.js` fails on a stale stamp).
✅ **Indexing: requesting it is one-time per page** — both engines re-crawl on their own after that, and
she never needs to resubmit for a content change. **`<lastmod>` in the sitemap is the forever half and
is Claude's job** (`scripts/sitemap-lastmod.js --write` after any edit to `/edit`, `/finds` or
`/trending` — hashes content only, never styling; a first run with no baseline SEEDS, it never stamps,
to avoid lying to a crawler about an unchanged page).
🚨 **A REAL BUG IN THIS SCRIPT, FOUND AND FIXED 2026-09-13: `/trending`'s slice boundary was wrong.**
Its `to` marker was `id="s-wardrobe"`, but `s-wardrobe` actually sits BEFORE `s-trending` in `index.html`
(screens were reordered at some point and this was never updated) — so `indexOf(to, i)` never found it
after `s-trending`, and the slice silently ran to END OF THE FILE. **Every edit anywhere later in the
whole file — all the JS, `WEEK_STARS`, everything — was bumping `/trending`'s `<lastmod>` even though
nothing on that page changed.** Caught only because two unrelated Star-of-the-Week edits both restamped
`/trending` with nothing trending-related touched. **Fixed:** the boundary is now the real next screen,
`id="s-wishlist"`. Confirmed idempotent (a second run reports "nothing moved") and `editshare.js`'s
"every curated page's sitemap date matches what is actually on it" check passes. ⚠️ **The lesson
generalises: a slice bounded by a `to` marker is only as safe as that marker actually being AFTER `from`
in the file — if screens are ever reordered again, re-verify every `SURFACES` boundary in this script.**
✅ **Menu entry: one row in the Shop group beneath the Edit, calling `openFinds()`** — never a bare
`show('s-finds')`, the same affiliate-wrap trap as `/edit`.
⚠️ **TWO HARNESS LESSONS FROM BUILDING THIS PAGE, BOTH GENERALISE:** a render that injects CSS overrides
on top of the real stylesheet is not a render of the real app — delete any `addStyleTag` override before
photographing the real thing; and a deploy check that greps for a colour value can pass on an old
comment that happens to name the same hex — grep the RULE (the selector plus its declaration), never
the bare value.

### 🛒 HIGH/LOW — HER OWN WORRY, ANSWERED BY MEASUREMENT
Her worry: mixing high and low without the app reading as a discount platform. She proposed a third,
splurge-only page and doubted it herself. ✅ **Measurement settled it: her Edit is ALREADY a high/low
mix** (roughly a third under $100, a third $100–299, a third $300+ at every count so far) — **no third
page was needed**, and building one would have split her best page and given her a third thing to
maintain. 🚨 **HER OWN LINE, ON BOTH PAGES, EACH POINTING AT THE OTHER — NEVER REWORD IT:**
***"Mixing high and low is how I dress my clients — here's the other half."***

### 🛒 AMAZON — WHAT CAN AND CANNOT BE DONE FROM HERE
- ✅ **TAX INTERVIEW FULLY COMPLETE, BOTH COUNTRIES — 2026-09-13.** Cath's Associates dashboard flagged
  "Canada Current Tax Status: Incomplete" alongside the already-complete US one. **This is normal, not a
  mistake or a sign she's done anything wrong** — Amazon Associates runs one account across both the
  amazon.com and amazon.ca marketplaces, so it asks every US Associate to also certify non-resident status
  for Canada, in case a Canadian shopper ever buys through her link on amazon.ca. She completed it as a
  non-resident: no permanent establishment in Canada, not an intermediary, is the beneficial owner, no SIN,
  not claiming a treaty-reduced withholding rate, not GST/HST registered. **Both countries now show
  Status: Complete** — US at 0.0% withholding (correct for a US person), Canada at 25.0% (the standard
  non-resident default; it only matters if Canadian-sourced income ever actually occurs, which isn't
  expected). ⚠️ **Nothing further to do here — do not re-flag this as an open item.**
- ⚠️ **Amazon product pages are bot-walled — price and stock can never be verified from this session.**
  Always say so plainly on an Amazon piece; her figure is the only source (same bucket as lululemon and
  Target). The Saturday watchdog files an Amazon piece as NEEDS HER EYE, never BROKEN, by design.
- ▶ **Canonicalise every link to `https://www.amazon.com/dp/<ASIN>`** — strip `ref=` (pure tracking off
  her orders page); keep `th=`/`psc=` only when she deliberately pinned a colourway.
- 🚨🚨 **HER OWN "PHOTOS ON FINDS WILL BE MY OWN, OR NONE" RULE IS RETIRED — HER WORDS, 2026-09-22:
  *"I don't want to keep that as a rule. If we could use Amazon photos that would be amazing."*** ▶▶
  **PROMPTED BY REAL FEEDBACK: two independent testers the same day both asked for photos on this page.**
  ⚠️ **THIS IS A DELIBERATE REVERSAL OF A RULE SHE HERSELF SET (2026-09-11-era), NOT A CORRECTION OF A
  MISTAKE — do not read the old rule as ever having been wrong; she changed her mind with new evidence.**
  `ownPx` (her own photography of a piece she owns) is no longer the only door; Amazon's own catalog
  photos are now something she genuinely wants, WHEN they can honestly be shown.
  ⚠️⚠️ **BUT WANTING THEM DOES NOT MEAN THEY CAN BE USED YET — THE GATE ITSELF IS UNCHANGED BY HER
  DECISION, AND IT ALSO CHANGED NAME THIS SESSION, BEFORE SHE EVEN ASKED.** The "Product Advertising API"
  this file used to name was DEPRECATED by Amazon on May 15, 2026 — it no longer exists. Its replacement,
  the **Creators API**, carries the same shape of gate, confirmed by web search this session (not
  re-derived from an old note): **3 qualifying sales within 180 days of JOINING to become initially
  eligible, then 10 qualifying sales in a TRAILING 30 DAYS to both get AND keep API access** — the old
  "10 sales in 30 days" figure in this file was previously flagged as reported-not-confirmed; it is now
  confirmed, just under the new API's name. ⚠️ **IT IS NOT AUTOMATIC.** Even once eligible, she has to go
  INTO Associates Central herself — Tools menu → Product Advertising API/Creators API — and see a "Join"
  button before credentials exist; nothing in the app can check or trigger this from here.
  ▶▶ **THE ACTUAL NEXT STEP, HERS TO DO, BEFORE ANY CODE GETS WRITTEN: CHECK THAT SCREEN.** Nothing
  about building the photo feature can start until she knows whether a "Join" button is even there for
  her yet. ▶ **AND EVEN IF SHE GETS IT, NOTHING IN THE CODE USES IT TODAY** — wiring the Creators API
  into `/finds` (or the Edit, or anywhere else Amazon photos might now belong) would be new, unbuilt
  work: real API credentials, a new Netlify function or an extension of an existing one, a call to fetch
  each ASIN's image, and a decision about what happens to a piece whose photo call fails (never invent
  one — same honesty floor as everything else in this app). ⚠️ **NOT STARTED. Do not begin wiring this
  in speculatively — confirm eligibility with her first, THEN scope the build with her.**
  ✅✅ **SHE CHECKED, SAME DAY — REAL SCREENSHOT OF `affiliate-program.amazon.com/assoc_credentials/home`,
  NOT ASSUMED.** Confirms everything the web search found, straight from her own account: **both entry
  checkboxes read green — "Have achieved 3 qualifying sales in 180 days" and "Have an Approved
  Associates Account."** ⚠️ **BUT THE PAGE ITSELF, IN RED TEXT, SAYS THE OLD PATH IS RETIRED:** *"PAAPI
  is now available on Creators API. To generate credentials and access PAAPI, please visit Creators
  API."* The legacy "Request for PA API access" button is the one being phased out — she was told to
  click **Creators API** instead, not that button. ▶ **WHAT THIS PAGE DOES NOT SHOW: her actual
  trailing-30-day qualifying-sale count against the 10-sale maintenance bar** — meeting the two green
  boxes opens the door; the 10-in-30 is the separate, harder bar that keeps it open. **NEXT: she clicks
  through to Creators API and reports what it shows about that number** — that is what actually decides
  whether building this now is worth it, or worth waiting for.
  ✅✅ **SHE CLICKED THROUGH, SAME DAY — REAL SCREENSHOT OF `affiliate-program.amazon.com/creatorsapi`.**
  Confirms the mechanism in Amazon's own words, but **the page is generic documentation, not a
  personalized dashboard — it does NOT show her actual trailing-30-day qualifying-sale count.** Their
  own FAQ, verbatim: *"In addition to an approved creators account, you must also have at least 10
  qualifying sales within the past 30 days to access the PA API through the Creators API."* ▶ **AND A
  GENUINELY USEFUL DETAIL THE FAQ ALSO GAVE UP: CREATING AN APP COSTS NOTHING AND DOES NOT ITSELF
  REQUIRE MEETING THE 10-SALE BAR.** The "Create App" button is free to click; the gate only bites when
  she actually CALLS the API afterward — an ineligible account gets `AssociateNotEligible` (and Amazon
  says to allow up to 48 hours before treating that as a real answer, not a bug). ▶▶ **SO THE FASTEST
  WAY TO GET A DEFINITIVE ANSWER ISN'T READING MORE DOCS, IT'S TRYING IT: she can click Create App,
  generate credentials, and a real API call will tell her directly whether she's eligible today** —
  faster and more certain than trying to reconstruct a rolling 30-day count by hand from the dashboard.
  ⚠️ **HER LAST KNOWN DASHBOARD FIGURE (2026-09-21): 13 ordered items, 4 shipped, in a 30-day window** —
  possibly short of 10 depending on how many of the 13 ultimately ship and clear, but that snapshot is
  a week stale against a rolling window, so it's a hint, not an answer. **NEXT, HERS TO DO IF SHE WANTS
  TO KNOW NOW: click Create App and see what a real credential/API call reports.** Nothing gets built
  on this side until she has that answer AND decides she wants the photo feature scoped.
  ⚠️ **A SEPARATE, ALREADY-LIVE NUANCE, WORTH KNOWING BUT NOT ALARM: this rule was always about the
  CURATED `/finds` page.** Amazon has been a scored `STORES` entry and is in the live finder's domain
  allowlist since her Associates approval, so an Amazon result CAN already surface on chat/Shop your
  Style/Wardrobe Ideas, same as any other store — and when it does, its card photo comes from **SerpApi's
  Google Shopping thumbnail**, not from Amazon's own licensed catalog data. That is a different image
  source than the Creators API paragraph above is about, so it does not appear to be the same licensing
  risk — but it was never explicitly reasoned through as its own decision, so flag it if it ever comes up
  rather than assuming it is fine.
- ✅ **`/finds` prices round UP, never to the nearest** (`Math.ceil`, printed with a tilde — `~$17`) —
  a cheaper surprise is recoverable, a dearer one is not (her 2026-07-31 sale-price rule, one step out).
  A trailing qualifier survives rounding ("$9.99 for 4" → "~$10 for 4"). Exact price stays in
  `data-price`. **The Edit keeps exact prices — its shops CAN be read. Do not unify the two pages; the
  difference is a truth difference, not a style one.**
- ✅ **No colour in ANY Finds name** (widened by her from 3 pieces to the whole page), unless the colour
  IS the piece's identity rather than a colourway it happens to ship in — and if a name drops its
  colour, the note must say so ("comes in gold or silver") so nobody arrives to an unexpected variant.
- ▶ **No dashes in Finds copy unless grammatically needed** — her rule, deliberately left untested; it's
  a judgement call (`2-in-1`, `Non-Slip` etc. are all correct), never a regex, and her own copy is never
  rewritten to satisfy it.
- ▶ **A pack goes in the name** ("Ponytail Cuff, 4 Pack"); **a brand goes in the store column**
  ("CRZ YOGA · Amazon") — both measured off her own existing page (3-of-4 and 10-of-11 already did it
  that way), not invented conventions.
- ✅✅ **SHE IS APPROVED (CONDITIONAL) — 2026-09-12. `_AMZ_TAG='stylestar01-20'`, live everywhere.**
  Every Amazon link in the app now tags itself at runtime through the one `_affUrl` branch — the Finds
  page, the Mall, and any Amazon result the live finder surfaces on chat, Shop your Style, Wardrobe
  Ideas or Complete the Look. ⚠️ **She has 180 days from approval for 3 qualifying sales, and only
  TAGGED clicks count** — this edit is what actually starts the clock earning.
  ⚠️ **"CONDITIONAL" MEANS BOUND BY THE OPERATING AGREEMENT** — she flagged this herself; if that
  status ever changes (revoked, or moves to unconditional), it belongs here, live operational status.
  ✅ **Amazon's required sentence, her exact wording, is now on every screen an Amazon link can
  reach** — *"As an Amazon Associate, I earn from qualifying purchases."* (note the comma — this is
  HER wording, not the placeholder that used to sit in this comment).
  ✅ **DISCLOSURE PRESENTATION, SETTLED 2026-09-12 AFTER SHE CALLED THE COMBINED WORDING "CRINGY"
  ON `/finds`.** Her words: *"is there way to make the disclosures look and sound less cringy?"*
  Neither sentence's WORDING changed (Amazon's is contractual, the generic one is her own settled
  copy) — only presentation and placement moved. **`/finds`** drops the generic "Some links may earn a
  commission." line entirely — the whole page is Amazon links, so Amazon's own sentence alone covers
  it; `.dc-disclosure` there reads only *"As an Amazon Associate, I earn from qualifying purchases."*
  **The Mall** moved Amazon's sentence OFF the page-top blanket notice (which wrongly implied all 25
  stores are an Amazon relationship) DOWN to sit under the **"Value & Basics"** category heading — the
  one category with an Amazon card (new `.mall-az` div, injected in `renderMall()` only when
  `group.cat==='Value & Basics'`); the page-top notice reverts to the generic line only. ⚠️ **If a
  second Amazon-tagged store ever lands in a different category, that check needs a second home too.**
  **Everywhere both sentences still apply** (both Shop your Style `shopdisc` locations, Complete the
  Look, the Shop your Style/wishlist screen, chat, both Wardrobe tabs, the Wishlist page) they render on
  **separate lines** via a new `.disc-az{display:block;margin-top:3px}` span, so two facts read as two
  facts rather than one sentence restating itself.
  ⚠️ **SHE ALSO ASKED WHETHER "I" COULD BECOME "we" OR "Style Star LLC" — LEFT AS "I", DELIBERATELY,
  PENDING CONFIRMATION.** No authoritative source found on whether a first-person swap satisfies
  Amazon's required-wording rule, and she is bound by the Operating Agreement now. **Not guessed at;
  flagged to her as a real open question if she wants to pursue confirming it with Amazon directly.**
  ⚠️ **NOT on the Edit** — it carries zero Amazon links today (both moved to `/finds` 2026-09-11); add
  the sentence the day one returns. ⚠️ **NOT on the Star of the Week `.wks-disc`** either, for the same
  reason — no Amazon piece is in `WEEK_STAR_PHOTO_ORDER` today.
  ▶ **The Finds page is the SEVENTH disclosure location**; counting Mall, both Wardrobe tabs and the
  Wishlist too, Amazon's sentence lives on eleven screens — identical everywhere except Finds (alone)
  and the Mall (both sentences, two different places on the page).
  🚨 **THREE WRAP/CENTRE BUGS HER OWN SCREENSHOTS CAUGHT THE SAME DAY, ALL FIXED AND VERIFIED WITH REAL
  RENDERS AT 390/375/360/320px — full measurements are in `CLAUDE-archive.md`:**
  1. **"purchases" wrapped alone onto a second line on Shop your Style and the Wishlist** (her words:
     *"I prefer how it looks on wardrobe list where it all stays on one line"*) — and, found while
     checking every location, on chat too. All three sit inside a 28px side-padding frame that
     Wardrobe's own screen doesn't fight (it already bleeds its own `.scr` into that padding for
     unrelated reasons). Fixed: `.disc-az` on those three now carries a matching `-28px` margin,
     recovering that padding for just the disclosure line — verified to match Wardrobe's own behavior
     exactly, wrapping only at the extreme 320px width as Wardrobe does too.
  2. **That fix's side effect: Shop your Style's disclosure text shifted off-centre.** Cause: CSS's
     over-constrained-margin rule — `#s-shopstyle .ss-disc-top` still inherited `max-width:320px`, and
     with BOTH margins explicitly `-28px` (neither `auto`), the browser silently recalculated
     `margin-right` to force the fit, shifting the whole box left (measured: centre landed at 183px in
     a 390px frame whose true centre is 195px). Fixed with `max-width:none` on that one selector —
     verified centred exactly (195px) at 390 and 360px.
  3. **A second, separately-missed wrap: `/finds`'s own standalone `.dc-disclosure`** — the fix above
     only touched `.disc-az`, a span used where BOTH sentences appear; `/finds` shows Amazon's sentence
     alone with no span, so it was never in scope. Fixed with its own `-36px` margin (an extra 8px
     `.dc-wrap` layer sits on top of `.inner`'s own 28px, so it needs both), scoped to `#s-finds` only —
     the Edit's own longer paragraph shares the base selector and is supposed to wrap. Verified one line
     at all four widths.
  ▶ **THE SHOP YOUR STYLE WAITING STAR, HER ASK, TWO ROUNDS — final CSS: `.ss-find-wait{justify-
  content:flex-start;gap:68px}` plus `margin-top:65px` on `.ss-find-star`.** She wanted the star centred
  between the disclosure and the "Checking what's actually in stock..." caption below it (its horizontal
  centring was already correct, measured, no change needed there). ⚠️ **HER CORRECTION, KEPT GENERAL:
  when two elements are out of balance, the one she's always seen in one spot should anchor — the one
  that's wrong is the one that moves.** Round 1 (`justify-content:flex-start` alone) balanced the gap
  mathematically but did it by pulling the CAPTION up from where it always sat; she caught it —
  *"put the bottom phrase back where it was before and bring the star down. Instead of bringing the
  words up."* Round 2 measured the true midpoint (star's spin animation frozen first, since a live CSS
  transform otherwise inflates `getBoundingClientRect`) and built it as `margin-top:65px` on the star
  plus `gap:68px` on the container — the caption lands back within half a pixel of its original spot
  while the star sits at the true midpoint, 68px clear on both sides. Full numbers in the archive.
- ▶ **Amazon's trademark rules** (read from their own guidelines): a descriptive heading like "Amazon
  Finds" is fine; their marks may never appear in a domain/subdomain (a second reason the path is
  `/finds`); displaying their LOGO triggers a further attribution requirement — so the page uses only
  the word and her own gold star, never their logo.

### 📦 BATCH-ADDING FINDS PIECES — `data/amazon-finds.csv` is the source of truth
```
node scripts/finds-from-csv.js data/amazon-finds.csv          # dry run
node scripts/finds-from-csv.js data/amazon-finds.csv --write  # applies it
node scripts/finds-from-csv.js --check                        # does the page still match the CSV?
```
Columns: `name,store,price,note,url,category` (url takes a full Amazon link or a bare 10-char ASIN,
canonicalised automatically; a non-Amazon link is refused). Category is optional — empty everywhere means
the flat page with no headings; her row order is the page order, and a category first appears where it
lands. Removals are blocked by default (`--allow-removals` to override) so a spreadsheet missing rows
can't silently delete her page. ⚠️ **Pieces are matched by ASIN, never by name** — a rename prints as
`~ old → new` and needs no override, because the ASIN is the piece and the name is a label she edits.
Restamp the sitemap after every batch (`node scripts/sitemap-lastmod.js --write`).
🚨🚨 **EVERY `.dc-*` ANCHOR IS NOW AMBIGUOUS BETWEEN THE EDIT AND FINDS SCREENS.** Always slice by screen
id (`s-dream` / `s-finds`) before searching for one — the importer, `linkwatch` and the watchdog have all
already been bitten by matching the WHOLE file and filing Finds pieces under "the Edit."

### 🚨 `.dc-sign` NOW EXISTS ON TWO PAGES — same trap as above, generalised
Anything anchored on `<div class="dc-sign">With love, Catherine` finds the EDIT'S copy first, because
that's the first occurrence in the file. Slice the screen first (`index('id="s-finds"')` to
`index('id="s-shop"')`), then anchor inside that range. **After any curated-page edit, print BOTH
screens' item counts before doing anything else** — the cheapest habit that catches this every time.

### 💰 WHICH EDIT PIECES EARN
🚨🚨 **AS OF 2026-09-28, ALL 21 EARN — re-measured from the code, not carried forward.**
⚠️ **RE-MEASURE BEFORE QUOTING THIS AGAIN; she may add more at any time, and she has an active ask to
add a lot of FALL pieces.** *The history:* Measured 2026-09-10 at 35 items (17 earning, 18 not), then 33,
then 30 as she trimmed non-earning pieces by hand, then 18 on 2026-09-12 when she had the last eleven
non-affiliate, no-photo items deleted outright (see the Master To-Do List's Edit row for the names), then
19 on 2026-09-13 when the Cashmere & Silk Pashmina was added — her FIRST Edit piece earning through CJ
rather than Rakuten (see "THE MALL NOW HAS ALL EIGHT..." for how CJ wrapping works). **Re-measure before
quoting this if the Edit changes again** — she may add more at any time. What's still true regardless of count:
**`_wlDecorateEdit()` rewrites every `.dc-item-btn` href to an affiliate link AT RUNTIME**
(`index.html:9963`) — the raw hrefs sitting in markup are the SOURCE, not the live link, so a `grep` for
`_affUrl` in the Edit's markup finding zero proves nothing is broken. ⚠️ **Never hard-code affiliate URLs
into the Edit's markup** — it would strand saved wishlist rows on a stale affiliate id and break her
add-by-hand workflow. ⚠️ **Nordstrom is still the one live blocker left** (declined for Impact/traffic);
Amazon now has `_AMZ_TAG` set but carries zero Edit items today (both her Amazon pieces live on `/finds`
— see money-path and the Finds section).

### 🚨 ADDING A MERCHANT IS **FIVE** EDITS — and two of them fail SILENTLY
**(1)** the `STORES` entry, `index.html` — **the only one that needs her** ·
**(2)** `_AFF_MID`, `index.html` — the domain → MID map, or nothing earns ·
**(3)** `MID_TO_STORE`, `scripts/rakuten_feed.py` ·
**(4)** `BUILD_MIDS`, same file, or the nightly feed never ingests it ·
**(5)** ⚠️ **`netlify/functions/lib/store-domains.js` — GENERATED. Run `node
scripts/build-store-domains.js`.** This is the finder's allowlist; miss it and the finder cannot see
inside the shop she was just approved for. **`--check` fails if it is stale. Run it.**
▶ **A SIXTH EDIT WAS RETIRED: `SEARCH_DOMAINS` in `style-ai.js` is now DERIVED from the same generated
file** — it went stale twice in one day when it was hand-typed. ⚠️ **Keep it derived, and do not re-add
a search tool to the stylist to give it a job.**
▶▶ **BOTH SILENT MISSES WERE CAUGHT BY DERIVED TESTS AND BY NOTHING ELSE.** On screen everything looked
perfectly normal — a shop in her table that quietly could not be searched.
▶ **`scripts/store-draft.js` DRAFTS a new store's tags from neighbours she already scored; she
corrects. It never writes.** Her standing ask: *"I want to be able to get approved for more affiliates
and be able to add them without having to go through all."* ⚠️ **A draft she approves is not an
invention — the Garnet Hill lesson was about inventing SILENTLY.**

### 🚨 STANDING DON'Ts LIFTED OUT OF THE ARCHIVED BLOCKS — every one was paid for
- ⚠️⚠️ **NEVER ADOPT A SAVE TOKEN FROM A RESPONSE THAT WASN'T A SUCCESS.** `user-data.js` hands back a
  token even on a FAILED save (502) — by design, so a retry of the SAME save can reuse it. `saveUserRecord()`
  on the client used to adopt it unconditionally, found 2026-09-12: a device whose very first save ever
  failed (the Supabase-401 incident that day) walked away holding a real, valid token for an email with
  NO row behind it, and everything kept working locally until "Get my link" tried to read that row back
  and 404'd in a way that looked exactly like an expired token from the outside. **Gate every token/email
  adoption on `res.ok`, never just on the field being present.**
- ⚠️⚠️ **A CACHED TOKEN MUST BE TIED TO THE ACCOUNT IT WAS MINTED FOR, NEVER TRUSTED FOREVER.**
  `ss_sharelink` (the wishlist share link) was cached in localStorage the moment it was minted and
  shown as "Your wishlist is shared" indefinitely, with no check that it still matched `ss_email` —
  found 2026-09-12 when she texted herself her own share link and it opened to one stray item and a
  test note that were never hers, almost certainly left over from testing the feature live back on
  2026-08-21. **Fixed by tagging every minted token with the email it was minted for
  (`ss_sharelink_email`) and refusing to show/copy it — clearing it out — the moment that stops
  matching the current `ss_email`, including any token cached before this fix shipped (no tag = not
  trusted).** The lesson generalises past this one token: any value cached client-side that encodes
  "which account," never just "what," needs its own account tag checked on every read, not just on
  the day it was written.
- ⚠️⚠️ **DO NOT RE-ADD A WEB SEARCH TOOL TO THE STYLIST CHAT "to help her find more."** That is exactly
  what invented four dresses and four prices for her. **The finder is the only product route in chat.**
- ⚠️ **DO NOT REBUILD THE STORE WORD INDEX.** A rarity-weighted index over her 100 store descriptions
  was built, shown to her and `git revert`ed whole on her word: ***"I don't want this to be complicated.
  I feel like the AI is intelligent enough to already know what each store specializes in."***
- ⚠️ **DO NOT REINTRODUCE "your shops" / "your stores"** in a status line, an empty state or a debug
  label. ***"Clients want me to check all stores. Not just 'your stores' that wording is off so let's
  get rid of it everywhere please."***
- ⚠️ **DO NOT ADD THE THREE DOTS TO `_findStatus`.** **DOTS MEAN THINKING, THE TURNING STAR MEANS
  SHOPPING** — her distinction, and collapsing them throws it away. ⚠️ **And the chat star's gold stroke
  is 1.5 on purpose: at 0.9 it melts into the pink at that size. Do not thin it back because it looks
  heavy in a diff — it was judged at the size it actually renders.**
- ⚠️ **DO NOT TIGHTEN THE PADDING INSIDE A CONTROL.** *"Start a fresh conversation"* has vertical
  padding because that padding IS its tap target; at zero it becomes a 14px-tall button and **her
  audience runs to 80.** ▶ **Tighten the MARGINS around a control, never the padding inside it.**
- ⚠️ **DO NOT PUT THE SOLD-OUT SERPUI BAG BACK IN `WEEK_STAR_PHOTO_ORDER` without checking stock.** Its
  `WEEK_STARS` entry is deliberately KEPT and marked SOLD OUT because it carries the `pxPos` crop that
  `starpx` uses as its worked example.
- ⚠️ **DO NOT DELETE `scratchpad/chatfallback.js` SECTION 13 TO SPEED THE SUITE UP.** It reloads the
  page for real, and it is the only thing that caught a `wrap is not defined` crash where not one card
  rendered. **No parser, no grep and no static test saw it.**
- ⚠️ **A HARNESS THAT DOES NOT SERVE `styles.css` MEASURES BROWSER DEFAULTS AND CALLS THEM FACTS.**
  Seven checks once read `object-fit:fill`, `height:0` and a 60px footer that way — and **two of them
  PASSED, comparing transparent to transparent.** ▶ **`copy.js` serves the real files off disk and runs
  a GUARD CHECK first. Put any rendered-number check there.**
- ⚠️ **`untagged.js` IS PINNED TO `3d1aad4`, NOT TO `HEAD`.** A baseline that moves is not a baseline —
  compared against `HEAD` it passed exactly once and then began reporting that the bug never existed.
- ⚠️ **`affq`'s `TEMPLATES` COUNT STAYS HARDCODED — it is the one count that must not be derived away.**
  It counts CODE PATHS OUT OF THE APP, and an unnoticed outbound anchor is an untagged link that earns
  nothing. **A tripwire is supposed to be tripped: find the new anchor, check it is `sponsored` and
  `_affUrl`-wrapped, then bump the number with a line naming the template.**
- 🚨🚨🚨 **PIN THE RULE, NEVER THE STRING — THIS COST FIVE ROUNDS IN ONE DAY (2026-09-11) AND EVERY ONE
  WAS A CHECK WRITTEN HOURS EARLIER IN THE SAME SESSION.** Each failed on GOOD NEWS: her copy improved,
  or she edited her own page, and a test written for the previous wording went red.
  | what was pinned | what broke it | the rule it should have named |
  |---|---|---|
  | `name.includes('—')` | her legitimate *"— 5 Pack"* | no appended COLOURWAY |
  | `note` contains `"gold or silver"` | her better *"both gold and silver"* | the note names BOTH METALS |
  | `name === 'Ponytail Cuff'` | *"Ponytail Cuff, 4 Pack"* | the name carries no METAL |
  | `Edit count === 33` | she removed two pieces | the importer cannot REACH the Edit |
  | `class="dc-cat"` exactly | a second class was added | match `dc-cat[^"]*` |
  | the invitation is UNDERLINED | her 2026-09-29 ruling made it a framed pill | it is SET APART — underline **or** frame |
  | pink/teal read off `color` | the same ruling moved both colours into the FRAME | each colour is worn SOMEWHERE on its own pill |
  | "own line" = height ÷ line-height | a padded, bordered pill counted its padding as lines | a real GEOMETRIC overlap of the two boxes |
  | the invitation is PINK on both pages | her "The Amazon button is supposed to be tan" | **a pill wears the colour of WHERE IT GOES, not of its page** |
  | *(no check at all)* — the silver was a GRADIENT because `.dream-mirror` is | her *"I don't want the silver to be gradient"* | **the edge is FLAT and one colour — asserted as "no gradient", never as a hex** |
  ▶▶ **THE LAST FIVE ROWS ARE 2026-09-29 AND THEY WIDEN THE LESSON PAST STRINGS: a CSS PROPERTY and a
  PIECE OF ARITHMETIC go stale exactly the same way a word does.** Each named the MECHANISM she happened
  to be using rather than the thing she asked for, so a correct page went red the moment she restyled it.
  ⭐ **THE QUESTION THAT CATCHES ALL OF THEM: if she restyles this tomorrow and it still looks right TO
  HER, does this check still pass?**
  ▶▶ **THE TELL IS ALWAYS THE SAME: the assertion names a VALUE she is free to change.** A count she
  edits weekly, a word she is free to reword, an attribute another class can join. ⚠️ **AND IT KEEPS
  HAPPENING BECAUSE THE STRING IS ALWAYS THE EASIER LINE TO WRITE** — the rule takes a sentence of
  thought and the string takes none. ▶ **Before writing an assertion, ask: could SHE change this
  legitimately tomorrow? If yes, it is not the rule.**
- 🚨 **WHEN A TEST BREAKS, ASK WHETHER THE APP GOT WORSE OR MERELY BIGGER.** Four suites broke the day
  she was approved for a shop — **they failed on good news.** ▶ **If it merely got bigger, rewrite the
  assertion to name the RULE, never to bump the number.** All four got STRONGER in the rewrite.
- 🚨🚨🚨 **WHEN SHE SAYS IT LOOKS WRONG AND THE MEASUREMENT SAYS IT IS RIGHT, THE MEASUREMENT IS ANSWERING
  A DIFFERENT QUESTION — 2026-09-29, AND IT COST HER FOUR ROUNDS.** She said the pink and teal were the
  wrong colours. They were pixel-exact (`#EC4899`/`#0FA6B6`, sampled out of the real render), and that was
  said back to her twice. ▶▶ **THE FAULT WAS THE 5px METALLIC GRADIENT SITTING BESIDE THEM**, which dulled
  both — she was reading the whole edge, Claude was measuring one hex inside it. ⭐ **WIDEN WHAT IS
  MEASURED BEFORE REPLYING THAT NOTHING IS WRONG.** Her eye found a real fault that every check passed.
- ⚠️⚠️ **A TREATMENT THAT WORKS AS A BIG SURFACE CAN READ WRONG AT EDGE WEIGHT — BOTH DIRECTIONS NOW
  MEASURED.** 2026-09-22: the page tan `#ECBD83` read *"greenish brown"* as thin outline/text ink and right
  as a FILL. 2026-09-29: `.dream-mirror`'s gradient reads as a mirror at a 13px PAGE FRAME and as a smear
  at a 5px BUTTON EDGE. ▶ **"It is already in the app" is not a reason a treatment will survive a change of
  scale.** Contrast maths catches neither; **render it at the size it will really be, and look.**
- 🚨🚨 **A PHONE-FIRST APP STILL HAS TO BE LOOKED AT ON A LAPTOP — HER CATCH 2026-10-05, AND THE FAULT
  HAD BEEN LIVE ON EVERY DESKTOP SINCE THE PILLS SHIPPED.** Both curated pages' closing invitation
  (`.dc-xlink`) is HER SENTENCE with the pill as a `<span>` inside the same box. The base rule sets
  `.dc-xlink>span{display:block}` for exactly this reason — but the two later pill rules each set
  `display:inline-block` to get a width and padding on the span, silently undoing it. **An inline-block
  pill is part of her sentence's text flow**, so as soon as the column is wide enough to hold the last
  word beside a 284px pill, it sits there: she photographed *"clients."* stranded to the LEFT of the
  button, with the button shoved 22px off centre by it. ▶ **MEASURED AT THE REAL COLUMN WIDTHS: 278px
  and 318px clean; 388px and every width above broken — and the column caps at 392px.** So it was wrong
  on EVERY laptop and right on every phone, by a margin of about 70px. ✅ **FIXED: `display:block` on
  both `.dc-xlink>span` rules** (`block`, never `flex` — the arrow is an inline SVG welded by `.nb` and
  centred with `vertical-align:middle`, and flex would turn her copy into flex items and break its
  wrapping). `storefrontlink` 22/22, `findspage` 113/113, both re-rendered and looked at at 1280px.
  ⚠️ **EVERY RENDER HARNESS IN THIS REPO SHOOTS AT PHONE WIDTH.** That is why no check caught it and why
  it took her laptop. ▶ **When a layout rule is about how two things MEET — text and a button, a caption
  and an image — render it at the WIDEST column the app allows, not just the narrowest.**
- ⚠️ **MEASURE TO FIND CANDIDATES, LOOK TO DECIDE.** A crop detector once accused her FARM Rio fix of
  being broken; rendering all ten Star photos and looking disproved it — **it was measuring a grey
  studio backdrop as though it were the dress.** ▶ **Reporting that number to her unchecked would have
  been a fault she then had to disprove herself.**

### ⚠️⚠️ THREE KNOWN PRE-EXISTING FAILURES IN `curated.js` — DO NOT PANIC, AND DO NOT DISMISS THEM EITHER
🚨 **`curated` reports 64/1 on *"never ruffles" removes the ruffled item*, and it is NOT a regression.**
▶ **PROVEN by running the SAME suite in a worktree at `097585b` and getting the IDENTICAL failure.** It
also passed 65/0 twice the same day, so it is **time- or state-dependent, not code-dependent.**
✅ **HER NEVER-WEAR RULE ITSELF IS FINE, measured three ways.** ▶ **The likely cause: `curated.js` runs
many checks in one page and earlier ones mark pieces "seen this week", so by the time this check runs
the rotation state has moved.**
🚨🚨 **FIX IT WITH AN ISOLATED CONTEXT, NEVER BY LOOSENING THE ASSERTION: it guards the never-wear list,
which exists because of a box of shift dresses, and a test that cries wolf on THAT rule teaches the next
session to wave it through.**
⚠️ **THE SECOND ONE: *"good CSV converts clean"* fails on her six DEACTIVATED catalog picks**
(`p001` `p015` `p057` `p064` `p089` `p104` — Madewell, COS, Marine Layer named in the frozen catalog CSV
but no longer keys in `STORES`, because she froze the catalog and those shops closed). Not a bug; the
converter doesn't yet know a deactivated row may name a dead store.
⚠️ **THE THIRD, ADDED 2026-09-12 AFTER IT WAS WRONGLY ASSUMED TO NEED CHECKING: *"every family sees ≥3
jeans"* is ALSO pre-existing** — proven the same way, against a worktree at `8140b92` (the commit before
this line was written), which reproduces it identically. It has nothing to do with the Edit; it's a
catalog/feed coverage gap unrelated to anything a session touches by removing an Edit item.
🚨 **SO: `curated` PASSES AT 62-63 OF 65, NOT 65 OF 65, ON A CLEAN CHECKOUT — three named failures, all
proven pre-existing.** ⚠️ **If any OTHER check in `curated` fails, treat it as real** — verify against
the current `origin/main` HEAD in a worktree before believing a new one, the same method used here.

### ▶ WHAT IS STILL OPEN OUT OF THOSE DAYS
1. ⚠️ **THE PRICES, AND NO CODE FIXES IT.** Every fed store is `$$$`/`$$$$`. Live medians: **dresses
   $398 · tops $260 · shoes $790 · bags $1,490**; 0 of 200 dresses under $100. ▶ **But her own STORES
   table is already mid-market — 57 of 108 entries START at `$$` or below and only 15 are `$$$$`
   throughout.** ⭐⭐ **SO THE AFFORDABILITY PROBLEM WAS NEVER HER TASTE OR HER CURATION: the feed just
   reaches the dearest seventh of her list, because those are the ones that approved her.** A search
   across all her shops fixes it with no new approval at all — which is what the finder now does.
2. ⭐ **SHE ALREADY TAGGED WHICH STORES CARRY WIDE WIDTHS, back in July — 8 of them:** Nordstrom ·
   Macy's · Nordstrom Rack · Amazon · Naturalizer · Lane Bryant · Zappos · DSW. **She answered the width
   question months ago; the app just never used her answer to FIND anything.**
3. ⚠️ **THE FEED CARRIES NO WIDTH DATA AT ALL**, so fed shoes cannot be ranked for width. **A question
   for a future merchant's feed, not code.**
4. ✅ **VILEBREQUIN STAYS — HER DECISION:** ***"I think it is fine to keep Vilebrequin. It should not
   come often but since they approved us I think it is fine to keep them in our mix."*** ⚠️ **NOT to be
   reopened as a bug.** *"It should not come often"* is already how the shelf behaves (feed ceiling +
   `_storeCap('compare')`) — **nothing further is needed and nothing should be added to suppress it.**
5. ▶ **`docs/store-scoring-brief.md` AND `docs/store-list-prompt.md` STAY IN THE REPO** for the day an
   affiliate approval brings a new shop. **They are no longer waiting on her** — she sent her own roster
   instead. ▶ **What the brief contains, so it never has to be rebuilt:** the business-model exclusions
   first · the five fields a store needs · the ten scores in order with the pairs explained as pairs ·
   the polish-ranks-never-matches rule · her 30-label archetype vocabulary · the measured range and mean
   of every dimension across her 108 · and all 108 with her real scores as anchors. ⚠️ **WHAT TO WATCH
   IN ANY DRAFTED TABLE: a flat table.** A model will want to score everything a 7, and a table where
   nothing varies cannot rank anything. **Her own 108 use the full 1-10 range on every dimension except
   polish.**
6. ⭐ **THE STORE-EXPANSION SHAPE IS A POWER LAW, so do NOT bulk-add: 98 of the 123 missing sources
   appeared exactly ONCE in 400 results.** Ten adds took coverage 44% → 60%; the long tail is worthless.
   ⚠️⚠️ **AND EXPANSION FIXES VOLUME, NOT JUDGEMENT: her "blush silk wrap dress" search gained ZERO from
   all ten candidates.** That query failed because it is hard to ASK FOR. **Adding stores will never fix
   a wording problem.**

### ⚠️ THE CLONE QUIRK, IT WILL HAPPEN AGAIN
**The session's LOCAL `main` is a stale checkout with unrelated history**, so `git checkout main && git
merge` fails with *"refusing to merge unrelated histories."* ▶ **Nothing is wrong with the repo.** Never
touch local `main`: verify `git merge-base --is-ancestor origin/main <branch>` then
`git push origin <branch>:main`. **Check `origin/main`, never local `main`.**
## 🚨🚨🚨 THE RULE LEDGER — EVERY RULE SHE HAS GIVEN, BOTH HALVES, AND THE TEST THAT GUARDS IT
▶▶ **THIS SECTION NEVER ARCHIVES. It is the answer to her question of 2026-09-06:** *"The confusion of
one half of the app following some rules and the other half not — I do not understand how this happened
because the overall intent and goal of this whole app is very clear."*
🚨🚨🚨 **HER STANDING DIRECTION, 2026-09-08, AND IT OUTRANKS THE INSTINCT TO ADD MACHINERY:**
***"I want the AI to be using intelligence and I would like to reduce the amount of rules and breakable
things we put in there."***
▶▶ **THE TEST TO APPLY BEFORE BUILDING ANY NEW MECHANISM: is this a PROMISE or a JUDGEMENT?**
**PROMISES** — never a never-wear item · never claim a size/colour/fabric that was not checked · only
her shops · womenswear only · don't stack one store. **These are the whole list, and they stay in code**,
because a promise that depends on a good day is not a promise. **JUDGEMENTS** — is this fitted? is this
her? is it worth showing? **These go to the stylist, who can read.**
⚠️ **EVERY FAULT SHE FOUND ON 2026-09-08 WAS A JUDGEMENT BUILT AS A PROMISE.** The 8-word `CUT` list is
the clearest: a question needing eyes, answered by a lookup table.
▶ **AND THE SAME TEST RETIRES WORK SHE WAS ABOUT TO DO.** Her ~200 new stores were going to need ten
hand-scored numbers each. **They do not.** ▶▶ **A shop needs a NAME to be findable. THAT IS ALL SHE
OWES.**
🚨🚨 **SHE PUSHED ONE STEP FURTHER AND SHE WAS RIGHT AGAIN — MEASURED 2026-09-08, NOT ASSUMED.** Told she
should supply one describing sentence per shop, she asked: ***"why do I need to provide that? I would
think the AI would know all of these answers already."*** **It does.** Asked cold, with an instruction
to say NOT SURE rather than guess:
| shop | the stylist, with nothing supplied |
|---|---|
| Kohl's | *budget-friendly · everyday basics and activewear · carries plus and petite* ✅ |
| Tuckernuck | *mid-to-higher · classic preppy American style · limited plus, some petite* ✅ |
| Baby Gold | *mid-range · delicate minimalist gold jewelry* ✅ |
| Sexy Little Robe | **NOT SURE** |
| Jackie Mack Designs | **NOT SURE** |
▶▶ **SO THE ONLY THING THAT IS GENUINELY HERS IS *WHICH* SHOPS — the curation and the quality bar.**
What a shop IS, the model already knows; and where it does not, **it says so rather than inventing**,
which is the same honesty the whole app is built on. **The gaps come back as a short list of tiny
independent labels, and only those need her.**
⚠️ **DO NOT ASK HER FOR PRICE TIERS, ARCHETYPES, SIZE TAGS OR SCORES ON NEW STORES. ASK FOR NAMES.**
▶ **Her existing 108 tags STAY — they are real stylist knowledge, they are hers, and the Wardrobe
shelves still read the numbers. Keep them; just never ask for more.**
🚨 **SO WHEN A FUTURE SESSION WANTS TO ADD A TABLE, A LIST, A SCORE OR A KEYWORD RULE, THE QUESTION IS:
would a good stylist need this written down, or would she just look?** If she would just look, **let
her look.**

⚠️⚠️ **THE SENTENCE TO KEEP: A RULE APPLIED TO ONE HALF IS NOT APPLIED.**
🚨🚨 **AND ON 2026-09-09 THAT SENTENCE CAME TRUE IN THE MOST LITERAL FORM IT EVER HAS.** Four code
routes render a stylist bubble — the main answer, the cut-off answer, the live stream, and the retry.
**THREE of them stripped the internal marker. ONE did not**, and that is the one Cath photographed:
`<<FIND item=white top; cut=fitted; size=XS>>` sitting on her screen as though the stylist had typed it.
▶▶ **THE FIX IS THE GENERAL LESSON: A RULE THAT MUST HOLD ON EVERY ROUTE BELONGS AT THE CHOKE POINT,
NOT AT EACH CALL SITE.** The strip now lives inside `addChatMsg`, where every bot bubble passes, so a
fifth route added next year cannot forget it. **When you find yourself applying the same rule at three
call sites, that is the signal to move it underneath them — the fourth call site is already coming.**
🚨🚨 **THE SECOND LESSON OF THAT DAY, AND IT IS THE HARDER ONE: A PROMPT RULE IN CAPITAL LETTERS IS
STILL ONLY A PROMPT RULE.** The stylist's instructions said *"AN ITEM WITHOUT ITS ADDRESS DOES NOT
EXIST"* and *"Never invent an item"*. **It invented four items and four prices anyway**, and told her
it was doing so. ▶ **Shouting at the model is not enforcement. REMOVING THE ABILITY is.** The stylist
no longer holds products at all, so there is nothing left to invent — which is the same move as
`filterNeverWear` running in code instead of asking nicely in a prompt.
🚨🚨 **AND THE SECOND SENTENCE TO KEEP, ADDED 2026-09-08 AFTER SHE ASKED THE RIGHT QUESTION:
WHEN HER WORDS ADMIT TWO BUILDS, SAY SO BEFORE BUILDING — NOT AFTER SHE FINDS IT ON HER PHONE.**
▶ **WHAT PROMPTED IT.** Her step 4 of the agreed shopping experience reads: *"Each product is CHECKED
against the checklist — comparing facts, never guessing. No tick without evidence."* **That sentence is
clear.** It was then built as a fixed list of eight words — because *"never guessing"* was read as
*"never let the AI decide"*, which is a live fear here (the Stitch Fix box IS someone ignoring her
written note). ▶▶ **BUT "COMPARING FACTS" MEANS READING THEM.** A stylist who reads `95% polyester` and
says *"that is not silk"* is comparing facts, not guessing.
⚠️⚠️ **THE MISTAKE IN ONE LINE: "DON'T GUESS" WAS COLLAPSED INTO "DON'T THINK."** They are not the same,
and the difference was the entire fault she found six weeks later.
🚨 **THE WORSE HALF WAS THE SILENCE, NOT THE CHOICE.** Her sentence honestly admitted two builds; one
was picked without a word, and she discovered it from a screenshot. ▶ **A fork taken silently is
indistinguishable from a spec that was followed — which is the same shape as every other bug in this
file.**
▶ **HER QUESTION, WHICH IS THE REASON THIS ROW EXISTS: *"Am I not clear about how I want this to
actually function?"* THE ANSWER IS NO — SHE WAS CLEAR.** Her six numbered steps are still accurate
months later and none of them needed rewriting. **The gap was never in her brief; it was between her
brief and the build, and nothing was watching that gap.**
⚠️ **THREE TIMES IN ONE DAY, ALL THE SAME SHAPE:** a phrase Claude coined (*"the cap is the seatbelt"*)
quoted back as hers · a coined shorthand (*"the shrug"*) used as if shared · and her *"comparing facts"*
built as string matching. **Her words in, an interpretation out, and no flag on the difference.**
▶▶ **THE HABIT: ONE LINE, BEFORE BUILDING. "Your words could mean A or B; I am building B because X."**
It costs a sentence and it is the cheapest test in this whole file.
▶ **THE TWO HALVES.** The **AI path**: `_shopRules`, `_sizeGuidance`, `_wardrobeIdeaGen`, `sendChat`.
The **feed/shelf path**: `curatedPicks`, `scripts/slot_match.py`, `data/slot-rules.json`,
`netlify/functions/product-search.js`.
▶ **WHEN A NEW PICKER IS ADDED, IT MUST CALL THESE, NEVER COPY THEM.** Adding a second copy IS the bug —
that is the whole lesson of 2026-09-06 and it repeated twice more on 2026-09-07.

| Her rule | AI half | Shelf/feed half | Test | State |
|---|---|---|---|---|
| Never-wear list | `filterNeverWear` + prompt | `curatedPicks`, **same `_nwHit`** | curated · feedshelf · **chatfallback 55** | ✅ one shared implementation — **and it governs the 2026-09-09 browse wall too, tested** |
| Colour no's | `neverOther` verbatim in prompt | `_wdrNoColors` | curated | ✅ both |
| **Size range PER CATEGORY** | `_sizeGuidance`, built from `_FIT_FAMILIES` | `_fitApplies()` | **sizefit 38** | ✅ **fixed 2026-09-07** |
| A sweater is not a top | `_WDR_IDEA_EXCLUDE` | `data/slot-rules.json` | slot_match · feedshelf | ✅ both |
| The sibling-row map | `_WDR_IDEA_EXCLUDE` in prompt | Gate 1 in `curatedPicks` | feedshelf | ✅ both |
| **Store variety per surface** | `_shopRules` from `_STORE_CAP` | `_storeCap(mode)` | **storecap 15** | ✅ **fixed 2026-09-07** — ⚠️ **and DELIBERATELY SUSPENDED on the chat's product row, her ruling 2026-09-09: *"I don't mind if multiple cards for one store show up... I want to show as many cards for her to swipe as possible. Not limited."* Not a regression.** |
| Price spread | prompt line (`index.html:5015`) | band logic + feed ceiling | curated | ✅ both |
| Luxury via her retailers | `sendChat` prompt | n/a — feed links ARE her affiliates | ▶ none | ✅ verified by reading |
| **Store-pool eligibility** | `STORES` table only | **all 8 feed stores resolve, all have her dimensions** | **storepool 47** | ✅ **TESTED 2026-09-08 — the prediction came true on schedule** |
| **Never invent a store's tags** | **an unscored store is NAMED, never described** | Gate 2 uses her own tables | **untagged 18** | ✅ **both, tested 2026-09-07** |
| Never name her body/size back | prompts, `_sizeWordsOut` | **`_feedName()` strips a trailing size clause** | **feedname** | ✅ **both, 2026-09-08** |
| Never ask her age | app-wide, no age question | n/a | ▶ none | ✅ |
| **Womenswear only** | store list + prompts; `getStoreUrl` women's scoping (`w`/`gp`) | `keep_row()` gender column **+ NAME** | **rakuten_feed 55 · searchtune 79 · storepool 47** | ✅ **both halves tested 2026-09-08** |
| **Width is a shoe rule** | `_sizeGuidance` width line | `widthFit` via `_isShoeSlot` | **sizefit 46** | ✅ **built 2026-09-07** |
| **Never claim a save that failed** | n/a | `user-data.js` + `doStay` | **savetruth 14** | ✅ **fixed 2026-09-07** |
| Checklist is a possibility map | copy + framing | n/a | ▶ none | ✅ copy-only rule |
| **One photo renders the SAME on every screen** | **`pxPos`/`pxFit`/`px2` on the Star card (`.wks-px`)** | **the same override on the Edit (`.dc-item-px`), off ONE shared css rule** | **starpx 29** | ✅ **both, `px2` added 2026-09-08** |
| **Never claim a requirement is verified when it is not** | **the chat's cards: `judge()` + the three verdicts** | **`verifySize`/`verifyColour`/`verifyFabric`/`verifyCut`/`verifyWidth` in `find-products.js`** | **findprod 63 · chatfind 63** | ✅ **BUILT 2026-09-06, and the `n/a`s below have now expired as predicted** |
| **A cut the STYLIST chose is searchable only when SHE handed over the choice** — ⚠️ **ON SHOP YOUR STYLE'S DEFAULT VIEW THIS IS SUPERSEDED BY HER 2026-10-02 RANGE RULING: no single pick is made or searched there at all; it still governs the chat** | **the stylist may name a silhouette AND search for it when a woman delegates — and must say out loud that it was her own pick, so it stays hers to overrule. 🚨 ON SHOP YOUR STYLE THE TEST IS MECHANICAL AND EXACT: `_ssAsk` EMPTY = a full hand-over, so `_findKeepHerWords` does not run and the stylist's `cut` reaches all four queries; `_ssAsk` NON-EMPTY = her words, and it runs unchanged** | **`_findKeepHerWords` still deletes colour/fabric/cut she did not say on every other path** | **findprod 63 · chatfind 63 · ssfind 60** | ✅ **HER RULING 2026-09-08 (*"yes, that makes sense"*), LIFTED HERE 2026-09-09 when its home block was archived. 🚨🚨 AND IT REACHED SHOP YOUR STYLE ONLY ON 2026-09-10, AFTER SHE FOUND IT MISSING ON HER PHONE — the lead said *"I chose a belted dress"* and the shops received `["women's dress"]`. HER WORDS: *"I want the stylist to deliver exactly what she is promising."* ▶ A LEDGER ROW IS NOT A GUARANTEE THAT EVERY SURFACE OBEYS IT: this row existed, was correct, named its test suites, and one of the two surfaces had never been wired to it. **When a row says "when a woman delegates", check EVERY surface where she can delegate.** 🚨 A NARROW EXCEPTION — DO NOT WIDEN IT. The test is NOT "did the stylist name a cut", it is "did the woman HAND OVER the choice": *"what's in style now?"* / *"you pick"* → searchable; *"I want a blush silk wrap dress"* → her words only. The rule it bends exists because the model once recommended a jewel tone and then searched for one as though she had asked.** |
| **The chat's two failure sentences are APPROVED AS WRITTEN** | **the "my search didn't come back" and "nothing close enough" lines in `_findBlockHtml`** | n/a — the shelves write no such prose | **chatfallback 105 §12-13** | ✅ **HER RULING 2026-09-08, LIFTED HERE 2026-09-09 when its home block was archived: *"I think what you came up with is fine and the stylist chat already has a good personality and words things well."* ⚠️ They are NO LONGER placeholders. Do not rewrite them.** |
| **NEVER NAME A PRODUCT WE DID NOT FIND** | **the stylist may not name a product, price, size or link AT ALL — the ability is removed, not forbidden** | **every card carries a real verified offer from `find-products.js`** | **chatfallback 35** | ✅ **BUILT 2026-09-09, after she was shown four invented dresses** |
| **The internal `<<FIND>>` marker is never seen** | **stripped in `addChatMsg`, the ONE choke point every bot bubble passes through** | n/a — the shelves render no stylist prose | **chatfallback 35** | ✅ **fixed 2026-09-09; it had leaked from the one render route of four that forgot** |
| **Never say "your shops" / "your stores"** | **status lines, empty states, row headers — the phrase is absent, asserted** | n/a — the shelves write no such prose | **chatfallback 81 · copy 69** | ✅ **her rule, 2026-09-09: *"Clients want me to check all stores"*** |
| **A product photo is never cropped** | **the chat's AND Shop your Style's cards: `.fc-img` is `contain` in a 150x170 frame, banded in the card's own white — AND, since 2026-09-10, the "More from the Edit" strip (`#wbEditTeaser .wet-card>img`, `contain` in a 3:4 frame banded `#F5EFE2`)** | n/a — the shelves and the Star use `pxPos`/`pxFit`/`px2`, which choose a crop for ONE known photo | **copy 49 · wbedittasr 42** | ✅ **her catch 2026-09-09, and SHE CLOSED THE BAND QUESTION THE SAME DAY: *"I have not noticed a white band on anything."*** ⚠️ **The shoe-photo complaint is NOT this rule failing — it is the retailer's own margin, measured at 9-10% fill. A zoom to fix it would break this row.** 🚨🚨 **THE STRIP JOINED THIS ROW ON 2026-09-10 AFTER SHE SAID IT TWICE: *"can't see the whole Jean"*, then *"Jeans are cut off at the bottom."* THE FIRST FIX MATCHED THE STRIP TO THE EDIT CARD'S CROP AND WAS STILL WRONG — matching the Edit was Claude's inference from her *"it looks fine in the main page"*; her requirement was seeing the WHOLE piece. ▶ WHICH SURFACE A NEW PHOTO ROW BELONGS TO IS DECIDED BY ONE QUESTION: has a PERSON looked at this exact photograph? The Star and the Edit are hand-tuned per item, so they may crop. The finder's cards and this strip show many photos of many shapes sight-unseen, so they may not.** ⚠️ **The EDIT PAGE still crops and that is deliberate — she said it looks fine and it was left alone, not swept along.** |
| **The finder's honesty rules hold on EVERY surface that shows found products** | **chat AND Shop your Style render through the ONE `_findBlockHtml` and fetch through the ONE `_findFetch` — there is exactly one `product-find` call site in the app, asserted** | n/a — the shelves show feed products, judged by `curatedPicks` | **ssfind 52 · chatfallback 105** | ✅ **BUILT 2026-09-09 with Shop your Style. A second card loop is how the `<<FIND>>` marker leaked and how the two-row regression happened; there is none here to drift.** |
| **A SAVED ROW MAY CLAIM NO MORE THAN THE CARD IT WAS SAVED FROM** | **`_findCard`: a CHECKED card saves `exact` (real product page → "Shop it" + price); a BROWSE card saves store+search (→ "Find it", no price)** | **`renderWishlist` labels off that same flag, and rebuilds the search link every render** | **chatfallback 98, §15 — and both checks proven to bite** | ✅ **BUILT 2026-09-09 with the save heart. It is her 2026-09-06 rule one surface further out: a price and "Shop it" on a row that lands on a RESULTS PAGE is the "generic store search dressed as a find" she banned.** |
| **GOLD IS THE APP'S VOICE, PINK IS CATHERINE'S** | **the LARGE spinning waiting star (`.ss-find-star`, 66px) is GOLD and has NO `path` colour rule — it keeps `_starSpin`'s own gold** | **the small stylist MARKS stay PINK (`.sa-star`, `.shop-load-star`), and `.chat-typing-star,.find-load-star` IS the pink selector** | **ssfind 52, both halves** | ✅ **HER RULING 2026-09-09, LIFTED INTO THE LEDGER 2026-09-10 because it lived only in a session block and was one archive away from being lost: *"66px but I want the gold one not pink. Pink only for the chat."* and, correcting a sweep: *"I didn't want you to change those other stars. Just the one I said."* 🚨 NEVER add `.ss-find-star` to the pink path selector. Her 2026-08-09 mark system: gold = hers, pink = when Catherine herself is speaking.** |
| **HER OWN COPY IS NEVER PARAPHRASED FULLER** | **the product row says exactly *"Here are some options."*** | n/a — the shelves write no such prose | **chatfallback 105 pins it verbatim AND asserts the excusing wording is gone** | ✅ **HER LINE 2026-09-09, replacing Claude's *"Showing you as much as I could find."* LIFTED HERE 2026-09-10. ⭐ WHY HERS IS BETTER AND IT GENERALISES: Claude's line APOLOGISED for the row before a woman had found anything wrong with it. Hers just opens the door — the same instinct as her near-miss sentence, STATE THE TRUTH AND STOP.** |
| **A SHOE IS JUDGED ON POINT OF VIEW, NEVER ON SIZE** | **the Edit's hand-picked cards: a photo is chosen by LOOKING at the angle, and the empty space a correct angle costs is an accepted price** | n/a — the finder shows hundreds of unknown photos a minute and can hand-tune none of them | **▶ none; it is a judgement, not a promise** | ✅ **HER RULE, GIVEN 2026-09-09 AND RE-PROVEN 2026-09-10: *"it is not the size that is the problem it is the particular photo the angle of the shoe is not right... It's the point of view and angle of shoe."* 🚨🚨 IT HAS NOW BEEN BROKEN TWICE THE SAME WAY: fill percentage was measured and recommended from, and FILL IS A SIZE METRIC. On 2026-09-10 the measurement said the top-down filled 92% of the card and the three-quarter only 24%; SHE CHOSE THE THREE-QUARTER, because it shows the block heel. ▶ MEASURE TO FIND CANDIDATES, RENDER THEM ALL, AND LET HER LOOK — the renders are the only reason this was caught.** |
| **THE SEARCH HOLDS WORDS A SHOP PRINTS, NEVER AN OCCASION OR A SENTENCE** | **the prompt says so on every surface; `_findShopWords` is the floor under it — three words maximum, never ending on a dangling joiner** | n/a | **ssfind 96, on the three values the LIVE stylist actually wrote** | ✅ **HER CATCH 2026-09-10: *"I asked it for vacation dress and for white jeans and neither one of those worked."* 🚨 MEASURED LIVE, three replies put 46, 35 and 50 CHARACTERS OF PROSE into `cut` — and `cleanReq` accepts 40 and DROPS the rest SILENTLY, so TWO OF THREE sent the shops a bare "dress" beneath a sentence promising a wrap. That is her morning's complaint returning in a new costume hours after it was fixed. ▶ THE PROMPT IS THE FIX; THE FLOOR IS UNDER IT, because a prompt rule is only ever a prompt rule. ⚠️ AND A DANGLING JOINER IS NO BETTER THAN A SENTENCE — cutting at three words alone leaves "belted wrap with", which no shop prints either.** |
| **AN OCCASION IS TRANSLATED, NOT SEARCHED** | **`chose` — a field of its own, filled ONLY when her own words hold nothing searchable, applied ONLY when the her-words guard dropped NOTHING, and always NAMED in the lead** | n/a | **ssfind 96, and the same reply is checked for an invented colour in the same run** | ✅ **HER RULING 2026-09-10, AND IT OVERTURNED CLAUDE'S ANSWER AN HOUR EARLIER. She was told translating "vacation" into linen would break her own honesty rule. HER ARGUMENT: *"Vacation dress is one of the example prompts we give on the shop your style so we really need to be able to find that for her if we are suggesting it as a search term."* ▶▶ THE APP PUT THE WORDS IN HER MOUTH, so answering its own suggestion is the job, not an invention — and checking her point found FIVE of the NINE suggestions were things the app could not do. 🚨🚨 THE HOLE THE SUITE CAUGHT BEFORE IT SHIPPED, AND IT GENERALISES: the fields end up empty for TWO OPPOSITE REASONS — she named nothing, OR everything the model wrote was thrown out as invented — and afterwards THOSE LOOK IDENTICAL. So a translation is taken only from a reply that invented NOTHING: a stylist who has just made up a colour does not then get to choose the cut. ⚠️ AND THE LEAD IS FORCED ON, on a path that is otherwise silent: a translation she cannot see is the app narrowing her search behind her back.** |
| **THE APP MAY NOT SUGGEST WHAT IT CANNOT DO** | **`_ASK_RING` — every one of the nine suggested prompts must be answerable by a find request** | n/a | **ssfind 96 asserts no prompt promises a price filter** | ✅ **HER RULING 2026-09-10: *"Let's take the price off if we can't honor it."* ▶▶ A SUGGESTED PROMPT IS THE APP PUTTING WORDS IN HER MOUTH, which is why it is held to a higher standard than anything a woman types herself — and it is the same reasoning that made the occasion translation right rather than an invention. ⚠️ THE CLAUSE CAME OFF, THE PROMPTS STAYED ("tops", "white jeans"): they are good examples and the only thing wrong with them was the promise. ▶ PUT THEM BACK VERBATIM THE DAY A PRICE FILTER EXISTS.** |
| **THE APP REMEMBERS WHAT IT HAS ALREADY PAID FOR** | **`_findLSGet`/`_findLSSet` keep a search's answer in HER BROWSER for 24h; a hit paints instantly and a stale one refreshes behind her** | n/a | **ssfind 84 — and the check RELOADS the page with the network killed** | ✅ **HER DECISION 2026-09-10. TWO caches already existed and BOTH LIVED IN MEMORY, so almost every search she ran was a COLD 4-12 second search INCLUDING the identical one she had just run. 🚨🚨 AND WHY IT IS NOT IN THE DATABASE, WHICH MUST NOT BE "IMPROVED" LATER: the shared version was written first and thrown away. Remembering server-side means WRITING to Supabase, and her schema deliberately gives Netlify a READ-ONLY key (db/products.sql, 2026-09-05 — the writing key can also read every woman's name, email, sizes and wishlist). ▶▶ A WRITE DOOR ON A KEY THAT IS PUBLIC IN THE PAGE'S SOURCE WOULD LET ANYONE INSERT FAKE PRODUCTS WITH LINKS TO ANYWHERE, SERVED AS REAL FINDS — a phishing vector in a shopping app. A shared cache must go somewhere SERVER-ONLY (Netlify Blobs), never through the publishable key.** |
| **NO APOLOGY WHERE SHE ASKED FOR NOTHING** | **`_findBlockHtml(data,req,quiet)` — the caller that knows she named nothing sets `quiet`; the Wardrobe does, chat and the ask box never do** | n/a | **ssfind 84, both halves** | ✅ **HER RULING 2026-09-10, made by LOOKING at the shelf rendered at phone size: *"take the apologizing line off"*. ▶ On the Wardrobe she TAPPED A ROW and named nothing, so there is no exact match to fall short of and *"Nothing came back as an exact match"* apologises over real products at real prices. Her own rule one surface out: STATE THE TRUTH AND STOP. ⚠️ SCOPED, NOT DELETED — it still appears wherever she NAMED a thing. ⚠️ AND `quiet` COMES FROM THE CALLER, never inferred from the request, which would be the same guessing this app keeps paying for.** |
| **HER PAYING SHOPS GET A SEAT, NEVER THE HEAD OF THE TABLE** | **`_findSpread` interleaves affiliate pieces 1:1 through the BROWSE stretch, starting with a non-paying card so the natural order still leads. No cap: five FARM Rio pieces stay five.** | n/a — the shelves show feed products, and the feed IS her affiliates | **ssfind** | ✅ **HER RULING 2026-09-09: *"is there a way to make affiliated stores be in the searched mix more often - I don't want them at the very top but I also don't want them in the bottom of the barrel either... How can we have them have some level of priority but not maximum?"* 🚨🚨 THIS ROW WAS ADDED 2026-09-10 AFTER SHE ASKED FOR THE SAME THING AGAIN AND IT WAS ALREADY BUILT — her ruling existed ONLY in a code comment, in NEITHER `CLAUDE.md` NOR the archive, so nobody reading her file could know. ▶ A RULING THAT LIVES ONLY IN CODE IS A RULING SHE WILL BE ASKED FOR TWICE. ⚠️ IT IS NOT HER OPTION A TIE-BREAK, and the distinction is the whole justification: Option A governs RECOMMENDATIONS, the checked cards that wear a tick and make a claim. Those lead the row and their order is pure merit, untouched. This reorders only the browse stretch, which claims nothing about anything.** |
| **THE APP NEVER PROMISES BEFORE IT KNOWS IT CAN DELIVER** | **the stylist's `findlead` is HELD in `_ssPromise` and spoken by `_ssFindPaint` only when real cards exist. During the wait: the turning star and `_FIND_STEPS`, which claim nothing.** | n/a — the shelves make no promise ahead of their own contents | **ssfind 68, measured DURING the wait with the star still turning** | ✅ **HER DECISION 2026-09-10, AFTER THREE FAULTS IN ONE DAY TURNED OUT TO BE ONE SHAPE: *"the same pieces waiting"* → different pieces · *"I chose a belted dress"* → any dress · *"I chose a belted dress"* → nothing at all. ▶▶ EVERY ONE WAS A PROMISE MADE BEFORE THE APP KNEW IT COULD KEEP IT. ⭐ AND NOTE WHAT THE FIX IS NOT: not a rule, not a guard, not a test to maintain. The promise is unbreakable BY CONSTRUCTION because it cannot be spoken until the thing it promises is in hand — her standing direction, fewer rules and breakable things, applied to a bug. ⚠️ DO NOT MOVE THE LEAD BACK INTO THE WAITING MARKUP to "reassure her sooner"; the star already does that.** |
| **HER OWN STORE SCORES ORDER THE BROWSE ROW** | **`_findByHerShops` sorts by `_storeFit` before `_findSpread` seats her affiliates through it; an UNSCORED shop sorts LAST and is never given an invented score** | n/a | **ssfind 68, and the check asserts the row really MOVED, not merely that it is in some order** | ✅ **HER DECISION 2026-09-10: *"I would like to see the nicer shops first."* ⚠️ SHE WAS ASKED WHICH OF TWO BUILDS SHE MEANT, because this and her 2026-09-09 *"one row starting with the ones that match her search terms the best"* point different ways. SHE CHOSE NICER SHOPS GENUINELY FIRST, and her September order survives as the TIE-BREAK (the sort is stable, so within one shop the best match still leads). ▶ DO NOT SILENTLY RESTORE THE OLD ORDER. ⚠️ ONE BUILDER, so it lands on the CHAT's row too, deliberately and with her told: "nicer shops first" is her taste, not a screen setting.** |
| **AN EDIT NAME CARRIES NO COLOURWAY, AND MAY DISAGREE WITH THE SHOP'S OWN TITLE** | n/a — the stylist names no products at all | **the Edit's hand-written `.dc-item` names, and the rule is written into the markup beside them** | **▶ none; it is a judgement, and the markup carries the warning** | ✅ **HER TWO RULINGS, 2026-09-10, LIFTED INTO THE LEDGER WHEN THEIR SESSION BLOCK WAS ARCHIVED — a rule she gave never archives. (a) *"Let's take the dash and the word Beige off of this Edit item"*, then unprompted on the sandal *"don't call it brown, just leave the color out."* (b) Olivela's own title says *"Diamond & 14k Gold **LARGE** Bezel Pendant Necklace"* and her ruling is *"leave out the word large. They call it large, but it is not really large."* 🚨 THAT IS HER SALE-PRICE RULE ONE STEP OUT: a woman who arrives to find a piece DAINTIER than billed feels misled; one who finds it as delicate as described does not. ⚠️ A FUTURE SESSION WILL SEE THE MISMATCH WITH THE SHOP'S TITLE AND WANT TO "FIX" IT. It must not. ⚠️ The urls still say `beige`/`brown`/`large` — the shops' own product handles, never shown to a woman and not ours to change. 🚨🚨 **AND SHE SHARPENED IT INTO A TEST ON 2026-09-11, ON THE FINDS PAGE: IF THE NOTE BRAGS ABOUT THE COLOUR RANGE, THE NAME CARRIES NO COLOUR.** Her words: *"on the 3 pieces that name a color and then brag about the range - should we not say the color, that seems like the best fix there. She can see the colors when she clicks on it, we don't need to name it."* ▶ Three names lost their colourway first (the ones whose notes say *comes in lots of colors*) — 🚨🚨 **AND MINUTES LATER SHE WIDENED IT TO THE WHOLE PAGE: *"actually I don't think I want to put color on any of them."*** ▶▶ **SO NO NAME ON `/finds` CARRIES A COLOURWAY AT ALL — all 7 came off, her own PRETTYGARDEN maxi included.** ⚠️ **THE SCOPE IS THE APPENDED SUFFIX ONLY: "Gold Ponytail Cuff" keeps its gold, because that is the piece's identity rather than a colourway she picked.** ⚠️ **AND THE EDIT WAS NOT SWEPT — 4 of its 33 still carry one and she has not ruled on them; ask, do not assume.** ⭐ **A LOOK BEFORE THE SWEEP CAUGHT ONE THAT IS NOT A COLOUR AT ALL: the Edit's *"Align Pant — Full Length 28″"* matches the same em-dash pattern and is a LENGTH.** ▶ **A regex over her copy needs eyes on its matches before it runs.** ⭐ AND IT PAIRS WITH THE 2026-07-31 RULE RATHER THAN REPLACING IT: link to the BASE product when the note brags about range — now the NAME matches that link instead of arguing with it.** |
| **A RESUME SHOWS HER THE PIECES SHE LEFT, NOT A FRESH SEARCH** | **Shop your Style: `_saveShopFind` stores the found row beside the six picks, and `_ssFindPaint` paints it before the waiting star is ever set going** | n/a — the shelves rebuild from the feed, and promise nothing about sameness | **ssfind 54, and the check answers the resume with DIFFERENT products so it can tell memory from a re-ask** | ✅ **HER CATCH, 2026-09-10: *"the whisper said... the same pieces waiting. So I clicked on it and this was not true."* 🚨 THE WHISPER IS A PROMISE, AND HALF THE SHELF WAS KEPT: the six text cards are advice, the PHOTOGRAPHS are what she came back for. ⚠️ `t` is never re-stamped by a late row, or a slow search would quietly extend the six-hour promise. 🚨🚨 AND THE CHECK GUARDING THIS PASSED ON THE BROKEN CODE FOR A WHOLE DAY, because the harness answered every search identically: A STUB THAT ALWAYS ANSWERS THE SAME THING CANNOT TELL "it remembered" FROM "it asked again".** |
| **A PRICE SHE CANNOT CHECK IS ROUNDED UP, NEVER TO THE NEAREST** | n/a — the stylist names no prices at all, by construction | **`/finds`: `renderPrice()` in `scripts/finds-from-csv.js` ceilings her real figure and prints `~$17`; the exact cents stay on the card in `data-price`. The Edit keeps EXACT prices, because its shops can be read** | **findscsv 45 · findspage 92** | ✅ **HER ASK 2026-09-11, and the ROUNDING MODE was corrected before it shipped. The spec said "nearest", which prints ~$16 for a $16.25 piece — she arrives to find it DEARER than the page said, which is her own 2026-07-31 sale-price rule broken by a word. 🚨 CEILING ONLY: the cheaper surprise is the only recoverable one. ▶ WHY FINDS AND NOT THE EDIT IS A TRUTH DIFFERENCE, NOT A STYLE ONE — Amazon pages are bot-walled, so the price can never be verified from here and moves daily; the Edit's shops can be read. ⚠️ DO NOT UNIFY THE TWO PAGES. ⭐ AND THE EDIT ALREADY TILDES 6 OF ITS 33 PRICES, measured — the convention is hers already, not a new invention. ⚠️ A QUALIFIER SURVIVES THE ROUNDING: "$9.99 for 4" → "~$10 for 4", because four cuffs for ~$10 is a different offer from one.** |
| **NO DASHES IN HER COPY UNLESS GRAMMATICALLY NEEDED** | n/a — the stylist writes no product copy | **`/finds` names and notes; the four originals were CHECKED against it, not assumed** | ▶ none — it is a judgement about her voice | ✅ **HER RULE, 2026-09-11, given with her 20-row sheet: *"1. No dashes in app copy unless grammatically needed."*** ⚠️ **DELIBERATELY UNTESTED. Her standing direction is fewer rules and breakable things, and "grammatically needed" is a judgement only she can make — a regex would fail on `2-in-1`, `Non-Slip`, `Roll-Up`, `built-in` and `3-Piece`, all of which are correct.** ▶ **THE ONE SURVIVING EM-DASH WAS HERS AND WAS FLAGGED RATHER THAN EDITED** — *"Interchangeable Gold Purse Chains — 5 Pack"* — and she changed it herself to a comma. **Never rewrite her copy to satisfy a rule she wrote.** |
| **NO COLOURS IN PRODUCT TITLES — AND ONLY SHE KNOWS WHICH COLOURS ARE THE PIECE** | n/a | **`/finds`: no name carries an appended colourway; a colour that IS the piece's identity stays** | **findscsv 50 §7b** | ✅ **HER RULE 2026-09-11, widened by her from 3 pieces to the whole page: *"actually I don't think I want to put color on any of them."*** 🚨🚨 **AND THE PART THAT GENERALISES, LEARNED THE SAME DAY: "IS THIS COLOUR THE PIECE, OR A COLOURWAY?" IS A QUESTION ABOUT THE PRODUCT, NOT ABOUT THE WORDS.** The ledger's worked example used to be *"Gold Ponytail Cuff keeps its gold"* — then she found the cuff and the bangles **also come in silver**, so their gold had never been identity at all. **Both names lost it and both notes gained *"Comes in gold or silver."*** ▶ **The example moved to the purse chains, which she ruled on by name: *"keep the gold on the purse chains."*** ⚠️ **A NAME THAT DROPS ITS COLOUR MUST SAY SO IN THE NOTE, or a woman reaches a silver piece off a page that told her nothing. Asserted.** |
| **A PACK GOES IN THE NAME; A BRAND GOES IN THE STORE COLUMN** | n/a | **`/finds`: `Ponytail Cuff, 4 Pack` · `CRZ YOGA · Amazon`, `PRETTYGARDEN · Amazon`** | ▶ none — a convention, not a promise | ✅ **HER ASK 2026-09-11: *"there are three CRZ YOGA pieces now, so worth picking one"* — and she left the choice to Claude.** ▶▶ **BOTH WERE DECIDED BY COUNTING HER OWN PAGE, NOT BY TASTE: 3 of 4 multipacks already put the pack in the NAME, and 10 of 11 branded pieces already put the brand in the STORE column.** ⭐ **She asked a taste question and got a count of her own app back — the pattern that has worked every time.** ⚠️ **AND A COLLISION WAS FLAGGED RATHER THAN RESOLVED SILENTLY: her "keep the four originals exactly as they are" and her "your call which way to standardise" cannot both hold, because the two pieces she asked about WERE originals. The later, more specific instruction won, and both changes were named to her.** ▶ **PRETTYGARDEN had the identical split and was NOT swept — she had written it that way in that very sheet, so she was asked. She said move it.** |
| **A SECTION HEADING OUTRANKS WHAT IT GOVERNS** | n/a | **`/finds` category headings: bigger than her note and her store line, smaller than the product names, with more air above than sits between two cards** | **findspage 101** | ✅ **HER CATCH 2026-09-11: *"the font is small on those, i almost missed them when I was scrolling."*** ▶▶ **MEASURED, AND SHE HAD FOUND A REAL HIERARCHY INVERSION: 11.5px heading against a 20px product name and a 15.5px note — THE SECTION LABEL WAS THE SMALLEST TEXT ON THE PAGE.** On a page a woman scrolls, that label is the only thing telling her where she is. 🚨 **AND 16px NOT 15, BECAUSE A TEST SAID SO: 15 still lost to her 15.5px note and only LOOKED bigger because it is uppercase, bold and letterspaced. OPTICAL WEIGHT IS NOT SIZE, and "looks fine to me" is the judgement that let 11.5px ship.** ⚠️⚠️ **HER TWO ASKS ON THIS ELEMENT PULL OPPOSITE WAYS AN HOUR APART — "I almost missed them", then "too much white space" — AND THE ANSWER IS NOT A COMPROMISE, IT IS TWO DIFFERENT GAPS: a heading after a CARD keeps 38px; the FIRST heading follows the DISCLOSURE, has nothing to separate from, and takes 20px.** ▶ **The guard is RELATIONAL, never a pixel value, so it survives any restyle.** |
| **A CURATED PANEL MAY NEVER CLAIM THE QUIZ CHOSE WHAT IS ON IT** | n/a — the stylist names no products at all | **`_renderEditGallery()`'s heading and subtitle on the quiz results (`#resEditGallery`): they say only that SHE picked these, because that is all that is true** | **fromedit.mjs §2 — and it is PROVEN TO BITE: putting the exact bad heading back turns 3 checks red** | ✅ **HER CATCH, 2026-09-28, and she caught it when no test did.** The first build read *"Styled For You"* over *"Chosen for a polished trendsetter who leans fitted, detailed and a little bit glam"* — above pieces she picked MONTHS AGO, in Edit order, with nothing personalised about them. **HER WORDS: *"these pieces were not selected based on anyone's quiz answers... I don't like implying that the AI stylist chose this based on her quiz answers."*** ▶▶ **IT IS HER 2026-09-06 RULE ONE SURFACE FURTHER OUT: never imply something is confirmed/personalised when it is not.** ⚠️ **AND THE WORSE HALF WAS CLAUDE'S: the same write-up flagged a MECHANICAL problem (two DVF pieces leading the grid) while the false CLAIM sat in gold above it — a fault named beside a bigger one that went unnamed.** 🚨 **THE TEST NAMES THE RULE, NEVER HER WORDING** (a regex of personalisation CLAIMS — "styled for you", "based on your", "picked for you"…), because she stays free to reword this panel tomorrow and must never trip her own test by improving her copy. ⭐ **AND HER OBJECTION WAS A BETTER PRODUCT, NOT JUST SAFER WORDS: "a real stylist picked these" is the one claim no competitor can copy — Sally's north star, stated at the exact moment a woman has just been served by an AI.** ⚠️ **IF THIS PANEL IS EVER GENUINELY PERSONALISED it needs real matching underneath it AND a SEPARATE honest label. Do not quietly re-word this one.** |
| **SHOP YOUR STYLE'S DEFAULT VIEW SHOWS A RANGE, NEVER ONE GARMENT SHE DID NOT ASK FOR** | **with nothing typed, the stylist picks no single garment; `_ssMixFind` searches up to three of her own six picks and folds them into one QUIET row — no "I chose…" lead, no near-miss sentence** | n/a | **ssfind 98** | ✅ **HER RULING 2026-10-02, from a screenshot of *"I chose a blazer dress… I couldn't find exactly what you asked for"* when she had asked for nothing: *"I would rather the shop your style search for a range of items based on her quiz. Not a specific item she didn't ask for and there is no need to say couldn't find."*** ▶ Same family as "no apology where she asked for nothing". ⚠️ Typed asks are unchanged and still get her near-miss sentence. |
| **AMAZON GETS THREE SEATS IN EVERY FINDER ROW, NEVER THE FIRST** | **`_findBlockHtml`: `_AMZ_PER_ROW=3`, seated by `_seatAmz` at whole-row positions 3/6/9; never-wear applies; Amazon data never enters the 24h browser cache** | n/a | **amzrow 11 · sslive (live)** | ✅ **HER ANSWER "3", 2026-10-02.** 🚨 **First built at browse-stretch seats 2/5/8 — which sat ~15 swipes in behind up to 12 checked cards; her catch: *"nothing from Amazon showed up"*. ▶ A SEAT IS COUNTED ON THE WHOLE ROW SHE SWIPES, never on a sub-stretch she cannot see.** `_AMZ_NEVER_BRANDS` exists and is empty until she names a brand. |
| **THE SAME PIECE NEVER SHOWS TWICE IN A ROW** | **`_once` in `_findBlockHtml`: a repeat by store + `_feedName(name)` OR by photo is dropped, across exact, browse and Amazon cards; first copy wins** | **`_feedName` strips sizes (`Size: XL`, `M9/W10.5`) and a trailing "at <store>"** | **amzrow 11 (her real Varley/Vans titles) · feedname 14** | ✅ **HER CATCH 2026-10-02: *"Anthropologie is showing duplicates."*** ⚠️ **Her 2026-09-09 rule still holds: the same STORE twice stays, the same PIECE twice goes.** The copies differed only by a SIZE in the name — which also broke her never-name-her-size rule on the card itself, so one fix closed both. |
| **ONE ROW, PHOTOS FIRST, NO "SEE MORE" BUTTON** | **Wardrobe + What's Trending: the wait is a card-sized slot at the FRONT of the same scroller; found photo cards replace it; a swiped row is held still** | n/a | **wdrmerge 14** | ✅ **HER RULINGS 2026-10-02: *"There should not be a second row."*, then that "+ See more ideas" was redundant and photos should come before the no-photo cards.** ⚠️ The slot needs `min-width:0;max-width:150px;overflow:hidden` or the scroll anchor breaks. "— refresh" at the top is the way to new ideas. |
| **EVERY HEADING ON THE PORTRAIT SCREEN IS THE LARGE BLACK SERIF** | **`#s-res .eng-lbl` + `.sc-lead`: DM Serif Display, 28px, `#1a1a1a`, mixed case, no gold rules** | n/a | **reshead** | ✅ **HER PICK 2026-10-02 — option 2 of three rendered, then *"I think for all the headings"*.** She called the old ones *"small and brownish"*. ⚠️ **One size-only exception: "Your Style Portrait" is 20px when her name sits under it** (told to her, hers to overrule). ⚠️ Analyze an Outfit's screen was NOT changed — scoped to `#s-res`. |
🚨🚨 **THE "A PRODUCT PHOTO IS NEVER CROPPED" ROW IS SEPARATE FROM THE `px2` PHOTO ROW ON PURPOSE, AND
THE DIFFERENCE IS THE USEFUL PART.** `pxPos`, `pxFit` and `px2` are **per-item overrides she or Claude
choose by LOOKING at one known photograph** — the Star of the Week, an Edit pick. They work because
somebody eyeballed that exact picture. ▶▶ **The finder's cards are the opposite: hundreds of unknown
photos a minute, from shops nobody has looked at, in shapes measured at anything from 0.77 to 1.00.**
**Nothing can be hand-tuned there, so the rule has to be a GUARANTEE that holds sight-unseen — and the
only crop that is safe on every unknown photo is no crop at all.**
⚠️ **DO NOT "unify" the two rows by giving the cards a `pxPos`.** A per-item override needs a person;
this surface will never have one.
⚠️⚠️ **THIS ROW WAS WRITTEN BEFORE ITS CODE EXISTED, AND THAT WAS THE POINT.** Her words, 2026-09-06:
*"we should never imply that a specific size, width, colour, material or other requirement is confirmed
unless we can actually verify it."* **She gave it while NOTHING was built** — so for once a rule existed
before the picker it governs, instead of being reverse-engineered after she found the fault on her phone.
✅✅ **AND THE PREDICTION IN THIS PARAGRAPH CAME TRUE, WHICH IS WHY THE TABLE'S `n/a` WARNING WORKS.**
It used to read *"the two `n/a`s here are honest TODAY and expire the moment a product search ships"* —
**the product search shipped that same evening, and the row sat stale until 2026-09-07.** ▶ **Filled in
now: the rule is enforced STRUCTURALLY, not by a prompt** — `CONFIRMED` · `REJECTED` · `UNKNOWN`, and
**UNKNOWN IS NEVER A PASS**, so a product is an exact match only when every requirement she stated is
CONFIRMED, and everything she KEEPS must be CONFIRMED while only what she RELEASED may be unknown.
🚨 **THE LESSON IS ABOUT THE TABLE, NOT THE RULE: AN `n/a` GOES STALE SILENTLY.** Nothing failed, nothing
broke, and the row simply described an app that no longer existed. **Re-read every `n/a` in this table
whenever a new surface ships — that is what this column is for.**
🚨 **This is the direct answer to the 2026-09-08 lesson — "a rule too obvious to write down is the one
that drifts." Womenswear-only had no row and a men's shirt reached her Tops shelf. This one has a row on
day zero.**
🚨🚨 **THE PHOTO ROW IS NEW ON 2026-09-07 AND IT IS THE LEDGER'S OWN THESIS ARRIVING THROUGH A PICTURE
RATHER THAN A PICKER.** Her Star of the Week bag was cut off, and the SAME photo file renders both on the
Star card and in the Edit off two classes that share one 3:4 top-anchored crop. ▶ **Fixing one and not
the other is the same bag cut off on one screen and right on the next** — *a rule applied to one half is
not applied*, in pixels. **The Crosbie Jean proved it twice over: the Edit had already fixed that photo
correctly on 2026-08-25 and the Star card had never been told.**
⚠️ **SO THE ROW IS NOT ABOUT CROPPING. It is about any per-item presentation override**, and the next one
added must be applied to every surface that renders that item, not just the one she happened to be
looking at when she noticed.
✅✅ **AND THE NEXT ONE ARRIVED ON 2026-09-08 AND OBEYED THAT SENTENCE ON DAY ZERO: `px2`, A STACKED
PAIR — HER IDEA.** Her words on the Saint Laurent sunglasses: *"Is it possible to stack the 2 photos
into one? So we can see the front of the glasses and the side with the logo and fill up the space on the
card too?"* ▶ **It renders two views of one piece, one above the other, filling a card that a single
wide-short photo leaves two-thirds empty.**
▶▶ **IT IS A THIRD MECHANISM RATHER THAN A FOURTH VALUE ON AN EXISTING ONE, AND THE REASON GENERALISES:
`pxPos` picks which END of a too-tall photo to keep, `pxFit` chooses whether to letterbox — and BOTH
ASSUME THE GARMENT FILLS ITS PHOTO.** A wide, short object does not. The sunglasses sit at 66%–96% of a
3:4 frame and span 3%–97% of its WIDTH, so nothing is cut off and yet the card is mostly empty, and no
crop can fix it (any crop that enlarges them must leave 3:4, and at any other ratio the frame clips both
arms under `cover` or shows cream bands under `contain`). **Measured, then four versions rendered at the
true card size and looked at.** ▶ **Belts, clutches and cuffs will all hit this. `px2` is for them.**
🚨 **THE CSS IS ONE RULE NAMING BOTH CLASSES — `.wks-px.is-stack,.dc-item-px.is-stack` — DELIBERATELY,
and `starpx` asserts exactly that.** Giving the stack a rule per surface is precisely how the Serpui bag
ended up right on one screen and cut off on the next. **One rule, both classes, always.**
🚨🚨 **AND THE LICENSING DID NOT MOVE, WHICH IS WHY IT IS BUILT THIS WAY.** Both halves are the
RETAILER'S OWN photos, **hotlinked**, behind the same `_affMid` gate as `px` — asserted by a test that an
unapproved store renders no stack at all. ⚠️ **DO NOT "simplify" it by compositing the two into one file
served from `/stars/`: that is re-publishing their photography from our own server, and `ownPx` is
reserved for HER OWN pictures of pieces she owns, where there is nobody to ask.**

⚠️ **THE "never name her body/size back" ROW SAID `n/a — the feed writes no prose` AND THAT QUIETLY
STOPPED BEING TRUE.** The feed writes no prose but it does write a NAME, and hers carried
**"- Size M"** on a card. ▶ **An `n/a` in this table is a CLAIM, not a shrug — re-read every one when a
new source of text is added.**
🚨🚨 **THE ROW ABOVE WAS MISSING UNTIL 2026-09-08, AND ITS ABSENCE IS WHY A MEN'S SHIRT REACHED HER
TOPS SHELF.** "An app for women shows womenswear" felt too obvious to write down, so it was the one
rule with no row and no test — and it had ALREADY been fixed once, on the AI half, in August. ▶▶ **A
RULE TOO OBVIOUS TO WRITE DOWN IS THE ONE THAT DRIFTS, because nothing is watching it.** When a rule
feels unnecessary to add here, that is the argument for adding it.
⚠️ **The rows marked ▶ have no test yet.** Four of them are genuinely AI-only or copy-only rules where a
shelf-side test would assert nothing; **"store-pool eligibility" is the one worth a real test**, because
it becomes load-bearing the moment an eighth merchant is wired in.
⚠️ **`_storeFit` is now called in TWO places** (Gate 2 and the store ranking). It was called in exactly
one when a comment claimed it was the feed's style safeguard. **Grep for the call site before believing
a comment — a described safeguard is not a safeguard.**

## 📁 Where the history went
The session-by-session build history lives in **`CLAUDE-archive.md`** — **moved in three waves,
2026-07-28, 2026-09-05 and 2026-09-10, nothing deleted any time.** Read it for how something came to be: a
design tried and rejected, why a screen looks as it does, the detail of a build. **This file holds
what is still true**: standing rules, current decisions, the store system, open threads.

### 🚨 THE ARCHIVING RULE — READ THIS BEFORE ADDING A SESSION ENTRY (set 2026-09-05, after two cut-offs)
**`CLAUDE.md` is loaded in full at the start of every session, before Cath types a word. So its size
is not housekeeping, it is the session's working room.** On 2026-09-05 this file had reached
**1.3 MB (~327,000 tokens) against a context window of roughly 200,000** — larger than the whole
window — and sessions were being cut off before any work could begin. It was cut back to ~28,000
tokens. ⚠️ **It had already been archived once, on 2026-07-28, and grew back to THREE TIMES the size
of its own archive in six weeks**, because every session added a full entry and none were ever
retired. Archiving once does not fix this; the rule does.
- ▶ **THE RULE: when a session's notes are saved, the PREVIOUS session's entry moves to the archive
  in the same commit.** One "START HERE" entry lives here; everything older lives in the archive.
  **The file stops growing instead of needing rescuing.**
- 🚨🚨 **THE RULE WAS NOT BEING FOLLOWED, AND THE THIRD WAVE (2026-09-10) IS WHY IT IS RESTATED HERE.**
  The 2026-09-09 entry was left in place while 2026-09-10's was written above it, so the file carried
  TWO full session entries and had grown back to **~70,000 tokens — 27,500 of them (39%) in the
  2026-09-09 block alone.** ▶▶ **Archiving is not a chore to do when the file gets big; it is part of
  writing the session's notes.** ⭐ **THE METHOD THAT WORKED, USE IT AGAIN: archive the old block
  VERBATIM first, then read it back paragraph by paragraph and rewrite only what is TRUE RIGHT NOW into
  a compact STANDING REFERENCE.** It took 27,500 tokens down to 8,000 and lost nothing — and it is
  safer than editing in place, because the archive copy is made before a single word is cut.
  ⚠️ **THEN PROVE IT: grep the new file for every one of her verbatim rulings, every live status
  figure and every open thread BY NAME.** Five came back "missing" on the first pass and all five were
  line-wrapping — **which is exactly why the check has to be run rather than assumed.**
- 🚨🚨 **THREE THINGS NEVER ARCHIVE, and each was learned by losing it on 2026-09-06:**
  **(a) LIVE OPERATIONAL STATUS** — her affiliate approvals and rejections. **(b) A DECISION ABOUT SCOPE**
  — what we deliberately chose NOT to build yet, and why. I archived "the feed powers Wardrobe Ideas
  only" that evening and then re-derived it from the code hours later and presented it to her as a
  discovery. **(c) ANY RULE SHE GAVE** — see the wiring rule below.
  ▶ **THE TEST TO APPLY TO EVERY PARAGRAPH BEFORE MOVING IT: is this what HAPPENED, or is this what is
  TRUE RIGHT NOW? Only the first may move.** A build is what happened. A decision still governing the
  app is what is true.
- 🚨🚨 **LIVE OPERATIONAL STATUS NEVER ARCHIVES — added 2026-09-06 after this rule failed in exactly this
  way.** Cath's affiliate rejections (Impact, Bloomingdale's, Shopbop) were recorded correctly and then
  archived, so a session could hold 234 mentions of them in a file it does not read and 4 in the file it
  does — none naming a rejection. She had to tell me herself, and asked, rightly, whether her history was
  being lost. ▶ **A FINISHED BUILD is history. AN APPLICATION'S OUTCOME IS NOT — it is the current state of
  her business.** Before archiving anything, ask of every paragraph: *is this what happened, or is this
  what is true right now?* **Only the first may move.**
- ▶ **WHAT STAYS HERE, always, and it is never archived:** the standing rules (store-pool
  eligibility, the brand framing rule, the size-range rule, luxury routing, the disclosure list, the
  naming/voice rule, the catalog-vs-feed decision below), the founder truths and Cath's origin story,
  the app/hosting/backend notes, the "For Cath" instructions, and every open thread. **Rules and open
  threads are what "still true" means. A finished build's blow-by-blow is not.**
- ⚠️ **NOTHING IS EVER DELETED, and say so to Cath every time** — it moves to `CLAUDE-archive.md`,
  which is still in the repo and still searchable, and git holds every version regardless. This
  file's own history is one `git log` away.
- ⚠️ **A SECOND, SEPARATE SIZE COST: `index.html` is ~905 KB (~226,000 tokens) on its own**, which
  is LARGER than the whole context window. Archiving cannot touch it. ▶ **It is handled by a working
  rule instead — see "NEVER READ `index.html` WHOLE" above, which is the single most important
  operational rule in this file.**
- 🚨🚨🚨 **MEASURED 2026-09-29: THE ARCHIVING RULE ABOVE CAN NO LONGER KEEP THIS FILE DOWN, AND
  PRETENDING OTHERWISE IS HOW IT GETS RESCUED A FOURTH TIME.** The rule says to move the previous
  session's entry each time. **That was done this session and the file still GREW** — because the
  session block was only ~11 KB (3%) while the file sits at **329 KB (~82,000 tokens), about 3× the
  ~28,000-token target this rule was written to hold.**
  ▶▶ **WHERE THE WEIGHT ACTUALLY IS, measured, not guessed — and every one of these is a section the
  file itself marks NEVER ARCHIVES:**
  | section | bytes | share |
  |---|---|---|
  | THE RULE LEDGER | 43,069 | 13.1% |
  | AFFILIATE STATUS (live) | 30,669 | 9.3% |
  | THE BOARD | 24,188 | 7.4% |
  | THE MONEY PATH (live) | 19,269 | 5.9% |
  | AMAZON — what can/cannot be done | 15,735 | 4.8% |
  ▶ **So the growth is not session entries any more. It is LIVE STATUS ACCRETING**: the same fact
  re-reported each time it moves, with every earlier version kept in full beside it.
  ⭐⭐ **THE FIX, AND IT IS HER OWN TEST APPLIED *INSIDE* A NEVER-ARCHIVE SECTION RATHER THAN TO IT:**
  *is this what HAPPENED, or what is TRUE RIGHT NOW?* **A superseded status line is what HAPPENED.**
  **TWO MEASURED, SAFE TARGETS — (a) IS NOW DONE, (b) IS STILL OPEN:**
  ✅ **(a) DONE 2026-09-29.** The run of **seven successive Amazon dashboard snapshots** (09-13 → 09-14 →
  09-15 → 09-18 → 09-21 → 09-22 → 09-28) inside AFFILIATE STATUS was **10,895 bytes** of which only the
  LAST reading was true. ▶ **Now ONE TREND TABLE, one row per date — every figure kept, the trend MORE
  visible than it was as prose.** The originals are in `CLAUDE-archive.md` under *"ARCHIVED 2026-09-29 —
  THE AMAZON DASHBOARD SNAPSHOT RUN, VERBATIM"*, and **a 34-point grep proof ran clean** over every
  figure, every caveat, her verbatim *"and it wasn't me"*, and the whole Creators API technical note.
  ⚠️ **ADD A ROW TO THAT TABLE, NEVER REPLACE IT** — it is her business record and she watches it grow.
  🚨🚨 **AND THE HONEST RESULT, BECAUSE IT CHANGES THE PLAN: IT SAVED ONLY ~5.5 KB, 1.6% OF THE FILE.**
  The compacted replacement has to carry every figure and every caveat, so it is barely shorter than
  what it replaced. ▶▶ **COMPACTING PROSE IS NOT THE LEVER. (b) IS** — and so is the honest question
  nobody has asked yet: **how much of the RULE LEDGER (43 KB, the single biggest section) is a rule she
  gave versus the STORY of how it was found?** The rules never archive; the stories are history by her
  own test. **That is where the weight actually is.**
  ⏳ **(b) NOT STARTED.**
  THE BOARD is **27 closed rows and 3 open ones**; the closed ones are finished builds, which
  is history by her own test. ⚠️ **BUT SEVERAL CARRY EMBEDDED RULES** (row 25b alone holds *"RENAME THE
  HEADING FREELY. NEVER RENAME THE PATH"*, the Amazon-photos rule reversal, and the two-independent-
  testers case study). **Lift every ⚠️/🚨 clause out verbatim BEFORE compacting a row, or a rule she
  gave dies inside a row marked done.**
  ⚠️⚠️ **(b) WAS DELIBERATELY LEFT UNDONE ON 2026-09-29, AT THE END OF A SESSION SHE WAS SIGNING OFF
  FROM, AND THE REASON IS THE POINT: it risks silently losing a rule she gave, and that is not a thing
  to scramble when she cannot look at it.** ▶ **(a) was safe to do the same evening because it touches
  only FIGURES, which can be proven present one by one; (b) touches PROSE THAT HIDES RULES, which
  cannot.** ▶▶ **IT IS A REAL JOB FOR THE START OF A SESSION, NOT THE END: archive verbatim first, then
  read back and keep only what is true, then GREP FOR EVERY RULING BY NAME to prove nothing was lost.**
  ⭐ **THE METHOD IS PROVEN TWICE NOW — 37/37 clean on the 09-28 wave, 34/34 on (a) — use it again.**
- 🎯 **ARCHIVING ITSELF IS ONE OF THE THINGS CLAUDE DECIDES, NEVER CATH — HER STANDING RULE, 2026-09-10.**
  Her words: *"Why are you asking me about putting something on main? I don't even know what that means.
  I count on you to decide what needs to be saved or archived or put on main or the branch and all of
  that. I need you to keep track of everything and be honest with me."* ▶ **Branch, commit, archive,
  merge to `main` — all of it is Claude's to decide and do, then report in one plain line** ("saved and
  live"). The only thing that still goes to her is a PRODUCT decision. ⚠️ **And the second half of her
  sentence is load-bearing too: deciding for her is not permission to be vague about what was decided —
  say what was saved and where.**

## How the app is structured (important!)

The **entire front-end app lives in a single file: `index.html`.** It is a
single-page app — there are no separate HTML pages. Instead it shows/hides
"screens" using elements with `id="s-..."` (e.g. `s-wel` welcome, `s-quiz`,
`s-photo`, `s-chat`, `s-pref`, `s-res` results). All ~77 JavaScript functions
are inline in `index.html`.

🚨 **CORRECTED 2026-09-07: THE CSS IS **NOT** INLINE ANY MORE. It lives in its own
`styles.css` (~331 KB), pulled in by one `<link rel="stylesheet" href="/styles.css">`
at `index.html:239`.** This paragraph claimed otherwise and cost a real detour: a
search for the Star of the Week photo rule found the class used in `index.html` and
styled nowhere, which looks like a missing rule rather than a stale note.
▶ **SO: markup, data tables and JavaScript are in `index.html`; every `.class{...}`
rule is in `styles.css`.** Grep the one you need, not the one the note names.

So: to change a feature, text or data, edit `index.html`; to change how something
LOOKS, edit `styles.css`.

### 🚨🚨 NEVER READ `index.html` WHOLE — IT IS BIGGER THAN THE CONTEXT WINDOW (rule set 2026-09-06)
**`index.html` is ~905 KB, which is roughly 226,000 tokens. A session's context window is about
200,000.** So reading this file end to end does not fill the session, it **overflows it in a single
move** — and `/compact` cannot rescue that, because compaction has to hold the thing it is
summarising. ▶ **This is what "Prompt is too long" followed by two failed compactions looks like,
and Cath hit it in a real session before this rule existed.**
- ▶▶ **THE RULE: locate first, then read a RANGE. Never open the whole file.**
  `grep -n "functionName" index.html` to find the line, then `sed -n '4300,4380p' index.html`.
  The dedicated Read tool must always be given an `offset` and a `limit` here.
- ⚠️ **A careless `grep` is the other way in.** A pattern matching hundreds of lines dumps them all
  into the session. **Pipe through `head`, and prefer `grep -c` when you only need to know whether
  something exists.**
- ⚠️ **Same trap in the harnesses:** a script that prints the built page, or a Playwright run that
  dumps `innerHTML`, lands the same weight in the transcript. **Print measurements, not markup.**
- ▶ **This is NOT a problem to fix by splitting the file.** One file is the design, and splitting it
  would be a large risky refactor of a live app for no user benefit. **It is a problem to fix by how
  the file is READ**, which costs nothing.

## Hosting & deploy

- **Netlify** hosts the site. `netlify.toml` sets `publish = "."` (the repo root)
  and `functions = "netlify/functions"`.
- Deploys happen **automatically** when the `main` branch updates on GitHub.
  (GitHub `main` → Netlify build → live site.)
- It's a PWA: `manifest.json` + `icon-192.png` / `icon-512.png` / `apple-touch-icon.png`.
- ⚠️⚠️ **A REAL, LIVE-CONFIRMED PLATFORM LIMIT, 2026-09-16: TAPPING AN OUTBOUND SHOP LINK FROM THE
  HOME-SCREEN APP CAN LAND ON A STORE'S OWN "UPDATE OUR APP" NAG, AND THERE IS NO CODE FIX.** Cath
  tapped the Simkhai tote's Olivela link and got an Olivela-branded "please update to the latest
  version from the App Store" modal, over the correct product page (right name, right price, InStock
  — verified live the same session) — confusing, since she has no Olivela app at all. **She isolated
  the real cause herself, cleanly: from Safari the same link works fine; from Style Star's HOME-SCREEN
  ICON it pops up.** ▶▶ **THE MECHANISM, KNOWN iOS PLATFORM BEHAVIOR, NOT GUESSED:** `manifest.json`
  sets `"display":"standalone"` and `apple-mobile-web-app-capable` is `yes` (both confirmed in the code)
  — that's what makes Style Star a true home-screen app with no browser chrome. **On iOS, a standalone
  web app cannot open an outbound link in real Safari at all** — the OS always routes it through a
  constrained, embedded browser (the exact back/share/X/"open in Safari" toolbar in her screenshot).
  Olivela's own app-detection script apparently reads that embedded browser as an outdated app install
  and nags her to update it — a false read on THEIR side, and one their own script would produce for
  ANY standalone PWA's outbound tap, not something specific to a Style Star link. **No HTML/JS change on
  our side can force iOS to open full Safari instead from a standalone app** — this is an Apple platform
  constraint, confirmed by her own A/B (Safari vs. home screen), not a bug in `_affUrl`, the `dc-item-btn`
  markup, or anything wrapped in this session's Olivela check.
  ▶ **THE WORKAROUND, FOR HER OR ANYONE HITTING IT: tap the "open in Safari" icon in that embedded
  browser's own toolbar** (the compass-style icon, bottom right in her screenshot) — that escapes into
  real Safari, where this has never been seen to misfire.
  🚨 **SHE TRIED THE WORKAROUND AND IT DID NOT WORK — THE MODAL WAS NOT DISMISSIBLE.** Worse than first
  assumed: no tap on or around the card, and no visible escape in that toolbar, got her past it on that
  device in that moment. ⚠️ **So today, on her own phone, tapping an Olivela link from the home-screen
  icon is a genuine dead end** — not just an annoying popup, but no confirmed way through it to "Add to
  bag." Nothing on Style Star's side can fix this (see above — it's Apple's routing plus Olivela's own
  script, not our markup), but it should not be undersold as a minor nuisance either.
  ✅✅ **RESOLVED, 2026-09-16, SAME DAY — SHE TESTED INSTAGRAM DIRECTLY AND IT DOES NOT REPRODUCE THERE.**
  Her words: *"it seems like this only happens when i open it from my home screen style star app. not
  happening from instagram."* ▶▶ **THIS CONFIRMS THE MECHANISM RATHER THAN JUST NARROWING IT: the
  trigger is very likely `navigator.standalone`, an iOS-Safari-only flag that reads `true` ONLY inside a
  home-screen "Add to Home Screen" standalone app** — Instagram's own in-app browser is a different kind
  of embedded webview (a native app's own webview, not an iOS standalone-PWA context) and would read
  `navigator.standalone` as `false`, same as real Safari. So Olivela's script is very likely keying off
  that exact iOS home-screen-app signal, not "any embedded browser" as first guessed. **This is informed
  technical reasoning matching her real A/B/C test (Safari clean, home screen broken, Instagram clean),
  not something read from Olivela's own source** (their JS is client-rendered and unreadable from a
  sandbox fetch — see the tote page's generic `<title>Back</title>`).
  🚨🚨 **PRACTICAL UPSHOT — THE PART THAT MATTERS FOR CONTENT DECISIONS: HER EXISTING AND FUTURE
  INSTAGRAM TRAFFIC TO ANY OLIVELA PIECE (VIA THE EDIT, STAR OF THE WEEK, OR A DIRECT POST) IS NOT AT
  RISK OF THIS.** The "worth watching" line this used to carry — that Instagram traffic might hit the
  same dead end — is now STOOD DOWN by her own direct test. ▶ **Posting an Olivela product on Instagram
  is safe as far as this specific bug goes.** ⚠️ **The dead end is real but narrow: it only affects
  Style Star's OWN home-screen-icon users (including her) tapping out to Olivela specifically** — a
  smaller, still-real UX cost worth knowing about but not a marketing blocker.
  ⚠️ **STILL WORTH WATCHING, NOT YET MEASURED: any OTHER store running a similar `navigator.standalone`-
  keyed app-nag could show the same dead end from the home-screen icon.** Nobody has swept the other 8
  earning stores for this. If she or a tester sees the same modal on a different store FROM THE HOME
  SCREEN ICON, it's this, not a new bug — but if it ever shows from INSTAGRAM on any store, that would be
  a genuinely new, different mechanism worth a fresh look.

Two serverless functions in `netlify/functions/`:

- **`style-ai.js`** — proxies requests to the Anthropic (Claude) API to generate
  the personalized style write-ups, photo analysis, and stylist chat replies.
  Requires env var `ANTHROPIC_API_KEY`. Called from the front-end via
  `fetch("/.netlify/functions/style-ai", ...)`.
- **`user-data.js`** — email capture + saving/loading a user's results. Backed by
  **Supabase** (a `users` table). Requires env vars `SUPABASE_URL` and
  `SUPABASE_KEY`. Called via `/.netlify/functions/user-data`. On each save it also
  adds the signup to **MailerLite** (group "Style Star Signups", looked up by name)
  so the list can be emailed — requires env var `MAILERLITE_API_KEY`. The MailerLite
  call is wrapped so a failure never blocks the Supabase save.

- **`product-search.js`** — one wardrobe checklist row's worth of feed products
  out of Supabase. Takes a SLOT ID only. Requires `SUPABASE_URL` + `SUPABASE_KEY`.
- **`product-find.js`** — **NEW 2026-09-06.** Real products for a request a woman
  typed in her own words, out of the live shopping index, restricted to her own
  108 stores. Called from the stylist chat.
  🚨🚨 **IT NEEDS `SERPAPI_KEY` SET IN NETLIFY AND CATH HAS TO ADD IT.** Netlify →
  Site configuration → Environment variables. **Until it is set the chat simply
  gives ordinary stylist advice with no product cards — no error, no broken
  screen** (the function returns an empty pool on purpose).
  ⚠️ **THIS IS THE APP'S FIRST PER-USE COST.** ~15¢ a shopping question. The
  function caps itself at **4 searches + 6 product look-ups per request**, rate
  limits to **8 requests/minute per IP** (tighter than every other function here,
  because this one spends money), and caches for 30 minutes on a warm instance.

There is also a hidden Netlify Forms form (`name="style-star-emails"`) in
`index.html` as a backup email-capture mechanism.

> Note: only the copies inside `netlify/functions/` are deployed. Do not
> reintroduce root-level `style-ai.js` / `user-data.js` — earlier stray copies
> there were outdated duplicates and were removed.

## Fonts

🚨 **CORRECTED 2026-09-15: THIS SECTION NAMED FONTS THAT WERE NEVER ACTUALLY LOADED.** It used to say
Fraunces, Cormorant Garamond and Noto Serif — none of the three appear anywhere in `index.html` or
`styles.css`. **Caught only because Cath was about to send font names to a Fiverr designer to fix an
off-brand deliverable, and this file would have handed her the SAME wrong names that got Fiverr's work
off-brand in the first place.** Grepped `styles.css` directly for the real, live `font-family:` rules —
**five fonts, all Google Fonts, loaded in the `<head>` of `index.html`:**
- **DM Sans** — the default body font, most of the app's copy (30 rules).
- **DM Serif Display** — the elegant display serif, used for headlines and product names (e.g.
  `.wks-name`, the Star of the Week piece name).
- **Jost** — a geometric sans used for UI chrome: labels, eyebrow text, buttons and store names,
  especially on the dark "dressing room" screens (welcome, photo, results, welcome back).
- **Lora** — a warm serif used for editorial body text: stylist notes, subtitles, disclosures, quotes
  (`.wks-note`, `.dc-item-note`, `.dc-subtitle`).
- **Dancing Script** — the cursive signature font, used once: "Catherine," the gold-underlined link to
  My Story on the home page.
To use one, set `font-family` in the relevant CSS rule — no extra setup needed since they're already
loaded. ⚠️ **Re-grep `styles.css` before naming these to anyone outside the repo — this is exactly the
kind of note that goes stale silently, the same family as the Zara duplicate-key and the Kohl's re-add.**

## Working with this repo

- Make changes on a feature branch, open a Pull Request against `main`, review the
  "Files changed" tab, then merge. Merging to `main` is what makes a change go live.
- For tiny/safe tweaks, merging directly to `main` is also fine.
- Everything is tracked in git history, so prior versions are always recoverable.

---

## For Cath — how to come back and work on this

**You can never lose your work.** Everything real lives in **two permanent places on
GitHub** (`StyleStarApp/stylestar-app`): your **code** (the whole app) and **this
`CLAUDE.md`** (our shared memory — roadmap, decisions, where we left off). The chat is
just the conversation, like a phone call; GitHub is the filing cabinet, and it's
permanent. Even if a chat window disappears, the work does **not**.

### ▶ Each time you come back — do this:
1. Open the Claude app → **Code** tab (or go to **claude.ai/code**).
2. Click **"New session"** — start a *new* one each time. (A new session is also what
   activates the upgraded **network access** we set up 2026-06-25, so Claude can see the
   live site.) Our sessions show under **Recents** (e.g. "Claude code identification").
3. Choose the **stylestar-app** repo/project.
4. Paste this **restart phrase**:

   > _Continue my Style Star project. Read CLAUDE.md and tell me where we left off._

   (No branch name needed — each session gets its own, and Claude reads the current state from
   `main`. Naming an old branch here only ever caused confusion.)

5. Claude reads this file automatically, resurfaces the roadmap, and you pick up exactly
   where you stopped.

### 🧭 If you ever feel lost
Just say: **"Read CLAUDE.md and tell me where we left off."** Claude can always do this,
because it's saved on GitHub.

### How things "save"
- **Merging a Pull Request = saving + going live.** That's it.
- Anything merged (or pushed to a branch) is on GitHub forever and recoverable.
- The temporary chat workspace disappears between sessions — that's fine; the real
  project is always safe on GitHub.

### Quick reference
- **Code & history:** github.com/StyleStarApp/stylestar-app
- **Working branch:** a fresh `claude/...` branch each session; everything real lives on `main`
- **Live site:** served by Netlify (auto-deploys from `main`) — **stylestar.app**
- **Legal pages (for affiliate application forms):** stylestar.app/privacy · /terms · /story · /faq
- **Emails / user data:** Supabase (stores data) + MailerLite (sends email)

### ✅✅ DECISION (2026-06-28): affiliate applications ON HOLD until LLC + EIN + business bank — **THE HOLD IS LIFTED, 2026-09-08**
🚨🚨 **THIS CONDITION IS NOW FULLY SATISFIED AND THE HOLD NO LONGER APPLIES. Confirmed by Cath
2026-09-08: the LLC is active, the EIN is issued, the trademarks are filed, and she now has the
BUSINESS BANK ACCOUNT INCLUDING CREDIT AND DEBIT CARDS.** ▶▶ **So "waiting on the legal chain" is NOT a
reason to defer an affiliate application any more — and it was the reason for two months. The next
sequence item is LIVE: apply.** ✅ **CJ's account is now created and active (2026-09-12) — next is
applying to individual advertiser programs inside it.** **Amazon still goes LAST, for the 180-day
clock, which is a separate reason and still holds.**
▶ *The original decision, kept because it explains why the gap existed:*
Cath decided to **wait** on applying to affiliate programs until the **LLC, EIN, and
business bank account** are set up — so all affiliate income flows through the business
from day one (clean books / proper separation). This supersedes the earlier "Amazon
anytime" framing. So the new sequence is: **legal chain first (Almira → LLC → EIN → bank)
→ THEN apply to affiliates → THEN [Claude] wire affiliate links + product images + FTC
disclosure.** (Confirm tax-timing with her accountant; she'll also ask Almira.) None of
this blocks app work; the glow-up continues meanwhile.

### ▶ LEGAL — THE LLC IS ACTIVE. **STYLE STAR BY CATHERINE, LLC**, Florida document
**L26000395689**, filed **27 July 2026**, verified by Cath on Sunbiz herself.
Florida first refused "Style Star, LLC" (too close to the unrelated STYLESTAR USA, INC.,
which still coexists fine); her first-choice replacement cleared. **The brand name is
untouched — the LLC legal name and the brand/TM name never had to match.**
📁 *The full story — the rejection, the three ranked names, Almira's replies, the timeline —
is in `CLAUDE-archive.md`.*
- ⚠️ **STANDING RULE, and it still matters: any LLC-related ask for money that is not from
  Almira, the State of Florida directly, or the IRS is JUNK.** Public Sunbiz filings are
  scraped instantly, so expect fake "EIN service", "Certificate of Status", "annual report"
  and "labor law poster" approaches by text AND paper mail. **Her EIN comes through the Indie
  Law TM Max package; she never pays a third party for it.** Don't click, don't reply STOP.
- **Her home address is on the filing** (she is her own registered agent) — that is why the
  scrapers reached the household phones. Normal for a small LLC. A registered-agent service
  (~$100/yr) would keep it off FUTURE filings. Someday-option, zero urgency.
### 🏛️ CLOSING THE SOLE PROPRIETORSHIP — HER DECISION 2026-09-08, AND THE FULL HOW
⭐⭐ **HER DECISION, IN HER WORDS: *"I decided I don't want to keep the name. I am going fully into Style
Star now."*** ▶ **So "Your Fashion Friend", the d/b/a she has operated under since 2005, is being CLOSED,
not transferred.** She was offered the alternative — a fictitious name **can** be owned by an LLC, so it
could have continued as a d/b/a of Style Star by Catherine, LLC, preserving twenty years of name
recognition with her personal-shopping clients — **and she declined it deliberately.** ⚠️ **DO NOT
RE-PROPOSE IT.** Her personal shopping now runs under the LLC.
▶ **WHAT PROMPTED IT:** her business tax receipt arrived in the mail and reminded her. She had looked at
the website and believed she had to go to the office in person.

**🚨 THE CORRECTION THAT SAVED THE TRIP: SHE DOES NOT.** Closing a business tax receipt in Orange County
is done **by email or by mail.** ▶ **The in-person requirement she found applies to CHANGES** — address,
ownership, name — **not to closures.** (In-person changes are at 301 S. Rosalind Avenue.)

**▶▶ AND THE FRAMING THAT TOOK THE WEIGHT OFF: THERE IS NOTHING TO "DISSOLVE."** A sole proprietorship is
not a registered entity in Florida — it is just her, doing business. **Only three things exist and each
closes separately: the fictitious name registration (state) · the business tax receipt (county, and city
if inside Orlando limits) · her tax filings.** It is admin, not a legal unwinding.

**THE STEPS, IN ORDER:**
1. ⚠️ **LOOSE-ENDS CHECK FIRST** — cancelling the name does not move what is attached to it: any bank
   account, PayPal/Venmo/Zelle/Stripe in the old name · business insurance · domain, email, social
   handles (**cancelling the registration does NOT release the domain**) · any client mid-engagement or
   invoice in the old name.
2. ⏳ **CLOSE THE COUNTY BUSINESS TAX RECEIPT — TIME-SENSITIVE.** The Florida business tax year runs
   **Oct 1 – Sep 30**, so the notice that arrived is for the year starting October 1. 🚨 **DO NOT PAY
   IT.** Write on the notice *"NO LONGER IN BUSINESS…"* with the business name, receipt number, effective
   date and signature, and mail to **Tax Department, P.O. Box 545100, Orlando, FL 32854** — or email the
   **Notice of Business Closure** form to **btpc@octaxcol.com**. **Keep a photo of whatever she sends.**
3. ▶ **CANCEL THE FICTITIOUS NAME.** Form **CR4E001**, **section 4 ONLY**, printed and mailed — **it
   cannot be done online.** She needs the registration number, free to look up on Sunbiz by name.
   ⚠️ **Florida's Fictitious Name Act asks for this within 30 DAYS of ceasing to use the name.**
   ⚠️ **The cancellation FEE was NOT confirmed** — she was told plainly to check it on the form.
4. ▶ **GET STYLE STAR'S OWN BUSINESS TAX RECEIPT.** Home-based businesses in Florida still owe local
   business tax — **Fla. Stat. 559.955 (2021) limits what else a city may impose, but not the tax
   itself.** If she is inside Orlando city limits the city wants **two applications together**: the
   **Home Occupation Application** (one-time **$50**, zoning review, includes a floor-plan sketch, and a
   notarized letter if she does not own the residence) **and** the Business Tax Receipt application, plus
   proof of business name from Sunbiz. **Permitting: 407-246-2204.**
   ⚠️ **An Orlando MAILING ADDRESS does not prove city limits — she must confirm.**
5. ▶ **HER ACCOUNTANT NEEDS ONE DATE:** the day she stopped operating as the sole prop. **And the
   startup-expense conversation** — the LLC is at a loss and that is what matters this year.
6. ▶ **KEEP THE YOUR FASHION FRIEND RECORDS** — 7 years is the safe figure.

⚠️ **CLAUDE IS NOT HER LAWYER OR HER ACCOUNTANT AND SAID SO PLAINLY.** The research above was fetched
live from the state, county and city sources on 2026-09-08 rather than recalled. **The tax-timing
questions are genuinely her accountant's.**

### ▶ LEGAL UPDATE (2026-08-05 — Indie Law replied: LLC DOCS DELIVERED, TM word mark → FINAL ACTION STEPS)
Cath's follow-up email (sent this morning) got a same-day reply from the Indie Client Care Team:
**"Nothing further is needed from you for the trademark. We're sending your word mark application over for
the final action steps."** LLC documents delivered in a Google Drive folder (readable via the Drive
connector; folder id `1Hr9zRw0KnWSEGn7WvlqpgxBxPC2Wrzd_`). **Both documents were read and inventoried:**
1. **Articles of Organization (filed PDF)** — filed **July 27, 2026** (the state approved 4 days before the
   scam texts tipped us off), Document L26000395689. ▶ This is the document the BANK will want for the
   business account. **It answers the registered-agent question Cath cut from her email: she is her OWN
   registered agent at her home address (1559 Harston Ave, Orlando)** — that's why the scrapers found the
   household phones. Normal for small LLCs, nothing wrong; a registered-agent service (~$100/yr) can keep
   the home address off FUTURE public records if the junk mail ever annoys her. Someday-option, zero urgency.
2. **LLC Operating Agreement (docx)** — ⚠️ **DELIVERED INCOMPLETE: the effective date is blank and §1.2
   still reads `#Registered Agent Name#` (an unfilled template placeholder); Exhibit A (member name,
   ownership %, capital contribution) needs confirming.** Flagged to Cath with the suggestion to ask Indie
   Law to complete it or confirm she should fill + sign it herself. Banks often ask for this document too.
⚠️ **AND CATH'S OWN CATCH: her middle name is misspelled in the filed Articles** — "CATHERINE BAIL
ELLSPERMANN" in Articles III + IV (registered agent + member fields), while both signature lines correctly
say BAILEY. A data-entry truncation, not a validity problem (LLC name is perfect; the TM files under the
LLC, banks care about LLC name + EIN + her ID) — but it's her legal record, so it goes in the same reply
to Indie Law: fixable via amendment or the annual report, THEIR fix to make. **A combined 2-ask draft
reply (name correction + operating-agreement blanks) was given to her 2026-08-05 — check whether she sent
it and what Indie Law answered.**
▶ **WHAT TO WATCH NEXT:** (a) the TM word mark "final action steps" email — will need HER signature/
declaration, and it is REAL (distinguish from the scam wave); (b) the **EIN** (included in the TM Max
package — she never pays a third party for it); (c) then her two steps: business bank account (bring
Articles + EIN + operating agreement) → affiliate applications (NETWORKS FIRST, Amazon only with real
traffic). The money path is genuinely moving now.

### ▶ NORTH STAR (2026-07-14, from Sally Hogshead — award-winning marketing expert, author of "How to Fascinate"): DIFFERENTIATION = THE REAL STYLIST BEHIND IT
Sally (Cath's friend, a marketing/branding genius) gave Cath the single most important strategic note yet:
**Style Star must clearly, loudly differentiate on the one thing no competitor can copy — that it is built with
love, expertise, and real care by a REAL, experienced personal stylist (Cath, 20+ years).** Otherwise it reads
as "just another styling app / faceless AI." Sally believes what Cath offers is genuinely golden, unique, and
valuable — but the app needs CLARITY around that human/expert distinction, up front and everywhere.
- **The gap:** a brand-new visitor who doesn't know Cath cannot currently FEEL the "real stylist who cares"
  difference on the first screen. The AI, the quiz, the design are table stakes; the human soul is the moat.
- **▶ ACTION (next session, high priority — Cath wants this): surface the human/founder story on the HOME page**
  (`s-wel`, "Discover your signature style"). Add a small, elegant **founder line** — ideally first-person so a
  stranger feels met by a person, not a product — with a soft link to the existing **Our Story** page ("Read my
  story →"). Wording options offered (Cath to pick/refine): "Hi, I'm Cath. I've styled women for two decades.
  This is my gift to you." / "Created with love by Cath, a personal stylist of over 20 years." / "Real styling,
  from a stylist who's spent 20 years helping women feel like themselves." / "Personal styling from a real
  stylist who truly cares, not an algorithm." Design/placement to be built beautifully (don't crowd the hero).
- **Bigger principle:** weave the "real stylist, built with love + expertise" thread through the WHOLE app, not
  just home — welcome email, stylist chat, results, Our Story, FAQ. This is the positioning; make it felt
  everywhere. (Ties to the already-live chat line "Created with love by a real stylist, powered by AI" and the
  Style Star Edit "Curated by Catherine.") This north star should shape copy + design decisions going forward.

### ▶ FOUNDER & PRODUCT TRUTHS (from Cath, 2026-07-12 — north star + monetization + audience)
- **Audience = literally any woman, 18 to 80+.** No age or income bracket; every woman can use it, enjoy
  it, and gain value. Her hunch: women ~50s (her age) may use it most, but it's for EVERYONE, and for
  anyone who will share it. → Keep the tone warm/inclusive and the design highly READABLE (older users
  matter); never gate by sophistication or budget.
- **Monetization priority = AFFILIATE, and she loves it BECAUSE it's passive and quiet.** She is NOT
  looking to add more paid 1:1 styling (she has plenty already) — the app is NOT a funnel to her 1:1
  business. Substack: she doesn't know it, parked (offer a plain-English explainer if she's curious). A
  future in-app PAID TIER is possible *eventually*, but see the principle below.
- **▶ PRODUCT PRINCIPLE (Cath, strong conviction): VALUE FIRST, never pay-to-try.** She's frustrated by
  apps that demand payment before you get any value or even know if you like it. So: the core Style Star
  experience stays FREE; affiliate is the quiet income; ANY future paid tier must come only AFTER the
  user has already received real value (e.g., an OPTIONAL premium upgrade like a deluxe Style Guide /
  Vision Board), never a paywall up front. Bake this into every monetization decision.
- **North star:** a **lifestyle business she loves and is passionate about — her gift to the world.**
  Dream outcome: it would be amazing to make **a million dollars** from it. It is NOT lead-gen for her
  1:1 work; the app itself IS the business.
- **Origin / heart (use to keep copy + brand true):** 20+ years styling women; everyone kept telling her
  she's gifted at this and should help more people, but she couldn't figure out HOW to scale it — until
  **AI**. She took AI classes, got curious, and realized she could combine her craft with AI and offer it
  to the world as a way of **shining her own light and sharing her God-given gifts** and her creativity.
  It has been a **delightful** project for her. (Emotional core: the expansion of her gift + "shine your
  light" — protect it in every design and copy choice.)


### ▶ FOUNDER CONTEXT + COACHING NOTES (2026-07-14 — Cath's priorities, fears, and how to help her)
- **#1 priority right now:** make the app **beautiful, cohesive, on-brand, user-friendly** so a NEW user who
  doesn't know Cath **instantly "gets it," loves it, and gains value.** Clarity of vision + the Sally
  differentiation above are the frame for all app work.
- **Design confidence:** Cath worries she's "not a graphic designer" and fears the app could read **too Vegas /
  cartoonish / tacky** vs the **upscale-boutique + fun** feel she wants. Honest assessment given to her: it is
  NOT tacky — the chrome/gold/dressing-room world + DM Serif Display + linen cards read genuinely boutique. The
  refinement levers going forward are **RESTRAINT** (fewer shiny/shimmer/sparkle/reveal effects happening at
  once; more calm + negative space — luxury whispers) and **unifying the few off-palette bits** (the bright
  red/pink/teal icon tiles; emoji ⭐📸💫 vs the custom gold SVG stars — be intentional which is where). ▶ Offered
  a future **"sophistication / restraint audit"** (screen-by-screen, flag anything tipping tacky, pare back).
  Reassure her: her eye IS good — her calls (amber reads cheap, rounded-vs-square, shimmer let-down,
  readability for older users) are sophisticated instincts. Her worry is a confidence gap, not a competence gap.
- 🚨🚨 **SUPERSEDED BY HER OWN ACTION, 2026-09-09 — READ THIS BEFORE THE PARAGRAPH BELOW.** She has now
  SHARED IT: ***"I have already asked many friends and put it out on Instagram."*** ▶▶ **INSTAGRAM IS A
  PUBLIC POST, not the hand-picked circle this paragraph recommends, so she went FURTHER than the advice
  here.** ⚠️ **DO NOT "protect" a soft launch she has ended, and do not offer to help her find testers.**
  ▶ **The paragraph is KEPT because the FEARS in it are real and still hers** — the "evil eye", the
  AI-hostile friends, the worry that people won't understand the links aren't wired in. **Those matter
  when her feedback starts arriving, and some of it may be unkind.** *The original, as written:*
- **Launch / testers (Cath's emotional strategy — HONOR IT):** she is **deliberately NOT sharing widely yet.**
  She fears losing momentum, "evil eye," jealousy, negativity, and that people won't understand the affiliate
  links aren't wired in. Most of her friends don't understand AI and are somewhat anti-AI. She's confident in
  what she's building and wants zero negative noise until truly ready. This is legit soft-launch strategy, not
  silliness — protect it. When she IS ready for feedback: recommend a **small hand-picked circle of 5–10 warm,
  constructive testers** (skip AI-hostile people; consider a couple who DON'T know her to judge the product not
  the person), framed as a private in-progress honor, with a note that some links aren't live yet. (Offered a
  tester-invite message; she said not yet.)
- **▶ Cath explicitly asked me to keep PUSHING her on the to-do list and keep her ON TRACK / focused each
  session** (surface the master to-do, nudge toward the next step, gently guard against endless polishing).
- **Honest strengths/weaknesses shared with Cath (she asked directly):** STRENGTHS — exceptional ear for tone/
  warmth + copy; crystal-clear brand values (shine your light, value-first, never make a woman feel bad, every
  age/body/budget); authentic heart (the moat); courage to embrace AI when peers won't; persistence + craft.
  GROWTH EDGES — perfectionism can become a hiding place (more solo polish < 10 real users; the app is good
  enough to start learning from people; biggest risk to the dream is staying in the workshop too long); she
  UNDERESTIMATES herself (confidence gap, not competence gap); fear of others' judgment can become a ceiling;
  many directions → guard the "one lever at a time" discipline. The single most useful criticism: **her standard
  for the product is higher than her belief in herself, and that gap is what's most likely to slow her down —
  trust the work, and herself, more.** (Use this to gently encourage her toward shipping/sharing when ready.)

### ▶ REAL USER TESTING (2026-07-26): Cath's MOM used the app — still the best feedback yet
She **loved it and could not stop clicking the shopping links**, even told they weren't wired
up. **But she never found What's Trending from the tab** — only from the teaser strip at the
bottom. 📁 *Full build detail in `CLAUDE-archive.md`.* What must not be re-learned:
- ▶▶ **CONTENT IS MORE DISCOVERABLE THAN CHROME.** She found it at the bottom because that is
  where the actual *trends* were — she didn't need a control, she saw clothes she wanted.
  **Apply this to every future discovery problem before adding another button.**
- ⚠️ **GREY TEXT READS AS DISABLED.** The unselected tab was grey-on-transparent, so the pair
  read as "one button + one greyed-out label" rather than a two-sided switch. Amplified for a
  less app-fluent user, which is squarely inside an 18-to-80 audience.
- ⚠️ **ALWAYS RENDER BOTH STATES OF A TOGGLE BEFORE SHIPPING.** The fix shipped with a single
  arrow that pointed the wrong way in the other state; the mockups had only ever shown one side.
- **NET: three routes to What's Trending now** — the Build hub button, the bottom teaser strip,
  and the tab itself. **Adding a `trendItems` entry relights the New pill automatically.**
- ▶ **PARKED (her call): a strip of trending ITEMS near the top of My List.** The strongest
  version of the fix, but it competes with the list and two entry points already landed.
### ▶▶ THE SPREADSHEET IS FROZEN, NOT DELETED — WHERE SHOPPING RESULTS COME FROM (her decision, 2026-09-05)
**Her words, and she is right on the merits:** *"the spreadsheet was not a sustainable thing for me to
maintain and the goal moving forward is to get more stores wired in, and my curation is for the Edit,
Star of the Week and trends. The spreadsheet will go stale and it is not possible for me to fill the
whole thing out and check on every item every week."*
- ▶ **THE DECISION: the 107-item hand-picked catalog (`data/style-star-products.csv` → `products.json`)
  is FROZEN. She adds no more rows and checks no links. It is NOT deleted, and it still shows on the
  shelves.** ⚠️ **This was never formally decided before — her staleness worry was recorded on
  2026-08-14 and no retirement call was ever written down. It is written down now.**
- ▶▶ **WHY IT IS NOT DELETED, and this is the whole argument: EVERY SINGLE FED STORE IS `$$$` OR
  `$$$$`.** Mytheresa, DVF, Olivela, Marissa Collections and Vilebrequin are `$$$$`; Fleur du Mal
  `$$$-$$$$`; FARM Rio `$$$`. **So her 107 hand-picks are currently the app's ONLY affordable
  real-product inventory with a photo.** Deleting them today would make the whole app look dearer than
  it is, which runs straight against her founding value ("literally any woman, 18 to 80+, no age or
  income bracket").
- ▶ **THREE TIERS OF COVERAGE, and the answer to her question "what happens when the search is for
  something that is not in our fed stores and not on the spreadsheet either?":**
  1. **Feed match** — a real garment, real photo, real current price, exact product page. 6 stores today.
  2. **Spreadsheet match** — a real garment she chose, real price, exact product page, no photo. 107 items.
  3. **Everything else** — the AI names a plausible piece and builds a STORE SEARCH across all 108
     stores. **No photo, no stock check, no size check.** ▶ **This is the app's floor, it has always
     been the floor, and it is what every woman got before the feed existed. Nothing got worse; two
     better tiers were added above it.**
  ⚠️ **The tiers BLEND, they do not compete.** `curatedPicks()` merges her picks and the feed into ONE
  pool and applies the identical rules to both (never-wear, colour no's, size ranges, price spread,
  max two per retailer, the Sunday rotation). Two sources, one picker. A woman never sees a seam.
- ▶ **HER CURATION LIVES IN EXACTLY THREE PLACES NOW, and nowhere else: the Style Star Edit · Star of
  the Week · What's Trending.** Those are small, hers, and sustainable. **Do not ask her to fill in
  catalog rows again.**
- ▶▶ **THE TRIGGER THAT RETIRES THE SPREADSHEET: an AFFORDABLE or MID-MARKET store getting wired in.**
  The moment the feed carries real inventory a woman on a budget can buy, the 107 stop being
  load-bearing and can be dropped without a word. ⚠️ **NOT Under Armour — see the affiliate section: it
  covers ~13 activewear-ish rows of 100 and none of the apparel that matters (her correction,
  2026-09-08). Watch for a MID-MARKET GENERALIST or a department store instead.** ⚠️ **A mid-market approval is therefore worth MORE to this app than
  another luxury one** — say so when the affiliate order comes up.
- ⚠️ **Until that day, if a link in the 107 dies, it dies quietly.** That is an accepted cost of
  freezing, not an oversight. The Monday catalog-link Routine still reports them; nobody has to act.

### ▶ STORE-POOL ELIGIBILITY — THE FULL RULE (confirmed by Cath 2026-07-27)
Every store in the `STORES` table must be a place a woman can browse and **BUY AND KEEP** a specific
item, and must meet Cath's quality bar. **Three standing exclusions, all her explicit calls:**
1. **No subscription styling boxes** — Stitch Fix, Dia&Co, Trunk Club, Wantable, **Fabletics** (VIP
   membership model). Her words: *"No subscription boxes I cannot stand those things."* Coherent with
   the brand: a box picks FOR her; Style Star helps her see and choose for herself.
2. **No rentals** — Rent the Runway, Nuuly. *"No rentals either, same reason."* Clothes that go back
   are not hers.
3. **No fast fashion** — Shein, Temu, and (confirmed 2026-07-27) **Cider, Princess Polly, Meshki,
   Peppermayo, Cotton On**. Quality and ethics.
⚠️ **All of these names appear on Cath's wider retailer wishlist document** (the ~200-store universe she
sent 2026-07-27). They are excluded ON PURPOSE. **Do not add them from that list.** The rule is also
written into the comment above the `STORES` table in `index.html`.
▶ **Lesson that produced this:** when adding stores, check the BUSINESS MODEL, not just whether the
search URL works. A working URL on the wrong kind of company is still wrong.

### ▶ EVERY STORE CARRIES CATH'S OWN TAGS AND HER OWN SCORES (2026-07-27)
Cath reviewed all 102 stores herself and sent price tier, style archetype, sizes carried and
"best for" — then four further tables scoring every store 1-10 on dimensions she defined.
**This is real stylist knowledge and the most valuable thing in the table.**
📁 *The build detail, her vocabulary, the measured before/after, and the two bugs simulation
caught are all in `CLAUDE-archive.md`.* The standing rules:
- ▶▶ **IF A NEW STORE IS EVER ADDED, GET HER TAGS FOR IT. Do not invent them, and do not
  "tidy" hers.** (The Garnet Hill lesson, and the same rule the feed obeys.)
- ⚠️ **A RENAME IS A CRASH RISK.** `_STORE_ALIAS` values must be REAL keys in `STORES`, or
  `resolveStore` returns a key with no entry and `STORES[key].u` throws, taking the whole page
  down. **Rename a store → update its aliases → verify the OLD spelling still resolves**, since
  the AI has years of habit calling it the old name.
- ▶ **THE BUSINESS FIELDS STAY OUT OF THE APP.** Affiliate status, commission rate and AI
  priority belong in a spreadsheet she owns. **Commission data in the app would quietly bias
  picks toward what pays best, which is the exact opposite of the brand.** The app only ever
  knows what helps a woman shop: price, style, sizes, strengths.

#### ▶ THE DIMENSION SET — 4 PAIRS + 2 SINGLES, and it is COMPLETE
`d` is **10 numbers** per store:
`[relaxed, alluring, polish, classic, trendy, casual, dressy, fitted, neutral, colorful]`
⚠️ **The order reads oddly on purpose** (`relaxed` replaced an earlier single `fitted` score in
slot 0 and its partner was appended at the end). **Always go through the `_DIM_*` constants,
never a bare index.**
- **FOUR PAIRS, weighted preference scores** (more of her own side is simply better):
  relaxed/fitted ← slider 9 · classic/trendy ← slider 1 · casual/dressy ← slider 5 ·
  neutral/colorful ← slider 7.
- **TWO SINGLES:** `alluring` is a distance PENALTY (×2.5, so one axis still counts against four
  pairs). `polish` is a refinement tie-break (×0.15).
- ▶▶ **WHY INDEPENDENT PAIRS BEAT A SINGLE AXIS, and this generalises:** Nordstrom is 8 classic
  AND 7 trendy because it genuinely serves both; Talbots is 10/1. **Collapsed to one slider, a
  store that serves EVERYBODY looks identical to one that serves NOBODY** — both land mid-scale.
- ▶▶ **POLISH RANKS, IT NEVER MATCHES.** Two of her dimensions are TASTE; polish is QUALITY, and
  nobody wants less of it. A woman who dresses casually wants the most refined CASUAL store, not
  the least refined one. **Getting this backwards sends relaxed dressers to Old Navy.**
- ▶ **STOP HERE. Do NOT score the remaining sliders.** Every axis added dilutes the others, and
  the 12 sliders are not independent. Scoring all twelve would make matching *worse*.

#### ▶▶ SORT, DO NOT TRIM — the AI gets ALL 102 stores, best-fit first (reversed 2026-07-27)
Cath's priority, in her words: *"the last thing I want is for her to not get shown something she
would actually want."* A shortlist was built and then **deleted**: sorting does 100% of the
quality work, trimming only ever saved money, and the money is **under half a cent per shop**.
Measurement said the trim was riskier than it looked — for one archetype the best store in a
whole category sat at **rank 72**. ⚠️ **And two genuine bugs turned up in the coverage apparatus
that patched around the trim. The safest code is the code not written.**
▶ **If cost ever genuinely matters** (it will not until there are thousands of users), the honest
lever is caching, not trimming. **Re-read this before revisiting.**
- ⚠️ **A REAL RISK THE AXES CREATED: the dressier a woman's taste, the more her best-matched
  stores skew expensive**, because dressy correlates with price in her tags. The prompt line
  promising to match "including her budget range" was **deleted** (the app never asks her budget)
  and replaced with an explicit instruction to **spread the prices** and always include something
  genuinely affordable. ▶ **This is the same skew the 2026-09-06 measurement found again on both
  the feed shelves and the AI's own picks — see the affordability thread at the top.**
- ▶ **OPEN QUESTION FOR CATH — BREADTH vs FIT.** A store strong on BOTH sides of every pair scores
  near the max whatever her lean is, so **Nordstrom tops 20 of the 28 archetypes' top-5.** Arguably
  correct — she PREFERS department stores for wardrobe building — but a stylist's value is partly
  sending someone somewhere specific. **Deliberately left alone: a stylist judgment, not an
  engineering one.** The one-line lever is to subtract a small "breadth" term (the store's mean
  across a pair) from each pair's score.
### ▶ STORE VARIETY — "she could just go to Nordstrom" (Cath, 2026-07-27)
Cath's product insight, and it is an existential one: *"if Style Star gives every single suggestion at
Nordstrom she might think well I can just go straight to Nordstrom.com and skip this."* Also her
stylist view, which reframes the earlier Nordstrom-dominance worry entirely: **she PREFERS department
stores for wardrobe building** (better odds on size, colour, stock, returns) and uses boutiques for
the unique or non-mainstream piece. So big stores are not the problem. **A set that is ALL one big
store is.** The fix belongs in variety-within-a-set, NOT in the matching.
- **▶ FOUND: the chat prompt was actively causing it.** It said *"try to group from the same store when
  possible so she can shop in one place."* That is the "everything at Nordstrom" instruction, in
  writing.
- **The rules now differ by feature, on purpose:**
  - **Wardrobe "Ideas" carousel** — `_shopRules('compare')`. The 4 options are alternatives for ONE
    piece she is choosing between, so **every one must be a different store**. Four white blouses at
    one store tells her nothing she could not have found herself.
  - **Shop your style / wishlist / Complete the Look** — default `_shopRules()`. **No more than two
    picks at the same store**, plus include at least one smaller or specialist store when one honestly
    suits the piece better.
  - **Stylist chat** — Cath's call, and she is right: *"if she is getting suggestions on the chat of
    what to purchase it is easier for her to buy all at one store."* Chat answers are usually
    outfit-shaped and she is BUYING, so one order = one checkout, one shipping, one return. Chat now
    **groups within an answer** but is told **not to default to the same store across answers**, which
    is what protects against the go-direct problem.
- ⚠️ **A VARIETY RULE WITH NO BRAKE CREATES ITS OWN BUG.** The first live test came back with
  **Gorjana, a jewelry brand, selling a canvas tote** — the AI reaching for a different name and
  landing somewhere that cannot possibly stock the item. Added an explicit line: never pick a store
  that does not sell that kind of thing; repeating a store is better than sending her somewhere
  impossible. Re-tested clean (Naturalizer→pumps, Cuyana→satchel, Mejuri→necklace).
- ⚠️ **REAL BUG FOUND AND FIXED IN THE SIZE RULE, caught only by a live call.** `_sizeGuidance()`
  always emitted "add a size word to pants, dresses, tops…" even for a woman with NO size range saved.
  The AI dutifully looked for a size word, found none, and **invented one — appending "regular" to
  every search term** ("white poplin top regular"), which lands on a worse page than no word at all.
  Now the whole block returns `''` when she has given no fit or width, and when it does appear it says
  explicitly: only the words named below, never invent one, never write "regular"/"standard"/"misses".
- **▶ TESTING LESSON worth keeping:** prompt rules are only real if the model follows them, and
  headless render tests cannot tell you that. `scratchpad/variety.js` builds the REAL prompts for
  three archetypes plus the compare carousel and calls the LIVE `stylestar.app` function, then asserts
  store-repeat counts and store/category sanity. **Both bugs above were invisible to every static
  test and obvious on the first live call.** Use this pattern whenever a prompt rule changes.

### ▶ STORE-URL VERIFICATION STATUS (2026-07-28) — do not redo the confirmed ones
**FIXED AND LIVE this session (12):** Mejuri (`?q=`→`?query=`) · Chico's, White House Black Market, Soma
(`?q=`→`?searchTerm=`) · Sam Edelman, Naturalizer (`?q=`→**`#q=`**, hash) · Madewell (`/search?q=` →
`/search-results/?r_productGender=women&q=`) · J.Crew (retired `?Ntrm=` → `?term=`) · Sézane (`/us/search?q=` →
`/us-en/search?s=`) · Dillard's (`?text=` → path `/search-term/`) · Lacoste (needs a **`tpl` template**, term
appears twice) · Boden (`bodenusa.com/en-us/search?q=` → `us.boden.com/search?q=`; the old one 200'd but
redirected to the homepage with `/search` stripped).
**CONFIRMED ALREADY CORRECT, leave alone:** **Macy's** `/shop/search?keyword=` · **Bloomingdales**
`/shop/search?keyword=` · **Tory Burch** `/en-us/search/?q=` (byte-identical to Cath's) — all verified in her
browser. ⚠️ **Macy's and Bloomingdales are the same company and platform, and BOTH rewrite a typed search to
`/shop/featured/<hyphenated-term>`.** That rewrite looks like proof our url is wrong and is not: the plain
`?keyword=` search works on both. Do not "fix" either on the strength of a `/shop/featured/` url.
**THE WHOLE GAP FAMILY, confirmed by one URL:** Cath's Banana Republic search came back byte-identical to ours,
`https://bananarepublic.gap.com/browse/search.do?searchText=`. **Gap, Old Navy, Athleta and Banana Republic
Factory all use that same `/browse/search.do?searchText=` pattern on their own subdomain**, so one paste
effectively validated five stores. They had all been stuck in the "cannot tell" pile because they render results
client-side. **Lesson: when a store belongs to a family, verifying one usually verifies the siblings** — the same
was true in reverse for Chico's / Soma / White House Black Market, where one broken parameter meant three.
✅ **THE TWELVE-STORE PRIORITY LIST IS COMPLETE.** Cath checked every one in her browser. **14 fixed** (the 12
above plus Theory `?q=` → `/search/?lang=default&q=` and Levi's `?q=` → path `/search/`), **7 confirmed already
correct** (Macy's, Bloomingdales, Tory Burch, Aritzia, Banana Republic + the Gap family). Only a long tail of
rarely-surfacing stores was never checked; nothing left above 8/28 exposure.
✅ **EVERY CHANGE IS PROVEN END TO END.** Cath pasted the generated url for each store that could not be tested
from here and confirmed real results, including Theory (`/search/?lang=default&q=white%20skirt`) and Lacoste.
- ✅ **Lacoste confirmed by Cath**, `%20` inside the JSON parameter works exactly as `+` does. No encoding change needed.
- ⚠️ **A CLIENT-SIDE SEARCH LOADS THE PAGE FIRST AND THEN APPLIES THE QUERY, so there is a visible DELAY** before
  the results appear. Cath saw it on Lacoste. It is inherent to `#q=` and JSON-parameter stores (Lacoste, Sam
  Edelman, Naturalizer) and is NOT a broken link. Do not "fix" a slow store, and do not read a brief empty page
  as failure when testing one.
▶ **Rerun `scratchpad/render/priority.js` to regenerate that ranking** (it scores every unverified store by how
often `_storeFit` puts it in a woman's top 20).

### ▶ THE ADDRESS-BAR WORKFLOW, AND ITS BEST TRICK (2026-07-28)
Retail sites block this environment completely: `curl` gets 403 from about half of them, and **Chromium cannot
load a single one** (tested with the proxy, without it, and with `--proxy-server` forced; the requests never even
reach the proxy). So for any store that blocks us, **Cath's address bar is the only instrument that exists.**
It has now solved J.Jill, Mango, Kendra Scott, Sam Edelman, Naturalizer, Madewell, J.Crew and Sézane.
- **The normal ask:** search on the store's site, send the URL from the RESULTS page. The term must be visible in it.
- ⚠️ **▶ THE TRICK THAT RESCUED SÉZANE, and it generalises: a site can ACCEPT a parameter it never PRODUCES.**
  Sézane's own search box leaves the address bar on `/us-en/search` with no term at all, which looks like proof
  that it cannot be deep-linked. It is not. Claude proposed three candidate URLs, Cath pasted each into her address
  bar, and **`?s=` worked** while `?q=` and `?query=` did not. **So "the URL does not change when I search" NEVER
  means "this store cannot be linked."** Always propose 3 or 4 candidate parameters (`q`, `query`, `s`, `term`,
  `keyword`, `searchTerm`, `text`) for her to paste. She is the test harness for everything unreachable from here.
- **Two fixes usually hide in one URL.** Sézane needed BOTH a locale change (`/us/` → `/us-en/`) and a parameter
  change (`?q=` → `?s=`); Madewell needed a path change AND kept a women's filter; J.Crew's was an entirely retired
  URL format. Read the whole URL, not just the parameter.
- **A store url does NOT have to end in a parameter.** `getStoreUrl` simply appends the encoded term to `u`, so a
  PATH-based search works too: Dillard's is `https://www.dillards.com/search-term/` and the term becomes the next
  path segment. `%20` is fine in a path. Any test asserting the url shape must allow a trailing `/` as well as
  `?x=`, `&x=` and `#x=`.
- ⚠️ **Watch for an AUTOCOMPLETE url, it is not a search url.** Cath's first Macy's link was
  `/shop/featured/women-red-dress?cm_kws_ac=red+&ss=true`; `cm_kws_ac` means she clicked a dropdown SUGGESTION,
  which lands on a curated page rather than running a search. Always ask her to TYPE the term and press Enter.
  (Macy's then still rewrites to `/shop/featured/<hyphenated-term>`, so whether the plain `?keyword=` search url
  also works is still an open question at the time of writing.)

### ▶ DECISION (2026-07-28, Cath): LUXURY GOES THROUGH OUR RETAILERS, NEVER DIRECT TO THE BRAND
**Cath's words: "Definitely would prefer we direct her to purchase luxury from one of our affiliates instead
of have her purchase at Louis Vuitton for example."** This is now a standing rule, and it is a MONEY rule as
much as a styling one.
- **The stylist still names the designer freely** (that is real expertise and the whole differentiation), but the
  PURCHASE is always routed to a shop we carry: **Neiman Marcus, Saks, Bergdorf Goodman, NET-A-PORTER, Nordstrom,
  Bloomingdales**. Written as *"the Celine Shopping Tote at Neiman Marcus"*, never *"from Celine"*.
- **WHY IT MATTERS COMMERCIALLY:** Louis Vuitton and the other houses sell direct and have **no affiliate program**,
  so a link to louisvuitton.com can never earn a cent. The six retailers above all have programs. Same advice,
  same bag, but the click can actually pay once money-path step 7 lands.
- ✅ **BUILT** as a rule in the `sendChat` system prompt (the chat was the only shopping surface NOT already
  constrained to the store list; `_shopRules()` already says "PICK THE STORE from this list ONLY").
- ✅ **VERIFIED AGAINST THE LIVE API, 6/6 with ZERO direct-to-brand links**, including the hardest case
  ("Where should I buy a Louis Vuitton Neverfull?" → Saks, Neiman Marcus, Bloomingdales). A clarifying question
  back to her counts as neither pass nor fail; that is good styling, not a routing failure.
- ⚠️ **KNOWN EDGE, flagged to Cath, deliberately NOT special-cased:** a few houses genuinely do not wholesale at
  all (**Louis Vuitton, Chanel, Hermès**), so a department-store search for those specific bags may land on
  nothing or on resale. Every other house (Celine, Saint Laurent, Bottega, Gucci, Prada, Loewe) really is stocked
  there and works properly. Cath's preference is explicit, so the rule stands as written; revisit only if she sees
  it land badly in testing.
- **The Google Shopping fallback stays as a safety net** underneath this (PR #650), for when the model names a
  brand directly anyway. Belt and braces.
- ▶ **DO NOT add Louis Vuitton / Celine / Chanel as their own STORES entries.** They would need Cath's tags, they
  earn nothing, and the four multi-brand luxury retailers already in the 102 stock the same bags.

### ▶ THE LEGAL PAGES HAVE REAL URLs — `/privacy` · `/terms` · `/story` · `/faq`
Affiliate approval needs a URL for the privacy policy, and a single-page app had none.
`netlify.toml` **rewrites** these four (status **200**, not 301) to `/index.html`, and a small
router opens the matching screen — so the address bar keeps the pretty path and a reviewer sees
the real designed page. **The policy text is not duplicated anywhere.**
📁 *Build detail, the 56-check verification, and the boot-order reasoning are in `CLAUDE-archive.md`.*
- 🚨 **NEVER CHANGE THESE PATHS once a URL has been submitted to an affiliate network.**
  Also written into `netlify.toml` and the code comment.
- **To add a page later:** one entry in `_ROUTES`, one `[[redirects]]` block, one line in
  `_openRoute()`. ⚠️ **Every routeless screen must report `/`**, or the URL gets stranded.
- ⚠️ **DO NOT "TIDY" THE POLICY BACK INTO AN ABSOLUTE PROMISE.** It once read *"We never sell or
  share your personal information with third parties"* — but her email goes to MailerLite and her
  results to Supabase. **The absolute wording was the problem, not the practice.** It now reads
  *"We never sell your personal information, and we never share it with anyone who wants to market
  to you. We do share it with the trusted service providers who help us run Style Star…"*
  ▶ **A legal page is the one place a sentence must be literally true.**
- ▶ **STILL TO DO, low priority, flagged not fixed:** the policy does not name its sub-processors
  (Supabase, MailerLite, Anthropic) and has no California/CCPA section. Neither blocks affiliate
  approval. **Worth asking Almira when the trademarks are done.**
- ⚠️ **Amazon's required sentence is deliberately NOT on the page yet** — she is not an Associate
  and has no Amazon links, so it would be a false statement on the one page that must be true.
  See money-path step 7.

### ▶ EVERY SHOPPING SURFACE CARRIES AN AFFILIATE DISCLOSURE — the SIX places it lives
**This is the edit list for Amazon's required sentence at approval time.** One wording, byte-identical
everywhere, asserted by a test: **"Some links may earn us a commission."**
1. `.shopdisc` under **Complete the Look** (`#pShopList`, photo results)
2. `.shopdisc` under **Shop your style** on the photo results (`#shopContentPhoto`)
3. `.shopdisc` under **Shop your style** on the Style Portrait (`#shopContent`)
4. `.shop-disclosure` on the **Shop your style / wishlist screen** (`s-shopstyle`)
5. `.wdr-disclosure` **once at the top of Your Wardrobe**, below the tabs
6. `.chat-disclosure` in the **stylist chat** (the linkifier turns store names into links)
⚠️ **STILL SIX AFTER 2026-09-09, AND THAT IS DELIBERATE — CHECKED, NOT ASSUMED.** Shop your Style's new
row of real products adds **NO seventh**: `_findBlockHtml`'s `DISC` is empty (her own ask, *"please
let's take off that extra affiliate link wording too"*) and the screen already carries
`.shop-disclosure`. **`ssfind` asserts exactly ONE on that screen, never two.** ▶ **If the row is ever
moved to a surface with no disclosure of its own, the one disclosure has to MOVE there.**
📁 *The audit, the width measurement, and the frequency decision are in `CLAUDE-archive.md`.* The rules:
- ⚠️ **The Edit and the Mall keep their own longer "nothing here is chosen by AI" version.
  DO NOT "unify" them with this one.** The fuller wording also stays in the Privacy Policy, FAQ
  and Terms, where there is room.
- ▶ **"at no extra cost to you" was CUT deliberately** — 25 of 67 characters, **not legally
  required**, and the apologetic part. Cutting it fixed a two-line wrap AND the tone at once.
  Cath's words: *"I don't like reminding our user so much about the commissions."*
- ▶ **ONE PER PAGE IS THE NORM.** Reviewers check a disclosure exists and is findable, not how
  many times it appears. Wardrobe once showed five on one 7,300px page; that was an accident of
  per-carousel rendering, not a compliance decision.
- ⚠️ **IT MUST NOT GO INSIDE `.wdr-howto`** — that block collapses once she has hearted 3+ items,
  so a disclosure living there would vanish for exactly the returning users who shop most.
- ⚠️⚠️ **A DISCLOSURE THAT CANNOT BE READ IS NOT A DISCLOSURE.** The instinct to make a legal
  notice the quietest thing on screen is **backwards**, and doubly so for an 18-to-80 audience.
  First attempt measured **2.5:1** and failed; now `#6e6e6e` at 11px, **4.6:1**. **Measure contrast
  against the REAL painted background** — a colour that reads fine on a light card vanishes on the
  dark results screen.
- ▶ **Before offering to SHRINK something to fit, measure whether shrinking can possibly close the
  gap.** Here it never could: 380px of text into a 240px carousel. **The font was never the lever;
  the words were.**

### ▶ NAVIGATION AUDIT (2026-07-29) — ✅ BUILT 2026-07-30
Eight different footer link sets, no Home button anywhere, 12+ screens exiting only via a small
grey Back. Fixed by making the logo go home everywhere and standardising one footer.
📁 *The full audit and the reasoning against a dropdown are in `CLAUDE-archive.md`.*
⚠️ **The reason it is NOT a dropdown is her mom's user test: a dropdown hides navigation behind a
tap AND a mental model — the same failure mode one level deeper.**
### ▶ CATH'S PARKED QUESTIONS (raised 2026-07-29, answered in chat, nothing built yet)
She wrote these down so they would not be lost. **Do not treat any of them as approved work** — they are
questions she wanted understood, plus one feature idea she likes. Resurface when the money path unblocks.
- **1. "Will the shopping change completely once we wire in affiliate links?"** ▶ The answer she was given, and
  the distinction is the important part, because **three separate things were being conflated**:
  **(a) affiliate TAGS** — appending her tracking id to the links that already exist. A day's work, changes
  nothing about how items are chosen, just makes the same click earn. **(b) PRODUCT-LEVEL links** — landing on
  a specific product page instead of a store search. Needs product feeds from the networks; a real build.
  **(c) the AI actually SEEING real inventory** — ⚠️ **it does not today, and she did not know that.** Right
  now the model invents a well-judged item name from its training knowledge ("Blush Strappy Block-Heel
  Sandals"), picks a store it believes carries that kind of thing, and `getStoreUrl()` runs a SEARCH for it.
  Nothing checks that the item exists, is in stock, or is in her size. **That is exactly why her homework item
  6, the quality gate, is the highest-value thing she can do** — only she can judge whether the search term was
  the right one. Approval alone does NOT fix this; product feeds are what fix it.
  - **Partial approvals degrade gracefully:** approved stores get tagged links, unapproved ones stay plain
    search links. Same experience, some earn and some do not.
  - ⚠️ **A DECISION SHE WILL FACE, flag it before it arrives:** whether to prefer an approved store when two are
    equally good. The standing rule (2026-07-27) is that commission data stays OUT of the app so picks are never
    biased by what pays best. Preferring an approved store as a TIE-BREAK is defensible; letting it outrank fit
    is not. **Her call, and it should be a deliberate one, not a drift.**
  - ▶ **THE PRIZE NOBODY HAS NAMED YET: product feeds would let the app honestly say "in your size" again.**
    That promise was removed from four places on 2026-07-27 because a store search cannot filter size. Real
    feeds carry size and stock, so the feature could come back for real. Worth remembering when she weighs
    whether feeds are worth the effort.
  - **A cheaper middle step than full feeds:** many retailers accept size/colour FILTERS in the search URL, so
    `getStoreUrl` could build a filtered search rather than a bare one. Much less work than ingesting catalogs,
    and lands her closer. Needs per-store research, same address-bar method as the URL audit.
- **2. "Can she save items she wants to buy later — a Style Star cart or faves list?"** ▶ She likes this and it
  is a genuinely good idea. **Most of the machinery already exists:** `wardrobeData` already persists hearts to
  localStorage AND Supabase, so a saved-items list is an extension, not a new system. **The gap is what gets
  saved:** the Wardrobe hearts save CATEGORIES ("White tops"), whereas she is describing saving a SPECIFIC
  suggestion — the actual card, item name + store + link. So: a save control on `_shopCard`, a new list, a
  screen to see it.
  ▶ **Why this is the strongest feature idea on the board: it connects three things already on the roadmap** —
  the long-parked **"Email me my wishlist"**, the planned **email capture on the Wardrobe page** (a high-intent
  moment), and **product images** at money-path step 7. It is also the natural reason for a woman to COME BACK,
  which is the one thing the app currently has no mechanism for.
- **3. She asked for other ideas.** ⚠️ **Deliberately given only a few, and told plainly that the honest answer
  is she does not need more ideas — she needs users.** Per her own stated growth edge (perfectionism as a
  hiding place, many directions at once), the useful move is to protect the one-lever-at-a-time discipline.
  **If she builds one more thing before testers, it should be the saved list.**

### ▶ CONTENT TO-DO (Cath, 2026-07-26 — she wants these, resurface each session)
- **📝 Add MORE items to What's Trending.** Cath explicitly wants to keep growing this list. Working pattern:
  Claude drafts candidate names + one-line blurbs in her voice (dash-free), Cath approves/cuts/rewrites — she is
  the trend authority, Claude never adds unilaterally. Remember to **re-sort seasonally** (first three feed the
  teaser). Every addition automatically relights the New pill for returning users.
- **📝 Add MORE items to the Style Star Edit** (`s-dream`, the founder-curated product list, `.dc-item`s in the
  markup). Cath wants to do this soon. NOTE the Edit's own "NEW" pill works the same way (`wbEditSig()` = the
  number of `.dc-item`s, stamped against `ss_edit_seen`), so adding items lights it up automatically too.
  When affiliate programs approve, this is also where product images + tagged links land (money-path step 7).

### ▶ RULES LEARNED / REAFFIRMED THIS SESSION (apply to all future Edit + Mall additions)
- **▶ EVERY new outbound product link gets `rel="sponsored noopener"`** (2026-07-31, affiliate-readiness
  pass). The 17 existing Edit links, the Mall cards and all AI shopping surfaces carry it; a new `.dc-item`
  added by hand must too, or `scratchpad/affq.js` fails on the anchor count/rel check.
- **▶ ALWAYS TRIM TRACKING PARAMETERS off product links.** Three reasons, the third is the money one: they go
  stale, they make links fragile, and **once affiliate links are live, extra tracking params can interfere with
  commission attribution.** What was stripped this session: Nordstrom `origin=`/`recs_*`/`breadcrumb=`/`color=`;
  Everything But Water `nav=root`, `List=Site+Search`, and a malformed empty `&=&`.
  **Canonical forms:** Nordstrom `https://www.nordstrom.com/s/<id>` · Bloomingdale's
  `/shop/product/<slug>?ID=<id>` (**the `?ID=` is REQUIRED, not tracking — do NOT strip it**) · Zappos
  `/p/<slug>/product/<id>/color/<n>` (already canonical; the short `/product/<id>` just redirects to it) ·
  **lululemon** `/p/<category>/<Name>/_/prod<id>` — strip BOTH `?color=` and `cid=` (the latter comes off their
  share button). **Confirmed working on-device by Cath 2026-07-27**, which matters because lululemon 403s every
  automated request including its own homepage, so it can never be machine-verified. · **Target**
  `/p/<slug>/-/A-<tcin>` (already canonical; note Target renders PRICE client-side and walls its own API, so the
  price always has to come from Cath).
- **▶ LIST THE REGULAR PRICE, NEVER THE SALE PRICE** (Cath asked directly about the $79/$71.10 espadrilles).
  Sales expire and the Edit is meant to be evergreen. The asymmetry is the argument: arriving to find an item
  **cheaper** than listed feels lucky; arriving to find it **more expensive** feels misled. Only one is recoverable.
- **▶ NAMING: brand first**, matching the existing entries ("L'AGENCE Dani Silk Charmeuse Blouse"). Append
  **" — Colour"** only when the link pins a specific colourway. Drop internal colour codes (Good American's
  "Indigo446" reads like a typo).
- **▶ LINK TO THE BASE PRODUCT (no colour pinned) when the note brags about colour range**, so the shopper sees
  all of them. Done for the Seafolly ("six beautiful colors") and the Felina ("get it in both nude and black").
- **▶ CLAUDE MUST NEVER PICK THE PRODUCTS.** The disclosure says "Nothing in the Style Star Edit is chosen by AI.
  Every piece is personally selected by our founder." Claude identifies GAPS and polishes NOTES; the picks are
  Cath's. Same for Mall stores. Protect this.
- **▶ RETAILER BOT BEHAVIOUR (saves re-testing):** **Bloomingdale's returns 403 to everything**, including its own
  homepage — a 403 there means nothing is wrong; verified by testing the long-live MZ Wallace link as a control.
  **Nordstrom returns 200 but serves a JS shell**, so the page loads yet the product name isn't readable
  server-side. **Zappos and Everything But Water serve real content** — those two can be fully verified (product
  name, price, even colour count). Always say plainly which details were verified and which weren't.
- **▶ VERIFICATION PATTERN for content-only edits** (no render harness needed): a Node script that (1) re-parses
  BOTH inline `<script>` blocks — all the app's JS lives in one block, so a stray character is fatal, (2) evaluates
  `trendItems`/`mallStores` directly in a VM to confirm counts and shape, (3) counts `.dc-item` blocks and checks
  stars/names/metas/links are all aligned with unique https URLs, (4) checks div-nesting balance after any
  hand-edited HTML, and (5) greps for mojibake (`Ã|â€|Â`).
- ⚠️ **GIT: `git cherry-pick` has NO `-q` flag.** Using it exits 129 *after* `git checkout -B` has already reset the
  branch, orphaning the just-made commit. Recovery: `git reflog --format="%H %gs" | grep -m1 "<subject>"` then
  cherry-pick that SHA. Nothing is lost, but check `git log` before assuming.
- ⚠️ **GIT: `--force-with-lease` fails if the remote-tracking ref is stale** (e.g. after fetching only `main`).
  Fix: `git fetch origin <branch>`, then confirm the remote branch holds only already-merged content with
  `git diff origin/<branch> origin/main --stat -- index.html` (empty = safe), then force.
- ⚠️ **GIT: two Edit items added in separate PRs WILL conflict** — every new `.dc-item` inserts at the same anchor
  (just above `<div class="dc-sign">`). Resolve by keeping BOTH, then re-verify item counts and div balance.

### ⭐⭐⭐ NEXT SESSION, AGREED WITH CATH 2026-09-06: WRITE HER BRIEF DOWN ONCE, AND TEST BOTH HALVES
▶▶ **THE JOB: go through every rule she has ever given, check that BOTH halves of the app obey each one,
write the list somewhere it can never be archived, and put a test on each.** Her words for why:
*"The confusion of one half of the app following some rules and the other half not — I do not understand
how this happened because the overall intent and goal of this whole app is very clear. It needs to match
her style with excellent searches and it needs to be user friendly."*

**⚠️ SHE ASKED WHETHER SHE NEEDS A NEW PROJECT FILE. THE ANSWER IS NO, and say so plainly if it comes up
again:** starting over would throw away her 107 picks, her store tags, her ten dimension tables and the
whole history, and would fix nothing — the file was never the problem.

**▶ THE DIAGNOSIS, in the words that finally landed with her: the app has TWO STYLISTS picking clothes.**
The AI, which has had her brief for months. And the nightly feed, added 2026-09-02, **which was never
handed the brief at all.** Nothing in this app says "when a new picker arrives, give it every rule", so
each rule had to be copied across by hand — and the ones that were missed looked exactly like working
rules until she saw them on her phone. **Four separate faults in one day, all the same shape:**
never-wear (two drifting copies) · her Tops sibling map (AI only) · the style filter (feed exempt) ·
her sweater call (feed only, and my half-fix made it MORE visible because the ceiling gave the AI more
cards). **Her intent was never unclear. It was in one head and not the other.**

**▶ THE RULES TO SWEEP, none invented — every one is hers and is written in this file or the archive:**
never-wear list · colour no's · size ranges per category · sweaters not on Tops · the sibling-row map
(`_WDR_IDEA_EXCLUDE`) · max two per retailer / all-different in a compare carousel · price spread ·
luxury routed through her retailers, never direct to the brand · store-pool eligibility (no subscription
boxes, no rentals, no fast fashion) · never invent a store's tags · never name her body or size back to
her · never ask her age · the checklist is a possibility map, never a requirement.
**▶ THE TWO HALVES to check each against:** the AI path (`_shopRules`, `_wardrobeIdeaGen`, `sendChat`
prompts) and the feed path (`curatedPicks`, `slot_match.py`, `data/slot-rules.json`).
⚠️ **A rule applied to one half is NOT applied. That is the sentence to keep.**

### 🚨 WHAT THE FEED DOES AND DOES NOT POWER — HER DECISION, NOT A LIMITATION
▶▶ **The nightly feed fills the 100 rows of the Wardrobe checklist ONLY. It is called from exactly one
place in the app.** The stylist chat, Shop your Style and Complete the Look do NOT consult it: there the
AI names a good piece, picks a store and opens that store's SEARCH page — no photo, no stock check.
✅ **THIS IS DELIBERATE AND IT IS CATH'S OWN CALL:** test the 6 new product feeds on the wardrobe list
first, with her eye on a real phone, before letting them reach the other shopping surfaces.
⚠️ **SO "more affiliate approvals" DOES NOT by itself improve chat or Shop your Style.** Those surfaces
have to be wired to the feed as a separate piece of work, and that work is hers to green-light.
🚨 **RESTORED 2026-09-06 AFTER I ARCHIVED IT AND THEN RE-DISCOVERED IT FROM THE CODE, and told her she
probably did not know it — her own decision, handed back to her as news.** It was in this file at the
start of that session; I moved it to the archive a few hours before. ▶ **A DECISION ABOUT SCOPE — what
we chose NOT to do yet, and why — is an open thread, not a finished build. It never archives.**

### 💰💰 AFFILIATE STATUS — LIVE, AND IT NEVER GOES TO THE ARCHIVE (restored 2026-09-06)
🚨 **WHY THIS SECTION EXISTS: on 2026-09-06 Cath said she had been rejected by Bloomingdale's, Nordstrom and
Shopbop, and I did not know. Measured immediately: the archive held 234 mentions of her affiliate networks;
`CLAUDE.md` held 4, and NOT ONE named a rejection.** The history was recorded properly and then archived —
but the archive is not loaded at session start, so from inside a session it may as well not exist.
▶▶ **THIS IS LIVE OPERATIONAL STATUS, WHICH IS AN OPEN THREAD, WHICH BY THIS FILE'S OWN RULE IS NEVER
ARCHIVED. Keep it here and keep it current.** Her words: *"all of that is important to overall strategy."*

🚨🚨 **DATABASE INCIDENT, FOUND AND FIXED 2026-09-12 (fourth session) — LIVE OPERATIONAL STATUS, NEVER
ARCHIVES.** The `SUPABASE_KEY` Netlify was using went stale (Supabase rejecting it with a 401), so **no
save reached the database for an unknown period, for most likely every user, not just her.** Found via a
live diagnostic on the wishlist share endpoint, fixed by her: got the current `service_role` secret from
Supabase (Project Settings → API → the legacy keys tab) and updated it in Netlify, then redeployed.
✅ **RE-VERIFIED LIVE, FIXED:** both the save endpoint and real share-link creation now succeed end to
end. ⚠️ **STILL OPEN AND WORTH DOING IF SHE WANTS TO KNOW: no way from here to tell how long it was
broken, or whether any real woman's save was silently lost during the window** (her own testing/local use
kept working regardless, since everything lives on-device first) — Supabase support could tell her their
API error history if she asks. **MailerLite signups were unaffected** (that call runs independently of
the Supabase save), so her email list itself is not missing anyone.
▶ **The likely trigger, not confirmed:** Supabase silently rotating the underlying JWT signing secret,
which invalidates old legacy `anon`/`service_role` keys without warning. If `SUPABASE_KEY` ever goes
stale again with no code change on this side, check Supabase's own API-keys page FIRST, not just whether
the project is paused. Full story of the hunt is in this session's "WHERE WE LEFT OFF" above (moves to
`CLAUDE-archive.md` next session, but the incident line here does not).

🚨🚨 **A SECOND, SEPARATE INCIDENT, FOUND AND FIXED 2026-09-12 (sixth/seventh sessions) — LIVE
OPERATIONAL STATUS, NEVER ARCHIVES: HER OWN PHONE'S SAVE TOKEN HAD BEEN POINTING AT THE WRONG ACCOUNT
FOR MONTHS.**
▶ **WHAT SHE SAW:** she texted herself her own wishlist share link and it opened to one item she never
saved ("Belted Midi Dress," Bloomingdales) plus a note she never wrote ("Notes test does this work?"),
instead of her real, many-item wishlist.
✅ **CONFIRMED LIVE, NOT GUESSED:** her real email's Supabase row (`cath.ellspermann@icloud.com`) was
read directly (safely — the existing "Find my results" email-code exchange, never a raw database
query) and had **NO `wardrobe` field at all, generic placeholder quiz answers (`[6,6,6,...]`), a
generic un-personalized portrait, and `updatedAt: 2026-07-17`.** ▶▶ **HER REAL WISHLIST, HER REAL
SLIDER ANSWERS AND HER REAL PORTRAIT HAD NEVER REACHED THE SERVER, SINCE JULY 17 — EVERYTHING SHE HAD
DONE SINCE THEN HAD LIVED ONLY ON HER PHONE.** The "Belted Midi Dress" content was almost certainly a
*different* account entirely (a leftover from testing the sharelink feature on 2026-08-21) that her
phone's save token had been silently authenticating as, this whole time.
✅✅ **FIXED AND CONFIRMED WORKING, 2026-09-12 (seventh session).** She used an in-app "Reconnect my
saved account" control (built specifically because she opens Style Star from a home-screen icon, a
storage container separate from Safari, so a link tapped in Messages could never have reached her real
data) — pasted a fresh save token obtained via the safe email-code exchange, which pushed her phone's
own already-correct local data (wardrobe, wishlist, prefs, real quiz answers) up to her real account,
never reading anything back from the server. **She confirmed "Get my link" now shows her real
wishlist.** Both temporary recovery mechanisms built for this (`?resync=` in the boot sequence, the
"Reconnect my saved account" control) were removed from `index.html` once confirmed working — neither
was ever meant to stay in the shared app permanently.
▶ **HER OWN FOLLOW-UP QUESTION, AND IT WAS THE RIGHT ONE TO ASK: *"will this be broken for all our
other users too?"*** ▶▶ **ANSWERED PLAINLY: NO.** The mismatch could only happen because a save token
got planted pointing at a different account, and the only time that has ever occurred is live testing
on Cath's own device while building the sharelink feature — never on any other real woman's device. A
normal signup mints a token tied to her own email on day one and nothing in ordinary use ever swaps it.
**So this specific incident could not have reached anyone but her.**
✅ **WHAT DID ship for every user, and stays permanently:** the cached wishlist share link
(`ss_sharelink`) used to be trusted forever with no check that it still matched the account currently
signed in on that device — now tagged with the email it was minted for and cleared the moment that
stops matching (`scratchpad/sharelink-drift.mjs`, 6/6). This is a genuine safety net for every account
going forward, whatever future cause a similar drift might have.
▶ **NOT BUILT, AND JUDGED NOT WORTH IT:** a general safety net for `?r=`'s pull-and-overwrite behavior,
in case a save-token drift ever recurs on a different account for a different reason. Downgraded from
an open task to a "worth remembering" line, since the incident is now confirmed unique to one
dev-testing history and fully closed — see "WHAT IS OPEN FOR CLAUDE" for where that note lives.

👥👥 **SHE HAS SHARED THE APP — 2026-09-09, HER WORDS: *"I have already asked many friends and put it out
on Instagram."*** 🚨 **LIVE OPERATIONAL STATUS, WHICH BY THIS FILE'S OWN RULE NEVER ARCHIVES.** ▶ **It is
the first time Style Star has been put in front of anyone but her.**
✅ **CLOSED, 2026-09-11 (second session): what came back has already been discussed with her, in
detail — do not ask her again.** ⚠️ **The content of that feedback isn't written down anywhere in this
file, because the conversation that covered it happened outside a session that saved its notes here —
worth asking her whether it's worth capturing, so it isn't lost the way chat-only context always is.**
More feedback is an ONGOING thing now, not a single pending question. ⚠️ **No analytics have ever been
read** — `track()` exists and has never been looked at. 🚨🚨 **CORRECTED 2026-09-28: THIS IS NOT A BUILD, IT IS A LOGIN. PLAUSIBLE ANALYTICS IS INSTALLED AND
LIVE IN THE APP** (`plausible.io`, in `index.html`'s head — found when a render harness tried to load
it). ▶▶ **The data has been collecting all along in a hosted dashboard she can open.** Ask whether she
can get into that account, then read the numbers with her — it answers "did anyone use it" and "is
there enough traffic for the Amazon clock" with no code written. 

🎉🎉 **FIRST REAL, NON-CATH TRAFFIC CONFIRMED — 2026-09-13, LIVE OPERATIONAL STATUS, NEVER ARCHIVES.**
Her own Amazon Associates dashboard, the day after approval, showed **6 clicks and 2 ordered items — her
words, *"and it wasn't me."*** ▶▶ **THAT WAS THE FIRST DIRECT EVIDENCE ANYONE BUT HER HAD EVER USED STYLE
STAR TO SHOP.** Not a hypothetical, not a guess from analytics nobody had read — a real stranger clicked an
Amazon Finds link and bought something.
📈📈 **HER DASHBOARD, EVERY READING SHE HAS SENT — one row per real screenshot, nothing estimated.**
🚨 **COMPACTED 2026-09-29 FROM SEVEN SUCCESSIVE PROSE ENTRIES; the originals are in `CLAUDE-archive.md`
under "ARCHIVED 2026-09-29 — THE AMAZON DASHBOARD SNAPSHOT RUN, VERBATIM".** ⚠️ **EVERY FIGURE IS KEPT —
only the repeated prose around them was cut. This is her business record and she is invested in watching
it grow: ADD A ROW, never replace the table.**
| date | earnings | shipped | ordered | clicks | conversion |
|---|---|---|---|---|---|
| Sep 13 | — | — | 2 | 6 | — |
| Sep 14 | — | — | 4 | — | — |
| Sep 15 | — | 2 | 5 | — | — |
| Sep 18 | — | 4 | 6 | — | — |
| Sep 21 | **$3.40** | 4 | 13 | 175 | **7.43%** |
| Sep 22 | **$4.47** | 6 | 14 | 228 | 6.14% |
| Sep 28 | **$6.89** | 10 | 25 | 338 | **7.40%** |
| Sep 30 | **$8.18** | 11 | 28 | 347 | **8.07%** |
| Oct 31 *(October only)* | **$8.81** | 5 | 17 | 207 | **8.21%** |
🚨 **2026-10-31: AMAZON PHOTO ACCESS LAPSED.** `amazon-images` and `amazon-search` both get **403** from the Creators
API (eligibility: under 10 shipped in the trailing 30 days — October shows 5). She saw every /finds photo gone. The app
degrades as designed (tan square + gold star on /finds, Amazon cards drop out of finder rows, links still earn). **No code
change needed; access returns on its own once shipped sales are back at 10+.** Re-check with a Referer header:
`curl -H "Referer: https://stylestar.app/" .../amazon-images?asins=B07RBV936R` → `why:"upstream"` while lapsed.
⚠️ **"ORDERED" IS NOT A SALE YET.** An ordered item stays PENDING until it ships AND clears its return
window — that is when Amazon confirms it as a qualifying sale, counts it toward the 3-sales/180-day clock
and pays. **No figure in this table is certified; every one is her dashboard's own live reading.**
⭐⭐ **THE NUMBER THAT MATTERS MOST IS THE CONVERSION, AND IT IS GENUINELY STRONG: typical e-commerce runs
2-4% and she sits at 6-7.4%.** ▶▶ **SO THE BOTTLENECK IS TRAFFIC, NOT THE SHOPPING EXPERIENCE — of the
women who do click through, an unusually high share buy. The app is doing its job on the clicks it gets.**
⚠️ **"ITEMS SHIPPED THIS MONTH" IS A PROXY FOR "QUALIFYING SALES IN A TRAILING 30 DAYS", NOT A MATCH.**
The dashboard box is headed *"This Month"* while the chart above it says *"Last 30 days"*, and neither is
guaranteed to be the rolling window Amazon's own eligibility check uses. **Crossing 10 on this screen is a
strong sign, never a certified pass.**
⚠️ **CLEARING "CONDITIONAL" STATUS AND GETTING CATALOGUE API ACCESS ARE TWO SEPARATE GATES — DO NOT
CONFLATE THEM.** Conditional status changes NOTHING about what the app can build: Associate links, tagging
and earning are fully live regardless. ▶ **Conditional lives under Account Settings, not the dashboard home,
so it has never been visible in any screenshot she has sent — ask her to check that specific field rather
than inferring it.**
✅✅ **THE CREATORS API APP EXISTS AND ITS CREDENTIAL IS ACTIVE — 2026-09-22.** App **"Catherine-StyleStar"**
(`Applicationid: stylestar01-20.catherine-stylestar`), one credential generated and downloaded as CSV.
⚠️ **A stray click landed on "Create App" (which starts a SECOND app) instead of "Add new credential" —
caught before it duplicated; she cancelled and used the right button.** ⚠️ **HER SECRET KEY WAS VISIBLE IN A
SCREENSHOT SHE SENT** — flagged to her gently, not urgent; Amazon supports a second credential per app for
rotation if she ever wants a clean one.
🚨🚨 **THE REAL ELIGIBILITY TEST WAS RUN LIVE, 2026-09-28 — A REAL RESULT, NOT A GUESS: `AssociateNotEligible`.**
She shared her real Access Key ID / Secret Access Key in-session; a one-time script got a real OAuth token
(200 — which confirms the credential itself is valid) and then called the real catalogue endpoint with her
real `partnerTag` (`stylestar01-20`). The corrected call, with valid parameters, returned a clean **403
`AssociateNotEligible`: "Your account does not currently meet the eligibility requirements."**
⚠️⚠️ **AND THE MISTAKE INSIDE THAT TEST, KEPT BECAUSE IT GENERALISES: the FIRST attempt's 400 (a `resources`
enum typo on Claude's side, `ItemInfo.Title` vs the real `itemInfo.title`) WAS WRONGLY READ AS GOOD NEWS AND
HAD TO BE CORRECTED TO HER.** ▶ **Validation happens BEFORE the eligibility check, so a 400 proves nothing
about eligibility.** **A malformed request cannot answer the question it was sent to ask.**
▶▶ **`AssociateNotEligible` IS CONSISTENT WITH "NOT YET REVIEWED", NOT NECESSARILY "NO"** — the Creators API
FAQ allows up to 48 hours after crossing the bar, and she hit 10 shipped items the same day the test ran.
**The credential was used for that one live test only, was never written to the repo or committed, and is
not stored anywhere by any session. A retest needs her keys again.**
▶ **THE TECHNICAL DETAIL, KEPT SO IT NEVER HAS TO BE RE-DERIVED: the Creators API uses OAuth2
client_credentials (Login with Amazon), NOT the old PA-API's AWS SigV4 signing.** Token endpoint
`https://api.amazon.com/auth/o2/token` (v3.1 = US/CA/MX/BR), body
`{grant_type,client_id,client_secret,scope:"creatorsapi::default"}`, token valid 3600s. Catalog calls go to
`https://creatorsapi.amazon/catalog/v1/getItems` (also `searchItems`, `getVariations`, `getBrowseNodes`) with
`Authorization: Bearer <token>`, `x-marketplace: www.amazon.com`, and a body carrying
`itemIds`/`itemIdType`/`marketplace`/`partnerTag`/`resources` (a large closed enum, **camelCase** — e.g.
`itemInfo.title`, `images.primary.medium`, `offersV2.listings.price` — not the old PascalCase PA-API names).
⚠️ **The old AWS Access Key/Secret Key PA-API credentials will NOT work here at all — a genuinely different
auth system, not just a new key.**

📊📊 **PLAUSIBLE ANALYTICS — SHE GETS THE MONTHLY EMAIL REPORT; FIRST ONE READ 2026-11-01. ADD A ROW, NEVER REPLACE.**
| month | visitors | pageviews | bounce | top referrers | quiz started → completed | product clicks | outbound clicks |
|---|---|---|---|---|---|---|---|
| Oct 2026 | 246 (+23%) | 697 (+10%) | 29% | ChatGPT 103 · Instagram 14 · Google 13 · DuckDuckGo 6 · Bing 4 | 128 → 121 (95%) | 43 | 43 |
Top pages Oct: / 235 · /results 136 · /finds 41 · /edit 34 · /wardrobe 9. ▶ **CHATGPT IS HER BIGGEST SOURCE (42% of visitors)**
— not yet known whether that is real discovery or her own/friends' ChatGPT use; her dashboard's Sources → ChatGPT shows
landing pages. ▶ **Amazon logged 207 clicks in October vs 43 visitors clicking out of the app** — most Amazon traffic
likely comes from her Storefront/Instagram, not the app (goal counts are per visitor, so not exact). Visitors include her own.

💵💵 **EARNINGS TO DATE, HER FIGURE 2026-09-08: $27 IN THE RAKUTEN DASHBOARD. EVERYTHING ELSE HAS BEEN
AN EXPENSE.** ▶ **Recorded because it is live operational status and because it is the honest baseline
that makes any future number mean something.** ⚠️ **It is also the whole argument in one line: the app
works, the feed works, the finder works — and $27 is what no users looks like.** **Not a failure, a
measurement.** ▶ **And the expenses are the tax-relevant half this year — see the accountant item.**

**✅ RAKUTEN — publisher APPROVED, SID 4740535.** This is the whole live feed today, **8 stores**:
**Mytheresa · FARM Rio (MID 44912) · Diane von Furstenberg (53590) · Vilebrequin (43322) · Olivela ·
Marissa Collections · Fleur du Mal · COUTR (54152).** ⚠️ **Every one is `$$$`/`$$$$` — that is the
affordability problem at its source, and no amount of code fixes it.**
⭐ **COUTR — APPROVED 2026-09-08, HER 8TH MERCHANT, WIRED THE SAME MORNING.** A designer marketplace
(Balenciaga, Bottega, Burberry, Celine, Fendi, Ganni, Golden Goose, Jacquemus, Prada, Saint Laurent).
Women's prices measured on their own pages: **$30 to $2,719, median $479.**
▶ **THREE THINGS ABOUT IT WORTH KEEPING:**
**(a) IT IS NOT RESALE, AND THAT WAS CHECKED RATHER THAN ASSUMED.** The word "marketplace" would have
disqualified it under her scoring brief, so it was verified first: their own page says *"Every item on
COUTR is brand new and 100% authentic, sourced directly from trusted vendors"* — new stock from designer
boutiques, one checkout. It passes her real rule (browse and **BUY AND KEEP** a specific item), and it is
none of her three exclusions. **Pinned by a test so nobody "tidies" it onto the resale list on the
strength of the word.**
**(b) ITS SEARCH URL IS GENUINELY VERIFIED FROM THE SANDBOX, WHICH ALMOST NEVER HAPPENS.**
`https://www.coutr.com/search?q=` returns 35 products for *silk blouse* and **ZERO for a gibberish
term** — the control that **Olivela and Mytheresa both FAIL**, which is why those two are still marked
unverified. **She was not asked for her address bar on this one.**
**(c) IT SELLS MENSWEAR, KIDSWEAR AND FRAGRANCE, so it carries `w:1`, and that was MEASURED:** a plain
search for *sweater* returned 36 products of which **10 were men's**; *womens sweater* returned 36 with
**ZERO**. Same fault she caught live in her Banana Republic results on 2026-08-08.
⚠️ **AND THE HONEST HALF, SAID PLAINLY: IT DOES NOT FIX THE PRICES.** Median $479 sits right alongside
the existing `$$$$` feed. **It is an eighth luxury store, not a mid-market one.** It earns, it unlocks
photography for anything she picks from it, and it is a genuine addition to the luxury-routing list
(it stocks Celine, Saint Laurent and Bottega, the exact houses that rule was written for) — **but the
answer to affordability is still users.**

🆕 **RAKUTEN → IMPACT.COM MIGRATION — LINKED 2026-09-15, LIVE OPERATIONAL STATUS, NEVER ARCHIVES.**
Rakuten Advertising is folding its publisher business into impact.com. She got Rakuten's own migration
email for SID 4740535 and worried about which login to use, since Impact already remembered her
`partners@stylestar` address from her August application. ▶ **SHE WAS TOLD TO USE THE SAME ACCOUNT,
NOT CREATE A SECOND ONE** — duplicate publisher accounts are a real risk with affiliate networks, a
past decline is not, and this Rakuten-driven linking is a different process from a general network
application even inside the same account. **SHE DID, AND IT WORKED: confirmed by screenshot, the
linked account reads "Style Star by Catherine, LLC, 7645411"** — her real LLC name, so this is
genuinely her account, not a stray one.
⚠️ **THIS IS A LINK, NOT AN INSTANT TRANSFER.** Impact's own confirmation screen: *"As Brands join
impact, partnerships related to your Rakuten Advertising SID 4740535 will **appear** in your Style
Star by Catherine, LLC, 7645411 account."* Future tense, conditional — matches Rakuten's own email
("as each advertiser migrates from Rakuten Advertising to impact.com, you'll already be set up in
their program with your commission rate intact"). **Her 8 current Rakuten advertisers do NOT all show
up in Impact today.** Each one migrates to Impact on its OWN schedule; until it does, it keeps paying
her through Rakuten exactly as now. ⚠️ **NOTHING TO DO RIGHT NOW** — just watch this Impact account
over time for advertisers appearing in it.
🚚 **FIRST BRAND MOVED: MARISSA COLLECTIONS, 2026-10-06** — impact.com email *"Your partnership with Marissa
Collections has launched on impact.com"* (to her Style Star Partners inbox, as expected). ▶ **What it means,
checked not assumed:** (a) **her app links keep earning** — impact.com honours Rakuten tracking links for
linked accounts (*"continues to support Rakuten Advertising tracking links for a while"*, no end date given;
other reports say at least two years). No code change needed now. (b) 🚨 **HERS TO DO: add PAYMENT AND TAX
details in impact.com** — *"you'll need to add them before we can issue any payments."* Banking does NOT copy
over. Do it from the Impact dashboard directly, never via an email link. (c) ⚠️ **THE NIGHTLY PRODUCT FEED IS
THE UNKNOWN** — Impact's FAQ says nothing about Rakuten's FTP catalogs. Marissa still came through on
2026-10-06 (8,667 pieces). If it stops, `rakuten-ingest.py` FAILS the job (GitHub emails her) and the
sweep's 60% brake keeps her pieces in place, so nothing is wiped — but they would slowly go stale. ▶ **If that
night comes, the fix is an Impact catalog feed for that brand, a real build — ask Impact support how
migrated brands' catalogs are delivered.** ✅ **Partly answered 2026-10-06 from Impact's own help pages:** partners can download a brand's catalog in the dashboard, by **FTP** (credentials emailed on request, needs Technical Settings permission) or by **API**, in the brand's own format or a standard "Impact format". ▶ **So the fallback would be a second source added to the existing FTP ingest, not a rewrite.** Not needed until a feed actually stops. Each of her other 7 Rakuten brands will move on its own date. ✅ **2026-10-06: she added her bank account in Impact (Menu → Settings → Finance → Bank Account). TAX FORM RULE, HERS AND CONSISTENT ACROSS EVERY NETWORK: the LLC is a single-member DISREGARDED entity, so W-9s go down the INDIVIDUAL path with her SSN, her legal name, and Style Star by Catherine, LLC as the business/DBA name — never the LLC's EIN. Her words: *"on the other sites we used my SSN not EIN because I am an LLC and it is only me."* Never ask for or record the numbers themselves.** ✅✅ **W-9 SIGNED IN IMPACT, 2026-10-06 — payment AND tax are both done, so Impact can pay her.** ⚠️ Her first preview came out with line 2 blank and no 3a box ticked (the Confirm had not saved); she went back, re-entered it, and the signed form carries both. **If another network's W-9 is ever filled in, check the PREVIEW for line 2 and the 3a box before signing.** 🛍️ **SAME DAY SHE BROWSED IMPACT'S BRAND MARKETPLACE (Discover → Brands): MOST WOMEN'S BRANDS SHOW "NOT ELIGIBLE YET", and the open ones accept 2-9% (J.McLaughlin 2%/3% commission; Boden only as a "Creator" per-post influencer program, 9%). She parked it, her call — revisit when traffic grows; do not push it.** ▶ When she returns: skip "Creator"/per-post listings and "Social Influencer"-only models; look for "Online Sale X%"; choose on FIT, not acceptance %, since low single digits are normal there.
▶ **AND IT IS SEPARATE FROM HER 2026-08-20 IMPACT NETWORK DECLINE (traffic).** The link went through
clean, no warning, no rejection — supporting the read given her at the time: a general publisher
application and a Rakuten-relationship migration are different gates even inside one account. This
does not reopen or need to overcome that August decline.

👠 **PEDRO APPROVED ON RAKUTEN, 2026-10-15 — HER 9TH RAKUTEN MERCHANT, WIRED AND LIVE THE SAME DAY.** Email verified
genuine (its link carries her own publisher id `jZNkkinrr1k`). MID **43892**, read off the approval link's own redirect
(`ranMID=43892`). All five edits done: `STORES` · `_AFF_MID` (`pedroshoes.com`) · `MID_TO_STORE` · `BUILD_MIDS` · regenerated
`store-domains.js` (134). Search url `pedroshoes.com/us/search?q=` VERIFIED (real term → products, gibberish → 0); `w:1`
because its search mixes menswear. ⭐ **ITS WOMEN'S PRICES MEASURED ~$90-$135 — THE FIRST `$$` STORE THAT EARNS.** Shoes and
bags only, so it eases the shoe/bag price skew, not dresses or tops. ⚠️ **ITS TIER, ARCHETYPE AND TEN SCORES ARE A
`store-draft.js` DRAFT (neighbours Sam Edelman, Cuyana, Everlane, Coach) — HERS TO CORRECT.** ⚠️ Whether Rakuten actually
delivers a Pedro product FEED is unknown until the nightly ingest runs; if it does not, the links still earn.
🚨 **ANSWERED THE SAME NIGHT: NO PEDRO FILE YET** (FTP `550 NoSuchKey`), so the 2026-10-15 ingest failed and GitHub
emailed her; the other 8 stores ingested fine. Fixed: `PENDING_MIDS` in `scripts/rakuten_feed.py` makes a MISSING file for a
brand-new approval a logged "not published yet", never a failure; any other error still fails. Tried nightly, so it ingests
itself the day Rakuten publishes it. ✅ **PUBLISHED 2026-10-16: 1,162 lines, 633 women's pieces; 43892 taken back out of `PENDING_MIDS` (empty is normal).**

🚨 **FLEUR DU MAL ENDED THE RAKUTEN PARTNERSHIP, FOUND 2026-10-31 — RETIRED THE SAME DAY, HER CALL.** Its nightly file
vanished (`550 NoSuchKey`) and her dashboard no longer lists it; she tested the Edit link herself and it did not work:
*"let's go ahead and delete all the fleur... I don't want our users to click on broken links."* ✅ **Removed everywhere:**
Edit card (Edit now **19**), `WEEK_STARS` entry + Star turn, Mall card, `STORES`, `_AFF_MID`, the `fleurdumal` alias (a
dangling alias is a crash risk), `docs/current-stores.txt`, `store-domains.js` (**133**). ▶ **`RETIRED_MIDS` in
`scripts/rakuten_feed.py`** (new): not fetched, and every write run deletes its leftover `products`/`product_sizes` rows
(idempotent). **To re-approve: move 50739 back into `MID_TO_STORE`/`BUILD_MIDS` and redo the five merchant edits.**
⭐ **SAME DAY, HER CALL: the Simkhai Stella sandal (Olivela) is OUT of Star of the Week** — the Olivela "update our app"
modal from the home-screen icon (known, see Hosting). It **stays on the Edit**. ✅ **Then ALL Olivela out of the Star, her call: *"take the Olivela out of Star of the week but keep in the edit"*** —
the Devon tote and Zoe Lev too. ⚠️ **No Olivela piece may go back into `WEEK_STAR_PHOTO_ORDER` without her say.**
▶ **STAR SCHEDULE NOW (13, measured with `_weekStar`):** Nov 1 Gucci GG mini bag · Nov 8 Stella McCartney Falabella ·
Nov 15 Pashmina · Nov 22 VLOGO belt · Nov 29 Isabella Celini bracelet · Dec 6 Saint Laurent SL M136 · Dec 13 Vilebrequin ·
Dec 20 Crosbie · Dec 27 Rockstud pouch · Jan 3 Pointed Toe boots · Jan 10 Open Heart · Jan 17 Valentino Square sunglasses ·
Jan 24 DVF Jeanne, then repeats.
📧 **MYTHERESA EMAIL, 2026-10-15 — INFORMATIONAL, NOTHING TO DO.** Their affiliate team explained where to see the
order flags behind their commission tiers (Rakuten → Reports → Individual Item Report → add *Customer Status*
(New/Existing) and *Customer Segment* (topcustomer/assisted)). ▶ **Meaning: Mytheresa pays differently for a first-time
buyer vs an existing or VIP customer, and prizes new customers.** No link, payment or account change asked, so no
scam check needed. Worth a look only once Mytheresa orders actually appear.

**❌ THE REJECTIONS, AND THE ONE THING THEY ALL HAVE IN COMMON:**
| Who | When | Level | Reason |
|---|---|---|---|
| **Impact** | 2026-08-20 | **NETWORK** | **Traffic** (confirmed by their support 08-21; they invite reapplication) |
| **Bloomingdale's** | 2026-08-21 | one advertiser | **Traffic**, by elimination |
| **Shopbop** | — | one advertiser | one advertiser, reapplyable, predicted |
▶▶ **ALL THREE WERE TRAFFIC. NOT the app, NOT the policy pages, NOT the build.** For Bloomingdale's, three
of the four possible reasons were **ruled out by measurement the same hour**: the site returns 200 to any
user agent, apex and www 301 correctly, `/privacy` `/terms` `/faq` all 200, and — the one that actually
mattered for a single-page app — **the page renders fully readable WITH JAVASCRIPT OFF** (`scratchpad/nojs.mjs`
re-runs it; `scratchpad/reviewer-jsoff.png` is the proof).
⚠️ **DO NOT WEIGH THE IMPACT DECLINE LIKE THE OTHER TWO. It is NETWORK level and it gates NORDSTROM (6 of her
22 Edit items) AND PRODUCT PHOTOS.** The other two are single advertisers and cost her nothing to reapply.
▶ **Contacting a declining advertiser now is LOW VALUE — if the reason is traffic there is nothing to say
yet. Reapply from a stronger position; it costs nothing.**
⭐⭐ **THE STRATEGIC CONSEQUENCE, and it is the honest answer whenever she asks what unlocks the app: the
thing standing between Style Star and a mid-market feed is USERS, not code and not craft.** That is also
the strongest argument this file has for her own stated growth edge — *more solo polish < 10 real users*.
**Say it plainly when the affordability question comes round again; it is the same answer.**

**▶ THE ORDER TO APPLY, unchanged and still right:**
1. **AWIN** — 🚨 **CHECKED BY HER 2026-09-15: Under Armour DECLINED, Jackie Mack Designs and TERI JON
   still PENDING.** No reason given by AWIN. ▶ **She's applying to more stores on AWIN now** — see the
   candidate list handed to her the same session.
   ⚠️ Small **REFUNDABLE** deposit to apply (their spam filter, refunded against the first commission) —
   **verify the amount on the day.**
   🚨🚨 **CORRECTED 2026-09-08, BY CATH, AND THE OLD CLAIM HERE WAS WRONG.** This file used to say
   *"Under Armour is the nearest thing to a mid-market approval on the board, which is why this file
   keeps naming it"* — which quietly turned into "Under Armour would fix the prices." **Her words:
   *"That is only sporty workout clothes. It won't change much at all."*** ▶▶ **MEASURED against her own
   100 checklist rows, and she is right: Under Armour could serve about 13 of them** — the 11 activewear
   rows (`ac1` legging · `ac2` jogger · `ac3` training short · `ac4` sports bra · `ac5`-`ac7` training
   tops · `ac8` track jacket · `ac11` athletic set · `ac12` skort · `ac13` socks), plus `sh10` running
   shoe and `bg6` gym bag. **It touches NONE of the 75 rows where the luxury skew actually hurts:** 8
   tops · 8 dresses · 10 bottoms · 10 jackets/coats · 15 other shoes · 12 other bags · 12 jewellery and
   accessories. **It is performance kit, not clothes a woman gets dressed in.**
   ⚠️ **AND NEITHER DO THE OTHER TWO PENDING ONES: Jackie Mack Designs is jewellery, TERI JON is
   occasion/eveningwear.** So **none of the three pending AWIN applications changes the price problem.**
   ▶ **WHAT ACTUALLY FIXES IT IS A MID-MARKET GENERALIST** — a department store, or a broad brand
   carrying tops, dresses, bottoms, jackets, shoes AND bags across price bands. **That is exactly what
   Bloomingdale's and Nordstrom were, and both declined her for TRAFFIC.**
   ⚠️ **SO THE ANSWER IS STILL USERS, NOT AN APPLICATION** — which is the uncomfortable one, and the
   honest one. Say it plainly instead of naming a brand that sounds like progress.
   ▶ **THE LESSON FOR THIS FILE: "the only mid-market thing pending" is NOT the same claim as "the thing
   that fixes affordability", and it silently became one.** She caught it; the numbers agreed with her.
2. ✅✅ **CJ** — account ACTIVE, first advertiser APPROVED (Cashmere Boutique, 2026-09-13, added to
   `STORES`) AND NOW EARNING (2026-09-13, same session — see "THE MALL NOW HAS ALL EIGHT..."). ⏳
   Pending: Belk, Macy's, TJ Maxx, Marshalls, Talbots, Lands' End and others — check back; each just
   needs its own real CJ link pasted the same way the moment it approves.
3. **NORDSTROM CREATORS** (`nordstromcreators.com`, Impact's creator product) — **door 2 for Nordstrom**,
   when her follower count is not the weakest thing she brings.
4. **AMAZON — SHE ASKED TO APPLY 2026-09-10, AND THE FACTS WERE RE-CHECKED LIVE RATHER THAN RECALLED.**
   ✅✅ **APPROVED (CONDITIONAL) — 2026-09-12. The 180-day clock for 3 qualifying sales is now RUNNING.**
   `_AMZ_TAG` is set and every Amazon link in the app tags itself — see "AMAZON — WHAT CAN AND CANNOT BE
   DONE FROM HERE" in the Standing Reference for the full detail (disclosure locations, what's still
   NOT wired). ⚠️ **"Conditional" means bound by the Operating Agreement, her own words — watch for
   that status to change.** *The original entry below is kept for the reasoning that's still true: why
   the catalogue couldn't come first, and why the Finds page never needed it.*
   ***"I want to go ahead and apply and start using their catalog."***
   🚨🚨 **THE CATALOGUE CANNOT COME FIRST, AND THIS IS THE PART THAT CHANGES HER PLAN: Amazon's Product
   Advertising API (the catalogue) IS GATED BEHIND SALES SHE HAS NOT MADE YET.** ▶ **Access needs the
   3 qualifying sales first — the catalogue is the REWARD for selling, never the tool to sell with.**
   ⚠️ **AND KEEPING IT IS HARDER THAN GETTING IT: reported at 10 qualifying sales in a TRAILING 30 DAYS
   in 2026, with keys revoked after 30 days without 3.** ⚠️ **THAT 10-SALE FIGURE IS REPORTED, NOT
   CONFIRMED BY AMAZON HERE — say so, and re-read the terms on the day she applies; programme rules
   change and this file has been burned by a stale number before.**
   🚨 **THE 180-DAY CLOCK IS REAL AND STARTS AT APPROVAL, NOT AT LAUNCH.** 3 qualifying sales within
   180 days or the account closes. **Applying while the app has no measured users spends the window.**
   ✅✅ **BUT — AND THIS IS WHY HER IDEA STILL WORKS — AN AMAZON FINDS PAGE NEEDS NEITHER.** ▶▶ **Plain
   hand-picked Associates links work from day one with no API and no sales.** **The catalogue was never
   what her page needed; her own curation is, and her disclosure REQUIRES that every piece be personally
   selected by the founder anyway.** ⚠️ **So the only real question is TIMING THE CLOCK, not whether to
   build the page.**
   ▶▶ **WHAT DECIDES IT, AND IT IS ALREADY ON HER BOARD AS AN UNSTARTED JOB: READ HER ANALYTICS.**
   🚨🚨 **CORRECTED 2026-09-28: THIS IS NOT A BUILD, IT IS A LOGIN. PLAUSIBLE ANALYTICS IS INSTALLED AND
LIVE IN THE APP** (`plausible.io`, in `index.html`'s head — found when a render harness tried to load
it). ▶▶ **The data has been collecting all along in a hosted dashboard she can open.** Ask whether she
can get into that account, then read the numbers with her — it answers "did anyone use it" and "is
there enough traffic for the Amazon clock" with no code written. `track()` exists and nobody has ever looked. **3 sales in 180 days is a traffic question, and this
   project has never once measured its own traffic.** ⭐ **That makes "read the analytics" the thing
   that answers "should I start the Amazon clock" — a small, unblocked, Claude-side job that turns a
   guess into a decision.** ▶ **SHE WAS TOLD THE RISK ONCE, PLAINLY. IF SHE STILL WANTS TO APPLY, THAT
   IS HER CALL AND IT GETS BUILT — do not re-litigate it a second time.**
🚨 **STANDING CORRECTION — SHAREASALE NO LONGER EXISTS.** Awin bought it and closed it at the end of 2025.
**The live list is: Rakuten Advertising · Awin · Impact · CJ.** Any older entry naming ShareASale is stale.

### ▶ REMINDER FOR WHEN AFFILIATE APPROVALS LAND (Cath asked 2026-07-27 to be reminded — surface at money-path step 7)
Cath's own words: *"when it comes time for us to get approved for affiliate links please remind me to think about
adding more swim stores to the mall and also figure out how to make the most of our links and provide broad ranges etc."*
So, at that moment, walk her through:
1. **Add more swim stores to the Mall** and split out a proper dedicated swim section (see the 2-column-grid note above).
2. **Get the most out of every link** — deep-link to actual PRODUCTS rather than store search URLs (the whole app
   still uses `getStoreUrl()` search links, which convert far worse than product links), and audit every outbound
   link so each carries her tag: Mall stores, Style Star Edit items, "Complete the Look" on outfit results, the
   "Ideas" carousels in Your Wardrobe, and Shop-your-style picks.
3. **Provide broad ranges** — price (she already spans $17 to $510, keep it), sizes (inclusive/extended, petite,
   tall, wide-width), and store mix, so every woman in an 18-to-80 audience finds something she can actually buy.
4. **Prefer retailers with real affiliate programs.** Flagged this session: **Sexy Little Robe** and **Baby Gold**
   are small independent brands that may have NO affiliate program, so those two Edit items may earn $0 forever.
   Fine for genuine loves, worth knowing. Big multi-brand retailers are also more DURABLE (a sold-out product on
   Nordstrom still resolves; a small brand's link breaks).
5. Then: product images on the Edit + Mall + Your Wardrobe List (turning them into real lookbooks), and confirm
   final **FTC disclosure** wording/placement with Almira. ▶ **Cath asked (2026-07-31) to be REMINDED at this
   moment: product images are also the answer to the Build hub feeling small** — real photos turn the wardrobe
   list + trending into a lookbook, which is why Build stayed its own hub. Raise it when feeds land.
6. ⚠️ **ADD AMAZON'S REQUIRED SENTENCE — deliberately NOT shipped yet, see 2026-07-29 below.** The moment the
   Associates account is approved AND the first Amazon link goes live, the exact string must appear:
   **"As an Amazon Associate I earn from qualifying purchases."** Not a paraphrase — Amazon requires that
   wording. Put it in the Privacy Policy's Affiliate links section and beside the link surfaces.
   ✅ **Every shopping surface now carries a disclosure (done 2026-07-29)** — see the audit section below for
   the list of **six** places the wording lives, which is exactly the list to edit at that moment.
7. ⚠️ **AMAZON'S 180-DAY CLOCK — a sequencing trap, tell her before she applies.** Once accepted, Amazon
   requires **3 qualifying sales within 180 days** or it closes the account. The clock starts at APPROVAL, not
   at launch. So applying to Amazon the day the business bank account opens, while the app still has no users,
   burns the window for nothing. **Apply to the networks without that rule first** (most of the 102 stores run
   through Rakuten / Awin / Impact / CJ — ⚠️ **NOT ShareASale, which Awin closed at the end of 2025**),
   and save Amazon until there is real traffic. Re-check the
   current terms at application time; program rules change.

### ▶ BRAND FRAMING RULE: how to talk about "10 categories, 100 items" (agreed 2026-07-27)
Cath wants 10-and-100 as a memorable talking point. It's a strong hook, but the FRAMING matters and she sensed it
herself (she wrote "need (or want)" and hedged).
- **❌ Avoid:** "women NEED 100 items for a complete closet." To a woman on a budget, or one who owns thirty things,
  that lands as a bill she can't pay. It's the one framing that works against the brand's core promise that she is
  never lacking.
- **✅ Use instead, a MAP not a MANDATE:** **"10 categories. 100 pieces. Everything a complete wardrobe could hold."**
  Or: *"The 100 pieces that make up a fully rounded closet, heart the ones missing from yours."* The number keeps
  all its memorable power; the promise becomes *here is the whole territory* rather than *here is what you owe*.
  It's also truer to the feature: nobody wants all 100, and the list never asks her to.
- **⚠️ Practical consequence:** once 100 is said publicly, the list is PINNED at 100. Every future addition needs a
  matching cut. Healthy constraint on a curated list, but a real one. Flag it before she uses the number in copy.
- This rule generalizes: **the checklist is a possibility map, never a requirement list.** Apply it to any future
  copy, marketing, or the eventual paid Style Guide.

### ▶ SIZE RANGES: what we can honestly promise (decided 2026-07-27)
- ⚠️ **The app currently OVER-PROMISES "in your size" in FOUR places** and cannot deliver it: the Wardrobe how-to ("tap
  Ideas to see them in your size and style"), every trending card and teaser card ("See ideas in your size →"), and the
  FAQ ("shopping ideas in your size"). A store search returns every size; nothing filters. **Cath's call: fix the copy,
  do not promise size finds we can't do.** What IS true today: colors mostly carry through (colour is in the search
  words), and never-wear exclusions are honoured absolutely by the prompt.
- ✅ **What we CAN honestly do: size RANGES via the search term.** `petite midi dress`, `plus size midi dress`,
  `tall trousers` all return real results at most major retailers. So numeric sizes no, ranges yes.
- ✅ **Refine question changing** from the pants-length question (`pantsFit`, ~line 4339: "I often need shorter/cropped
  lengths / Standard lengths work fine / I usually need longer lengths") to a direct **"Do you usually shop petite,
  regular, tall, or plus?" — MULTI-SELECT** (petite-plus is real). Migrate old saved answers: shorter/cropped → petite,
  longer → tall, standard → regular. Cath and other early users already have saved prefs, so don't drop them.
- **▶ CATH'S KEY RULE (stylist insight, protect this): size range applies PER CATEGORY, never globally.** Her words:
  short clients still wear regular-length dresses, athletic wear, bags and accessories, "so let's make sure our special
  sizing ladies don't get fewer pickings because of that."
  - **Petite/Tall** matter for: pants, jeans, trousers, maxi dresses, coats, anything length-driven. **Irrelevant for:**
    bags, jewelry, accessories, shoes, most tops, most dresses.
  - **Plus** matters for apparel generally. **Irrelevant for:** bags, jewelry, sunglasses, hats, shoes.
  - The size qualifier AND any store narrowing apply ONLY where fit depends on it. Everywhere else she sees the full
    store list. **Nobody gets a smaller world because of her body.**
  - Consequence: prefer petite/plus-carrying stores for a petite trouser; ignore that entirely for a handbag (sending a
    plus-size woman to Zara for a dress is a bad experience no matter how good the search is).

### ▶ CATH'S HOMEWORK — things only she can do (list requested 2026-07-27, resurface each session)
Cath asked what she can do to be more thorough between sessions. These are genuinely blocked on her expertise or her
phone, not on Claude's time. Roughly in value order.
⚠️ **STATUS 2026-07-27 night: items 1, 2, 3 and 5 are DONE** — Cath tagged all 102 stores herself across three
batches, then sent four more dimension tables (fitted/alluring/polish, classic/trendy/casual/dressy,
relaxed/fitted, neutral/colorful). Item 6, the real quality gate, is IN PROGRESS: she has started tapping through
and found two things so far. **Only 4, 6 and 7 remain.**
**1. ✅ DONE — SIZE METADATA PER STORE.** For each of the ~70 stores: does it carry **petite**,
   **plus**, **tall**, and (for shoes) **wide/narrow widths**? She has already given petite for Talbots, LOFT and
   Banana Republic. Claude will draft the full set and she corrects it, but anything she notes while shopping is
   directly usable. Remember the reframing: petite/tall is mostly a SUB-LINE of stores already on the list, so this is
   tagging work, not sourcing work.
**2. ✅ DONE — CATEGORY STRENGTHS — pure stylist knowledge Claude cannot infer.** Which store is her go-to for dresses? For
   denim? Work clothes? Occasion? Shoes? Jewelry? This is what lets the AI send a woman to the right place instead of
   a plausible one, and it is exactly the expertise that differentiates the app.
**3. ✅ DONE — PRICE TIER SANITY CHECK.** Claude will assign budget / mid / luxe per store; Cath knows where each really sits
   for HER audience, which spans 18 to 80 and every budget.
**4. SPOT-VERIFY THE UNVERIFIABLE STORES** using the address-bar trick that solved J.Jill and Mango (search on the
   site, send the URL). Only worth doing for stores she would actually send a client to. Currently unverified:
   Talbots, Kendra Scott, SKIMS, Lane Bryant, Dia&Co, Sam Edelman, Lacoste, Tory Burch, Belk, Bergdorf Goodman,
   TJ Maxx, Sunglass Hut, Warby Parker, Dillard's, plus the ~11 bot-walled ones already proven by being live today.
**5. ✅ DONE — THE TWO PIECES OF COPY.** ("Find it" chosen; "in your style" replaced every size promise.) Originally: (a) The card wording — is "Find this at Nordstrom →" right, or does she
   have better? (b) The four "in your size" spots — replacement wording in her voice ("in your style"? "picked for
   you"?).
**6. ⭐ IN PROGRESS — THE REAL QUALITY GATE:** tap through 10-15 suggestions across Shop your style, Wardrobe
   Ideas and Complete the Look, and tell Claude **where the searches land wrong**. Claude can verify a link returns
   results; only Cath can judge whether "pink midi dress" is the right search for a blush silk wrap dress. This single
   step is the difference between the fix working and half-working.
**7. ✅ DONE 2026-09-09 — SHE SHARED IT WITH FRIENDS AND ON INSTAGRAM. See the master to-do; do not
re-propose this.** *(The original wording, kept because the reasoning about WHO still applies if she ever
wants a second, more targeted round.)* (No pressure, her own timing) THINK ABOUT FIRST TESTERS. Once the shopping is honest, who are the 5-10 warm,
   constructive people? Her soft-launch instinct is legitimate and protected — this is just so the list exists when
   she wants it.

---

### ▶ WHY STYLE STAR LOOKS THE WAY IT DOES (Cath, 2026-09-04) — her own origin story, in full, so it never has to be re-derived
She said she had never said this out loud before. Recorded here verbatim-ish because it is the deepest founder-truth
document in this whole file, and every standing product rule below it can be traced straight back to one line in it.

**Why she built it at all.** Before Style Star existed she tried, and PAID FOR, every competitor styling app and
subscription box on the market — not as competitive research, in her words, but in the spirit of *"I am a stylist,
wouldn't it be fun for me to have a stylist too."* She has always been curious about AI, thought it would be a fun way
to enhance her own wardrobe, and was genuinely willing to pay because she loves clothes and accessories and shoes, and
because looking the part is part of her job. **Every single app disappointed her.**

**The Stitch Fix story — the sharpest one, and it is the origin of the never-wear guarantee.** Her first box asked her
to write a note to her assigned stylist describing her style and her likes and dislikes. She wrote something detailed
and specific: she does **NOT** like shift dresses; she has broad shoulders and prefers halter necklines, spaghetti
straps and 3/4 sleeves; she never, ever wears a shift dress or a wide-strap tank top, because neither is flattering on
her. She also wrote admiringly about Cindy Crawford's casual street style — jeans, relaxed-shoulder blouses, belts,
good shoes and bags — and noted she is about Cindy's own age and size. **She received a box full of shift dresses.**
She was mortified, and cancelled immediately. Her own words: *"Stitch Fix's marketing made me feel like a real person
would read my note."* It didn't. (She's fair-minded about it — she assumes they've improved their practices since.)
▶ **This is the real-world failure that Style Star's `filterNeverWear()` GUARANTEE exists to make structurally
impossible** — a rule stated in a prompt is exactly what failed her; a rule enforced in code, checked on every card
before it renders, is the fix.

**The other failures, and what each one built:**
- **Closet-photography apps** ("photograph your whole closet first") — would take *"one million years,"* would
  frustrate her, and she'd hate for her own clients to have to do it. Her line: *"People want fresh new clothes, not a
  cleaning project. That is a whole other service."* ▶ This is why the Wardrobe checklist is a **possibility map, never
  an inventory requirement** — the standing brand-framing rule (2026-07-27) that the 100 items are things a closet
  COULD hold, never a bill she owes.
- **Generic like/dislike outfit-photo quizzes** — she never liked any of the photos shown; too generic to express her
  real style. ▶ Style Star's quiz uses her own sliders (Classic↔Trendy, Casual↔Dressy, Natural↔Glam, etc.) and produces
  a written archetype, never a photo-tinder pass.
- **Invasive personal questions** — age, height, weight, job, and selfie/body-photo asks, all "annoying." ▶ **This is
  the direct origin of two already-standing rules**: the app never asks a woman her age (reaffirmed 2026-08-22, the
  prom/homecoming conversation), and the app never mentions a woman's body or size range back to her while she is
  shopping (2026-07-28). Both traced back to this exact complaint.
- **An immediate, non-dismissible email ask, and paywalls before trying any feature** — *"incredibly annoying."*
  ▶ This is the direct origin of the standing **VALUE FIRST, never pay-to-try** principle (2026-07-12) and of the
  house rule that every in-app whisper/nudge is dismissible, non-blocking, and appears only after real value has
  already been shown — most recently the 2026-08-20 refine-done screen rebuild, which put the "Let's go shopping"
  button in front of EVERY woman rather than hiding it behind an email ask.
- **A Rachel Zoe-backed app** (she loves Rachel Zoe) that composited her photo onto a featured outfit — a fun idea in
  theory, but *"absolutely ridiculous"* in practice, because real body measurements and size charts aren't matched by
  that technology yet, so it never worked like an actual try-on. ▶ This is the honest boundary behind why Analyze an
  Outfit gives feedback ON what she's already wearing rather than compositing her photo onto new garments — an honest
  limit, not an oversight.

**The business philosophy, stated as an analogy she chose herself:** she knows it would probably be smarter, business-
wise, to grab emails immediately and charge for a subscription up front — and she finds that cringy. She compared it to
Zappos launching free shipping and free returns: *"it was like what? a shoe company home try-ons and free returns"* —
it felt outrageous at the time and became beloved and huge because of exactly that generosity. Her words: *"I want this
to be awesome to use, fun, easy, free but I also want it to gain followers/users so we can make it better than ever."*

**The competitive frame she wants remembered:** she looked at another shopping app that was raising millions of dollars
to launch and could not see the value in it. Her own words, kept verbatim because they are the truest sentence in this
whole file about what this project actually is: *"This thing is just you and me alone building it. No millions of
dollars, but thousands of micro decisions made and a lot of tenacity to stick with it."*

**Her closing ask, held onto for every future session:** *"Sometimes I feel like I am losing momentum or not going to
get it done. Don't let me quit."* ▶ **STANDING INSTRUCTION: answer this with real, specific, countable momentum, never
generic cheerleading, every time it comes up again.**
