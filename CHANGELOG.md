# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.14.4] - 2026-12-30

### Changed

- No change to the package itself. The packages locked for its development are updated, with security fixes for pyarrow, filelock, and soupsieve.

## [0.14.3] - 2026-11-13

### Changed

- Development tooling follows the repotemplates 0.15.0 release: ruff 0.17.3, newer SHA-pinned CI actions, and updated Renovate and workflow guide links

## [0.14.2] - 2026-11-01

### Added

- `perspectives`, `recent_posts`, `top_stories`, and `local_news` rows now cover the cards Google defers. A `requests` capture holds those cards only as inline `jsl.dh` script text, including carousel cards past the first few and posts in collapsed topics, so they were dropped. These parsers now fill their own placeholders first. A browser capture has already run the scripts, and a placeholder that holds content is left alone.
- A match header's deferred highlight clips are now in the `knowledge` row's `details.urls`, each with `visible: false`.
- `details.section_heading` and `details.section_summary` on a card in a collapsible section of a carousel, such as "Christian McCaffrey suffers thigh injury".
- `details.author_url` on an embedded post, which links its author apart from the post.
- `details.key_moments` on a `videos` or `general` video row, one entry per moment with its `seconds`, `title`, and `url`. A `requests` capture holds these only as inline script text, along with the video card behind `details.channel` and `details.publish_date`, which these rows now fill too.
- `features.deferred_calls` and `features.deferred_read`, the `jsl.dh` calls on a page and how many could be read. A share read that falls across a crawl means Google changed the format and deferred results are going missing. A rename of the call itself shows as `deferred_calls` falling to zero.
- `ai_overview` entries in `details.sources` now take their `title`, `snippet`, and `publisher` from the source card when no payload gives them, as on most `requests` captures, where they were empty. A video's card also adds `channel` and `duration`.
- An `ai_overview` row now reads the whole answer on a `requests` capture. Parts of it, down to single list items and whole sections, sit in deferred fragments, and were cut off: about half the answer text on the pages checked. `details.sections`, `citations`, `sources`, and `follow_up` grow with it, so text and counts from earlier parses of these captures are low.
- `products`, `images`, `buying_guide`, `most_read_articles`, `locations`, `twitter_cards`, and `short_videos` now read their deferred content on a `requests` capture: more rows, a buying guide's answers, and a short video's channel and date. Row counts for these types rise on those captures.
- `details.source_tray` on an `ai_overview` row, the hidden list of source links each with `visible: false`. On a `requests` capture it holds more than `details.sources`, which it overlaps, so count one or the other.

### Changed

- 2026-10 post cards now fill `cite` from their attribution line, such as "oursf49ers · Instagram".
- Embedded posts now record `details.timestamp`.
- `details.visible` is now `false` on a `perspectives`, `recent_posts`, `top_stories`, `local_news`, or `latest_from` card that Google marks `data-init-vis="false"` or that sits in a collapsed section. These cards are not on screen when the page loads, and browser captures now flag them too, so counts filtered on `visible` change.
- A row identical to another in its component in every field but `sub_rank` is now dropped, and the rest renumbered. Google sometimes shows the same image twice in one block. A repeat that differs in anything, such as a post in two sections, stays.
- A `videos` row's `title` is now the title alone. Its source line, such as "YouTube · A channel 6 minutes, 55 seconds 2 weeks ago", moved to `cite`, unless the row has a different cite of its own, so anything matching or grouping on `title` or a videos `cite` changes.
- `ad` carousels now keep cards not yet shown, with `details.visible: false`, where they used to drop them. Ad row counts rise and `sub_rank` moves for any consumer that counts every row.
- `images` rows now record `details.visible: false` under an inline `display:none` or on `data-init-vis="false"`, such as the tail of a "more images" block.

## [0.14.1] - 2026-10-29

### Changed

- The browser backend waits for an AI overview that is still generating before it captures the page, up to 15 s. An overview has finished when its container carries `data-loaded="1"`. Before, the capture waited only for a quiet network, up to 8 s, and saved slow overviews, such as the conversational answers Google gives "Tell me about {name}" queries, at their "Thinking" stage, where they parse as `not_loaded`. Pages without a generating overview are unaffected. Each wait is logged as a DEBUG `ai_wait` event with the time the overview took to load, or that the cap passed.

## [0.14.0] - 2026-10-29

### Added

- `start` on `SearchEngine.search()` and `SearchParams` sets Google's result offset. Multiples of 10 land on page boundaries; other values slide the window, and `None` or `0` selects the first page. Each call fetches one page, parsed as its own SERP with ranks starting at 0.
- The `start` field on the SERP record saves the requested offset, and the `search` log event carries it when set.
- `ws-demo search --start N` fetches a page at the given result offset.

### Removed

