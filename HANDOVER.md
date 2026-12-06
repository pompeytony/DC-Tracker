# HANDOVER: DC-Tracker

## What it is
A one-page reading tracker for Tony's comics. Tony has short-term memory difficulties, so each entry's 'What You Need to Know Before Reading' recap is the most important part of the app.

The page has four tracks:

1. DC 2025 onwards. The existing list: 57 story entries and 326 tickable issue lines.
2. DC from 1990 onwards, one year at a time. This branch has 1990 only: 83 story arcs and 274 issue lines. The next year to add is 1991.
3. Marvel from 1990 onwards, one year at a time. This branch has 1990 only: 29 story arcs and 99 issue lines. The next year to add is 1991.
4. Marvel 2025 onwards. A checked starter list: 26 story arcs and 117 issue lines. It is not the full line. On this tab, Event order shows the official One World Under Doom checklist for February and March 2025. Later official months are not copied in yet.

Merging to main publishes the site. The DC 2025 track and both Marvel tracks are already on the live site. The DC 1990 track goes live when its pull request is merged.

## Where it lives
- Code: https://github.com/pompeytony/DC-Tracker (public, branch main)
- Live site: https://pompeytony.github.io/DC-Tracker/ (GitHub Pages)
- Every merge to main goes live straight away.

## How it's built
- One file, index.html: plain HTML and JavaScript, no build step, no backend.
- Styling: Tailwind CSS from a CDN, with Google Fonts Inter (body text) and Oswald (headings).
- Look: dark page with a faint blue dot pattern and rounded cards. The page background is #070A12. The header and the `dcDark` token are #090D16. Cards are #111827. Other colours: DC blue #0476F2, Absolute red #E11D48, gold #F59E0B, and Marvel red #EC1D24 on the Marvel tracks. Emerald marks a story or issue as read (and is also the DC trade-paperback badge). Amber is the 'Next up' line (and is also the single-issue badge). Marvel story cards are still drawn CSS covers. On the DC track the big volume card shows a Comic Vine trade cover, and falls back to the drawn card if that picture fails (see Trade paperback covers). Each issue line shows a Comic Vine thumbnail (see Cover thumbnails).
- DC data: a hard-coded list `READING_DATA`. Each entry has id, order, era, format (`TPB` or `Single Issues`), title, subtitle, whatYouNeedToKnow, issues, coverTheme and ultraSearch. The recaps aim at about 25–50 words. In the DC file they run from 22 to 52 words.
- `ultraSearch` on a DC entry is a search phrase, not a full web address. The page turns it into `https://www.dcuniverseinfinite.com/search?q=` plus that phrase.
- Marvel entries use the same shape. Every Marvel link opens `https://www.marvelcomicsapp.com/`. On 17 Nov 2026 the addresses `/search` and `/search?q=spider-man` both returned 404, and issue pages use a private number (`/issues/2578`), so there is no confirmed search address. The button says so.

## How progress is saved
- Only in the browser (localStorage). Separate for each device and browser.
- DC key, unchanged: `dc_ultra_tracker_2025_2026_v1`.
- DC 1990 key: `dc_1990s_tracker_v1`.
- Marvel 1990 key: `marvel_1990s_tracker_v1`.
- Marvel 2025 key: `marvel_2025_tracker_v1`.
- The last track chosen is remembered under `reading_tracker_active_track_v1`. That key is not the progress. On Marvel 2025, the Story arcs / Event order choice is remembered under `reading_tracker_event_view_v1`. That key is not the progress either, and Backup JSON does not include it.
- Ticks are saved by entry id and the issue's position in its list (for example `vol-01::0`, `d90-01::0` or `m90-01::0`). Never reorder or rename existing entries or issues. Some DC 2025 lines are ranges, such as `Deathstroke: The Terminator #1–5`, and each line is one tick. DC 1990 lines are single issues.
- The completion percentage is based on finished entries, not on individual issues. The issue count is shown beside it.
- 'Backup JSON' downloads all four tracks (still version 2, with the DC 1990 key added). 'Restore' replaces only the tracks that are in the file. An old DC-only backup still works: it replaces the DC 2025 track and leaves the others as they are. A backup from before the DC 1990 track leaves that track as it is. Tony should back up before any big update.

## Cover thumbnails
Each issue line shows a small cover from Comic Vine. Only public image links are stored, in a `COVERS` constant in index.html. There is no API key in the repo, and one must never be added.

The shape is `{ base, note, tracks: { dc, dc1990, marvel1990, marvel2025 } }`. Those track names are the same as `TRACK_KEYS`, so no extra mapping is used. DC 1990 covers are filled: 274 of 274 issue lines. Swamp Thing #91–102 come from the Swamp Thing 1986 Comic Vine volume. A key is the same as a tick: `entryId::issueIndex`. For example, on the DC track, `vol-03::0` is Absolute Batman #1. The index is the position in that entry's `issues` array. The thumbnail address is `base` plus the stored path (about 104×160). The larger picture in the lightbox is that same address with `scale_avatar` replaced by `scale_medium`.

