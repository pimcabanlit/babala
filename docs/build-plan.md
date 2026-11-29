# Build Plan

Solo build, Nov 12 to Nov 29, 2026 (Manila time). Submissions close Mon Nov 30, 2:00 PM PT, which is Tue Dec 1, 6:00 AM in Manila. The target is to submit on Sat Nov 29. Build what the video shows first; stretch goals come last.

How it works is in [architecture.md](architecture.md), the data and checker rules in [data-schema.md](data-schema.md), the Firebase setup in [firebase-setup.md](firebase-setup.md), and each contest rule against what is built in [requirements-map.md](requirements-map.md).

## Decisions already made

| Decision | Value |
| --- | --- |
| Project name | Babala (Filipino for "warning"). Other options considered: Hudyat ("signal"), Bantay ("watch") |
| Category | Web (Chrome): Gemini Nano through Firebase AI Logic. One platform |
| Users | A village (barangay) disaster officer on a laptop in Chrome, and residents on any phone browser |
| Household types | General, Seniors, Families with kids, Fishers. Each gets its own alert. The Fishers alert doesn't need an evacuation centre (`src/drafting/households.ts`) |
| Demo data | Fictional only: Typhoon Katy over Hillcrest Village, with Zone 1, Zone 2 and Zone 3, in plain English for judges (`src/checker/fixtures/hillcrest.ts`; Typhoon Sample, Barangay Halimbawa and its puroks until Nov 23). Every page shows "Demo, not official guidance" |
| Firebase plan | Spark, with no billing account, so heavy use ends in quota errors rather than a bill. No Google Account Quota sprint accounts |
| Repo | Public, Apache-2.0, on Pim's own GitHub account |
| Target laptop | Acer Aspire 14 AI (Snapdragon X, 16 GB, Windows 11, Chrome). Gemini Nano runs at performance class **Low** |
| On-device job size | At most 3 sentences, streamed. After 30 s the console offers the cloud (Remote Config `ondevice_budget_seconds`) |
| Cloud model | `gemini-3.5-flash-lite` (Remote Config `cloud_model_name`). On Nov 12, `gemini-3.8-flash` returned "high demand" errors while flash-lite answered in 1 to 5 s |
| Draft shape | Both models answer in JSON with one field per sentence, using the same schema on both paths. Code joins the fields, and the checker checks the joined text |
| Routing limit | At most 3 AI calls per alert: one on-device draft, one on-device retry and one cloud call. There is never a second cloud call. After that, the officer edits by hand (`src/drafting/route.ts`) |
| Fact sheet | Plain code reads the demo bulletin format, and the officer confirms every fact. A free-form or long bulletin can be read in the cloud ("only in cloud", one call per click): the model gives each fact with the bulletin's words it came from, and code keeps only the facts it finds in those words (`src/factsheet/cloud.ts`). The fact sheet is the summary of a long bulletin; there is no separate prose summary (Pim's call, Nov 16) |
| Checker | Eight rules in deterministic TypeScript, never a model ([data-schema.md](data-schema.md), *Checker rules*): rules 1 to 6 for drafts, rule 7 for translations, rule 8 for answers to residents' questions. The claim-word lists are in Remote Config (`checker_claim_words`, `checker_translation_claims`, `checker_answer_claims`) |
| Saved alerts | One current alert per household and area at `alerts/{household}__{areaKey}`, replaced by the next approval. The app can't delete them. An officer can withdraw one with a reason: the alert is marked withdrawn and keeps its text, and the reason is kept in the ledger only |
| Resident copy | Residents read `residentAlerts/{household}__{areaKey}`, never `alerts`: the alert's text, place, signal, storm and time, without officers' user IDs or the bulletin. It is written with every approval and withdrawal, the rules hold it equal to the alert, and a withdrawn alert's copy has no text |
| Ledger | One locked entry per approval or withdrawal at `ledger/{autoId}`, written in the same batch as the alert, with the drafts and checks behind an approval and the reason for a withdrawal. The rules refuse one without the other, and nothing can change or delete an entry. Officers only (`src/ledger/`) |
| Officers | Google sign-in, plus a document in `officers` that Pim adds by hand in the Firebase console. Judges share one test officer account, with an email and password, on the same list |
| Translations | Filipino and Cebuano, cloud only ("only in cloud" mode), because Nano writes only de, en, es, fr and ja. Each is checked on its own against the approved English (rule 7, with Filipino and Cebuano claim words in Remote Config), approved by an officer, and published on the resident copy with a `translated` ledger entry |
| Ask | A resident's question is answered on the device (Nano, English only, only when already downloaded), in the cloud (online, at most 6 cloud answers per phone per hour, Remote Config `ask_cloud_per_hour`), or by a no-AI text search of the saved alert. At most one call per route. An AI answer is shown only after rule 8 passes it, with the alert sentences it rests on quoted word for word. Questions aren't saved (`src/ask/`) |
| App Check | reCAPTCHA Enterprise (Fraud Defense), enforced on AI Logic, with limited-use tokens, and on Firestore (Nov 13). Classic reCAPTCHA is deprecated, so it isn't used |

## Phases

### Phase 1 — Setup and first hybrid call (Nov 12–13) · done