- `num_results` on `SearchEngine.search()` and `SearchParams`. Google stopped honoring `num` in September 2025 and [confirmed that it does not support a results-per-page parameter](https://searchengineland.com/google-search-confirms-it-does-not-support-the-results-per-page-parameter-462244). Passing `num_results=` to `search()` now raises `TypeError`. `start`, `ai_expand`, and `headers` are now keyword-only, so a positional `num_results` also raises `TypeError`.

## [0.13.1] - 2026-10-28

### Changed

- The browser backend's WARNING `capture` event for a capture without `#search` carries the search's `qry` and `loc`, so the log line says which search it was
- An empty `ai_overview` whose body had not loaded when the page was captured is `sub_type="not_loaded"` instead of `unavailable`. Both decline messages ship hidden on every AI overview page, so the old rule could not tell a decline from an overview the page's script had not yet streamed in. `unavailable` now requires a decline message that is shown. Requests-backend captures, which never run that script, and browser captures taken too early land in `not_loaded`; every `unavailable` row in the test corpus moves there. Callers that count `unavailable` as declines will see most of those rows move to the new label

## [0.13.0] - 2026-10-28

### Added

- `has_search` on the response and the SERP record: whether the captured HTML holds the `#search` results container. It is `False` for a challenge page, an empty capture, or a SERP shell, so a caller can retry without parsing first. The browser backend also logs a WARNING `capture` event when it captures a page without `#search`

### Changed

- The `captcha` feature is keyed on challenge markup instead of the word "CAPTCHA" in the page text: the `/sorry/` page's form, a reCAPTCHA container or frame, and the in-page "Captcha Dialog" overlay (a frame of a `/sorry/` page shown over a SERP with results). A SERP whose result snippet quotes a site's form ("protected by reCAPTCHA") is no longer flagged, and the overlay, which was not detected before, now is. The `/sorry/` redirect URL still flags it independently. Callers that branch on `captcha` will see fewer flags on normal SERPs
- `update_locations_file` pulls the oldest listed geotargets release newer than the ledger instead of only the newest, so a caller that loops until it returns `None` records every release, one at a time, in order. When the ledger's last release is older than every release the page lists, it prints a warning naming the gap. New `get_release_urls` lists every dated release link on the page, oldest first, and `get_latest_url` returns the last of them
- The weekly locations job runs on `dev`, commits each new release separately, and merges its own pull request, so a release can no longer be replaced by a newer one while its pull request waits

### Fixed

- The browser backend waits for the SERP to finish loading before capturing it, instead of fixed 2 s sleeps before and after the `#search` wait, which together took 4 s on every request. A SERP that replaced itself in that window was captured as an ~80 KB shell without `#search` or raised "the page is navigating"; the capture now waits for load and for the network to go quiet (up to 8 s), re-checks `#search`, and retries the read while the page is still navigating. The quiet wait covers a streamed AI overview, which can keep loading for about 5 s after `#search`, and ignores the speculative prefetches of result links (`Sec-Purpose: prefetch`), which Chrome can hold open for about 10 s and which kept the browser driver's own network-idle wait from ending on about a fifth of SERPs
- One engine reused across queries could record the previous query's SERP, or a late navigation of it, under the next query. Each request now starts from a blank page, and the page is replaced when the previous SERP's navigation interrupts that reset
- `ai_expand` waits up to 5 s for the show-more click and for the control's `aria-expanded="true"` instead of a fixed sleep (a control without `aria-expanded` still gets a fixed 2 s), and logs its outcome as a DEBUG `ai_expand` event (`expanded`, `unconfirmed`, `not_expanded`, `no_control`, `click_failed`, or `capture_failed`), so a missed click is distinguishable from a SERP without an AI overview

### Security

- `brotli>=1.2.1`, past the decoder out-of-bounds write in 1.2.0 (GHSA-9v8h-qqgm-4m35); the lock also moves the dev-only `virtualenv` past GHSA-cx6f-vjhg-g3cc

## [0.12.3] - 2026-10-26

### Added

- Sponsored listing carousels in the 2026-10 layout ("Sponsored tickets & tours", "Sponsored hotels", "Sponsored events": `role=listitem` cards in `#tads`) are parsed as `ad`/`carousel` rows with title, url, and the sponsored hotel carousel's price / source / rating `details`, plus the block heading as `details.heading`; every such block had returned "no subcomponents parsed". Hotel cards link to `#`, so their url is `None`
- Vehicle ad carousels (`g-inner-card.mDwMqb` cards) are parsed with title, url, and the price / MSRP / condition / seller / location rows as `text`; every field of their rows had been empty
- The 2026-10 "Complementary Results" right-hand panel parses its `lab/fact/*` rows as `side_bar`/`fact` rows, with the fact's source as `details.source`, and its level-3 sections ("People also search for", "Listen", "About", ...) as `side_bar`/`links` rows; the panel had returned "no subcomponents parsed". Older right-hand panels gain the level-3 sections they used to drop. A level-3 section keeps only links no earlier row of the panel carries, and one without links is skipped
- A right-hand link whose anchor has no text takes the text of the list item it sits in (the name beside a "People also search for" card)
- "Reserve a tee time" and "Book an appointment" booking widgets are typed `knowledge` instead of `unknown`
- An `ad` sub-type `place` for local place ads: a `div[data-text-ad]` unit that is only a place card (business name, rating, address, "Website" / "Directions" buttons), with no landing URL or display URL

### Fixed

- Text ads with a place card had no url or description: a location-extension ad now takes its url from the `a[data-pcu]` link, a local place ad (sub-type `place`) from its first action button ("Website"), and both read their description from `div.aDWSGc`; the place ad's title drops the trailing whitespace of its "Why this ad?" affordance
- Entity facts (`lab/fact/*`) in the "Featured results" band took their last text fragment as the value, which was the fact's source ("Year: <source>") or its second line ("Born: Ulm, Germany"); the value now keeps both lines ("Mar 14, 1879 · Ulm, Germany") and every list entry ("Andrea Swift, Scott Kingsley Swift"), and the source moves to `details.source`

### Changed

- Row-count change for `perspectives`, `recent_posts`, `latest_from`, and `local_news`: carousel cards not yet loaded at capture (empty `role=listitem` placeholders with no text or link) no longer parse to rows with `title`, `url`, `text`, and `cite` all `None`; a carousel holding only placeholders parses to the "no subcomponents parsed" error row. In captures from 2026-07 on these placeholders outnumber the loaded cards, so per-type row counts drop; reparse earlier captures with this release before comparing them with later ones

## [0.12.2] - 2026-10-26

### Added

- Top stories in the 2026-10 layout (`g-section-with-header.yG4QQe`, one `a.aJWbwf` per card in both the vertical list and the `div.MmyPhf` clusters) are parsed with title, url, and source; every component in that layout had returned "no subcomponents parsed"
- Top-stories cards, and the perspectives, recent-posts, latest-from, and local-news cards that share their parser, record the source name (`div.MgUUmf`) as `cite` and the story age ("8 hours ago", `div.OSrXXb`) as `details.timestamp`
- Text ads in the 2026-10 layout (`div[data-text-ad]` without the `div.uEierd` wrapper) are parsed as `ad` rows with title, url, display url, description, and `div.qmaLCb` sitelinks, keeping the `standard`/`submenu` sub-types; the same block rendered mid-page outside `#tads`/`#tadsb` (root `div.yhQgZb`) is typed `ad` instead of `unknown`
- The "Featured results" band rendered as `div[role=group]` (film and person pages) is typed `knowledge`/`featured_results` instead of `unknown`, and its inline trailer becomes a `video` row carrying the video title
- A sports "Bracket" module is typed `knowledge`

### Fixed

- The AI-overview "Thinking" / "An AI Overview is not available" banner, which the 2026-10 layout wraps in the `qTdDb` knowledge controller, was typed as an empty `knowledge` panel; it is `ai_overview`/`unavailable` again

## [0.12.1] - 2026-10-21

### Added

- AI overviews in the 2026-10 role-heading layout (a `div[role=heading]` title with a `div.mZJni` body under the `EYwa3d` controller, and no `Fzsovc` or `h2`) are classified as `ai_overview` and parsed, including their script-push payloads, instead of falling through to `knowledge_panel`
- A people-also-ask block whose first question ships its AI overview answer already expanded (the 2026-10 layout) keeps that answer as `details.answer`, with the question text and the main overview's fields, and the row carries `sub_type` `ai_overview`; source cards are scoped to that question
- An AI overview's closing follow-up prompt is kept as `details.follow_up` instead of being dropped from the body
- The 2026-10 flight-search widget, now headed "Search flights", is typed `flights` again by its `es75Cc` controller

### Fixed

- Right-hand-side knowledge panels rendered without the `kp-wholepage`/`knowledge-panel` wrappers (the `jOAHU`/`rhs_column` and `A6K0A` layouts, and "See results about" boxes) were dropped from the parse entirely; they are now routed to the `knowledge_rhs` parser via their `data-attrid` markers (13 corpus SERPs gain 76 `side_bar` rows), and any other non-empty `#rhs` content is kept as an `unknown` rhs component instead of vanishing
- Parsers no longer raise, losing the whole component, on an anchor without `href` (general top-menu, scholarly_articles, twitter_result, view_more_news) or on a news_quotes card with an unexpected number of children; a parser row that fails `BaseResult` validation becomes that component's error row instead of aborting `parse_serp`
- `general` submenu ratings parsed the selectolax node repr instead of the sibling text (rating `'<LexborNode'`), the rating regex matched the empty string, and a review count lost its leading digit when the text carried no bullet; `twitter_cards` legacy headers read the url from the `h3` (always `None`) instead of its anchor; `videos` description text was re-extracted without a separator (`TitleChannel`); `top_stories` emitted all-`None` rows for HTML comments inside `div.qmv19b` and parsed cards matched by two selectors twice; `ad` components hosting two layouts repeated `sub_rank` (now renumbered across the component, carousel ranks contiguous); the footer omitted-results notice nested in `#bres` was emitted twice; `general_questions` dropped the general row's own details when the PAA block was empty and never carried its `sub_type`
- AI overview `lDPB` script-push payloads decoded non-ASCII text as Latin-1 (`CafÃ©`) and left emoji as lone surrogates; they are now decoded as a JS string literal
- Extractor: whitespace-only `#tads`/`#tadsb`/`#atvcap` shells were emitted as empty ad components, padded accessibility labels (`<h2> Main results </h2>`) passed the bad-label filter, and the no-rso Twitter section selected the wrong wrapper (`css_first` matched the node itself)
- Classifier preconditions that were narrower than their classifiers: `products` now reaches `[data-attrid="apg-product-result"]` cards and the "Explore brands" heading, and the AI-overview `EYwa3d` banner no longer needs the `hdzaWe` wrapper class; `maps`, `events` and `covid_alert` (emitted by `knowledge_box`) are registered component types
- Requests backend: per-search `headers` no longer persist on the shared session for later searches, and the recorded `user_agent` is the one actually sent; `RequestsConfig.sesh` is a real optional field (a supplied session is honored; it was rebuilt on every access and leaked into `model_dump`)
- Patchright backend: `cleanup()` stops the driver even when closing the browser context fails, and a launch that fails at any step (driver start, browser launch, first page) closes whatever started and removes the temp profile immediately
- File IO (`write_lines`, `read_lines`, `load_html`, `save_serp`, `ws-demo show`) is UTF-8 regardless of locale and creates missing parent directories; the geotargets update job raises a clear error on an HTTP failure or a page without a geotargets link, and its CSV uses a newline-safe writer on Windows

### Changed

- `short_videos` reports an empty component with the no-subcomponents error like `videos`/`top_stories`; sponsored hotel cards and footer image cards with no data carry no `details` instead of a hollow `{"type": ...}` block
- `knowledge` panel text joins skip whitespace-only spans, so a `|`-joined text no longer carries empty `| |` entries (one corpus SERP changes)
- `Logger()` defaults to `file_mode="a"`, matching `LogConfig` (SearchEngine behavior unchanged); the SERP `version` stamp comes from `WebSearcher.__version__` rather than installed-package metadata
- `ai_overview` registers its `unavailable` sub_type and `knowledge_rhs` its `panel`/`fact`/`links` sub_types; `component_types` is complete for every type the classifiers emit
- Internal: shared `_slx.is_element`/`bounded_text`/`text_contains`, `_common.first_text`/`under_any` helpers replace per-module copies; `.attrs` replaces `.attributes` on CSS-selected nodes; the classifier chain table is built once at import
- Development tooling follows the project template's 0.11.7 release: ruff 0.17, pyrefly 1.4, and newer SHA-pinned CI actions

### Removed

- Dead code: `utils.start_sesh`, `generate_ssh_tunnels`, `exit_handler`; `ads.classify_ad_type`; `Component.to_dict`, `ComponentList.to_records`, the unused classify/parser override hooks and parser option parameters; the test-only per-section parser label dicts
- `SearchEngine.method`, a copy of the configured method kept beside the config; read `SearchEngine.config.method.value` for the same string

## [0.12.0] - 2026-10-16

### Added

- Persistent browser profiles for the patchright backend: a new `PatchrightConfig.clear_cookies` toggle (default `True`, the current behavior) lets a profile passed as `user_data_dir` keep its cookies between requests, a new profile directory is created with a `.gitignore` of `*` so its cookies stay out of git, and `ws-demo search`/`searches` take `--user-data-dir [PATH]` (bare flag: `./.ws_profile`), which also keeps cookies. A `~` in `user_data_dir` is now expanded (plan 054)
- `ws-demo search`/`searches` take `--leave-open`, which keeps the browser window open after the run until Enter is pressed, e.g. to solve a CAPTCHA by hand while warming a profile

### Changed

- Require `selectolax>=1.0.0` (from `>=0.4.10`). WebSearcher already used only the lexbor backend, so its API and parsed output are unchanged (snapshot suite byte-identical). Parsing the 102-SERP fixture corpus is about 47% faster (corpus total 828 ms vs 1569 ms on selectolax 0.4.13, same-session A/B), mostly from faster HTML parsing and CSS matching. Note for applications that also use selectolax directly: 1.0 removed the Modest backend (`selectolax.parser` now raises `ImportError`) and `parse_fragment()`, so such code must move to `selectolax.lexbor` before upgrading (plan 059)
- Dev tooling: parse benchmark rows in `tests/benchmarks/results.jsonl` record the installed `selectolax_version`
- A search that lands on a `/sorry/` CAPTCHA page now logs a WARNING `captcha` event (either backend) instead of patchright's ERROR `#search` timeout traceback, and the `ws-demo` `search`, `headers`, and `locations` commands print a CAPTCHA notice instead of only "(no results)". Known gap: a CAPTCHA dialog overlaid on an otherwise normal SERP is not yet flagged as `captcha`

### Fixed

- A patchright `SearchEngine` left open at interpreter exit is now closed by an `atexit` hook (weak reference; `close()` unregisters it). The `__del__` fallback often never ran at exit, leaving the temp browser profile behind, and when it did, the close failed with an `EPIPE` trace from the driver. Call `close()` (or use `with`) to close a browser mid-run; the hook does not run in processes that end via `os._exit`, such as `multiprocessing` pool workers
- Dev tooling: the parse benchmark no longer runs out of memory on a full corpus run. Timing pauses the garbage collector, and each parse leaves reference cycles that hold its document tree, so they piled up across SERPs; it now collects (untimed) after each SERP. On the current corpus this also lowered measured parse times by about 10-15%, so compare new benchmark rows only with rows recorded after this fix

## [0.11.6] - 2026-10-14

### Changed

- Type the whole package under pyrefly's strict preset (explicit type arguments on every `dict`/`list`, annotated parser and extractor signatures); annotations only, with the parser snapshot suite unchanged
- Packaging: the project URLs use `https`, and the sdist allowlist is root-anchored
- Dev tooling: synced CI, pre-commit, and tool config to proj-template 0.11.2 (ruff 0.17, a branch-coverage floor in CI, and the 3.12/3.13 CI cells now actually run on those Python versions)

### Fixed

- Fix the requests backend's error path storing raw `bytes` in the `str` `html` field of a search response: on a failed content decode it now stores `response.text`

### Security

- Relocked `urllib3` (2.8.0), `soupsieve`, and `virtualenv` past published advisories; the lockfile governs the repo's dev and CI environments, not installs from PyPI

## [0.11.5] - 2026-07-11

### Changed

- **Breaking (logging):** `import WebSearcher` no longer configures logging as a side effect. Ten modules ran `Logger().start()` at module scope, attaching the JSONL `StreamHandler` to the root logger and forcing root to DEBUG on bare import -- silently swallowing a later `logging.basicConfig(...)` in the importing application (root already had a handler, so `basicConfig` no-ops) and raising verbosity process-wide. Those modules now use plain `logging.getLogger(__name__)` loggers and the package installs a `NullHandler` on its own logger -- the standard library pattern: root belongs to the application, and a `basicConfig` after import now takes effect. Import likewise no longer force-sets third-party logger levels (`requests`/`urllib3` to WARNING, `asyncio`/`chardet.charsetprober`/`parso` to INFO), so an application whose root logger runs at DEBUG will now see e.g. `urllib3` connection chatter from the `SearchEngine`-free HTTP helpers (`download_locations`) unless it sets those levels itself; crawl runs still apply them. Parse-only use (`parse_serp`, `load_html`, classifiers, extractors, and the `ws-demo parse`/`show` subcommands) is now fully silent -- including warnings and parse-error lines that previously printed as JSONL to stderr, since the `NullHandler` also suppresses Python's `lastResort` fallback -- until the application configures logging; parse-error markers still land in the parsed rows either way. Crawl-time logging is unchanged: constructing a `SearchEngine` still configures the full JSONL crawl log (console and file sinks, foreign-log capture included) exactly as before (plan 057)

## [0.11.4] - 2026-07-10

### Changed

- Parse micro-optimization (byte-identical, snapshot-pinned): replaced the classifier chain's sequential `css_first` boolean-OR probes with a single comma-union `css_first`, so selectolax runs one short-circuiting subtree walk per classifier instead of N independent walks (plan 056)
- Dev tooling: bumped the SHA-pinned GitHub Actions to their latest releases

### Fixed

- Recover the result-count/time estimate on SERPs where the `#result-stats` div is injected client-side and so is absent from the static markup: a fallback now scans the inline `<script>` bodies for the escaped copy Google emits there (e.g. `result-stats\">About 0 results\x3cnobr> (0.19s)`) and feeds it to the existing count/time regexes, so `features` carries the estimate exactly as it would from the rendered div. Both the regex (`_extract_from_html`) and structural (`_extract_from_soup`) paths use the fallback; new fixtures and coverage tests pin it

## [0.11.3] - 2026-07-09

### Added

- Classify knowledge-panel and image related-entity carousels as `searches_related` instead of letting them fall through to `unknown` (or an empty-shell `general` row). Four aria-level-2 heading labels -- "Search instead for", "Other people search", "You can also search for", and "People also search in Images" -- are registered on the `searches_related` component type (with their dynamic sub_types declared); these carousels are already rows of `a.ngTNl` `google.com/search?q=` query links the existing parser extracts, so only the heading labels were unregistered. The change is additive `header_texts` on a main-section type (the did-you-mean "Search instead for:" `notice` is header-section and classified on a separate path), so existing corpus snapshots are unchanged; a new parametrized coverage test pins every heading

## [0.11.2] - 2026-07-08

### Added

- Parse the true-empty no-results card ("Your search - `<qry>` - did not match any documents." plus its "Suggestions:" body) and the 32-word query-truncation card ("... was ignored because we limit queries to 32 words.") as `notice` components (`sub_type="no_results"` / `sub_type="query_truncated"`) carrying the card title and text, instead of the previous boolean feature flags. A new `extract_status_notices` pass picks up the structural `div.card-section` cards Google renders in `#topstuff`/`#botstuff` outside the `#oFNiHe` notice widget, scoped so the low-relevance in-`#rso` "did not match any documents" banner stays typed separately. New fixture SERPs and coverage tests pin both cards

### Changed

- **Breaking (output):** renamed the `features.notice_server_error` flag to `features.server_error` (bare error-page chrome stays a page-state flag, not a component)
- **Breaking (output):** renamed the `general` host-group sub-result `sub_type` from `subresult` to `indented`; consumers filtering on the old value must switch

### Removed

- **Breaking (output):** removed the `features.notice_no_results` and `features.notice_shortened_query` boolean flags -- both notices now surface as `notice` components (see above), so consumers reading the flags must switch to scanning components for `sub_type` `no_results` / `query_truncated`

### Fixed

- Capture `div.d4rhi` host-group sub-results nested *inside* a `div.g` main result (the 2023+ "second result from the same host", stacked/indented under it) -- the `div.g` branch previously returned before the sub-result branch and silently dropped them; each nested block is now emitted as its own organic result (`sub_rank` 1, 2, ...)

## [0.11.1] - 2026-07-08

### Added

- Broad parser-coverage pass classifying the large majority of previously-`unknown` components across the crawl corpus. New component types: `gallery` (JS-hydrated discovery gallery), `places_nearby` ("Explore places nearby" carousel), `datasets` ("Datasets" search module), `refine_by` and `shopping_ideas` (faceted product-filter and product-category chips), and `articles` (entity-panel "Articles" module). Extended types: `knowledge` gains the left-bar dictionary panel plus hotel, entity, sports, and attribute submodules; `recipes`, `recent_posts`, `top_stories`, and `election_dates` gain new carousel and heading variants; `images` parses left-bar and inline thumbnail strips; `products` types JS-hydrated tray carousels; `flights` handles bare-`<h2>` status widgets; and `locations` matches multi-span hotel-carousel headings. All rules are additive and end-of-chain, so existing corpus snapshots are unchanged -- the only same-row changes are hollow `general`/`unknown` shells upgraded to typed rows with content. New fixture SERPs and coverage tests pin every path
- Classify the standalone AI-overview loading/unavailable banner as `ai_overview`/`sub_type="unavailable"` (previously `unknown`)

### Changed

- Drop bare accessibility section-heading shells ("Web results", "Ads", and "Description") at extraction instead of surfacing them as empty `unknown` rows

### Fixed

- Capture modern ad sitelinks (bare `a.ynAwRc` anchors) as `ad/submenu` instead of silently dropping them, and the "Sponsored results" ad unit embedded in the "Find related products & services" module
- Close the browser in the `ws-demo` CLI run path, and enable the Chrome sandbox in the patchright backend

## [0.11.0] - 2026-07-04

### Added

- Added `SearchEngine.close()` for deterministic teardown of the searcher backend (closes the browser window / HTTP session), and made `SearchEngine` a context manager (`with ws.SearchEngine() as se:`) that closes on exit

### Changed

- **Breaking (logging):** crawl logs are now emitted as JSON Lines only -- one structured JSON object per line. The text formatters (`minimal`/`medium`/`detailed`) and the `console_format`/`file_format` selectors are gone from both `Logger` and `LogConfig`, so every console and file sink emits the `jsonl` schema. Each line always carries `timestamp`/`pid`/`level` and adds only the keys that apply (`event`; `message`; `response_code`/`qry`/`loc` on search lines; `output` for tracebacks; `source` with `event="external"` for third-party logs), so consumers must read the optional keys with `.get(...)`. This retires the after-the-fact text-log parser for new crawls (plan 052)

### Removed

- **Breaking:** removed the `selenium` (undetected-chromedriver), `zendriver`, and `playwright` browser backends, leaving `patchright` (now the **default**) and `requests` (the no-browser HTTP path). Constructing `SearchEngine(method="selenium"|"zendriver"|"playwright")` now raises (the `SearchMethod` enum no longer defines them), the default backend changes from `selenium` to `patchright` (a bare `ws.SearchEngine()` launches patchright instead of undetected-chromedriver), and `SeleniumConfig`/`ZendriverConfig` and the `selenium_config`/`zendriver_config`/`playwright_config` kwargs are gone. **Migration:** pass `method="patchright"` (now the default); the default `channel="chrome"` drives an installed Google Chrome (`patchright install chrome` if missing), or run `patchright install chromium` and set `channel="chromium"` for the bundled browser -- either way the browser binary is a post-install step pip can't run automatically. The install footprint drops `selenium` + `undetected-chromedriver` and adds `patchright` (which bundles its node driver); `requests` is unchanged. This is plan 039's green-lit migration follow-up, now that plan 049 confirmed patchright runs headed on a no-display host via Xvfb (plan 051)
- Dropped the `ws-demo` `--headless` flag -- the browser backend must run *headed* (Chrome's own `--headless` is reliably blocked by search engines), so the flag only exposed a non-working path for live collection; the `PatchrightConfig(headless=...)` passthrough is unchanged

## [0.10.2] - 2026-06-21

- Documented running the browser backends without a GUI -- on a headless server, CI runner, or container -- via an [Xvfb](https://www.x.org/releases/X11R7.7/doc/man/Xvfb.1.xhtml) virtual display (new README section). The browser backends must run *headed* (Chrome's own `--headless` is reliably blocked), so a no-display host needs a virtual display; confirmed end to end with the `patchright` backend (plan 049)

## [0.10.1] - 2026-06-21

- **Breaking (internal):** reorganized the flat parse modules into a single `WebSearcher.parsers` package -- `parsers.py` -> `parsers/parse_serp.py`, `component_parsers/` -> `parsers/components/`, and the top-level `component_types`/`components` modules folded in. Public entrypoints are unchanged (`import WebSearcher; WebSearcher.parse_serp`, and `from WebSearcher.parsers.parse_serp import parse_serp`), but deep imports of the old flat paths must switch (`from WebSearcher.parsers import parse_serp` -> `from WebSearcher.parsers.parse_serp import parse_serp`; `WebSearcher.component_parsers.<x>` -> `WebSearcher.parsers.components.<x>`)
- Hardened the parse pipeline (output byte-identical, pinned by the snapshot suite): every component is now classified before any is parsed, so the two DOM-mutating parsers (`general`, `ai_overview`) can no longer make a later component's classification depend on parse order; `Component.to_dict()` returns a shallow copy so callers can't mutate the live attribute table; and the local next-sibling walk is replaced by the shared `_slx.next_sibling` helper
- Dev tooling: dropped the `snakeviz` and `ipykernel` dev dependencies, fully evicting transitive `tornado` (which carried four open advisories) -- benchmark profiling now uses the stdlib `pstats`. Also added `.github/copilot-instructions.md`, made the README framing generic with the demo version aligned, and pointed the locations demo's geotargets download at the demo data dir

## [0.10.0] - 2026-06-20

- Reliable block/CAPTCHA detection: Google's `/sorry/` block redirect is now detected from the response URL (`utils.is_sorry_redirect`), not just the literal "CAPTCHA" in the page text. `parse_serp` accepts an optional `url` that feeds `features["captcha"]`, and `SearchEngine.parse_serp` passes it automatically. The browser backends (`selenium`, `patchright`, `playwright`, `zendriver`) now capture the live URL and rendered HTML when the `#search` wait times out (only when navigation actually moved off the prior page, recording the real HTTP status e.g. 429), and the `requests` backend records the final post-redirect URL -- so a challenge page is saved instead of discarded. `SearchEngine.parse_serp` also resets the previous parse each run so a swallowed error can't leave a stale `captcha` flag on the wrong query, and the `ws-demo searches` CAPTCHA guard now fires on a redirect block
- Added `update_locations_file` (alongside `download_locations`): downloads the latest Google geotargets CSV to one stable path and appends a row to an append-only ledger, change-detecting on the upstream filename's embedded release date so an unchanged upstream is a no-op. Runnable as `python -m WebSearcher.locations`; the repo now tracks both files (history seeded from a 26-snapshot archive spanning 2018-2026) and a weekly GitHub Actions cron refreshes them via a `data`-labeled PR
- Richer parsed output under the two-tier result schema: right-hand knowledge-panel entity facts now parse to `side_bar` rows with `sub_type="fact"` (label in `title`, value in `text`, source/links in `details`) instead of being dropped or flattened; video `details` are enriched from the hidden `evlb_*` "About this result" cards for `general[sub_type=video]`, `videos`, `top_stories`/`perspectives`, and `short_videos`; a `details["visible"] = false` flag marks items under inline `display:none` lazy-render containers; and item `timestamp` (relative date) is recorded in `details` for `news_quotes`, `twitter_result`, `view_more_news`, and `videos`. The `knowledge` panel `details` converged with the schema (keys only when informative, singular `img_url` -> a 1-element `img_urls` list), and a non-empty `details` always carries a `type`
- **Breaking (output):** moved the per-result `error` field into the `details` extras bucket -- a parse failure now surfaces as `details = {"type": "item", "error": "<message>"}`; read `r["details"]["error"]` (guarding `details is None`) instead of `r["error"]`
- **Breaking (output):** replaced the `local_results` `sub_type` header-slug derivation with a closed set (`places`, `locations`, `businesses`, `availability`); a header outside the set now carries no `sub_type` (the raw header is preserved in `details["heading"]`), so consumers filtering on the old slug values must switch
- **Shape note (output):** video `details` keys are now emitted only when populated (previously None-padded from selectors stale on modern SERPs) -- use `details.get(...)` rather than bracket access
- Made `buying_guide` and `products` classification robust to non-English or reworded headings via a structural CSS-class dispatch path ahead of the header-text match, and gated the `available_on` classifier on its `mgAbYb` heading (observed classifications unchanged). Optimized the parse hot path ~3.5% (byte-identical, snapshot-pinned)
- Added `SearchEngine.to_record()` / `save_record()` -- one merged per-SERP JSON record (collection metadata sans HTML, plus `features` and `results`), folding the separate `save_search` + `save_parsed` writes into a single line; `save_record(ws_version=...)` stamps a distinct `ws_version` so a later reparse never clobbers the collection-time `version`
- Dev tooling: replaced Dependabot with self-hosted [Renovate](https://docs.renovatebot.com) for dependency-update PRs (release cooldown, per-ecosystem grouping, SHA-pinned actions, no auto-merge); Dependabot vulnerability alerts stay enabled
- **Breaking (internal):** renamed the `WebSearcher.search_methods` subpackage to `WebSearcher.searchers` (the `SearchEngine` module moved into it). Public entrypoints are unchanged, but direct backend imports must switch from `WebSearcher.search_methods.<backend>_searcher` to `WebSearcher.searchers.<backend>_searcher`

## [0.9.0] - 2026-06-06

- **Breaking (internal):** rewrote the parse pipeline natively on [selectolax](https://github.com/rushter/selectolax) (lexbor backend) for ~2x faster parsing, dropping the BeautifulSoup + lxml runtime dependencies. The `parse_serp` / `SearchEngine` API and core output schema are unchanged, but `make_soup` / `load_soup` now return a `selectolax` node instead of a `BeautifulSoup` (bs4-style `.find`/`.select`/`.get_text` calls no longer work)
- **Breaking (output):** renamed the right-hand knowledge-panel rows from `type="knowledge"`/`sub_type="panel_rhs"` to `type="side_bar"` (`sub_type="panel"` for the main entity panel, `sub_type="links"` for each link box); consumers filtering on the old type must switch
- **Breaking (demos):** moved the demos into the package (`WebSearcher.demos`), run via a single `ws-demo` command (`parse|show|search|searches|headers|locations`); replaces the `demo-search`/`demo-searches` entry points
- Added `features.main_layout` to `parse_serp` output, and refactored the `standard-*` layout dispatch into a data-driven table with labels derived from the `kp-wp-tab-*` container each detects
- Added `election_dates`, `election_results`, and `election_resources` component types for whole-page election panels
- Broadened whole-page knowledge-panel (`kp-wholepage`) coverage: recovered near-empty complementary panel bodies (entity header, VisualDigest sub-results, music sections, related searches, and link boxes), parsed collapsed tabs as a sub-column to recover silently-dropped organics, and dropped the noisy "things to know" Q&A rows
- Split bare-`tF2Cxc` organic bundles in `general` into one result per organic (excluding People-Also-Ask sources)
- Optimized `get_text`, the hottest parse helper, with a native selectolax `text()` fast path (byte-identical output)
- Fixed a `no-rso` layout bug that duplicated the trailing page-level section, and `ComponentList.add_component` to honor an explicit `cmpt_rank` of `0`
- Dev tooling: emptied `scripts/` — the parse benchmark moved into the package as `WebSearcher.bench`, maintainer workflows became local `.claude/skills/`, and a tracked `tests/test_corpus_integrity.py` gates the fixture corpus in CI
- Package-wide simplification pass (dead-code removal, shared-helper reuse) with characterization tests pinning every main-layout routing and extraction branch

## [0.8.6] - 2026-05-26

- Fixed `demo_search_headers` for the `requests` method and current API, the `demo_locations` lookahead regex and multiprocessing main guard, and a demo-search Chrome-version import that broke against older installed `websearcher` versions
- Quieted Selenium teardown (direct `quit()`, muted `urllib3` retry noise)

## [0.8.5] - 2026-05-26

- Updated demo scripts, examples, and documentation
- Trimmed the published source distribution (`sdist`) from ~24MB to ~100KB by restricting it to the package, `scripts/`, and metadata (excluding `docs/`, `tests/` fixtures, and dev config); the installed wheel was already package-only, so this affects only the PyPI source archive (no runtime or `pip install` change)

## [0.8.4] - 2026-05-25

- Added a `products` component type (sub_types `grid` and `brands`) for organic shopping packs that previously slipped into `general` and emitted hollow "no title or url" rows; modern (`apg-product-result`) and older (`product-viewer-group` + `g-inner-card`) product grids now yield title, store, and a `ratings` details block, and "Explore brands" carousels yield brand title, merchant url, and store rating
- Added a `promo` component type (`sub_type="shopping"`) that captures the "Save with deals / Shop deals" banner; narrowed the extractor's `is_valid` promo-throttler guard to drop only the results-wrapper variant (carrying `div.g`) so the pure promo banner is no longer discarded
- Added a `most_read_articles` component type for the editorial article carousel (title and url per publisher card)
- Added a `buying_guide` component type for the faceted buying-guide accordion (one row per label/question facet)
- Added a `general` `sub_type="image_strip"` flag for results carrying a `g-img` thumbnail strip (Pinterest boards, Etsy markets, shop pages)
- Eliminated all remaining hollow `general` "no title or url" rows (29 -> 0 across the fixture corpus) by routing these misclassified blocks to their correct types

## [0.8.3] - 2026-05-25

- Added legacy 2024-SGE markup support to the `ai_overview` parser so historical crawls recover synthesized answer text and sources (detection already worked; content extraction returned empty against the current-DOM-only selectors)
- Added `ai_overview` `sub_type="unavailable"` to mark detected-but-declined overviews ("An AI Overview is not available for this search"), distinguishing a genuine decline from a parser miss
- Added a `recipes` parser (the component was unmapped and emitted a `<|>`-joined text blob); recipe cards now yield `title`/`url` plus a `ratings` details block (source, rating, n_reviews, duration, ingredients)
- Recovered empty `knowledge` sub_types: `featured_results` (panel text + source url), `dictionary` (headword + definitions via `data-attrid`), and `panel_rhs` (entity titles, "Things to know" topics; hollow placeholder rows dropped)
- Recovered `twitter_cards` card `title` from the tweet permalink handle on single-account carousels
- Added modern product-listing-ad support to `shopping_ads` (the `clickable-card` layout that previously emitted "no subcomponents parsed"), with price, source, and review-count details
- Backfilled README `Recent Changes` to cover `0.8.0`, `0.8.1`, and `0.8.2`

## [0.8.2] - 2026-05-24

- Reduced per-SERP `parse_serp` time ~24% (134 -> 102 ms over the fixture corpus) by replacing whole-document `str(soup)` re-serialization in feature extraction with structural lookups, gating the classifier chain on structural-signal preconditions, and trimming extraction-phase text and subtree walks
- Lazy-loaded `SearchEngine` so `import WebSearcher` no longer imports Selenium / undetected-chromedriver for parse-only use (~28% faster cold import); `WebSearcher.SearchEngine` still resolves on access
- Moved the feature extractor module to `WebSearcher.extractors.extractor_serp_features` (the public `WebSearcher.FeatureExtractor` is unchanged)
- Fixed the `is_valid` hidden-survey filter that never fired (an `"attrs" in c` guard tested child membership instead of attribute presence)
- Added `scripts/bench_parse.py` for parse benchmarking and cProfile profiling

## [0.8.1] - 2026-05-24

- **Breaking:** `ai_overview` is now a top-level component `type` (was `knowledge.sub_type=ai_overview`); new section-aware parser with `details.type="ai_overview"`, `details.sections`, and `details.sources` (publisher-labeled)
- **Breaking:** `ai_overview` `details.sources[*]` shape replaced: `{url, text}` -> `{source_id, url, title, snippet, publisher, favicon}`; `text` (publisher label) is renamed to `publisher`, and `title`/`snippet`/`favicon`/`source_id` are added from the inline payload data
- Added `citations` arrays to `ai_overview` `details.sections[*]` and `details` (lede-level): each entry is `{publisher, additional_count, source_ids}`, sourced from `button.rBl3me` widgets plus their backing payload data
- Added classifier guard so the "Related Links" sibling no longer matches `ai_overview`
- Fixed `Publisher +N` button labels leaking into `ai_overview` section text (buttons are now decomposed before text extraction)
- Bumped security floors via Dependabot: `urllib3` 2.6.3 -> 2.7.0 (cross-origin header forwarding, decompression-bomb bypass) and `idna` 3.11 -> 3.15 (IDNA encode bypass)
- Bumped dependencies via Dependabot: `requests` 2.33.0 -> 2.34.2, `protobuf` 6.33.5 -> 7.34.1, `pydantic` 2.12.5 -> 2.13.4, `polars` 1.38.1 -> 1.40.1, and `pytest-cov` 7.0.0 -> 7.1.0

## [0.8.0] - 2026-05-10

- Added `jobs` and `flights` parsers (`flights` previously emitted a "not implemented" placeholder)
- Added `videos` classifier and a `trailers-and-clips` sub_type
- Added `knowledge_subcard` classifier for entity-panel sections
- Updated `parse_ads` to capture mixed ad layouts; added ad regression fixtures
- Expanded `local_results` details with rating, price, category, address, phone, hours, and review snippet
- Captured modern `perspectives` items, including embedded tweets, via a `role=listitem` fallback
- Updated `available_on` parser and classifier for the current Google layout
- Added current-layout selectors to `searches_related` so related terms are extracted again
- Captured the modern rating widget and unblocked submenu detection in the `general` parser
- Updated knowledge-panel extraction and normalized text whitespace
- Dropped empty `video` details when both source and duration are null
- Added `scripts/show_parsed.py` (parsed-results table) and `scripts/show_serp.py` (serve saved SERP HTML locally, with `--raw`)
- Added project `CLAUDE.md` with inspection-script references and parser conventions
- Narrowed `Tag` types and standardized imports, `Selector` usage, and docstrings across the component parsers

## [0.7.1] - 2026-05-03

- Added component type registry: consolidates header-text mappings, parser dispatch, and labels (supersedes `cmpt_mappings.py`)
- Added `find_by_selectors` utility; applied to classifiers
- Added `Selector` NamedTuple in `utils` for tag/attrs selector lists
- Added pyrefly type checking; fixed all type errors across the codebase
- Added structural tests for component type registry; resolved "Ver más" collision
- Refactored ad parser and classifier; tidied carousel scope; edited local parser/classifier selectors
- Restored `knowledge_panel` cmpt-attr check on `jscontroller qTdDb`
- Moved `ClassifyHeaderText` into `main.py` as `ClassifyMainHeader`; removed dead `ClassifyHeaderComponent`
- Updated CI: ruff lint + format checks, pyrefly check, coverage; matrix narrowed to 3.12-3.14
- Switched publish workflow to tag-based with split build + publish jobs
- Added Dependabot config, PR template, pre-commit ruff + pyrefly hooks
- Bumped support floor: `requires-python = ">=3.12"`, ruff/pyrefly `target-version = py312`
- Bumped security floors: `requests>=2.33.0`, `lxml>=6.1.0`, `pytest>=9.0.3`; pulled Dependabot patches for `pygments`
- Fixed `ResponseOutput` not subscriptable for dict-style access
- Added `CHANGELOG.md` and changelog guide (migrated from README)
- Added `docs/plans/` development history with landing page

## [0.7.0] - 2026-03-15

- **Breaking:** `details` field is now always `dict | None` with a self-describing `type` key (e.g. `{"type": "menu", "items": [...]}`)
- **Breaking:** `parse_serp()` now always returns a dict with `results` and `features` keys; the `extract_features` parameter has been removed
- Standardized all models on Pydantic BaseModel (removed dataclasses)
- Added `ResponseOutput` and `ParsedSERP` typed models
- Removed `DetailsItem`, `DetailsList` classes
- Normalized `local_results` sub_type for location-specific headers
- Replaced `os` with `pathlib.Path` throughout
- Consolidated `webutils.py` into `utils.py`
- Added ruff formatting, linting, and pre-commit hooks
- Added test coverage reporting (69%)
- Added unit tests for utils, locations, models, and feature extractor
- Replaced pandas with polars in demo scripts

## [0.6.9] - 2026-02-22

- Fixed bugs in component parsers (class comparison, assignment operator, set literal)
- Fixed `return` in `finally` block in requests searcher
- Added captcha detection to feature extractor
- Added captcha handling and jittered delay to demo searches
- Dropped pandas from core dependencies
- Cleaned up legacy typing imports
- Removed poetry.toml

## [0.6.8] - 2026-02-20

- Migrated from Poetry to uv for dependency management
- Added Python 3.12-3.14 test matrix in GitHub Actions
- Added `flights` classifier and `standard-4` layout
- Added local service ad parser
- Extracted bottom ads before main column
- Fixed `return` in `finally` block warning in selenium searcher

## [0.6.7] - 2026-02-06

- Added `get_text_by_selectors()` to `webutils` -- centralizes multi-selector fallback pattern across 7 component parsers
- Added `perspectives`, `recent_posts`, and `latest_from` component classifiers
- Added `sub_type` to perspectives parser from header text
- Added CI test workflow on push to dev branch
- Added compressed test fixtures with `condense_fixtures.py` script
- Updated dependency lower bounds for security patches (protobuf, orjson)
- Updated GitHub Actions to checkout v6 and setup-python v6

## [0.6.6] - 2025-12-05

- Update packages with dependabot alerts (brotli, urllib3)

## [0.6.5] - 2025-12-05

- Add GitHub Actions section to README

## [0.6.0] - 2025-03-28

- Method for collecting data with selenium; requests no longer works without a redirect
- Pull request [#72](https://github.com/gitronald/WebSearcher/pull/72)

## [0.5.2] - 2025-03-09

- Added support for Spanish component headers by text
- Pull request [#74](https://github.com/gitronald/WebSearcher/pull/74)

## [0.5.1] - 2025-03-07

- Fixed canonical name -> UULE converter using `protobuf`, see [this gist](https://gist.github.com/gitronald/66cac42194ea2d489ff3a1e32651e736) for details
- Added lang arg to specify language in se.search, uses hl URL param and does not change Accept-Language request header (which defaults to en-US), but works in tests.
- Fixed null location/language arg input handling (again)
- Pull Request [#76](https://github.com/gitronald/WebSearcher/pull/76)

## [0.5.0] - 2025-02-03

- configuration now using poetry v2

## [0.4.9] - 2025-02-03

- last version with poetry v1, future versions (`>=0.5.0`) will use [poetry v2](https://python-poetry.org/blog/announcing-poetry-2.0.1/) configs.

## [0.4.2] - [0.4.8] - 2024-11-11 to 2025-02-03

- varied parser updates, testing with py3.12.

## [0.4.1] - 2024-08-26

- Added notices component types, including query edits, suggestions, language tips, and location tips.

## [0.4.0] - 2024-05-27

- Restructured parser for component classes, split classifier into submodules for header, main, footer, etc., and rewrote extractors to work with component classes. Various bug fixes.

## [0.3.13]

- New footer parser, broader extraction coverage, various bug and deprecation fixes.

## [0.3.12] - 2024-05-09

- Added num_results to search args, added handling for local results text and labels (made by the SE), ignore hidden_survey type at extraction.

## [0.3.11] - 2024-05-08

- Added extraction of labels for ads (made by the SE), use model validation, cleanup and various bug fixes.

## [0.3.10] - 2024-05-06

- Updated component classifier for images, added exportable header text mappings, added gist on localized searches.

## [0.3.9] - 2024-02-25

- Small fixes for video url parsing

## [0.3.8] - 2024-02-13

- Using SERP pydantic model, added github pip publishing workflow

## [0.3.7] - 2024-02-09

- Fixed localization, parser and classifier updates and fixes, image subtypes, changed rhs component handling.

## [0.3.0] - [0.3.6] - 2023-10-16 to 2023-12-08

- Parser updates for SERPs from 2022 and 2023, standalone extractors file, added pydantic, reduced redundancies in outputs.

## [2020.0.0], [2022.12.18], [2023.01.04] - 2022-12-19, 2022-12-21, and 2023-01-04

- Various updates, attempt at date versioning that seemed like a good idea at the time ¯\\\_(ツ)\_/¯

<!-- refs/tags/v2022.12.18 -->
<!-- refs/tags/v2023.01.04 -->

## [0.2.15]

- Fix people-also-ask and hotel false positives, add flag for left-hand side bar

## [0.2.14]

- Add shopping ads carousel and three knowledge subtypes (flights, hotels, events)

## [0.2.13]

- Small fixes for knowledge subtypes, general subtypes, and ads

## [0.2.12] - 2021-12-17

- Try to brotli decompress by default

## [0.2.11] - 2021-11-15

- Fixed local result parser and no return in general extra details

## [0.2.10]

- a) Add right-hand-side knowledge panel and top image carousel, b) Add knowledge and general component subtypes, c) Updates to component classifier, footer, ad, and people_also_ask components

## [0.2.9] - 2021-05-08

- Various fixes for SERPs with a left-hand side bar, which are becoming more common and change other parts of the SERP layout.

## [0.2.8] - 2021-03-08

- Small fixes due to HTML changes, such as missing titles and URLs in general components

## [0.2.7] - 2020-11-30

- Added fix for parsing twitter cards, removed pandas dependencies and several unused functions, moving towards greater package simplicity.

## [0.2.6] - 2020-11-14

- Updated ad parser for latest format, still handles older ad format.

## [0.2.5] - 2020-07-24

-  Google Search, like most online platforms, undergoes changes over time. These changes often affect not just their outward appearance, but the underlying code that parsers depend on. This makes parsing a goal with a moving target. Sometime around February 2020, Google changed a few elements of their HTML structure which broke this parser. I created this patch for these changes, but have not tested its backwards compatibility (e.g. on SERPs collected prior to 2/2020). More generally, there's no guarantee on future compatibility. In fact, there is almost certainly the opposite: more changes will inevitably occur. If you have older data that you need to parse and the current parser doesn't work, you can try using `0.2.1`, or send a pull request if you find a way to make both work!