`COVERS` has to be refreshed whenever issues are added or the order of an entry's issues changes. That includes the next year of either 1990s track (1991). Reordering issues would point a cover at the wrong line. One DC 2025 line has no cover: `vol-36::6`, The Flash 2025 Annual #1. Every DC 1990 line has a picture. A line with no picture, and any picture that fails to load, shows a plain placeholder in the track colour (DC blue or Marvel red). Tapping a thumbnail opens the larger cover and does not change the tick.

## Trade paperback covers
The big volume card on the DC track shows a trade cover from Comic Vine. Only public image links are stored, in a `TPB_COVERS` constant in index.html. There is no API key. Marvel tracks are unchanged and still use the drawn card.

The shape is `{ base, note, volumes }`. Each key is an entry `id`, such as `vol-03`, and the value is `{ path, source }`. The card picture is `base` plus `path`, with `scale_avatar` swapped for `scale_small` (about 417×640). Tapping the card opens the same lightbox as an issue thumbnail, using `scale_medium`, and does not mark the volume read. If the picture fails to load, the drawn colour card is shown instead.

`source` is `tpb` when the picture is the collected edition, and `issue1` when it is the first issue instead. Those cards show a small 'Issue #1 cover' tag. 24 trades are not on Comic Vine yet, so they use that first-issue cover and can be refreshed later. Five single-issue entries also use the first issue, which is the right picture for them.

Flag for Tony: `vol-19` is titled Titans Vol. 3: Out of the Shadows. Comic Vine says 'Out of the Shadows' is Titans Vol. 1, and Vol. 3 is 'Hard Feelings'. The title was not changed. That card uses the issue #1 cover rather than a guessed trade.

## Rules
1. Code changes go only through a cloud coding agent and a pull request. Never edit on Tony's Mac.
2. No merge and no deploy without Tony's explicit OK in chat. Merging means going live.
3. No secrets in the repo. It's public.
4. Only one assistant changes this app at a time.
5. Never invent results. Flag anything unverified, especially comic recaps and issue lists.
6. Keep the UI clean, friendly and in British English.
7. Keep the Status section up to date.

## Status (6 Dec 2026, evening)
- Marvel 2025 has an Event order for One World Under Doom, beside the existing story-arc list. February 2025 and March 2025 follow the official “Witness the Reign of Doom!” checklist from Tony’s copy, in that order. They are labelled official, with a short source note and a link to Marvel’s series reading list. That Marvel.com list is grouped by series, not month by month.
- No month after March is shown as official. April onwards is an empty note. Later issues of One World Under Doom reprint the same checklist page, and those pages still need to be copied in. The story-arc list still has the later issues of each series.
- Three checklist issues were not on the track. They are new entries at the end, so earlier ticks stay put: `m25-24` X-Factor (2024) #7, `m25-25` Weapon X-Men (2025) #1, and `m25-26` Storm (2024) #5. Their recaps follow Marvel’s solicits and have not been checked against the finished comics. Existing entry ids, issue order and storage keys are unchanged.
- A tick in Event order uses the issue’s existing key. NYX #9 stays on `m25-15`, Amazing Spider-Man #69–70 stay on `m25-02`, and Fantastic Four #29–30 stay on `m25-03`. One tick updates both views.
- Marvel 2025 is now 26 story arcs and 117 issue lines. The three new lines have public Comic Vine thumbnails. There is no API key in the repo.
- On-sale dates in Event order were checked against a Marvel.com issue page, Marvel.com’s release calendar, or a Grand Comics Database on-sale date.
- Tony should use Backup JSON on the live site before this is merged. Do not merge without Tony’s explicit OK.

## Status (6 Dec 2026)
- DC 1990 covers are done: 274 of 274. `COVERS.tracks.dc1990` is filled. Swamp Thing #91–102 come from the Swamp Thing 1986 Comic Vine volume. Lists, entry ids, issue order and storage keys are unchanged. There is no API key in the repo.