1. Firebase project `babala-hybrid` on Spark: AI Logic, App Check, Firestore, Authentication and Remote Config (done Nov 12; [firebase-setup.md](firebase-setup.md)).
2. Repo rules: build plan, `CLAUDE.md`, `REVIEW.md` with risk tiers and review rules, and the PR template (PRs #1–#6 and #14).
3. App skeleton: Vite, React, TypeScript (strict), Tailwind, oxlint, Vitest and the CI workflow (PR #7).
4. Firebase's official agent skills, vendored in `.claude/skills/` (PR #8).
5. Firebase, App Check and Remote Config connected, with a *Setup status* panel on the page (PR #9).
6. The hello-hybrid test on the laptop (PR #10). Its findings shaped the routing ([architecture.md](architecture.md), *Routing*):
   - every response says which model answered;
   - "prefer on-device" uses Nano only when it is fully downloaded;
   - the download starts only from a click;
   - the SDK falls back to the cloud only at the start, not when an on-device call fails;
   - an on-device call can't be cancelled.

**Done when:** a hybrid call runs on the laptop, on the device with Wi-Fi off and in the cloud. Done Nov 12 (PR #10), a day early.

### Phase 2 — Core loop (Nov 14–19, gate Nov 20) · done

1. **Checker** (PR #11). Seven plain-code rules (rule 8, for answers, came with Ask), tested against the six real day-1 drafts and a fictional bulletin with passing and failing cases. After Nano wrote the Hindi word "कृपया" into an English alert and it passed, rule 6 also rejects letters and digits from other scripts (PR #16).
2. **Fact sheet** (PR #12). "Read bulletin" turns the demo bulletin into a fact sheet with plain code (`src/factsheet/`) and lists any fact it couldn't find. The officer edits the facts and ticks "I checked every fact" before any draft. Editing a fact, or changing the area, cancels every approval.
3. **Drafting and routing** (PRs #12 and #13). For each area, the officer drafts the four household alerts one after another. The work so far:
   - Outline prompts that state every fact once.
   - JSON answers with one field per sentence, the same on both paths.
   - Retries that give the model one concrete edit per problem.
   - A word-level edit when the landfall time is on the wrong event.
   - A warm-up when the console opens, the 30 s budget with "Use the cloud instead", and "Copy test log".

   Round 5 on the laptop (Nov 12): Nano wrote all four alerts. Three passed on the first draft, and Families passed after its retry removed "safe".
4. **Officer sign-in and saving** (PR #15). The console opens only for an officer. "Approve and save" runs the checker again on the exact text and saves the alert to Firestore. Offline, the save waits on the laptop and uploads when the connection is back. The Firestore rules are tested on the emulator in CI and published.
5. **Ledger** (PR #19). Each approval writes a locked entry in the same batch as the alert: the fact sheet and bulletin, every draft on that card since its last approval with its model, time, verdict and problems, any hand edit, the claim words, and who approved it when. The rules refuse an alert without its entry, and nobody can change or delete an entry. The console's *Ledger* section traces each alert from the bulletin to the saved text. Drafts that never lead to an approval stay in the test log only. Rules published Nov 12. The first real trace on the laptop: Nano wrote the General alert for Purok Ilaya in 14.9 s, it passed on the first draft, and the entry shows it (9:09 PM).
6. **Withdrawing an alert** (PR #21). The console's *Saved alerts* section lists every saved alert, and "Withdraw" asks for a reason. The alert is marked withdrawn and keeps its text, and a `withdrawn` ledger entry records the text, the approval it withdraws, the reason, and who withdrew it when, in the same batch. The reason stays in the ledger, never on the alert, because residents will read alerts. A new approval for the same household and area replaces a withdrawn alert. Offline, the withdrawal waits on the laptop; if another officer replaced the alert meanwhile, the rules refuse it on upload. Rules published Nov 13.
7. **Test officer login for judges** (PR #22). One email and password account, made by Pim in the Firebase console and added to `officers` like any officer. The sign-in panel has a folded "Judges: sign in with the test officer account" form, and the rules accept an email and password sign-in for officers. The test officer can do what any officer can and nothing more, and the ledger records what it does. Email/Password sign-in, the account and the rules were set up by Pim on Nov 13 (PR #25; docs/firebase-setup.md, *Test officer for judges*).

**Done when:** the core loop (bulletin, draft, check, approve) works end to end on the laptop. Done Nov 12, with saving, the ledger and withdrawing, eight days before the gate.

### Phase 3 — Resident view, offline pack, translations and Ask (Nov 21–23) · built

1. **Resident view** (PR #23). At `/resident`, the resident picks their zone and household type once, and the phone remembers it. They see their alert with a "last updated" time, or a notice that it was withdrawn. A language choice appears once an alert has a checked translation.
2. **Resident access** (PR #23). Anonymous sign-in in the background, and read access to `residentAlerts` only. Each approval and withdrawal writes the copy in the same batch. Rules published Nov 13; alerts saved before then reach residents at their next approval.
3. **Offline pack** (PR #23). The whole pack is saved on the phone each time the server sends it, and a service worker and manifest make the app installable and open it with no signal. Tested offline in Chrome with a production build.
4. **Translations** (PR #24). Under *Saved alerts and translations*, the officer translates an active alert into Filipino, Cebuano or both, one cloud call per language and click. Each translation is checked on its own against the approved English: the same figures and place names, no new places, and no Filipino or Cebuano claim word the English doesn't back. The officer can edit or type it, and approves it. Publishing adds it to the resident copy with a `translated` ledger entry in one batch, and a new approval or a withdrawal clears it. Rules published and the cloud call checked on the laptop on Nov 13 (PR #25). The claim lists need a fluent speaker's review.
5. **Ask** (PR #28). Under the alert, "Ask about your alert" takes a question (up to 200 characters) or one of three example questions in the resident's language. Code picks the routes (`src/ask/route.ts`):
   - **On the device** when Chrome reports Gemini Nano downloaded, the alert is read in English and the question doesn't look Filipino or Cebuano. The resident view never starts a download; typing warms Nano up. After the 30 s budget it stops waiting.
   - **In the cloud** when online and this phone has cloud answers left (6 an hour by default).
   - **Text search, no AI**, always last, and the only route offline without Nano. It quotes the alert's best one or two sentences word for word, in English, Filipino or Cebuano.

   The model answers in JSON: whether the alert answers the question, which numbered sentences do, and a short answer in the resident's language. Rule 8 checks that answer against the approved alert, and only a passing answer is shown, with the sentences it cites quoted under it. A failed check, an error or a slow device moves on to the next route, and the resident sees why. The question is fenced off in the prompt and never saved. Tested with Vitest and in Chrome offline and with simulated cloud answers, then by Pim on Nov 13 with Nano and the real cloud on the laptop and the iPhone (docs/firebase-setup.md, *Follow-ups*). The Phase 4 redesign rebuilt Ask's screen, so Pim checks it again with the PR for item 6.
6. **Cloud reading of bulletins** (Nov 16). Step 2 of *Create an alert* says who read the facts and has "Read in the cloud" while online: one "only in cloud" call per click, at temperature 0, with the model from Remote Config (`createReadingModel`, `readBulletinOnce`). The model answers in JSON (`READING_SCHEMA`) with the storm name, each raised signal with its areas and the bulletin's words that give it, the landfall time and date with the sentence that gives them, the evacuation centres and the hotline. Then code confirms every fact (`confirmReading` in `src/factsheet/cloud.ts`): it finds the quoted words in the bulletin, whatever the spacing, bullets, punctuation or case, and reads the fact from the bulletin's own text there. A signal's words must hold that one signal number and the area, and must not say the signal is lifted; the landfall time must sit in a sentence about landfall, as rule 1 asks of drafts. Names and the hotline are taken as the bulletin writes them. A fact the cloud gave that code can't find is left out, named in a warning ("The cloud gave the hotline “0917 555 0101”, but the bulletin doesn't say it.") and opened as a field for the officer. Zones, villages and other figures stay plain code, as for the demo format. The officer still ticks "I checked every fact" before any draft. "Use the long demo bulletin" loads a fictional bulletin laid out in sections and lists, which plain code reads only partly (it misses the listed signals, the centres and the hotline, and no longer takes a lifted signal as raised), so judges and the video can see the cloud reading. The fact sheet is the summary of a long bulletin: drafts use only the fact sheet, so a separate prose summary would be one more model output to check without changing any alert (Pim's call, Nov 16). A bulletin over 20,000 characters, the most a saved alert keeps, is refused with a message. The ledger records the confirmed facts and who confirmed them, as before, not who read them: saying so would change the Firestore rules in freeze week. The test log keeps the reading's prompt and raw answer. Tested with Vitest and in Chrome on the emulators with simulated cloud answers (this session's App Check debug token was refused); the real cloud needs Pim's test on the laptop.

**Done when:** a phone with no signal opens its saved alert in the resident's language, and a question gets an answer by one of the three routes (video, 1:15–1:50). Done: deployed and checked on the laptop and an iPhone, Nov 13 (docs/firebase-setup.md, *Follow-ups*).

### Phase 4 — UI and UX redesign (Nov 14–23) · built (slices 1 to 8), deployed and checked Nov 15

Every feature works, but the app still looks like a test bench: one long page of stacked panels, with the setup checks at the top. Judges score **Design** as "a complete, coherent product experience, not a proof of concept" ([requirements-map.md](requirements-map.md), *Judging criteria*). This phase makes Babala look and feel like a real product: easy to follow, calm, and never overwhelming, without losing a single feature or state.

**Pim's review of slices 3 and 4 (Nov 14, on the hosted site):** the phone views are right. On a laptop the home and resident pages had awkward empty space and didn't feel like one product, and the officer's steps should each end with a button to the next one instead of a scroll. So: one full-width app bar on every page, with the logo in the same place; the home page and the resident page share one content width, and the resident page opens into two columns on a laptop (the alert on the left; help, Ask and install on the right); the home page's illustration shows one alert's way from laptop to phone instead of grey placeholder lines; and *Create an alert* shows one step at a time, with Back and Next.

**Pim's second look (Nov 14, on a 14-inch laptop at 150% scaling, about 1280 × 650 in the browser):** better, with three fixes. The home headline is larger, shares its left edge with the cards, and the page fits the hero and both ways in on the first screen from about 600 px tall, with the spacing and headline size following the window's height. On the resident page each laptop row lines up: status beside the purok bar, the red header beside *Need help?*, and the alert beside Ask, ending on one line until an answer makes Ask taller. In the officer workspace, Next sits in a footer that sticks to the bottom of the screen, with the step's status beside it instead of a notice above, so nothing the officer clicks moves it; step 1 fits on that laptop's screen. Phones are unchanged.

**Pim's third look (Nov 14):** the home page's alert card said the same as *How it works*, so faint signal rings take its place; the banner "Demo, not official guidance" goes from every page (Pim's call; the home page footer keeps the line, and CLAUDE.md's non-negotiable 5 changed with it); *How it works* moves up and fits whole on a 1280 × 800 full screen (F11); and the page keeps room for a scrollbar, so *Create an alert* no longer shifts sideways when a longer step adds one.

Pim's three mockups (Nov 13: a home page with a resident entry and an officer entry, an officer workspace with numbered steps in a sidebar, and a resident alert card) set the **structure**. They are a guide, not a pixel spec. The look follows Google's own: the Google Sans typeface, Material Design 3 (M3) colour roles, components and shapes, and Google's accessibility guidance.

**Slice 5, *Create an alert* (Nov 15).** Built as planned, with five choices made on the way: the bulletin box and the text the facts came from are kept apart, so editing a read bulletin changes nothing until it is read again (before, typing in the box changed the bulletin the checker reads claim words from, under facts already confirmed); "Draft all four" moves the household tabs along with the draft, until the officer picks a tab, edits or approves; starting a draft scrolls its text into view, since on a 1280 × 650 screen the panel starts below the fold; the console's quota message from *Phase 5*, item 4 lands here; and when every call in a round errs or is stopped, the panel says no model wrote a draft instead of "fix the highlighted words", and the textarea keeps the last draft a model wrote (before, a cloud error after a failed on-device draft left it empty).

**Slice 6, *Saved alerts* (Nov 15).** Built as planned, with four choices made on the way: the view is wider than the others (72rem, not 56rem), so the list and the open alert sit side by side on a laptop, and the translation boxes go side by side when the detail panel, not the screen, is wide enough; the filter chips show a count each, and an area chip clicked again shows every area; the list's Filipino and Cebuano marks are a check or an empty circle with the word, shown on active alerts only, since a withdrawal clears its translations; and "Next: translate" clears the filters, opens that alert and moves focus to it. The withdraw dialog opens with the cursor in the reason box.

**Slice 7, *Ledger* (Nov 15).** Built as planned, with five choices made on the way: the ledger is as wide as *Saved alerts*; every entry has its own address (`#ledger/<id>`), so picking a row, a link in a trace and "See its ledger entry" all work with the back button; with no entry in the address, a laptop shows the newest beside the list, and a phone shows the list alone, then the entry alone with "All entries" (M3's list-detail layout); on a laptop the list scrolls on its own beside a long trace; and "Show the bulletin" and "Show the prompt" stay folded. The trace keeps today's wording. A test officer reloading the page signs in again, as before, and then lands on the same entry.

**Slice 8, *Polish* (Nov 15).** Pim deployed the finished redesign the same morning and checked it: the officer workspace on the laptop (*Saved alerts*, the withdraw dialog, the ledger and its back button, "Skip to content"), and the resident view on an iPhone in Safari and the Home Screen app, online and in airplane mode. The accessibility pass ran axe 4.14 (WCAG 2.2 AA and best practice) on 22 views and states, at 1280 × 720 and 390 × 844: home, the resident choice sheet and alert, the officer sign-in, each step of *Create an alert*, *Saved alerts*, the withdraw dialog, the ledger and an open entry, *System status* and the phone drawer. It found one problem, the saved alerts' area names skipping a heading level, now fixed. Every page now starts with "Skip to content", hidden above the window until it has focus; it moves focus to `<main id="main">` without changing the address, since the workspace reads its hash as the view. Every page reflows with no sideways scrolling at 640 × 360 (200% zoom of 1280 × 720) and 320 × 640. Lighthouse 12.8 on a local production build (`npm run preview:hosting`), Nov 15:

| Page | Phone: performance, accessibility, best practices | Desktop: performance, accessibility, best practices |
| --- | --- | --- |
| `/` | 99, 100, 100 | 100, 100, 100 |
| `/resident` | 85, 100, 96 | 100, 100, 96 |
| `/officer` (sign-in) | 85, 100, 96 | 100, 100, 96 |

Best practices lose 4 points on a local build only: its Firebase calls fail without App Check (*Checks* above) and log errors, and the build has no source maps. SEO is 91 on each, for the missing meta description, which `index.html` could add later.

**Pim's fourth look (Nov 16).** Four changes, the layout kept: *How it works* takes grey icon circles, so the two ways in above it are what the eye lands on first; a bulletin once read (the demo one too) stays in view in full, a line apiece, with "Edit", and a long one scrolls inside its box so Next stays on a short laptop screen; the fact sheet opens as fields to check and fix, and "Done editing" turns it into the two-column list; and *Saved alerts* drops to two colours: blue for what is picked (the row and the filter chip) and the alert text's edge, and amber only for "Not uploaded yet". "Active", "Withdrawn" and "Published" are grey chips, the list's published marks are grey, the alert text sits on grey, not pink, and "Withdraw" is an outlined button: red waits for the dialog that confirms it. The translation headings move up a level, which axe flagged. After the deploy, Pim asked for two colours back: "Active" is green again, and the alert text's edge is red, on the same grey. The open alert drops its "Active" chip, which repeated the row's; "Withdrawn" and "Not uploaded yet" stay.

**Pim's fifth look (Nov 22, on the laptop and an iPhone).** Two changes. The officer workspace's drawer starts with "Home page", since the logo's link home wasn't easy to find (the logo now says "Home page" on hover too); the drawer's items are 48 px tall, not M3's 56, so it still fits above the System status card on a 650 px tall window. And on phones the largest text comes down to the sizes other phone apps use, below 640 px only: "Signal No. 3" 36 to 28 px, the resident's alert text and an answer 22 to 16 px, the hotline number 24 to 22 px, and the officer's page titles 28 to 24 px. The laptop keeps its sizes.

**Pim's sixth look (Nov 23).** Two changes. What is picked in the officer workspace is light grey, not blue, so it doesn't compete with what it opens: the drawer's current item, the open row in *Saved alerts* and *Ledger*, and the picked filter chip. And the demo speaks plain English, since "purok" and "barangay" are Philippine words that judges may not know: *Typhoon Katy* (not on any PAGASA naming list) over *Hillcrest Village*, with *Zone 1*, *Zone 2* and *Zone 3* (and *Zone 4*, whose signal the long bulletin lifts), the *Village Hall* and *Hillcrest Elementary School gym*. The screens say village and zone ("I'm a village officer", "Choose your zone and household"). The bulletin reader and the checker read "Zone …" and "… Village" as well as "Purok …" and "Barangay …", so a real Philippine bulletin still works; the fact sheet keeps its field names (`puroks`, `barangays`), so saved alerts and the Firestore rules don't change. Records from before Nov 23 below keep the old names (Typhoon Sample, Barangay Halimbawa, Purok 1, Purok Ilaya and Purok 2). After the deploy Pim cleared the old demo data in the Firebase console and approved all twelve alerts again from the new demo bulletin, and asked for two follow-ups: the open row in *Saved alerts* and *Ledger* is blue again (the drawer and the picked filter chip stay grey), and each filter chip's count sits in its own small badge, since "Zone 1 4" could read as "Zone 14"; screen readers hear "Zone 1 (4 alerts)".

#### Ground rules

- **UI only.** No change to the checker, `src/ai/`, routing, the Firestore rules, data shapes, the ledger or Remote Config. The hooks keep their contracts (`useDrafts`, `useHybrid`, `useSavedAlerts`, `useLedger`, `useTranslations`, `useResidentPack`, `useAsk`, `useOfficer`), and the screens are laid out again around them.
- **Nothing is lost.** Every feature and state has a place in the map below, including the ones the mockups don't show. Those use the same few patterns as everything else (banner, chip, empty state, dialog), so nothing looks bolted on.
- **No new runtime dependencies.** No component library, router or icon font. Tailwind v4 theme tokens, a small set of our own components, and inline SVG icons.
- **The demo banner stays on every page,** above the app bar, and can't be dismissed (non-negotiable 5). The mockups leave it out. (Pim dropped it on Nov 14; the home page footer keeps the line.)
- **No new words in safety text.** Anything a resident reads as an instruction is the approved, checked alert, word for word.
- **One slice, one PR.** The app works after each slice, so the phase can stop at any slice.

#### Where the redesign differs from the mockups, and why

1. **No "Evacuate now." headline or "Act now" chip** on the resident alert. Neither is in any approved alert, so the page would be making a safety claim that no checker or officer saw (non-negotiable 2), and "Evacuate now" is wrong for Fishers, whose alert is about staying off the sea. The highlighted box shows the approved alert itself, large, in the resident's language. The red header shows only what the approved copy holds: storm, signal number, area and household. "Do not wait for the connection to return" goes for the same reason.
2. **Red means danger.** The mockups use red for "Open workspace" and "Approve & save alert". Failed checks and "Withdraw" are red too, and a red approve button beside red problems reads as a warning. As in M3, where red is the error colour, main actions use the navy primary, and red is kept for the signal header, failed checks and withdrawing.
3. **The hotline isn't a call link in the demo.** The number comes word for word from the approved text, not a new field. The demo number, 0917 555 0100, is fictional, but 0917 is a real mobile prefix, so a tap could ring a real person. The card shows the number with "Demo number". A real deployment would make it a `tel:` button.
4. **The home page's alert card shows no signal number.** A made-up "Signal No. 3" on the front page is the kind of thing that could pass for a real alert. It became an illustration with a "Demo" label, then (Pim's third look) faint signal rings with no words at all.
5. **No "official".** "Official storm information" becomes "storm bulletin".
6. **Sentence case, not ALL CAPS,** as in Google's products and M3. Step labels read "Step 1 of 3", not "01 / OFFICIAL BULLETIN".
7. **The check result says what was checked.** "Code check passed: all numeric facts match" undersells the checker. It becomes "Passed all 6 checks", with the six listed (figures, places, nothing missing, no placeholders, no added claims, plain and short).
8. **The logo stays the red warning triangle** already on residents' home screens (`public/icon.svg`), not the mockups' "B".

#### Pages and routes

| Path | Page | For |
| --- | --- | --- |
| `/` | **Home** (mockup 1): what Babala is in one line, and two ways in: "I'm a resident" and "I'm a village officer" | Everyone, judges first |
| `/resident` | **Resident alert** (mockup 3) | Residents. The installed app still opens here (`start_url` unchanged) |
| `/officer` | **Officer workspace** (mockup 2), behind sign-in | Officers and the judges' test officer |

Until slice 2, `/` was the console. `firebase.json` gets `/officer` rewrites like the ones for `/resident` (High tier), and `officer(/.*)?` joins the regex for the page headers (`^/(index\.html|resident(/.*)?)?$`). Without it `/officer` would get Hosting's default one-hour cache, so it would go stale after a deploy, and no protection against being framed by another site (`X-Frame-Options`, `frame-ancestors`). The headers stay off `/__/`, which Google sign-in uses. The README and testing instructions change with it. The service worker already serves the saved page for any path, so `/officer` opens offline once the officer has signed in there once. The officer workspace and the resident view are each loaded with `React.lazy`, so phones opening `/` or `/resident` don't parse the console and ledger code, and the home page loads no Firebase at all (built in slice 2: the home page's JavaScript is 75 KB gzipped, against 333 KB for the whole app before). The service worker's list is built from the bundle, so it still saves every chunk for offline use.

**Home.** App bar with the logo, "Community warning system" and an "Offline ready" pill (from the service worker's state). The headline "When the signal drops, warnings shouldn't.", a one-line subtitle, and faint signal rings. "Choose your view" with the two cards: "View alerts" (tonal) and "Open workspace" (filled). A short "How it works" row (Gemini Nano drafts on the laptop, code checks every figure, phones keep the alert offline), which doubles as the judges' 20-second explanation. A footer with the demo line and the GitHub link.

**Officer workspace.**

- **App bar:** logo, "Officer workspace", a model pill ("On-device model ready", "Downloading 42%", "Warming up · 8 s", "Cloud only", "Offline"), and an account menu (name, email, an "Officer" or "Shared test officer" chip, "Sign out").
- **Navigation drawer** (288 px, so a locked step's reason fits on one line; a menu button under 1024 px). **Home page** first, then "Create an alert": **1 Bulletin**, **2 Fact sheet**, **3 Draft and approve**, each marked done, current or locked (with the reason). "Manage": **Saved alerts** (the number active, and a dot while any isn't uploaded) and **Ledger**. At the bottom, a *System status* card with a dot and a word each for the on-device model, the cloud and Firebase. It opens the *System status* panel.
- **Create an alert** (one step at a time, each with "Step N of 3", Back, and a Next that stays off with the reason until the step is done; the last one's Next opens *Saved alerts*. Built with the frame on Nov 14. The steps' insides below are slice 5, built Nov 15):
  - A greeting ("Good afternoon, Pim", from the Google profile's first name; the test officer gets "Good afternoon" and a banner saying the account is shared and the ledger records what it does) and one line: "Create an alert from a storm bulletin. Every fact is checked before you approve it."
  - A storm summary once the facts are confirmed: "Demo storm · Typhoon Katy · Landfall Nov 14, 6:00 PM", and a chip per area ("Zone 2 · Signal 3"). Built only from the confirmed fact sheet.
  - **Step 1, Bulletin:** paste box, "Read bulletin" (filled) and "Use the demo bulletin" (text button). Once read, the bulletin stays in view in full with "Edit". **Step 2, Fact sheet:** opens as fields, and "Done editing" turns them into a two-column list ("Edit facts" turns it back). Facts not found are listed in a warning with their fields open, problems in red, then "I checked every fact against the bulletin". Changing a fact or the area clears the approvals on the cards, and a snackbar says so.
  - **Step 3, Alert builder:** locked, with "Confirm the fact sheet to start drafting", until step 2 is done. Then the area picker and "Draft all four" (tonal), and **household tabs** (General, Seniors, Families with kids, Fishers), each with a status icon, so all four states show at a glance while the officer works on one. The tab's draft panel: a source chip ("On this laptop · Gemini Nano" or "Cloud · gemini-3.5-flash-lite"), the text streaming in with a progress bar and seconds, the budget banner with "Use the cloud instead" (or "Offline, so it keeps waiting"), any note from drafting, the editable text ("re-checked as you type"), and the check result: a green "Passed all 6 checks", or the text with each problem highlighted and the list of problems with a rule chip each. Then "Draft again" (outlined) and "Approve and save" (filled). After saving, the saved state ("Saved online at 2:14 PM", "Saved on this laptop, uploads when online" or "Withdrawn") with "See its ledger entry", and "Next: translate into Filipino and Cebuano", which opens that alert under *Saved alerts*. A folded *History* lists each attempt with its model, time and verdict, and "Why it failed". A disabled draft button says why (offline with no on-device model, or the cloud not configured).
- **Saved alerts:** filter chips (All, Active, Withdrawn, and one per area) and a list grouped by area. Each row has the household, a status chip ("Active", "Withdrawn", "Not uploaded yet"), the approval time, and Filipino and Cebuano chips ("Published" or not). Selecting a row opens its detail beside the list (below it on narrow screens): the text, the two translation boxes side by side with every state they have today, "See its ledger entry", and "Withdraw" (outlined, red). Withdrawing opens a dialog: the reason (300 characters, with a counter and "Residents don't see this"), then "Withdraw this alert" (filled, red) or "Cancel".
- **Ledger:** newest first, each entry with an icon for its kind (approved, withdrawn, translated), the time, household and area, a status chip ("Current alert", "Replaced", "Still withdrawn", "Current translation") and "Not uploaded yet" when it applies. Selecting one opens its trace beside the list as a vertical timeline: bulletin and facts, each draft, any hand edit, the approval, withdrawal or translation. Links such as "See its ledger entry" open `/officer#ledger/<id>`, so the browser's back button works.
- **System status panel** (a side sheet): setup (Firebase project, App Check token expiry, Remote Config values and where they came from, emulators), the on-device model (status, "Prepare on-device model" with download progress, warm-up), the cloud (online or not, model name), and the account. A *Developer* part holds "Copy test log", so it stays available for laptop runs without crowding the drafts. Development builds keep the App Check debug-token help. The panel reads each setting by name and never passes `import.meta.env` whole: Vite would then put every `VITE_` setting in the bundle, the debug token included, and `vite.secrets.ts` would stop Pim's deploy build. If Firebase isn't configured, `/officer` shows a full-page setup state with the steps instead.
- **Sign-in page:** one centred card: logo, "Sign in to the officer workspace", and a "Sign in with Google" button drawn to [Google's sign-in branding guidelines](https://developers.google.com/identity/branding-guidelines) (white fill, #747775 border, the full-colour "G", Google Sans Medium 14/20). Below it, the text button "Judges: use the test officer account" opens the email and password fields. Every other state shows in the same card: checking who is signed in, a sign-in error, checking the officer list, "offline and hasn't seen the officer list yet", "not on the officer list" with the user ID and "Copy user ID", and "couldn't read the officer list" with the rules hint. Links to the home page and the resident view.
- **Offline:** a banner under the app bar, "You're offline. Drafts use the on-device model, and saves wait on this laptop until you're back online.", next to the existing "Not uploaded yet" chips. A quota error shows "Busy right now, try again shortly" in the card it came from (*Phase 5*, item 4).

**Resident alert** (phone first, 360 to 430 px wide; at most 640 px wide on bigger screens):

- **App bar:** logo, "Your alert", and a status pill: "Live" (green dot), "Offline · saved 2:14 PM" (grey) or "Problem" (red). The full status line sits under the header card, as today (`role="status"`).
- **Header card** in alert red: "Typhoon warning · Hillcrest Village", "Signal No. 3", "Zone 2 · General households". A withdrawn alert gets a grey card, "Alert withdrawn", with "Don't follow it. Wait for a new alert, and listen to your village officials." No alert gets a neutral card: "No alert for General households in Zone 2 right now."
- **Your zone and household:** one bar with both choices and "Change", which opens a sheet with the two lists. On the first visit the sheet is open as the first card: "Choose your zone and household. This phone remembers them."
- **Language:** segmented buttons for the languages the alert has (English, Filipino, Cebuano). Hidden when there is only English.
- **Your alert:** the approved text in a highlighted box, large (22/32) from 640 px and 16/24 on phones, with its `lang` attribute.
- **Need help?** The navy hotline card, with the number from the alert (see change 3).
- **Footer lines:** "Last updated 2:14 PM · Approved by a village officer after a code check against the storm bulletin", and whether the page and alerts open with no signal.
- **Ask about your alert:** as today, restyled. A 48 px field and "Ask" button, example questions as chips, and the route line, cloud answers left and the privacy line in small text. While answering: a progress bar and seconds, with the on-device note. The answer card has a route chip, the answer, the quoted sentences with a left rule, the "written by AI and checked by code" note, and a line for each route that didn't answer.
- **Install:** a card with the offline state and "Install on this phone" (tonal) where Chrome offers it. Safari on iPhone never offers it, so on iOS the card says "Share, then Add to Home Screen", and that the Home Screen app keeps its own storage: open it once with a signal and pick the zone and household again before it works offline (found in the iPhone check, [firebase-setup.md](firebase-setup.md), *Hosting*).
- Loading: a skeleton in the shape of the header and alert, so nothing jumps. The unreadable-alerts warning stays as a banner.

#### Every feature and state, and where it goes

| Area | Feature or state today | In the redesign |
| --- | --- | --- |
| All pages | "Demo, not official guidance" banner | Dropped (Pim, Nov 14); the home page footer keeps the line |
| Setup | Firebase, App Check, Remote Config and emulator checks; "not configured" steps; debug-token help (dev) | System status panel, with a summary card in the drawer; the full-page setup state when not configured |
| Sign-in | Starting; signed out; Google sign-in; judges' test officer form; sign-in error; checking the list; offline before the list was seen; not on the list (user ID, copy); can't read the list; officer; test officer note | Sign-in card (all states in one place); account menu with the officer or test officer chip; the shared-account banner in the workspace |
| Models | Six on-device statuses; "Prepare on-device model" with download %; warm-up (warming, warm and where it answered, failed); cloud not configured, online or offline | Model pill in the app bar, detail and the prepare button in the System status panel, disabled-button reasons in the builder |
| Bulletin | Paste; "Read bulletin"; "Use the demo bulletin"; off while drafting | Step 1 card, folding to one line once read |
| Fact sheet | Nine fields; facts not found; parse problems; "I checked every fact"; editing clears approvals | Step 2 card: fields first, then a read view with "Edit facts", warning for facts not found, snackbar when approvals clear; storm summary from the confirmed facts |
| Drafting | Area; "Draft all four"; per household: Draft or Draft again, and Cancel while it drafts (also stops "Draft all four"), status (empty, drafting, passes, fails, approved), attempts with model, time, retry, stopped waiting, errors, "Why it failed", edited by hand; budget banner with "Use the cloud instead" or keep waiting offline; drafting note; editable text; problems highlighted; save error; saved, waiting to upload or withdrawn, with the ledger link and the saved text when it differs | Step 3 builder: household tabs with status icons and one draft panel; *History* fold for the attempts; banners for the budget, the note and errors; "Next: translate" after saving |
| Test log | "Copy test log" and the log itself | System status panel, *Developer* |
| Saved alerts | Intro; can't read saved alerts or translations; loading; none yet; unreadable documents; each alert with its state, text, times, who withdrew it and the ledger link, or "saved before the ledger"; withdraw error | List with filter chips and a detail panel; banners for errors; skeleton while loading; empty state |
| Withdrawing | Reason (300 characters, ledger only); "Withdraw this alert"; Cancel; why it can't start | Dialog with a counter, red confirm button and the reason's error in the dialog |
| Translations | Why it can't be translated (before the ledger, not uploaded, no fact sheet); offline note; "Translate into both"; per language: published or not, not uploaded, Translate or Translate again, "Write it yourself" or Edit, what residents get now and its ledger link, translating, who wrote it, editable text, problems, passes, "Approve and publish" and publishing, error | Two language boxes side by side in the alert's detail panel, same states, new components |
| Ledger | Intro; error; loading; empty; unreadable entries; latest 50; entries with kind, language, household, area, status and upload state; opening from a link and scrolling to it; approval, withdrawal and translation traces | List and a detail panel with a vertical timeline; `#ledger/<id>` links |
| Resident status | Live; offline with the time saved; getting the latest; problem; live but not saved on the phone; unreadable alerts | Status pill in the app bar, full line under the header, banner for unreadable alerts |
| Resident choice | Zone and household, remembered; "No alerts yet"; "Choose your zone" | Choice bar with "Change" and a sheet, open on the first visit |
| Resident alert | No alert; withdrawn; active with storm, signal, area and household; language choice when translated; last updated; "approved after a code check" | Header card (red, grey or neutral), language buttons, highlighted alert text, hotline card, footer lines |
| Ask | Question (200 characters); examples in the language; which route answers now; cloud answers left and when more come; privacy line; warm-up on focus; answering with seconds; answer with quotes and the AI note; "doesn't answer that" or "nothing matches" with the hotline sentence; each route that didn't answer and why, including "busy right now" | The Ask card, same content, M3 field, chips, progress bar and answer card |
| Install and offline | Saved for offline, saving, or not available and why; "Install on this phone"; install error | Install card on the resident page; "Offline ready" pill on the home page |

#### Visual language: close to Google

**Typeface: Google Sans.** Google Sans is the typeface of Google's own products, and Google released it under the SIL Open Font License 1.1 on Google Fonts in December 2025 ([Wikipedia](https://en.wikipedia.org/wiki/Product_Sans), [Google Fonts metadata](https://github.com/google/fonts/blob/main/ofl/googlesans/METADATA.pb), [OFL.txt](https://github.com/google/fonts/blob/main/ofl/googlesans/OFL.txt), [Creative Bloq, Jan 2026](https://www.creativebloq.com/design/fonts-typography/googles-iconic-brand-font-is-now-free-for-anyone-to-use)). Google's *Sign in with Google* guidelines name it for the button too ([branding guidelines](https://developers.google.com/identity/branding-guidelines)). So the app can use Google's real typeface, not a lookalike.

- **Why not Google Sans Flex.** Its sibling, also OFL since November 2025 ([Google Fonts metadata](https://github.com/google/fonts/blob/main/ofl/googlesansflex/METADATA.pb), [9to5Google](https://9to5google.com/2025/11/18/google-sans-flex-font-available/)), adds width, roundness and slant axes for expressive display type. Babala needs none of them, and Flex is bigger (51 KB against 36 KB for the same Latin subset). It stays the alternative if Pim wants a more expressive home page.
- **Licence.** The OFL lets an app bundle and serve the font. Keep `OFL.txt` beside the files and credit the font in the README. The OFL file names no Reserved Font Name, so a subset can keep its name. Google Sans Text isn't in the open collection, so it isn't used.
- **Subset.** Latin and Latin Extended only. Filipino and Cebuano use Latin letters, and checker rule 6 holds alerts to Latin anyway. Weight axis only, 400 to 700, with the optical-size and grade axes at their defaults. Measured from the Google Fonts API on Nov 13 (Google Sans v76, woff2): **36 KB** for Latin and **22 KB** for Latin Extended. A browser downloads Latin Extended only when a page uses one of its letters, but the service worker saves both, 58 KB in all. Keeping the optical-size axis makes Latin 55 KB, for a difference too small to see at these sizes, so it isn't planned.
- **Serving.** Self-hosted woff2 files in `src/assets/fonts/`, with `OFL.txt` and a note of the source URL and version, and `@font-face` rules in `src/index.css` with `font-display: swap` and `unicode-range`. Vite fingerprints them into `/assets/`, which Hosting caches for a year, and the service worker saves every built file, so the fonts open offline with no change to `sw.js`. Not from `fonts.googleapis.com`: the service worker skips other sites, so a phone that opened the app offline would lose them, and every visitor's IP address would go to another server.
- **Fallbacks:** `Roboto, "Segoe UI", system-ui, sans-serif`. Monospace (bulletin, user ID, test log): the system's `ui-monospace`, nothing to download. Google Sans Code (OFL) would match, but the bulletin box doesn't need it.
- **If Pim prefers M3's default typeface:** Roboto (OFL, 43 KB Latin). Same plan, different files.

**Type scale.** M3's roles ([type scale tokens](https://m3.material.io/styles/typography/type-scale-tokens)) as Tailwind tokens (`text-headline-md` and so on), in `rem`, using weights 400 and 500, and 700 for the home headline only.

| Role | Size / line (px) | Used for |
| --- | --- | --- |
| Display small | 36/44 | Home headline (Headline large, 32/40, on phones); "Signal No. 3" (Headline medium, 28/36, on phones) |
| Headline medium | 28/36 | Page titles: the greeting, "Saved alerts", "Ledger" (Headline small, 24/32, on phones) |
| Headline small | 24/32 | Card titles: "Source information", "Draft by area and household", "Your household alert" |
| Title large | 22/28 | The resident's alert text and an answer to a question (at 22/32 for reading; Body large on phones); the hotline number on phones |
| Title medium | 16/24, 500 | List items, tabs, the step names in the drawer |
| Body large | 16/24 | Body text and every input (16 px also stops iPhones zooming into fields) |
| Body medium | 14/20 | Officer secondary text |
| Body small | 12/16 | Meta lines and helper text on the laptop; 14 px is the floor on the resident page |
| Label large | 14/20, 500 | Buttons and chips |
| Label medium | 12/16, 500 | Status chips, step numbers |

**Colour.** M3 colour roles ([colour roles](https://m3.material.io/styles/color/roles)) as CSS variables in `src/index.css`. They were generated once from a navy seed (#1B3A5B, M3's "tonal spot" scheme) with Material's own colour library, `@material/material-color-utilities` 0.3.0, run outside the repo, so nothing is added to `package.json`. Alert red, success green and warning amber are custom colours with their own tonal palettes. They aren't harmonised, because harmonising pushed the red towards pink. Contrast ratios were measured on Nov 13; WCAG AA needs 4.5:1 for text, and 3:1 for large text and parts of controls.

| Role | Colours | Used for | Contrast |
| --- | --- | --- | --- |
| Brand navy (tone 10) | #001C37 with #FFFFFF, and #A2C9FD for secondary text | App bar, home hero, hotline card | 17.2:1 and 10.1:1 |
| Primary | #37618E with #FFFFFF | Main buttons, links, current step | 6.4:1 |
| Primary container | #D2E4FF with #1C4975 | Tonal buttons, selected drawer item and tab | 7.2:1 |
| Surface | #F8F9FF with #191C20, and #43474E for secondary text | Page background and text | 16.3:1 and 8.9:1 |
| Surface containers | #FFFFFF, #F2F3FA, #ECEEF4, #E7E8EE, #E1E2E8 | Cards, panels, wells, from lowest to highest | — |
| Outline | #73777F | Field borders and chip edges | 4.3:1 on surface (needs 3:1) |
| Outline variant | #C3C6CF | Dividers only, never a control's edge | decorative |
| Alert red | #B91D20 with #FFFFFF; container #FFEDEA with #93000E | Resident header, failed checks and highlights, Withdraw | 6.4:1 and 8.3:1 |
| Success | #006D38 on white; container #CCF2D1 with #173721 | "Passed all 6 checks", "Saved", "Live" | 6.5:1 and 10.7:1 |
| Warning amber | #FFDCBD with #2C1600; text #8A5100 | Budget banner, facts not found, "Not uploaded yet" | 13.3:1, and 6.4:1 for the text on white |
| Highlight amber (tone 80) | #FFB86E on brand navy | The home headline's last word | 10.1:1 |

Every state shows an icon and a word, never colour alone. The mockups' grey secondary text (#6B7785 on #F2F5F7) measures 4.2:1 and fails AA, so secondary text uses #43474E. One red for every active signal: no colour per signal number, which would copy a real agency's warning scheme. A dark theme isn't planned before the freeze; the tokens make it a later addition. With the navy palette, `theme-color` in `index.html` and `theme_color` and `background_color` in `public/manifest.webmanifest` change too (today red #b91c1c and #f8fafc); both files are served `no-cache`, so phones pick them up on their next visit.

**Shape and elevation.** M3's shape scale ([shape](https://m3.material.io/styles/shape/corner-radius-scale)): 8 px for chips and small parts, 12 px for cards, 16 px for large cards and side sheets, 28 px for dialogs and the resident header, and fully round buttons and pills. Surfaces are told apart by tone, not shadow; only menus, dialogs and sheets get a light shadow.

**Components.** Our own small React components, built to the M3 specs ([components](https://m3.material.io/components)) with Tailwind:

- **Buttons:** filled for the one main action of a view; tonal for secondary actions ("Draft all four", "Translate into both", "Install on this phone"); outlined for "Draft again", "Cancel" and "Withdraw"; text buttons for links such as "See its ledger entry" and "Use the demo bulletin"; red filled only for confirming a withdrawal. 40 px tall on the laptop and 48 to 56 px on phones, always with at least a 48 × 48 px target, label large, sentence case.
- **Chips:** assist chips for the example questions, filter chips for saved alerts, and small status chips with an icon.
- **Segmented buttons** for the language, **tabs** for households, **outlined text fields** with the label above, helper text and a character counter, **checkbox** with a 48 px target, native `<select>` restyled (it keeps phones' own pickers and screen readers), **dialog** (native `<dialog>`), **side sheet**, **snackbar**, **banner**, **linear progress**, **navigation drawer**.
- **Not `@material/web`.** Google's M3 web components have been in maintenance mode since June 2024, with no new components planned ([announcement](https://github.com/material-components/material-web/discussions/5642)). Adding them would mean a new dependency and web components inside React for what Tailwind tokens already give: the look and the rules.

**Icons.** Material Symbols Rounded, under Apache 2.0 ([Material Symbols guide](https://developers.google.com/fonts/docs/material_symbols)), copied in as about 20 inline SVG components (warning, check circle, error, laptop, cloud, wifi off, translate, history, receipt, description, fact check, edit, call, language, install, expand, menu, account, logout, copy). No icon font: the full font is 295 KB, and the small subsets come from Google's servers, which the service worker doesn't save.

**Motion.** M3's standard easing, `cubic-bezier(0.2, 0, 0, 1)`, 150 to 300 ms, for sheets, tabs and progress only. Turned off under `prefers-reduced-motion`. Streaming text isn't animated.

**Words.** Sentence case and plain words, with buttons named for what they do ("Approve and save", "Withdraw this alert"). Lines about safety, privacy, the shared test account and the ledger keep today's wording, which was written with care.

**Google's marks.** No Google logo anywhere, except the "G" in the sign-in button, as Google's guidelines allow. Font names never appear in the UI, and nothing suggests Google made or endorses Babala (contest rules, *third-party marks*).

#### Accessibility (WCAG 2.2 AA)

- Contrast as in the colour table, for every pair of text and background used.
- Touch targets at least 48 × 48 px, 8 px apart ([Google's accessibility guidance](https://support.google.com/accessibility/android/answer/7101858)). WCAG 2.2 asks only for 24 px.
- A visible focus ring (2 px primary, 2 px offset) on everything that takes focus, a logical tab order, and "Skip to content".
- One `h1` per page, landmarks (`header`, `nav`, `main`), and the drawer as a `nav`. The existing live regions stay: the resident status line, Ask's progress and answer, and the draft status. Streaming text isn't a live region, so screen readers aren't flooded.
- `lang` on the alert, translations and example questions, as today.
- Sizes in `rem`, so the pages work at 200% zoom and at 320 px wide with no sideways scrolling.
- The dialog traps focus, returns it, and closes on Esc. Form errors are linked to their fields with `aria-describedby`.

#### Performance and offline

- **Before** (`vite build`, Nov 13): JavaScript 1,087 KB (330 KB gzipped) in one chunk, CSS 18.5 KB (4.5 KB gzipped).
- **Tailwind reads only `src/`.** Tailwind v4 scans every file in the repo for class names, docs included: this plan alone adds 1.6 KB of unused CSS to the build. Slice 1 limits it with `@import 'tailwindcss' source('../src')` (or the equivalent setting).
- **Budget:** fonts at most 80 KB, CSS at most 30 KB, icons a few KB inline, no new JavaScript dependencies, and JavaScript at most 5% bigger, from layout code only. Splitting out the officer workspace should make the resident page's first load smaller than today.
- **Offline:** everything new is a built file, so the service worker saves it with no change. Checked after each slice that touches the resident page or the cache: a production build in Chrome with the network off, and an iPhone in airplane mode once Pim has deployed.
- **No jumping:** skeletons and fixed space for the header card and the status line.
- **Checks:** Lighthouse (with the Chromium in the cloud session) on `/`, `/resident` and the `/officer` sign-in page, phone and desktop: accessibility at least 95, and the performance score recorded. Lighthouse runs on a local production build (`npm run preview:hosting`, which also serves the real rewrites and headers; check each path with `curl -sI`), because the cloud session gets a 403 from the hosted site. A local production build has no App Check token (the reCAPTCHA key allows only the two hosted domains, and Firestore is enforced), so its data shows errors: use it for layout, routes, headers, offline and Lighthouse, and the dev server for screenshots with data.
- **Size:** Spark Hosting allows 360 MB of downloads a day, and a first visit is about 330 KB gzipped today, so the lazy-loaded workspace and the small font subset matter for residents on a weak signal too.

#### Slices and schedule

| Slice | Day | What | Risk tier |
| --- | --- | --- | --- |
| 1. Foundation | Nov 14 | Colour, type and shape tokens; Google Sans with `OFL.txt`; icons; buttons, chips, fields, banner, dialog, sheet, snackbar, progress; the page frame (demo banner and app bar). Every screen picks up the new font and colours with its layout unchanged | High: changes what the service worker saves, and `index.html` |
| 2. Home and routes | Nov 15 | `/` home, `/officer`, the `firebase.json` rewrite, the lazy-loaded workspace, README links | High: `firebase.json` |
| 3. Resident page | Nov 16–17 | Header card, choice bar and sheet, language buttons, alert box, hotline card, Ask card, install card, every state | Medium |
| 4. Officer frame | Nov 18 | Sign-in page, app bar with the model pill and account menu, drawer, System status panel, offline banner | Medium |
| 5. Create an alert | Nov 19–20 | Steps 1 to 3: bulletin, fact sheet, storm summary, builder with household tabs and the draft panel | Medium. Pim runs the Nano flow on the laptop before merging, because the video depends on it |
| 6. Saved alerts | Nov 21 | List, filters, detail panel, translation boxes, withdraw dialog | Medium |
| 7. Ledger | Nov 22 | List and the timeline trace, `#ledger/<id>` links | Medium |
| 8. Polish | Nov 23 | Accessibility pass, Lighthouse, screenshots, and the docs: architecture *Screens*, README, the stack table in `CLAUDE.md` (fonts), the *Design* row of the requirements map | Medium |

- **Cut line.** Slices 1 to 5 are what the video shows, and they must land. If slice 6 or 7 isn't merged by the evening of Nov 23, those views keep today's layout with slice 1's tokens and components, and the freeze holds on Nov 24.
- **Same week:** Phase 3 item 6 (reading bulletins in the cloud) and Phase 5 item 4 ("try again shortly" in the console). The console message touches the same files as slice 5, so it lands first or inside slice 5.
- **Each PR:** `npm run check` passes with the existing Vitest and rules tests unchanged, because this is UI only. New pure helpers get their own Vitest cases (the greeting for the time of day, the hotline number taken from the approved text, the storm summary from the fact sheet, the drawer's step states). Screenshots use fictional data, at 1280 × 720 for the laptop (about what Chrome shows on the Acer's 14-inch screen at Windows' usual 150% scaling) and 390 × 844 for a phone.
- **Deploys:** merging doesn't change the live site. Pim deploys from the laptop (`git switch main`, `git pull`, `npm ci`, `npm run deploy:hosting`; [firebase-setup.md](firebase-setup.md), *Hosting*), and phones get it on their next visit with a signal. Each slice's PR says whether it needs a deploy to be seen, and any slice touching `/resident` gets Pim's iPhone check (Safari and the Home Screen app, online and in airplane mode) after deploying.
- **How to revert:** each slice is one PR, reverted with `git revert -m 1 <merge commit>` and a redeploy by Pim. Reverting slice 1 takes the app back to system fonts and today's colours.

**Done when:** a judge opening `https://babala-hybrid.web.app` understands what Babala is within 20 seconds, finds both views from the home page, and every feature and state in the map above works in the new layout on the laptop and a phone, online and offline, with a Lighthouse accessibility score of at least 95 on each page.

### Phase 5 — Hosting and feature freeze (Nov 24)

1. Firebase Hosting (PR #26), **live at https://babala-hybrid.web.app since Nov 13** and checked on the laptop and an iPhone in airplane mode. Pim deploys from the laptop with `npm run deploy:hosting`, only from `main` as it is on GitHub and after `npm run check` passes; never from a pull request or CI. The settings come from the laptop's `.env.local`, and the build stops if the App Check debug token would be in it. Deploying from GitHub Actions would need a service account key in the repo's secrets, so it was left out.
2. App Check enforced on Firestore, **done Nov 13**. PR #30 made a page opened offline reach Firestore again when the signal returns; Pim enforced it after deploying that, and it was checked on the laptop, local dev and the iPhone, with a refusal test (docs/firebase-setup.md, section 4, *Enforcing on Firestore*).
3. A test officer login for judges, without putting personal data or production keys in the repo, the form or the testing instructions. Built in Phase 2 (item 7); the email and password go only in the private testing instructions.
4. Against free-tier limits on the Gemini API: a per-user rate limit and a clear "try again shortly" message (*Risks*). Done for residents' questions in PR #28 (6 cloud answers per phone per hour, and "busy right now, try again shortly" on a quota error), and for drafting in the console with Phase 4 slice 5 ("The cloud is busy right now. Try again shortly."). Still open: the same message for translations, and optionally a lower AI Logic per-user quota (docs/firebase-setup.md, *Cost and usage*).
5. Feature freeze.

**Done when:** the hosted URL is free, needs no login for residents, gives judges a way into the officer console, and stays up until judging ends (Dec 16).

### Phase 6 — Video and submission (Nov 25–29)

1. **Video**, made Nov 23–24 ahead of plan: 2:58.7, English, with Pim's voice-over, recorded on the hosted site on the laptop and the iPhone. Uploaded to YouTube on Nov 27. Re-cut on Nov 29 with a new opening on Super Typhoon Haiyan (Yolanda), in Pim's voice, and uploaded again as public: https://youtu.be/2yxaSCQIqFM, with the sources for both figures and chapters in the description. Everything after 0:18 is the same as the Nov 27 cut. Uploaded once more the same day after Pim caught that the Tacloban line misstated the study: the opening sentence about the study is re-recorded and the card fixed to match it (every victim studied had heard the typhoon was coming, and 88% did not understand the storm surge warning).

   | Time | Scene as made | What it proves |
   | --- | --- | --- |
   | 0:00–0:18 | Map of the Philippines as Haiyan crosses Samar and Leyte past Tacloban. Cards: Super Typhoon Haiyan (Yolanda), 8 November 2013, more than 6,000 dead; in Tacloban, every victim studied had heard the typhoon was coming, but 88% did not understand the storm surge warning (Ching et al., WPSAR 2015). Then black, and the real iPhone in the dark showing its saved alert | Why plain words matter, and the app working with no signal |
   | 0:18–0:45 | The saved alert up close, then the officer's bulletin and the fact sheet read by code | Facts come from the source |
   | 0:45–1:20 | Gemini Nano drafts on the laptop; the checker blocks an invented "severe", and the retry passes | On-device AI, and why checking matters |
   | 1:20–1:41 | The officer approves and the alert lands on the phone; the cloud translates into Filipino and Cebuano, and the phone gets both tabs | Cloud for what Nano can't do |
   | 1:41–2:16 | Signal down: the laptop's offline banner and "Cloud: Offline", Nano still drafts; the phone answers by text search. Signal back: the cloud answers | Three routes: on-device, cloud and no AI |
   | 2:16–2:26 | Ledger: which model wrote the draft, what the checker said, who approved it | Trust and accountability |
   | 2:26–2:52 | How it's built: the architecture card, each part lit up as it's named | Technical depth |
   | 2:52–2:59 | "Babala!", ba·ba·la, "When the signal goes, the warning stays." | The name and the promise |

   Changed from the 2:45 storyboard: no real-time Nano clip and no ledger count of on-device drafts (to stay under 3 minutes), and the end card has no URL or repo, which are in the description and the form instead.

   Rules for the video:
   - **Stats need a cited source**, checked before recording, with the source in the YouTube description. Casualty figures only for a past storm, from an official count or a published study (Pim's call on Nov 29 for the Haiyan opening). No dollar comparison of cloud-only against hybrid: on the Spark plan both cost $0, so the ledger count is the honest version.
   - **Sound:** no copyrighted music. Use recorded rain or wind, or a royalty-free track whose licence allows it, after checking the contest rules.
   - **The dark opening is a real shot**, not a mock-up: the iPhone in airplane mode opening the hosted app.
   - **Shoot on the hosted site** (https://babala-hybrid.web.app), not localhost. Nano, the cloud through App Check and the iPhone offline were all checked there on Nov 13, and it's the URL on the end card.
   - **Deploy last, then prime the phone.** After the final deploy, open the app on the iPhone with a signal and wait for "Live" before airplane mode; phones only get a deploy on their next online visit. The Home Screen app keeps its own storage, separate from Safari: open it from its icon with a signal and pick the zone and household again, or it opens offline with no alerts saved.
   - **Show the offline proof**: record with iPhone screen recording, which works in airplane mode, so the airplane icon and "Offline. Showing the alerts saved on this phone at …" are both on screen. With the laptop's Wi-Fi off, the console's offline banners and waiting saves are expected and worth showing.
   - **Demo data:** Pim cleared the old demo alerts, resident copies and ledger entries (Typhoon Sample, Barangay Halimbawa and its puroks) in the Firebase console on Nov 23 and approved all twelve alerts again from the new demo bulletin, with Zone 2 General translated. Some of those were approved before PR #57 and still say landfall on Nov 14 (Zone 3 General does, for one). Approve them all again from the demo bulletin before judging starts (Dec 10), so the dates and times look current.
   - **Nothing private on screen:** no reCAPTCHA key ID, App Check debug token, `.env.local`, test officer password, email or real user IDs. Crop user IDs in the ledger or sign in as the test officer, and use the code or a diagram, not console pages, for "How it's built".

2. **README and Devpost text**, done Nov 23–24 (README PR #56 and PR #58; the form text, testing instructions and gallery are drafted outside the repo). Cover the value proposition, setup, testing instructions, how Firebase AI Logic is used (with links to the calls), the AI coding tools used, and what was built during the contest (all of it).
3. **Requirements map.** Bring every row of [requirements-map.md](requirements-map.md) to its final status.
4. **Buffer and device tests** (Nov 28).
5. **Submit** (Nov 29), against this checklist:
   - [ ] Public GitHub repo, with the Apache-2.0 license showing in the About section
   - [x] Firebase AI Logic imported and called at runtime, and the README links to those calls
   - [x] README covers the value proposition, setup, testing instructions, and the AI coding tools used. It also states that no pre-existing code was reused
   - [x] App Check enforced (AI Logic and Firestore), with debug-token steps for running locally
   - [ ] Hosted URL that is free, needs no login for residents, gives judges a test officer login, and stays up until Dec 16
   - [x] Video under 3 minutes, public on YouTube, in English (https://youtu.be/2yxaSCQIqFM)
   - [ ] Text description: features, how Firebase AI Logic is used, value proposition, and what was built during the contest (all of it)
   - [ ] Platform selected: Web (Chrome)
   - [ ] No keys, secrets or personal data in the repo, form or testing instructions
   - [ ] No real agency logos or trademarks. Fictional storm and village, with "Demo, not official guidance" in the home page footer
   - [ ] Eligibility self-check: not employed by a government agency, and employer consent if your employer's policies apply
   - [ ] Submitted by Sat Nov 29 (cutoff Tue Dec 1, 6:00 AM Manila). Commits pushed after the cutoff aren't judged

**Done when:** the entry is submitted on Nov 29 with every checklist item ticked.

## Risks

| Risk | Fallback |
| --- | --- |
| Nano is slow on the laptop (15.4 s for 3 sentences) | Stream the text, keep jobs to 3 sentences, offer the cloud after 30 s |
| Nano adds placeholders and invented claims | The checker plus one retry. The failure becomes a demo moment |
| Most judges' machines lack Nano | The cloud route is complete on its own, and the app explains which route ran |
| Free-tier limits on the Gemini API | App Check, a per-phone limit on residents' cloud answers, and a clear "try again shortly" message |
| A fake alert mistaken for a real one | Fictional storm and village, "Demo, not official guidance" in the home page footer, "Demo number" on the hotline, no agency branding |
| The redesign (Phase 4) runs late and squeezes the freeze | One PR per slice, each leaving the app working. Slices 1 to 5 (what the video shows) first; anything not merged by the evening of Nov 23 keeps today's layout |
| Firebase's web hybrid API details differ from what we expect | Checked on day 1 with the hello-hybrid test on the laptop (PR #10) |

## Stretch goals (not built)

None are chosen yet. Ideas noted so far:

- A checker rule for softened orders, such as "evacuation is strongly advised" where the bulletin says residents must evacuate (laptop run, Nov 12).
- An Android or iOS version. The contest gives multi-platform apps strong consideration for the Grand Prize, but Babala is Web (Chrome) only.