## Status (5 Dec 2026)
- DC 1990s track added, modelled on Marvel 1990. One year at a time. This version has 1990 only: 83 arcs, 274 issue lines. Storage key `dc_1990s_tracker_v1`. The first entries are `d90-01` onwards. Later cards use `d90-51` onwards. Those ids stay put. The displayed order numbers follow the reading order, so they are not the same as the id. The other tracks' ids, issue lists and storage keys are unchanged.
- It is a reading order for 1990, not every comic with a 1990 cover date. The superhero year covers Superman (the three monthlies, plus Starman #28 because Krisis of the Krimson Kryptonite needs it), Batman, Detective Comics, Legends of the Dark Knight, Justice League America and Justice League Europe, the Flash, Green Lantern (Emerald Dawn's 1990 chapters and the new monthly), Wonder Woman, New Titans, the Five Years Later Legion, Doom Patrol, World's Finest, Green Arrow, Suicide Squad, L.E.G.I.O.N. '90, Hawkworld and The Demon. Story 1 is the spoiler-light briefing for where the DC Universe stands going into 1990.
- Chapters cover-dated 1991 are left out on purpose. That includes Green Lantern #8, Legends of the Dark Knight #14–15 (the end of Prey), the later Detective Comics chapters of Dark Knight, Dark City, New Titans #72 onwards (the rest of Titans Hunt), Doom Patrol #40–41, Wonder Woman #50, the Robin mini-series, Hawkworld #7, The Demon #7, Suicide Squad #49, Swamp Thing #103, Animal Man #31, Sandman #22 onwards (the rest of Season of Mists), and The Books of Magic #2–4.
- Sandman, Hellblazer, Swamp Thing, Animal Man and The Books of Magic are grouped after the superhero year. They were suggested for mature readers. Shade is not included.
- Also still not listed, so this stays a reading order rather than a full catalogue: Captain Atom, Starman (except #28), Doctor Fate, Hawk and Dove, Firestorm, Checkmate, The Question, Blackhawk, Huntress, Lobo #1–2, and annuals that are not part of a listed story (including Adventures of Superman Annual #2, which the L.E.G.I.O.N. annual follows, Batman Annual #14, Detective Comics Annual #3, The Flash Special #1, the Justice League annuals, Legion of Super-Heroes Annual #1 and New Titans Annual #6). Green Arrow #34 is listed, but the title index gives it no story title, so the note does not describe a plot.
- Cover thumbnails for the DC 1990 track were empty on this date. They were filled on 6 Dec 2026. See the status above.
- The tab is 'DC 1990s →', second in the row. It uses the DC blue chrome and DC Universe Infinite search. The format filter stays hidden, as on the Marvel tracks. The page still remembers the last track.
- The next DC year to add is 1991. Add it in its own pull request when Tony nears the end of 1990. The next Marvel year is still 1991, in its own pull request.

## Status (20 Nov 2026)
- DC volume cards now show a Comic Vine trade cover from `TPB_COVERS` (public links only). 24 trades not yet on Comic Vine use the first-issue cover, tagged 'Issue #1 cover', and can be refreshed later. `vol-19` (Titans Vol. 3: Out of the Shadows) may be the wrong title: Comic Vine says 'Out of the Shadows' is Titans Vol. 1, and Vol. 3 is 'Hard Feelings'. The title was not changed. See Trade paperback covers.
- Cover thumbnails are on every issue line, from public Comic Vine image links stored in `COVERS`. Lists, entry ids, issue order, names and storage keys are unchanged. One DC line has no picture: The Flash 2025 Annual #1 (`vol-36::6`). See Cover thumbnails.
- DC track: still the default. The list is unchanged: 57 entries, 326 tickable issue lines (51 trades and 6 single-issue entries). The storage key is still `dc_ultra_tracker_2025_2026_v1`.
- Three-track switch is on the live site as of this date. Tracks: 'DC 2025 →', 'Marvel 1990s →', 'Marvel 2025 →'. The page remembers the last one. Counts, the progress bar, Next up, era filters and search follow the selected track. The trade / single-issue filter is hidden on the Marvel tracks, because those lists are single issues only.
- Marvel 1990: 29 arcs, 99 issue lines. Key arcs for Amazing Spider-Man, Spectacular Spider-Man, the 1990 Spider-Man series, Uncanny X-Men, X-Factor, New Mutants, Avengers, Fantastic Four, Thor, Captain America, Iron Man and Wolverine. It is not every issue published in 1990. Chapters cover-dated 1991 are left out on purpose, including the last three chapters of X-Tinction Agenda, the last three issues of Armor Wars II, and Fantastic Four #348–349.
- The next Marvel year to add is 1991. Add it in its own pull request when Tony nears the end of 1990.
- Marvel 2025 onwards: 23 arcs, 114 issue lines. A starter list covering One World Under Doom and its main tie-ins, the 2025 Amazing Spider-Man launch, X-Manhunt, the Giant-Size anniversary, Hellfire Vigil, the spine of Age of Revelation, and the opening of Shadows of Tomorrow. Later issues of the ongoing 2026 books are not listed yet.
- Marvel data source: the Marvel Comics app powered by WEBTOON (launched 16 Nov 2026; it replaces Marvel Unlimited, which closes 7 Dec 2026). It has no public API and no export, and its terms ban scraping, so the lists are hand-curated from Marvel and reference pages, and ticked by hand.
- Anything still uncertain is written in the Marvel pull request. Do not treat a gap as a fact.
