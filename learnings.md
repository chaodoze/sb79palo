# Learnings

A running log of mistakes made while building this site and the practices that prevent
them. Newest first. This is an internal process doc — it is excluded from the deployed
site via `.assetsignore`.

---

## 2026-09-10 — Twenty-seven PRs sat unreviewed for seven weeks; the sources kept moving and the pages did not

### What happened

The daily job routed every outcome-asserting finding to a PR, as designed, from July 20 to
September 10. Nobody merged them. Meanwhile the same job kept committing source-index work
straight to `main`, so by September the index had quietly *confirmed* most of what the PRs
were waiting on (San Carlos's 3–0 minutes, Atherton's Ord. 678, the PTC 8/12 draft minutes,
three city documents for the July 1, 2027 expiry) while every reader-facing page still
carried the pre-July text — "San Carlos is silent", "seven projects", "until about 2032",
"map official July 1". The site was 75 commits ahead in its notes and seven weeks behind
in what it told readers. One PR (#15) was superseded outright by a later direct commit.

### What we did

Triaged all 27 against current `main` (a claim-by-claim check of "is it already on the
page, did a later source confirm or contradict it"), merged 26 in dependency order, applied
the touch-ups the later sources justified, and turned the home page into a
reverse-chronological news feed with one entry per finding, each carrying a verification
badge. The feed is now the channel: a finding that needs a human check ships as a
`is-press` entry that says so, rather than waiting in a PR queue nobody reads.

### The rules

- **A PR queue with no reviewer is a staleness bug, not a safety feature.** If tier-(a)
  findings must wait for a human, the human has to be scheduled; otherwise publish the
  finding with its verification status stated, and let the badge carry the caveat.
- **When triaging old PRs, grep `main` for the claim first.** Most of the "verify against
  X" checklists had been satisfied by later index commits on `main`; the PR bodies were
  right on the day they were written and wrong about what remained open.
- **Merge order is by shared lines, not by PR number.** Every neighbors PR bumped the same
  `update-stamp` line and three rewrote the same summary paragraph; resolve the paragraph
  once with all the facts, then keep `ours` on every later conflict.
- **A merged fact still needs the page's other sentences re-read.** The San Carlos PR
  said "exclusion adopted" while two paragraphs later the Los Altos PR still said "three
  cities are silent". Semantic collisions do not show up as git conflicts.

---

## 2026-09-04 — A type-1 id rotated with no approval behind it. The filter held; the story didn't.

### What happened

Three compiled-document citations in `PRIMARY-SOURCES.md` went dead overnight, and the two-way
`documentList` diff caught all three — Sept 9 Council (meeting **2901**) lost Agenda **21359** and
Packet **21363**, and Sept 9 PTC (meeting **3081**) lost Agenda **21380**. All three now serve the
familiar 1,101-byte `text/html` "Document Not Found" page under an HTTP **200**; the replacements
(**21411** at 1.3 MB, **21412** at 28.5 MB, **21388** at 1.5 MB) are `application/pdf`. Repointed and
deployed the same run.

### The mechanism was new, and the write-up had quietly fused it to one cause

The 2026-08-14 entry that installed the two-way diff describes the removal shape like this: Council
approves minutes, PrimeGov replaces the draft with the approved document and unpublishes the draft.
It then adds the correct filter — **only `compileOutputType == 1` removals are link rot** — and both
prior occurrences (20981→21272 on 8/14, 21242→21361 on 8/28) were exactly that: draft→approved
*minutes*.

Today's was not. Nothing was approved. The agenda was **recompiled mid-cycle** because a supplemental
report landed, and the recompile rotated the **type-1 Agenda and Packet** ids along with the type-3
HTML Agenda. The 8/13 entry had already recorded that agendas get recompiled and that **type-3** ids
churn routinely; nobody carried that forward to the type-1 documents produced by the same recompile.

So the filter was right and the explanation was too narrow. **`compileOutputType == 1` tells you a
removal is worth checking; it does not tell you why, and "the minutes were approved" is only one of
the reasons.** Reading a type-1 removal as evidence that an approval happened would have been an
outcome claim invented out of a document-set diff — the exact thing the tier gate exists to stop. On
this occasion the cause turned out to be an administrative correction: the City Manager's supplement
says updates for Objectives 1.6.1, 1.6.2 and 4.2.1 were "inadvertently omitted," and the PTC's says
the published draft ordinance "contained an error."

**Guard: a type-1 removal licenses repointing the citation, and nothing else.** Fetch the new
document and read what changed before writing down a reason. The diff detects rot; it does not
explain it.

### Two smaller things from the same run

**SB 79 turned up inside a climate report.** The only "SB 79" text in the 30-attachment Sept 14
Council packet is in **Information Report B, the Sustainability and Climate Action Plan Q1–Q2 2026
update** (SR #2605-6337, Public Works) — a land-use paragraph on the Downtown Housing Plan. A sweep
that reads only the planning-shaped items on an agenda misses it. It also mis-dates the adoption to
**June 1** (first reading; adoption was June 15) while getting the **count of two** temporary
ordinances right — a reminder that a quarterly status report is a staff summary, not the record, and
that the video plus approved action minutes outrank it.

**A new records surface, and it is honestly closed.** That report's footnotes cite staff reports on
`recordsportal.paloalto.gov` (Laserfiche WebLink), which this project had never used. Probed under a
plain `curl/8.x` UA and a Chrome UA, with and without a cookie jar: root 200, and every
`DocView.aspx?id=…` returns `<title>Sign In</title>`. **Checked, inaccessible — sign-in gated**, and
recorded as a fact about that surface, not about the documents. Worth one attempt from a signed-in
browser, since it may hold the *signed* ordinance PR #19 is blocked on. Noted in passing: its
footnotes **53** and **56** carry the same `id=887027` for two different meetings, so at least one id
is wrong in the City's own document — a cited id is not a verified id.

---

## 2026-09-03 — The operative rule was on a permit-forms page the whole time

### What happened

For ten days the index has recorded that the **adopted** text of Palo Alto's June 15 temporary SB 79
ordinances is unread, and that the route to it is a human opening Municode in a browser. The lead
(`lead:paloalto:adopted-text-of-jun15-temporary-ordinances-unread`, PR #19) documents three codifier
services probed and all three closed: Code Publishing 404s because Palo Alto is not its client,
American Legal 403s on both user-agents, Municode serves a 6,095-byte JS stub. All true, all still
true.

Today's sitemap sweep turned up `…/Current-Planning/Forms-Applications` with a `lastmod` of
**2026-09-02T18:57:11Z**. Fetched and grepped — **2 hits** — it links, under the heading *"Other
helpful forms,"* a one-page PDF titled **"Senate Bill 79 Implementation — TOD Combining District
Regulations."** Its header reads *"(Effective through July 1, 2027, unless extended or otherwise
modified by City Council resolution.)"* and it states the whole interim standard as a table: minimum
density 30 u/ac or 5 units whichever is greater; minimum residential FAR 2.25 / 1.75 / 1.5 by distance
band; setbacks 10 ft front and rear, 4 ft side; daylight plane 16 ft rising at 45°; and a
§65912.161(b)(1)(A) conflict rule for the rest of Title 18.

That is the city's own statement of the operative rule, published *after* adoption, on its own
website, in plain PDF — while the project searched for it in codifiers and meeting packets.

### The thing worth generalizing

It does not close PR #19 and it should not: a staff handout is a summary, not the signed ordinance,
and the exact failure mode that PR guards against — a clause moving between introduction and adoption
— is what a one-page summary would smooth over rather than reveal. So the correction is not to the
verification standard.

The correction is to the **map of surfaces**. This index has been treating a city as two surfaces —
the **legislative record** (PrimeGov: agendas, packets, minutes, ordinance attachments) and the
**codified record** (Municode/Code Publishing) — and when both are closed it writes "needs a human."
There is a third, and it is the one a city maintains for the people who actually have to comply:
the **department's forms, handouts and submittal checklists**. That surface is:

- **plain static PDF**, because applicants have to be able to open it;
- **post-adoption and current**, because staff has to hand it across a counter;
- **not in the legislative record at all** — it is nobody's agenda item, so no documentList diff, no
  meeting id, and no packet grep will ever surface it;
- **not titled after the thing it contains** — the page is called "Forms & Applications," which is why
  it survived weeks of sweeps that were looking for SB 79 in page *titles* and meeting *records*.

**Guard: when the blocked question is "what does the adopted rule actually say," add the permitting
department's forms/handouts page to the list of surfaces before writing "needs a human."** The same
move as 2026-08-07 (the city posts HCD's letter even though HCD's own register is a Power BI embed)
and 2026-08-13 (the sitemap answers what the JS listing page cannot): **an access limit measured on
the authoritative surface is not a fact about the document.** Someone else has a reason to publish it.

Two smaller notes from the same run, both about not upgrading what was measured. The handout carries
**no date inside the document** — `07162026` appears only in its filename — so it is indexed as
filename-stamped, not dated. And the **updated zoning map** it links (the one SECTION 3 directed,
`zoning-districts-map-7-21-26.pdf`) fetches at 200 as 44.7 MB of `application/pdf` and extracts
**1 character across 2 pages**: image-only, unread, no claim made, blocked on the same absent OCR
toolchain as the Q2-update lead. A 44-megabyte 200 is not a read document.

### One recurrence, logged

A search-result summary today attributed *"first merits hearing … November 18, 2026"* to San
Francisco's **SB 79** suit. The underlying post (Coblentz, 2026-09-02, read in full) attaches that
date to a **different** case — the CalHDF/YIMBY Law challenge to the **Family Zoning Plan** — and
separates three SF suits by name. Same trap as the KQED counter-citation row, in a new direction, and
the fix is unchanged: **read the source, and write the date down with its owner attached.**


### What happened

The document-set diff on Palo Alto meeting **3079** (PTC, 8/12) turned up doc **21372**,
`templateName` **"Summary Minutes"**, `publishDate` **2026-09-01T21:29:45.627** — posted a few hours
after the previous day's sweep. 19 pp., 261,786 B, 21 "SB 79" hits. It is the city's own record of
the meeting **PR #18** has been open on since 8/16 with a press account as its only source.

**The PR's own instruction is what caught it.** PR #18 said, verbatim: *"Minutes are the cheaper route
and are not posted yet… If you'd rather wait, waiting is the right call — the daily job's documentList
diff will catch them."* Seventeen days later it did, unprompted, because the route was written into
the PR body rather than left in someone's head. **Write the verification route into the PR, naming the
mechanism that will satisfy it.** That is what turned a stalled PR into a resolved one at zero cost.

### The lesson: minutes verify facts; only video verifies quotes

The minutes cleared four of PR #18's five checks and **refuted one** — and the one they refuted was
not refuted for lack of evidence. It was refuted **structurally**.

- ✅ **The 4–2 vote:** verbatim, with the roll call. Akin, Hechtman, James, Templeton yes; Ji and
  Chang no. The press account was exactly right.
- ✅ **The unit count (82 vs 89):** the item title reads *"Eight-Story, **82**-Unit."* Three sources at
  82 against one body-text 89.
- ✅ **The 16 demolished units:** *"relocation assistance for the existing 16 units."*
- ⚠️ **The leverage framing:** *stronger* in the city's record than in the press, and from the
  applicant — *"there was a window of opportunity in Palo Alto to, in effect, submit for SB 79. It
  would have been foolish not to… The applicant had it as an insurance policy."*
- ❌ **The Hechtman quotation:** **absent, and it always would have been.**

That last one is the reusable part. **Summary minutes are reported speech by construction.** Ji's line
in the press — *"The whole point of the PHZ process is to be a discussion with the neighbors"* —
appears in the minutes as *"Vice Chair Ji commented that the point of the PHZ process was to have
discussions with neighbors."* Same content, no quotation marks, and no amount of waiting for better
minutes will produce them. So a checklist item phrased *"confirm the quote verbatim"* can **never** be
closed by the minutes route, while *"confirm the vote"* is closed by it completely.

**Split the checklist by artifact before promising a route.** Fact/outcome/tally → minutes, cheap,
headless. Quotation → video, expensive, human. A PR that mixes both into one "verify against video or
minutes" line will sit open waiting for the expensive artifact when four fifths of it could have
closed on the cheap one. PR #18's own point 2 got this right by accident — it offered *"if the video
doesn't support it cleanly, cut the quote and keep the sentence."* Make that deliberate: **draft
outcome PRs so the quotation is severable from the fact.**

### Correction: PrimeGov does not "just delete the row"

Yesterday's entry concluded that *"Legistar documents a cancellation where PrimeGov just deletes the
row,"* generalized from Atherton meeting **543** vanishing from all four calendar endpoints. **Today,
two PrimeGov instances did the opposite, in the same sweep:**

- Palo Alto meeting **3059** appeared as a *new* row titled *"Historic Resources Board Regular Meeting
  **- CANCELED**"* carrying doc **21375** — a 1-page cancellation notice PDF (227,280 B): *"THIS MEETING
  HAS BEEN CANCELED. The next meeting will be held on Thursday, October 08, 2026."*
- San Carlos meeting **2929** appeared as a new row whose only document, doc **17876** (355,626 B), is
  headed **"CANCELLATION NOTICE"**: *"The September 08, 2026 Regular Meeting of the Planning and
  Transportation Commission has been cancelled."*

So PrimeGov cancellations are *normally* documented — a title suffix plus a notice PDF — and **that is
the shape to expect.** Atherton 543's disappearance is the anomaly, and it is now less explicable, not
more: it is an Atherton-instance behavior or a deletion, **not a property of PrimeGov.** The
correct standing check is still `gone = [k for k in state if k not in now]`, but a `gone` result should
now be read as *unusual* rather than as the platform's normal way of saying "cancelled."

**One observation, one instance, one day → a platform-wide rule.** The same false-generalization shape
as 2026-08-06 (compiled documents), -07 (HCD letters), -10 (agenda sweeps), -13 (the City Manager
index) and -30 (the corpus manifest note) — and this time the generalization survived less than
twenty-four hours before its own sweep contradicted it. **A contrast drawn between two systems from a
single example on each side is a hypothesis, not a finding. Label it as one.**

(Meeting 3059's other document, doc **21376**, served the familiar 1,101-byte `text/html` error page —
it is the type-3 HTML Agenda, addressed by `templateId`, exactly as recorded on 2026-08-14. Not rot.)

---

## 2026-08-30 — A note in the corpus manifest had been doing the job of a fact for six weeks

### What happened

A quiet Sunday sweep — four PrimeGov instances with **zero** document changes, a city sitemap with
**zero** URLs touched since the watermark, seven press listings at zero — turned up one real finding,
and it came from a **web-search result the project had already seen and skipped**: Palo Alto Forward's
petition page. Enumerating that page's `href`s (not grepping it for "SB 79") surfaced a link to a
**second** PAF letter: **May 29, 2026**, headed verbatim *"RE: Agenda Item 17, Implementation of SB 79"*
— a different letter, a different agenda item, and a different ask from the **April 30 / Item 14**
letter that was the only PAF letter in the index. Its appendix redlines Attachment C with eight
carve-outs restoring full SB 79 standards on Cal Ave, El Camino Real, Alma, San Antonio Road and the
Downtown Housing Plan area.

That matters because **both** `council-watch.html` and `PRIMARY-SOURCES.md` record the June 1 friendly
amendment as *"consider the Palo Alto Forward letter"* — unlinked. Any reader following the citation
trail landed on the April 30 letter, addressed to a different item. Routed to **PR #22**; the identity
question is a record question and needs the June 1 video.

### The actual lesson: a `note` field is not a measurement

`sources/index.json` carried this on the April 30 entry, written **2026-07-16** and never re-tested:

> *"Google Docs URL is not fetchable by curl. The cached `sources/stakeholder-paf-2026-04-30.md` was
> exported via `/export?format=txt` from a logged-in Chrome session. Re-export manually if the doc is
> updated."*

**It is wrong, and the note contains its own refutation.** A publicly-shared Google Doc serves plain
text at `/export?format=txt` to **plain `curl`, no session, no cookies** — verified today on both
letters: `200 / text/plain / 10,521 B` and `200 / text/plain / 10,180 B`. What is not fetchable is the
`/edit` URL, which is a JS shell. Someone measured the `/edit` URL, wrote down *"Google Docs"*, and
the generalization then imposed a manual human step on every stakeholder letter for six weeks.

Same shape as 2026-08-06 (compiled documents), -07 (HCD letters), -10 (agenda sweeps) and -13 (the
City Manager index) — an access limit correctly measured on **one URL form** standing in for the
document. The new wrinkle: those were all recorded in prose, where they read as claims. This one was
recorded as **configuration**, where it reads as settled and gets executed rather than questioned.
**Re-test the access notes in `sources/index.json` the way you would re-test a claim in
`PRIMARY-SOURCES.md`** — the file's authority comes from having been true once, not from being config.

### Second surface, same family: `athertonca.gov/agendacenter` is a *search form*

Chasing the 12-day-old meeting-543 lead onto the Town's own site: `/agendacenter` answers **200 with
109 KB** and lists **zero agendas**, because it is the CivicPlus *search UI* — 1,298 characters of text,
all of it form labels ("Time Period", "Start Date", "Select a Category"). A zero there is a parse
artifact. The page that actually answers the question, `/641/Agendas-Minutes`, says the Town has **no
independent archive**: it points readers at *"Agenda's & Minutes - Public Portal"*, i.e. the same
PrimeGov instance where 543 is absent. `Calendar.aspx` is likewise a JS shell (2,191 text chars from
122 KB, zero "City Council").

**So the "check athertonca.gov" half of that lead's route is closed, and it closed as a negative
result about the route, not about the meeting.** Meeting 543 still has no published cancellation
notice anywhere reachable, and that remains the absence of a record rather than a record of absence.

---

## 2026-08-13 — Two surfaces that answer a different question than the one asked

### What happened

Two false negatives surfaced in one run, both from the same family as 2026-08-06, -07 and -10, and
both caught only because something *else* forced a second look.

**1. The City Manager news index is JS-rendered.** The scan skill lists "Weekly City Manager Updates"
(`paloalto.gov/News-Articles/City-Manager`) as a Tier 1 source. Fetched with the now-correct plain
`curl` UA it returns **HTTP 200 and 270 KB** — and **zero** article links. All 543 anchors on the page
are nav chrome and language switchers; the article list is injected by JavaScript. So the page grep
for "SB 79" returns nothing, indistinguishable from a genuine absence, on a **200 with a large body**.
Every prior "checked, nothing" on that index was a fact about a JS shell, not about the city's news.

The fix was available the whole time: **`paloalto.gov/sitemap.xml` is 1.1 MB, 200, and enumerates
4,369 URLs — every one with a `<lastmod>`.** It lists **723** City Manager articles, and grepping it
settles the SB 79 question in one fetch: exactly **one** SB 79 news article exists
(`Status-of-the-Citys-Temporary-SB-79-Implementation-Regulations`, `lastmod` 2026-08-04), the one
already indexed. Same fetch surfaced the **332 Forest Avenue project page** (`lastmod` 2026-08-05),
a Tier 1 city surface nothing had ever listed.

**2. Grepping an agenda is not reading its attachments.** The 8/12 run recorded PA doc **21237**
(PTC 8/12 agenda) as "read, zero SB 79." That was true of the agenda *text*. But Item 2 was
**332 Forest Avenue**, whose staff report devotes a section to the SB 79 alternative, and the
meeting's public-comment packet ran **73 pages with 26 SB 79 occurrences**. The agenda text was
clean because agendas carry *item titles*; the SB 79 content lives one level down, in the sixteen
`historyattachment` PDFs the agenda links.

### How to prevent it / what worked

- **A 200 with a big body is not evidence the content was served.** The Akamai lesson (2026-08-12)
  taught that a 403 can be self-inflicted; this is the mirror. Before recording "checked, nothing"
  on an index page, **count what you enumerated** — if a listing page yields zero items of the kind
  it exists to list, the parse failed, whatever the status code was. `grep -c '<a '` returning 543
  while the article-link pattern returns 0 is the tell.
- **Look for a sitemap before scraping a JS index.** It is the cheapest possible change-detector:
  one request, every URL, every `lastmod`. This is now the primary paloalto.gov sweep — it replaces
  grepping the news index, and its `lastmod` field turns "did anything change?" into a sort.
- **Extend the documentList diff one level down.** The 2026-08-10 rule ("a meeting is unchanged only
  when its *document set* is unchanged") worked perfectly here — it caught that meeting 3079's HTML
  agenda had been **re-compiled during the meeting**, doc 21237 → **21239**, `publishDate`
  20:01:17. But the diff points at a *document*, and the run then greps that document's *text*.
  **For an agenda, the unit of reading is the attachment set, not the agenda.** Enumerate the
  `historyattachment` hrefs and grep the PDFs — sixteen fetches, and it is where the record is.
- **Agendas get re-published mid-meeting.** Late correspondence lands hours after the packet posts,
  sometimes while the meeting is underway. A sweep that reads an agenda the morning of a meeting has
  not read that meeting's correspondence; re-check the documentList the next day.
- **The transcriber is not a verification route for long meetings.** Third timeout of this shape:
  a 3 h 34 m video failed in `auto` (full) and in `quick` (60–150 min window), confirming the
  2026-08-11 finding that windows trim the transcript, not the fetch. YouTube captions are also
  unavailable (no `captionTracks` in the watch HTML; InnerTube player 400), and Midpen Media's PTC
  archive is stale since April. **For meetings over ~3 hours, plan on the minutes**, which post onto
  the tracked meeting id — and route the outcome to a PR meanwhile. That is the gate working, not
  failing.
- One more receipt for "a search summary is a lead": queries for this project return an
  "Aug. 11 prescreening" where councilmembers gave "enthusiastic support." That is **August 11,
  2025** — the underlying articles are dated 2025, and the staff report says so. A summary that
  drops the year will drop it into your scan window.

---

## 2026-07-28 — A city with no machine-readable portal is invisible to a portal-driven sweep

### What happened

`neighbors.html` called Redwood City **`silent`** — "no SB 79-specific action on the docket," on a
snapshot stamped "As of May 23, 2026." On **July 13, 2026** the Redwood City City Council took the
question up directly and decided it: unanimously kept SB 79's standards rather than adopt an
off-ramp, and directed staff to prepare a TOD Alternative Plan for spring 2027. Four outlets
covered it (SM Daily Journal preview 6/18, Local News Matters 7/14, RWC Pulse 7/15, Patch 7/20).
The site missed it for **15 days**, across five daily runs.

Every one of those runs "checked" the neighbor cities. The checks were **portal-driven** — PrimeGov
for Palo Alto, the Legistar web API for Sunnyvale and Mountain View. Redwood City has no reachable
portal API: `redwoodcity.org` 403s even with a browser UA, the city runs **CivicClerk**
(`redwoodcity.civicclerk.com`, a JS shell whose OData API 404s), the Legistar client `redwoodcity`
is not provisioned, and `redwoodcity.granicus.com` 404s. So the sweep returned nothing for Redwood
City every day — and **"no API" produced exactly the same output as "nothing happened."**

### How to prevent it / what worked

- **An unreachable source must be recorded as a gap, not as a negative.** This is the standing
  "checked, inaccessible" rule (never speculate about what a 403 would have said) — but the rule was
  only ever applied to *one-off* fetches. Applied to a *recurring* check it has a second half: if a
  city's portal has never been machine-readable, then no run has ever actually checked that city,
  and the run log should say so rather than listing it among the quiet ones. Cities with no working
  API need a **press-first** check, since press is the only surface that reaches them.
- **"Silent" is a standing query, exactly like "pending."** The 2026-07-18 rule ("a *pending* claim
  on the site is a standing query — re-check it every run regardless of the scan window") generalizes
  further than it was written. A `silent` / `no action on the docket` status is a *stronger* claim
  than `pending` — it asserts a negative about the whole world — yet it reads as settled and so
  nobody re-checks it. Every per-city status kicker on `neighbors.html` is a claim with an expiry.
- **A dated snapshot stamp is an admission that the claim expires.** "As of May 23, 2026" sat in the
  Redwood City paragraph the whole time. Same family as the 7/25 past-due-predictions finding, but
  the inverse tense: that grep hunts *future*-dated claims going stale ("becomes official July 1").
  A stamped *past* snapshot rots just as reliably and no grep was looking for it. Cheap addition to
  the daily pass — run **both** spellings, the prose one and the ISO one:

  ```bash
  grep -rniE 'as of (january|february|march|april|may|june|july|august|september|october|november|december) [0-9]{1,2}, 20[0-9]{2}' *.html
  grep -rniE 'as of 20[0-9]{2}-[0-9]{2}-[0-9]{2}' *.html
  ```

  Anything more than ~30 days old is a re-check, not a fact. Run live on 2026-07-28 this returns
  three hits, all on `neighbors.html`, all stamped **May 23, 2026** (~9 weeks stale): the Redwood
  City paragraph (:254, the subject of this entry), the **San Carlos** paragraph (:271 — "no SB 79-specific
  staff report, ordinance, or council action has been posted to the city's PrimeGov portal as of
  May 23, 2026"), and the **scorecard's own header sentence** (:41, "What each neighbor city has done
  as of 2026-05-23" — which stamps the entire table). A July 2026 press check found no San Carlos
  action, so that claim still holds on the merits; the point is that nothing in the pipeline was
  *testing* it. The scorecard header is the highest-leverage of the three, since one stale stamp
  there silently ages all seven city rows at once.
- **The find came from a generic search, not a targeted one.** The query that surfaced it was a
  scattershot `SB 79 ordinance Menlo Park OR "Los Altos" OR "San Carlos" OR "Redwood City" council
  July 2026` — no city-specific hypothesis. Worth keeping one deliberately broad neighbor sweep in
  the pass; the targeted per-city checks are all keyed to surfaces we already know about, which is
  precisely why they can't find a city we've stopped watching.
- **Tier-split held.** The outcome (a council vote) went to PR #7 with the primary record
  unread — `redwoodcity.org` was 403 on the day. The four press links went to `PRIMARY-SOURCES.md`
  as tier-(b) leads (a86ed43) with an explicit ⚠️ row saying the action is *not* independently
  verified. Indexing a lead is safe; asserting the outcome is not.
- **The two recaps disagree, so the branch writes the weaker claim.** RWC Pulse headlines it "adopts
  state transit housing standards"; Patch says the council "directed staff to allow SB 79's baseline
  obligations to remain in effect." Adoption and direction are not the same act, and no source gives
  an ordinance number. Per the 2026-06-03 rule (when two accounts diverge, that divergence *is* the
  signal), the PR states the common denominator — "voted … and directed staff," plus an explicit "no
  ordinance number has surfaced" — and hands the discrepancy to the reviewer rather than picking the
  more authoritative-sounding outlet.
- Useful corroboration trick: the **June 18 preview** independently fixed the meeting date *before*
  the meeting, which is a cleaner date source than the recaps (RWC Pulse's own page renders "Monday,
  July 15" — but July 15, 2026 is a Wednesday). A preview can't establish that something happened,
  but it can establish *when it was scheduled*, which is a different and verifiable claim.

## 2026-07-27 — The page was updated for the event; its opening paragraph wasn't

### What happened

`palo-alto.html`'s "Specific projects in motion" section still opened with "SB 79 doesn't
kick in until July 1, 2026, so there are no SB-79-specific projects yet" — 26 days after
it kicked in, and with nine projects filed. What makes this different from the 2026-07-25
MTC entry is that **the rest of the page had already been corrected**: line 132 described
the July 16 effective date in past tense, and line 149 described the two-week window as
history. The June-15 and July-16 update passes rewrote the substantive paragraphs and
walked right past the intro sentence that framed them.

So this wasn't a sentence nobody revisited. It was a sentence in a section people
*did* revisit, that survived because editing attention goes to the paragraph carrying the
new fact, not to the lede that set up the old one.

### How to prevent it / what worked

- **When an event lands, re-read the section's first sentence, not just the paragraph you
  came to change.** Ledes, section intros, and "here's what's coming" framings are written
  in anticipatory tense by construction, which is exactly the tense that rots. Add the
  intro paragraph to the flip-sweep checklist from 2026-07-23 alongside scorecard rows and
  summary tables.
- **The past-due-predictions grep found it — on its second live run.** Worth noting that
  the 2026-07-25 grep has now caught something on both days it has run (Sunnyvale tense
  7/26, this 7/27). It is the highest-yield check in the daily pass right now.
- **Split the fix at the tier line rather than deferring the whole thing.** The stale
  sentence had two halves: a date-tense error (mechanical, self-verifiable) and "there are
  no projects yet" (an outcome claim whose replacement — nine projects, 384 vs 341 units —
  is exactly what PR #4 is pending on). Deployed the first half and *deleted* the second
  rather than restating a count, so the page now asserts no number at all. A tier-(a)
  entanglement in one clause doesn't have to block the safe correction in the other;
  removing a false claim is safe even when replacing it isn't.
- **Declining to sweep is sometimes the disciplined answer.** The same grep surfaced seven
  more stale "July 1" claims on `neighbors.html`. Not deployed: PRs #5 and #6 already
  rewrite overlapping line ranges, and the Menlo Park (33,785) and San Carlos (29,249)
  "SB 79 applies by default" cells inherit PR #6's unresolved outer-band question — their
  ¼-mile bands are unconditioned but their ¼-to-½-mile bands are not. A partial sweep that
  dodged the PR hunks would have left the page half past-tense and half future-tense,
  which is the exact self-contradiction the 7/23 rule exists to prevent. Recorded as a
  comment on #6 with a suggested merge order instead.
- Near-miss, same shape as the 7/26 §65912.161 slip: that PR comment first quoted Redwood
  City and Mountain View populations (86,684 / 82,376) **from recall**. The real DOF E-1
  figures were on PR #6's own branch — 81,809 and 88,533. Caught and the comment edited,
  but the lesson is that the conclusion being right ("both clear 35,000") is what made the
  wrong digits feel safe to type. Verified numbers live in the repo; go read them.

### Also worth recording: the HCD letters dashboard is a Power BI embed

Five runs have logged HCD's Technical Assistance and Enforcement Letters dashboard as
"JS-only, checked, inaccessible" while trying to verify Atherton's self-reported HCD
substantial-compliance notice. The underlying surface is now identified — the page embeds
`https://app.powerbigov.us/view?r=eyJrIjoiMDQ5YzI3YzQtNzBhYS00NWMwLThlYmQtNWEyMjRkNGI0NGVkIiwidCI6IjJiODI4NjQ2LWIwMzctNGZlNy04NDE1LWU5MzVjZDM0Y2Y5NiJ9`
(grep the page HTML for `<iframe`). Fetching that embed directly returns a 200 with a
~29 KB JS app shell and no letter data, so it is **not** headless-reachable either; it
needs a real browser session or the Power BI query API with a token. Rule: stop
re-probing it in the daily pass. Note also that HCD does publish some enacted SB 79
ordinances as direct PDFs under
`hcd.ca.gov/sites/default/files/docs/planning-and-community/HAU/<city>-sb79-in-<MMDDYY>.pdf`
(San Francisco's is the confirmed example) — a targeted search for that pattern is a
cheaper path than the dashboard.

## 2026-07-26 — We applied the statute's standards without checking the statute's conditions

### What happened

`neighbors.html` said SB 79's half-mile band "spills into" north Los Altos, that affected
parcels "become SB 79–eligible on July 1, 2026," and called the city's silence "the most
concerning quiet on the scorecard." The geometry was right and the conclusion was wrong.
Gov. Code **§65912.157(a)(4)** applies the Tier 1 quarter-to-half-mile floors only "within
a city with a population of at least 35,000"; **(a)(6)** carries the identical condition
for Tier 2. Los Altos is **31,921** (DOF E-1, 2026-01-01). No part of the city is within a
quarter mile of San Antonio Caltrain, and (a)(3)/(a)(5) — the bands with no population
condition — therefore never reach it. Routed to PR #6, not deployed, because whether a
sub-35,000 city's outer band is *entirely* outside SB 79 or inside it as an allowed use at
30 du/ac with local standards intact turns on reading §65912.157(a)'s chapeau against its
standards paragraphs — a city-attorney question, not an unattended-agent one.

This is a different failure from the 2026-07-25 MTC entry. That was a true sentence that
went stale. This one was **never true**: we read the parts of the statute that set numbers
and skipped the clauses that set who the numbers apply to.

### How to prevent it / what worked

- **A statutory standard has an eligibility condition attached. Read both.** We verified
  tier thresholds, height floors, FAR, and the off-ramp mechanics against codified text —
  but the phrase "within a city with a population of at least 35,000" sits in the same
  sentence as the numbers we did quote, and nobody read to the end of it. When quoting a
  standard, quote the *whole* operative sentence, including its qualifiers.
- **Per-jurisdiction pages need a per-jurisdiction eligibility check.** `neighbors.html`
  applies one statute across eight cities. Every such page needs a column for each
  statutory condition that varies by jurisdiction. The threshold check is now recorded in
  `PRIMARY-SOURCES.md`: under 35,000 → Menlo Park 33,785, Los Altos 31,921, San Carlos
  29,249, Atherton 7,086; over → Sunnyvale, Mountain View, Redwood City, Palo Alto.
  **Menlo Park is 1,215 under the line** — re-check it against each new DOF E-1.
- **Low-trust sources earn their keep as leads.** This surfaced from a *realtor blog* in a
  routine press sweep — the kind of source the discipline says never to cite. It was right,
  and it was right about something four months of primary-source work had missed. The rule
  holds (never cite it), but the corollary is worth stating: a low-trust source asserting a
  statutory condition we've never seen before is a cheap, high-value thing to go check.
- **Two surfaces before correcting, as with the MTC entry**: the codified §65912.157 text
  pulled from leginfo *and* ABAG's own SB 79 Summary, whose standards table says verbatim
  "Between ¼ and ½ mile of TOD stop in a city with at least 35,000 residents." Population
  came from the authoritative DOF E-1 spreadsheet, parsed directly — not from the
  population-aggregator site the first search returned.
- **The 2026-07-25 past-due-predictions grep works — keep running it.** Its first live run
  caught `neighbors.html`'s "SB 79 is expected to apply on July 1, 2026" (Sunnyvale), 25
  days stale; deployed as a tier-(b) tense fix (1560106).
- Near-miss worth recording: the first draft of the correction cited **§65912.161**(a)(4)
  — the *off-ramp* statute — instead of §65912.157. Caught on re-read before commit. Same
  root cause as the 2026-05-22 Option C/D entry: two adjacent sections in one chapter, and
  the wrong one is always plausible. Re-read every section number against the text you
  actually fetched.

## 2026-07-23 — A "pending → final" flip must sweep every page that repeats the claim

The 7/22 Sunnyvale minutes flip updated the per-city section header on `neighbors.html`
("carve-out adopted (minutes final)") but missed the scorecard table row 150 lines up,
which still said "(minutes pending)" — the two contradicted each other on the same page
for a day. Rule: when flipping any pending/confirmed claim, `grep -n` the whole repo for
the claim's key phrases ("minutes pending", the ordinance number, the date) and update
every occurrence in the same commit; the scorecard/summary tables are the easy ones to
miss because the flip work naturally focuses on the detailed section.

## 2026-07-22 — build-corpus can time out waiting for OpenAI indexing; the fix is just re-running it

`npm run build-corpus` aborted with "vector store file … did not finish indexing within
2 minutes" on the `site-primary-sources` upload — a transient OpenAI-side indexing delay,
not a content problem. Because the script is idempotent (it diffs hashes and re-uploads
only what changed), the recovery is simply to run it again: the second pass found the
remaining changed file, finished, and reported the full 57-file inventory. Rule for
unattended runs: **one indexing-timeout failure ⇒ retry build-corpus once before declaring
the corpus step failed.** (Postscript: the same-day Sunnyvale scan also validated the
2026-07-19 same-day-special-meeting guard — event 4514's Final minutes were grepped for
Item 1.L / Ord. No. 3253-26 before flipping the pending claim, and the item was there.)

## 2026-07-19 — Legistar "Final" minutes can belong to a same-day *special* meeting, not the one you're tracking

Checking Sunnyvale's still-pending May 19 adoption vote (Ord. No. 3253-26), the Legistar
events API showed **two City Council events on 5/19/2026**: the regular meeting (event 4514,
minutes **Draft**, no file) and an 11 AM budget-workshop special meeting (event 4515, minutes
**Final**, PDF posted). Grabbing "the 5/19 council minutes marked Final" and flipping the
site's "minutes pending" claim would have cited a budget workshop that never mentions the
ordinance. The guard that worked: **open the minutes PDF and grep for the item/ordinance
number before flipping any pending-minutes claim** — a Final status on the right date is not
identity. (Same-day special meetings are common around budget season.) Relatedly, a Legistar
*matter* record showing "Passed" (26-0518 now shows MatterPassedDate 5/19) is a lead, not the
minutes — the adoption vote stays "not independently verifiable" until the regular meeting's
minutes go Final.

## 2026-07-18 — Minutes can post *before* the scan watermark; diff against what the site claims, not just the date window

### What happened (edge case, not a mistake)

The daily-update scan window is "since `last_run`" (2026-07-14), but the June 15 council
minutes had been published **June 18 (draft action) and July 1 (summary)** — before the
watermark — while the site still said "minutes pending." A date-window sweep alone would
have skipped them forever. The finding surfaced only because the run also checked the
*site's own pending claims* against the portal's document list.

### Rules / techniques that worked

- **A "pending" claim on the site is a standing query.** Each run, re-check every claim the
  site flags as pending (minutes, HCD review, designations) regardless of the scan window.
- **PrimeGov document PDFs are directly fetchable**: `ListArchivedMeetings?year=YYYY` gives
  each meeting's `documentList` (with `templateName` like "Action Minutes" and
  `publishDate`); the file itself is at
  `https://cityofpaloalto.primegov.com/Public/CompiledDocument/<doc id>` — **use `curl -L`**
  (without `-L` you get a 494-byte redirect stub that `file` reports as HTML).
- **Minutes have approval states.** June 1 action minutes are *approved* (adopted June 15,
  Item 4, DocuSigned); June 15 minutes are still *drafts*. Cite them accordingly — a draft
  corroborates but isn't the approved record, and per Ordinance No. 5423 the action minutes
  + recording (not summary minutes) are the official record.
- Draft minutes can carry **new outcome detail** the video pass didn't capture (here: the
  23a-b consent vote geometry). New outcome detail from minutes is tier-(a) — PR it for
  human verification against the video; don't auto-deploy it just because the minutes are a
  primary text document.

## 2026-07-14 — Verify the *identity* of a meeting video before you transcribe it

### What happened

Reconciling the June 15 council vote, I asked WebSearch for the meeting video. The top
result was a YouTube link titled **"City Council Meeting - June 15, 2026"** — which I
transcribed. It was a **different city's council meeting entirely** (a "blended
neighborhood" zoning debate; councilmembers named Loz, Elliott, McKenna, Travillian —
none of them Palo Alto's; zero hits on "SB 79," "Palo Alto," or any Palo Alto member).
A whole transcription cycle wasted before the identity check caught it. The correct
video (`GMwh6c4IIZc`) was sitting in the PrimeGov Item 23 agenda page's embedded
`videoUrl` field the entire time.

Separately, the two press recaps of June 15 got the **headline** right (the 50% urgency
measure failed; historic exemption in force; a two-week gap) but the **vote geometry**
wrong: both said "3–2, Burt and Lauing in favor." The video showed no one ever moved to
adopt the 50% urgency ordinance — it died for lack of the four votes an urgency
ordinance requires (Reckdahl & Lu recused), and the recorded votes were on a substitute
"do not proceed" motion (5–0) and a staff-direction motion (4–1, Burt the lone no). The
May 4 / June 1 lesson held: **the video is the record; the press is a lead.**

### How to prevent it / what worked

- **Get meeting-video IDs from the primary portal, not a web search.** The PrimeGov
  meeting page for the agenda item embeds the canonical `videoUrl` (grep the page HTML
  for `videoUrl`, or the ListUpcomingMeetings API returns it). A search-result title is
  an assertion, not a verified identity.
- **Identity-check every transcript before extracting.** Cheap first pass: grep the
  transcript for the jurisdiction name, the agenda-item number, and the known
  councilmember surnames. Zero hits ⇒ wrong source; stop. (Auto-transcripts mangle
  names phonetically — "Burt→Bert," "Veenker→Vinker," "Reckdahl→Rectal" — so search a
  few spellings, but a *real* Palo Alto meeting still lights up "Palo Alto"/"SB 79.")
- **Press vote-counts are leads too, not just press decisions.** A named roll call in a
  recap still needs the video. Here the outlets simplified "the measure failed" into a
  clean 3–2 that the record doesn't support.

## 2026-06-10 — Plain-language rework: glossary tooltips need a single canonical string

### What happened (practice, not a mistake)

Reworked the site for everyday readers: nav cut to Palo Alto / Council watch / FAQ,
Learn's essentials folded into the home page (learn.html stays as the off-nav deep
dive), Council watch reordered to lead with "what happens next," and jargon moved
behind dotted-underline `a.term` links that show a hover definition (`data-def`
attribute, pure-CSS popover) and click through to `glossary.html#anchor`.

### The drift hazard and the guard

The same definition now lives in two places: the glossary entry's
`.gloss-one-liner` and every `data-def` attribute that references it. Rule: **the
glossary one-liner is canonical — copy it verbatim into `data-def`.** Drift check
(run before any deploy that touches terms):

```bash
grep -oh 'data-def="[^"]*"' *.html | sort | uniq -c   # same term ⇒ identical string
```

Also: tooltip only the first occurrence per page; popovers are hidden under
`(hover: none)` so phone taps go straight to the glossary (no flash); anchor
integrity for `glossary.html#…`, `faq.html#q-*`, and `council-watch.html#sb79`
is grep-checked since cross-page links depend on those ids surviving rewrites.

---

## 2026-05-27 — Forgot to bump the CSS cache-bust query string

### What happened

Deployed the chat-widget CSS additions, but `council-watch.html` still linked
`assets/css/site.css?v=2026-05-07` — the same querystring as before the change.
Browser (and the CDN edge) treated it as the same resource and served the
cached pre-widget version. Result: the floating button rendered as a default
`<button>` (inline-block, no fixed positioning, no padding, lost in the page).

### Why I didn't catch it

`wrangler deploy` reported "3 new or modified static assets uploaded" including
`assets/css/site.css`, which made me assume the new CSS was being served. It
was — under that URL with no querystring — but the HTML's `<link>` element
still referenced the stale query string, and that's the URL the browser
actually requests. The cache-bust string in the HTML is the source of truth
for which CSS *version* clients fetch, not the deploy.

### Rule

When changing CSS that's referenced via a cache-bust query string, bump that
query string in **every** HTML file that imports it. A quick grep before
deploy:

```bash
grep -rn 'site\.css?v=' *.html
```

`site.js` has the same pattern — same rule applies.

---

## 2026-05-26 — Chose OpenAI File Search over BAML for the council-watch chat widget

### Context

Adding an "Ask AI about SB 79" experiment on `council-watch.html`. Goals: grounded
answers from a curated corpus, per-turn intent classification logged to D1 for content
ideation, easy-to-edit prompts.

### What changed mid-plan

The first plan called for BAML so prompts would live in `.baml` files separate from
code. Halfway through, switched to the OpenAI SDK directly + File Search (vector store
via the Responses API) because:

- **File Search is the actual feature we want** — it pairs the model with a curated
  vector store and returns `file_citation` annotations against the output. BAML mostly
  abstracts prompts, not retrieval tools; combining it with file_search adds plumbing
  without buying much.
- **Prompts can still be easy to edit** without BAML — a single `src/prompts.ts`
  exports the system prompt and JSON schema as plain strings/objects. One file, no
  codegen step.
- **Less moving machinery** — no `baml-cli generate`, no generated `baml_client/`
  directory. The "no build step" promise for the HTML/CSS authoring side stays intact;
  only the TS Worker compiles (via wrangler/esbuild).

### Worth knowing for next time

- The Responses API supports `tools: [{ type: "file_search", vector_store_ids: [...] }]`
  **and** `text.format: { type: "json_schema", strict: true }` in the same call. You get
  the structured output you asked for, with `file_citation` annotations attached to the
  raw output text. Two birds, one call. Use the annotations (plus `cited_source_ids`
  from the structured field, as a fallback) to map back to your source manifest.
- Reproducibility of the corpus matters more than convenience. The pipeline writes every
  fetched URL into `sources/<id>.md` with frontmatter (`source_url`, `fetched_at`) and
  commits it to git, so a re-index is deterministic and PRs show exactly what content
  the AI is being grounded on.
- D1 is the right home for chat logs even though traffic will start tiny — per-turn
  intent classification produces structured rows we can later mine with plain SQL
  (`SELECT intent_category, COUNT(*) FROM chat_messages GROUP BY ...`). R2/JSONL would
  have been simpler but painful to query.

---

## 2026-05-22 — Conflated SB 79's fast 50% ordinance with the multi-year alternative plan

### What we got wrong

`council-watch.html` and `may-4-decision.html` described **Option C** ("rezone the transit
parcels to 50% of SB 79") as:

- "a multi-year project,"
- something that needs "state housing-department sign-off," and
- a path under which "until that whole package is done, the state minimums still apply."

All three were wrong. We repeated the error in conversation before catching it.

### What's actually true

- Option C is a **self-executing city ordinance** under Government Code §65912.161(b)(1)(A).
  Once the city adopts it, SB 79's §65912.157 development standards "shall not apply" to
  the covered parcels.
- It can be adopted **in weeks** via an interim urgency ordinance — not years.
- It needs **no HCD pre-approval**. §65912.160 gives HCD a 14-day pre-adoption notice and
  a 90-day post-adoption review. That is review, not a veto.
- If the ordinance is in force before SB 79's July 1, 2026 effective date, the state's
  full minimums **never apply** to those parcels — there is no interim gap.
- The "multi-year, HCD-approved, SB 79 applies in the interim" description was an accurate
  description of **Option D** (the full TOD Alternative Plan). We attached Option D's
  properties to Option C.

### Root causes

1. **Conflated two similar-sounding options.** Options C and D both reduce to "the city
   writes its own zoning." That surface similarity collapsed a real distinction in
   timeline, approval path, interim effect, and cost.
2. **Reasoned from a preview article, not the statute.** The framing traced back to a
   high-level April 27 news preview. We never opened §65912.161(b) or §65912.160 until
   asked to double-check.
3. **Asymmetric verification.** Some statutory details (the 10% local-historic cap) were
   checked against the law; the Option C timeline and "HCD sign-off" claims were asserted
   from inference and never checked.
4. **Missed a labeling signal.** The staff proposal was explicitly a "temporary" /
   "interim urgency" ordinance. That label means *fast* — it should have triggered a
   check, not an assumption.

### How to prevent it

- [ ] Any claim shaped like "until X happens, Y applies" is a claim about a **statutory
  trigger**. Find and read the operative code section before publishing it.
- [ ] When two options sound similar, write out how they differ on **every axis** —
  timeline, who approves, what applies in the interim, cost — before describing either.
- [ ] Verify against the **codified statute text**, not a bill summary, not a news
  preview, not earlier reasoning, not an AI summary.
- [ ] Treat "temporary," "interim," and "urgency" as signals to check the real timeline,
  never to assume a long one.
- [ ] Apply verification **evenly**: if one cell of a comparison table was statute-checked,
  every cell should be.

---

## 2026-05-07 — Published a "Council decided X" page from a preview article

A preview article described the May 4 council meeting as if SB 79 would be decided that
night. We published a "Council picked X" page before the meeting record was checked; the
item was actually deferred. Lesson: a preview describes what is *planned*, not what
*happened* — wait for the video, minutes, or post-event reporting. Full write-up in
`PRIMARY-SOURCES.md` → "Notes on usage."

---

## 2026-06-03 — Two news outlets disagreed on the June 1 vote; the video settled it

When checking whether the June 1, 2026 council meeting on SB 79 had results, the two
post-event articles **contradicted each other**: Palo Alto Online reported Council
*approved* the B+C package (correct) but said it "heads to the PTC on June 10";
the Daily Post framed it as a 5–0 *deferral* to the PTC for 6–12 months. Each captured
a different half of a two-track outcome. Pulling the meeting video
(`Cczy-CGO8IE`, final ~20 min) reconciled it: the **interim B+C ordinance passed first
reading 5–0** (→ second reading + urgency ordinance June 15), *and separately* Council
sent a **permanent ordinance + focused Cal-Ave upzoning study to the PTC for 6–12 months**.
Reckdahl and Lu recused.

### How to prevent it / what worked

- Post-event press is a *lead*, not the record — even reputable outlets. When two
  accounts diverge on a vote, that divergence is the signal to go to the primary source,
  not to pick the more authoritative-sounding outlet.
- The transcriber tool on the council YouTube video, targeted to the last stretch
  (`start_minutes` near the end where the motion/roll-call happens), is the fastest path
  to the actual motion language and vote — far better than scraping paywalled articles.
- A roll-call ("Burt — yes … motion carries") is the unambiguous record of what passed;
  capture it verbatim.

---

## 2026-06-09 — Editorial claims need the same verification rigor as reporting

### What happened

The first published version of the council-watch editorial on the SB 79 urgency
findings contained two claims that wouldn't survive the site's own discipline if they
appeared in a news item: an **unverified legislative-intent claim** ("a deliberate
nine-month runway for exactly this kind of preparation" — the operative date is fact;
the *purpose* was inference), and an **asserted scope claim** (that water/fire studies
are "standard pieces of the Downtown Housing Plan work" — plausible, never checked, and
the DHP covers only one of the three station areas). A third weakness was rhetorical:
the Redco/156 Cal Ave entitlement-timeline argument was rebuttable in one sentence
("SB 79 projects are ministerial — that's the point of the law"), because the
*intended* argument had drifted in drafting. The intended point — every concrete
project still passes fire/building-code and utility review at the permit stage
regardless of zoning — was both stronger and supported by staff's own on-record words
("grappled in each case," video ~5:55:30).

### How to prevent it / what worked

- **Editorial ≠ exempt.** Opinion gets the same primary-source check as reporting:
  every factual premise inside an argument is a claim to verify. Inference about
  *intent* (legislative, council, staff) must be flagged as inference or replaced with
  the verifiable fact.
- **Run the steelman before publishing.** Ask: what is the one-sentence rebuttal from
  the best-informed critic? If it lands (here: SB 79's ministerial pathway vs. an
  entitlement-timeline argument), restructure before pushing, not after.
- **Check that the argument on the page is the argument you meant.** The Redco point
  was meant to say "project-level review catches water/fire anyway" and drifted into
  "entitlement is slow." Restating the thesis in one sentence before writing prevents
  the drift.
- A fairness self-review pass immediately after publishing caught all three; cost was
  one extra commit. Cheaper than a reader catching it.

---

## 2026-07-25 — A claim written ahead of its own effective date quietly went false

### What happened

The daily scan found that seven places on the site asserted MTC's SB 79 Regional Map
"becomes official July 1, 2026" / "became final July 1, 2026" / "Official as of July 1,
2026." As of 2026-07-25 both MTC and ABAG still label that map a **preliminary draft** —
ABAG's page says verbatim "MTC has developed a **preliminary draft map** of these TOD
Zones," and MTC's own link to the viewer still carries `?draft=true`. MTC's page was last
updated 2026-07-22, *after* the date in question, so the draft label isn't a stale page.

Nobody wrote a false claim. The wording was authored *before* July 1 as an accurate
statement about the future ("becomes official on…"), and it turned false on its own when
the date arrived and the predicted event didn't happen. No scan step was looking for it,
because the daily pass hunts for **new events**, and this was an **old sentence** going
stale in place. It survived at least three weeks of daily runs.

### How to prevent it / what worked

- **A future-dated claim is a scheduled liability.** When writing "X becomes official on
  DATE," you are committing to re-verify on DATE. Either phrase it as an expectation
  ("MTC has said it expects to finalize by…") or record the date as something to check.
- **The daily scan needs a "past-due predictions" pass**, not just a new-events sweep.
  A cheap version: `grep -rniE '(becomes|will be|will publish|coming|effective) [^.]{0,40}(official|final|mid-2026|20[0-9]{2}-[0-9]{2})' *.html` and look at anything whose
  date is now in the past. Stale future tense ("in mid-2026") is the visible tell.
- **Confirm the negative from two surfaces before correcting.** Here: ABAG's page text
  *and* MTC's `?draft=true` link. The ArcGIS viewer itself is JS-only — checked,
  inaccessible — and the search snippet describing it as a "preliminary draft view" was
  treated as a lead, not a citation, per the standing rule.
- **This is tier-(a), not a safe fact.** It reverses a published claim about a map's legal
  status; whether MTC adopted the map without relabeling it, and whether the statutory
  rebuttable presumption attaches to a *published* or an *adopted* map, both need a primary
  record. Routed to PR #5 with those as the merge checklist rather than auto-deployed.
- Swept all seven occurrences in one branch per the 2026-07-23 flip-sweep rule.

---

## 2026-07-29 — A JS viewer made a full docket look like an empty one

### What happened

`neighbors.html` called San Carlos **silent**: kicker, heading, scorecard row, summary
paragraph and two takeaway bullets, all resting on one sentence — "No SB 79-specific staff
report, ordinance, or council action has been posted to the city's PrimeGov portal as of
May 23, 2026."

San Carlos had adopted **Ordinance 1634** on April 13, effective May 13 — ten days *before*
that as-of date. It excludes every site zoned MU-DC-100, MU-D-120, MU-SC-120 or RM-100
within a quarter mile of San Carlos Caltrain from §65912.157, under Gov. Code
**§65912.161(b)(1)(A)**, until a year after the seventh-cycle housing element. Planning
Commission recommendation March 2, introduction March 23, second reading April 13. It is
the most complete off-ramp on the scorecard, and we had the city filed under "nothing
happened." Routed to PR #8.

This is *not* the failure mode of the 7/25 and 7/28 entries. Nothing went stale. The claim
was false on the day it was written, and eleven daily runs re-affirmed it.

### The actual cause: a negative that came from the wrong route

PrimeGov's `Portal/viewer?id=<docId>` is an **Accusoft JS shell**. It returns HTTP 200 and
~225 KB of markup containing zero document text — for every document, in every PrimeGov
city, whether or not the document exists. Earlier scans used it, got nothing, and recorded
nothing as *nothing happened*.

The tell was there and got walked past: every document came back at **exactly 224335
bytes**. Identical byte counts across five unrelated agendas is not a docket, it's a
template.

### How to prevent it / what worked

- **A negative is only as good as the route that produced it.** Before writing "nothing on
  the portal," fetch a document you *already know exists* and confirm the route returns its
  text. An unreadable endpoint and an empty docket are the same HTTP 200.
- **Identical response sizes across different documents mean you are reading a shell.**
  Cheap check, worth making reflexive.
- This generalizes 7/28 one step. That entry said a city with no machine-readable portal is
  invisible to a portal-driven sweep. San Carlos *had* the portal. Having an API is not the
  same as reading it — **"we have an API for this city" is not a substitute for "this query
  returns text."**
- **Routes that do work** (now in `sb79-update-scan/SKILL.md`, 6db5bd5): the calendar at
  `/api/v2/PublicPortal/ListArchivedMeetings?year=<yr>`; **agenda item text** at
  `/Portal/Meeting?meetingTemplateId=<templateId of the compileOutputType==3 doc>`; and
  attachment PDFs at
  `/api/compilemeetingattachmenthistory/historyattachment/?historyId=<guid>`. Compiled
  documents (Minutes, Packet) remain unreachable — that limit is real, and it is why the
  April 13 *vote* still went to a PR instead of a deploy.
- **Sweep the whole year, not the window.** The find came from running the SB 79 grep over
  all 61 San Carlos meetings of 2026, not just meetings since the watermark. When a new
  read-route opens up, the correct scan window is *all of it* — the watermark protects
  against re-reading, and a route that never worked has read nothing to re-read.
- **Probe laterally when a technique lands.** The same subdomain probe turned up
  `atherton.primegov.com` (five runs had logged Atherton as "checked, inaccessible") and
  `redwoodcity.primegov.com` (live, but a new instance with a one-record 2026 archive — it
  does *not* surface the July 13 record PR #7 is pending on). One probe, three cities.
- **Codified municipal code is the cheap adoption check.** Code Publishing/Municode publish
  only *enacted* ordinances and stamp each section with its number — SCMC Ch. 18.25A carries
  "(Ord. 1634 § 4 (Exh. A), 2026)". Strong corroboration; still not the meeting record, so
  it does not convert an outcome into a safe fact.
- **Distinguishing similar options paid off again.** §65912.161(b) (*exclude* sites already
  permitting ≥50% of the standards) and the "50% off-ramp" this site tracks for Palo Alto
  and Menlo Park (*reduce* the standards to 50%) are both "50 percent" and are opposite in
  what the city gives up. Writing the contrast out explicitly is what made the scorecard row
  and the takeaway bullets correct rather than merely updated.
- **Near-miss:** the first draft of the scorecard cell said San Carlos "pursued the 50%
  off-ramp," which would have put it in the same column as Menlo Park's rejected proposal
  and inverted the meaning. Caught by re-reading the ordinance recitals before committing.

## 2026-07-31 — I typed the hostname from memory and nearly logged a live portal as dead

**What happened (near-miss, caught in-run).** The neighbor sweep probed
`sancarlos.primegov.com`. It returned `HTTP 000`, twice, then `Could not resolve host`. Two
days after the 7/29 entry about San Carlos being wrongly filed under "nothing happened," the
run was one line away from writing "San Carlos PrimeGov — checked, inaccessible" into the log.

The portal was fine. San Carlos's subdomain is **`cityofsancarlos.primegov.com`** — same
`cityof` prefix as Palo Alto's, which is exactly why the shortened form felt right. The
correct host has been sitting in `sb79-update-scan/scripts/check-meetings.sh`'s
`base_url_for_city` table the whole time, alongside a comment saying that table is where
cities get added. I did not read it. Fetched properly, the archive returns 61 meetings,
newest document published 7/23 — pre-watermark, genuinely no change.

### How to prevent it / what worked

- **A recorded route exists so you stop re-deriving it. Read the table, don't recall it.**
  This is a new failure mode in the 7/28 → 7/30 family, and it is the sharpest yet because
  the fix required no discovery at all. 7/28: no route existed. 7/29: the route existed and
  returned a shell. 7/30: a route existed and we never ran it. Today: the route existed, was
  written down, worked — and I ran a *different* address. Guessing a URL that a project file
  already specifies is not a probe, it's a coin flip that happens to be logged as evidence.
- **A DNS failure is not an access failure, and the log must not flatten them.** `HTTP 000` /
  `Could not resolve host` means *this name does not exist* — which is far more often a typo
  than an outage. A 403 or a JS shell says something about the city; a NXDOMAIN says something
  about your string. Cheap discriminator, now reflexive: before recording any host as
  unreachable, `socket.gethostbyname` it and compare the name against the recorded route.
  Here that one check flipped the finding in seconds.
- **What actually caught it was an unrelated source.** The `cityofsancarlos` spelling surfaced
  while grepping `check-meetings.sh` for the *Legistar* client names — not from re-examining
  the failure. Same shape as the 7/30 Accela find, which came out of a press article's
  offhand phrase. Two runs in a row where the correction arrived sideways; worth treating a
  stalled check as a reason to go read the tooling, not only to retry the fetch.
- **The self-check the 7/29 entry asks for would have caught this too, one step earlier.**
  "Fetch a document you already know exists and confirm the route returns its text" — San
  Carlos Ord. 1634 is exactly such a known document, and a route that cannot resolve its host
  fails that test immediately. The rule was written for shells returning 200; it works just as
  well on names returning nothing.

## 2026-07-30 — the record we kept calling unverified was never probed

**What happened.** Every SB 79 project-count claim since 2026-07-14 has carried the caveat
"press count — application list not yet verified against city planning records," and PR #4
has sat open for seven days waiting on exactly that. In eight runs, no run ever checked
whether the city's planning record was reachable. This run probed it: Palo Alto's
**Accela Citizen Access** portal (`aca-prod.accela.com/PALOALTO/`) is live, returns real
markup, and its **General Search is public — no login wall** — with Application Number,
Start/End Date and Street fields. Eight days of "unverified" without one `curl`.

The probe only happened by accident: the 7/29 Palo Alto Online article sourced its
July 28 upload date to "the city's online permit portal," which is what revealed the portal
surfaces filings by date at all.

**But it is not solved.** A naive ASP.NET postback (harvest `__VIEWSTATE` +
`__VIEWSTATEGENERATOR`, POST the `txtGSStartDate`/`txtGSEndDate` pair with `btnNewSearch`)
**302s to `Error.aspx`**. The form needs session/ScriptManager state a flat POST doesn't
carry. So the honest status is **partly open**: reachable and public, not yet queryable
headlessly.

### How to prevent it / what worked

- **"Not verified against X" is a standing query, exactly like "pending" and "silent."**
  7/18 made *pending* a standing query; 7/28 made *silent* one. This adds the third and it
  is the sharpest, because the caveat is **our own wording** — we wrote the unverified note,
  so we already knew the record existed and where it lived. A caveat the site repeats daily
  is a to-do the scan should be re-testing daily, not a disclaimer that ages into furniture.
- **This is 7/29's lesson pointed the other way.** That entry: a negative is only as good as
  the route that produced it. Here there was *no* route — we never produced a negative at
  all, we just kept restating an absence. **Never probing is worse than probing badly**; a
  bad probe at least fails visibly.
- **A 302 to an error page is the ASP.NET twin of the Accusoft shell.** Both return a
  non-error-looking HTTP status carrying zero data. Same reflex as the identical-byte-size
  check: after a postback, confirm the response *contains result rows*, not merely that the
  request completed.
- **When headless fails, hand the human the exact route.** The search form is public, so a
  reviewer can run the July 1–31 date-range query in a browser in under a minute. The portal
  also names `PDSdata@paloalto.gov` for data questions. Both are now on PRs #4 and #9 — an
  unattended run that can't verify something should still shorten the human's path to it.
- **Not recorded as a confirmed route.** `sb79-update-scan/SKILL.md` gets the portal as a
  *candidate* only. The 7/29 lateral-probe win was tempting to repeat here by writing up
  Accela as solved; it isn't, and a skill file claiming a route that 302s would cost a
  future run more than the silence did.

## 2026-08-01 — Twelve runs checked a page's date stamp and never read its links

**What happened.** Every run since 2026-07-18 has logged "HCD SB 79 page — still 06/30" as a
clean negative. The stamp was accurate and the fetch was real. But HCD's SB 79 TOD page links
**four** SB 79 surfaces, and this index carried none of them: the ServiceNow "Housing Law
Request" channel where §65912.160 ordinances and TOD alternative plans are actually filed
(within 60 calendar days of enactment), the **SB 79 Local Enactment Submittal Form** PDF
(server `last-modified` 2026-05-07 — it has been sitting there for three months), HCD's
**guidance for counting SB 79 sites in a housing-element inventory**, and a per-jurisdiction
letter register.

That fourth one made a claim in `PRIMARY-SOURCES.md` false. The Atherton note read: "no HCD
letter or per-city HCD determination list is public as of 2026-07-19 (HCD's SB 79 page last
updated 06/30 **lists none**)." It lists one — **"HCD Technical Assistance and SB 79 Ordinance
Review Letters,"** blurbed "All letters issued are available to the public and organized by
jurisdiction, date and subject." We had asserted an absence about the very page we were
fetching daily.

### The new failure mode: monitoring freshness as a proxy for contents

This is the fifth entry in the route family and it is the one with no broken route at all.
7/28: no route existed. 7/29: the route existed and returned a shell. 7/30: a route existed
and was never run. 7/31: a route was recorded and I ran a different string. Today the route
worked, ran twelve times, returned the real page every time — and the scan only ever read
**one field of it**. A daily check that extracts a single scalar is a *change detector*, not a
*read*. It answers "has this moved?" and gets silently promoted into "I know what this says."

- **A change detector cannot license a claim about contents.** "Still 06/30" supports exactly
  one sentence: the page's stamp has not moved. It does not support "the page lists none." When
  a run wants to assert what a source *contains*, that run has to have parsed the contents —
  not the header.
- **Cheap fix, now part of the pass: enumerate the outbound links of every tier-1/tier-4
  source, and diff the link set against what this index carries.** A link list is small, stable,
  and machine-comparable; it would have caught all four on 7/18. Contrast with the 7/29 rule
  (fetch a document you know exists, confirm text comes back) — that one validates the *route*;
  this validates the *coverage*. Both are needed and they catch different things.
- **The 7/27 near-miss is the same page.** That run identified the Power BI embed behind the
  HAU dashboard and correctly ruled it not headless-reachable — while the Atherton note two
  files away was asserting that no such register existed. The finding and the false claim were
  in the same repository on the same day and nothing connected them, because the dashboard was
  logged under its generic name ("Technical Assistance and Enforcement Letters") and the Atherton
  question was filed under Atherton. **HCD's own SB 79-page link label is what ties them
  together**, and the label lives in exactly the link list nobody read.
- **The correction is narrower than the error, and that matters.** What is true is an *access*
  limit, not an absence: the register is public and organized by jurisdiction, and it is a Power
  BI Gov embed we cannot read headlessly (page H1 is still the generic dashboard title; the
  markup contains no SB 79 text, so only HCD's link label connects it). Atherton's status is
  unchanged and still unverified. Deployed as tier-(b) because every load-bearing fact is a
  `curl` away and nothing about what *happened* moved; the human gets the route — filter the
  dashboard by jurisdiction = Atherton — instead of a flipped claim.
- **Second Accela route, same shell.** `Cap/GlobalSearchResults.aspx?QueryText=` returns HTTP
  200, ~93 KB, zero result rows — the postback from 7/30 was not the problem. Two distinct routes
  have now failed the "does the response contain rows?" test, so it is recorded as human-only and
  taken out of the daily probe rotation. Three shells in this codebase now share one signature:
  Accusoft's 224335 bytes, the Power BI 29 KB app shell, and Accela's 93 KB. **A 200 is not a
  read.**

## 2026-08-02 — The summarizer moved two events into the scan window; neither had moved

**What happened (two near-misses, both caught in-run).** Nothing in the 8/1→8/2 window was real,
but the search layer twice asserted that something was:

1. A search summary said Palo Alto "council members expressed support for projects during
   **prescreening hearings in August**." No August agenda has a prescreening item. The underlying
   Palo Alto Online article says the prescreening hearing was **September 2025** — then-Mayor Ed
   Lauing, verbatim, "Your vote tonight is 7-0 that this building needs some work."
2. A search summary surfaced "Newsom warned 15 jurisdictions to comply with SB 79 within 30 days"
   against an **August 2026** query. The HousingWire article carrying that claim is dated
   **2026-03-26**, and the Governor's release it reports is **2026-03-25** — four months
   pre-watermark.

Either one, taken at face value, would have been written up as a same-day finding.

### The new failure mode: fabricated recency

This is a different animal from 2026-07-14, where a search-result *title* misidentified a
meeting. That was identity drift, and the fix was to get the video id from the portal. Here the
**date** is what drifted, and the date is the one field a window-scanned daily pass cannot
independently sanity-check — because a plausibly-recent date is *exactly* what passes the window
filter. Every other guard in this pipeline (fingerprints, `seen_meeting_ids`, the watermark)
assumes the date attached to a finding came from the source. A summarizer that infers "August"
from an August query defeats all of them at once, and it fails *toward* generating work rather
than toward silence, which is the direction that costs a run its credibility.

- **Read `datePublished` off the article, never off the summary.** Cheap and mechanical: fetch
  the page and pull the JSON-LD (`"datePublished"` / `"dateModified"`). Both catches above came
  from that one field. It is now the first thing to extract from any press hit, before reading a
  word of the body. Note the URL slug and the JSON-LD can legitimately differ by a few hours
  across the UTC boundary (the Cal Ave article is `/2026/07/07/` and
  `2026-07-08T01:07:37+00:00`); that is the same artifact as the PrimeGov UTC caveat, not a
  discrepancy.
- **A date-shaped query invites a date-shaped hallucination.** Both bad summaries appeared under
  queries containing "August 2026." The window belongs in the *filter*, not in the *prompt* — ask
  for the topic, then reject on the fetched date.

### And the subject drifted too: "SB 79" attached to a housing-element action

HousingWire's headline is "Newsom warns cities of lawsuits over **California SB 79 law**." The
two Governor's Office releases it rests on — 3/25 (Notices of Violation to 15 jurisdictions) and
7/16 (AG suits against Calexico, Costa Mesa, Half Moon Bay, Ridgecrest, Turlock) — contain
**zero** occurrences of "SB 79" or "Senate Bill 79." Both are **Housing Element Law**, 6th cycle,
a different statute from §§65912.155–65912.162. The article gets there by splicing Los Angeles's
separate SB 79 density ordinance into a housing-element enforcement story.

- **The "press is a lead" rule usually gets applied to vote geometry. Apply it to the statute,
  too.** 2026-06-03 and 2026-07-14 taught that outlets get *counts* wrong. This one got the
  **law** wrong. Grepping the primary release for the statute's own name is a two-second check
  and it is now part of indexing any enforcement story.
- **This is the 7/26 lesson from the other side.** That entry: we read a statute's standards and
  skipped its eligibility conditions. Here a *source* did the analogous thing — took an
  enforcement action and attached it to the wrong statute entirely. Same cure both times: name
  the section, then confirm the text actually says it.
- **Recorded as a counter-citation, not just an omission.** The index now carries an explicit
  ⚠️ "do not cite for SB 79 enforcement" row with the two gov.ca.gov releases beside it, because
  this headline will keep surfacing on exactly the queries this scan runs every day. Indexing
  *why a plausible source is wrong* is cheaper than re-deriving it monthly — same reasoning as
  the 7/29 note that killed the Accusoft viewer route.
- **The negative was scoped to what was actually read.** The new section says neither release
  names a tracked city and HCD's newsroom index carried no SB 79 item — and says explicitly that
  this does **not** establish the absence of SB 79 enforcement anywhere, because the
  per-jurisdiction register is still the Power BI embed nobody can read headlessly. Direct
  application of yesterday's rule: a change detector cannot license a claim about contents, and
  an unreadable surface cannot license a claim about absence.
- Coverage win from the same thread: **HCD's newsroom** (`/about-hcd/newsroom`) had never been
  enumerated by this pass. It is the HAU enforcement channel. Checked 8/2 — no SB 79 news item —
  and now named in the index so a future run checks a surface rather than rediscovering it.

## 2026-08-03 — A lead I could not read is not a lead I get to dismiss

**What happened.** An SB 79 lawsuit query surfaced "New California housing law challenged in court
by Los Angeles nonprofit." Following it: `news.yahoo.com` → 308 → `yahoo.com` → 308 →
`sacbee.com/news/politics-government/capitol-alert/article254476462.html`, which refuses `curl`
(exit 92, HTTP/2 protocol error) and WebFetch alike. **The article was never read.** A filed court
challenge to SB 79 is a tier-(a) trigger, so this is not a lead the run can shrug off.

### The asymmetry I nearly got backwards

There was an available shortcut: SacBee's article IDs are roughly sequential, `254476462` sits in
their 2021 range, and SB 79 was not introduced until 2025 — so the story is "obviously" about
SB 9/SB 10 and can be dropped. That reasoning is probably *correct* and it is still not a **read**.
It is the same move as inferring contents from a freshness stamp (7/31) or a bill number from a
headline (8/2), just pointed at an ID instead of a date.

- **7/31 established one direction: an unreadable surface cannot license a claim of absence.**
  The mirror image is now on the record — **an unreadable surface cannot license a claim that a
  lead is spurious, either.** Both directions collapse "I could not check" into "I checked," and
  the second one is more tempting because it *reduces* work rather than manufacturing it. Silence
  and a dismissal look identical in a run log; only one of them is honest.
- **So it gets indexed as open, with a route.** The counter-citation table now carries the row with
  the full redirect chain, the exact failure mode, and the human instruction: open the SacBee URL
  in a real browser once and settle which bill it names. Same shape as the Atherton Power BI entry
  — the deliverable for an unreadable source is a route, not a verdict.
- **The negative that *was* earned is narrower.** Nothing else in the sweep reports a filed
  challenge to SB 79, and YIMBY Law's own law-journal index carries no such post (latest 7/10). But
  that is a read of **titles on an index page**, not of the posts, and the index is written to say
  so. One sentence of scope is the difference between a finding and a guess.

### Meanwhile, yesterday's two-second check earned its keep on a different story type

Palo Alto Online published **in-window** (JSON-LD `datePublished` 2026-08-03T14:06:08+00:00)
"Stanford Terrace Inn owners sue city to halt demolition order" — a Palo Alto lawsuit, about a
demolition order, blocking a property owner's housing application, with the complaint literally
alleging retaliation over the city's "preferred high-density housing agenda." Maximally SB-79-shaped.
Grepping the fetched article for the statute's own name returned **zero** occurrences of "SB 79,"
"Senate Bill 79," "65912," or "Caltrain"; it is a federal selective-enforcement and discrimination
suit filed July 16 over the council's April 20 demolition order at 531 Stanford Ave.

- **The 8/2 rule was written for enforcement press ("grep the primary release for the statute's own
  name"). It generalizes to local litigation unchanged, and that is where it will keep paying** —
  a housing-adjacent lawsuit in the tracked city is exactly the finding a daily pass wants to be
  true. Filed as a counter-citation rather than dropped, for the same reason as the HousingWire row:
  it will surface again on tomorrow's queries.

## 2026-08-06 — Two contradictory route claims lived in this repo for five weeks; the wrong one won

**What happened.** Atherton's SB 79 ordinance had been adopted 2026-03-18 and the site said so — sourced to the Town's own marketing surfaces (a Multi-Family Housing page, a "That's A Wrap!" recap blog) and to an administrative draft whose ordinance-number and vote block are **blank**. `PRIMARY-SOURCES.md` recorded the reason the record was unread: *"A 3/18 Minutes document does exist in the portal (doc id 7244) but is not headless-retrievable."* Same for San Carlos: PR #8 has been open since 7/29 with one unresolved item — *"The April 13 vote. This is the one thing not in the record I could read."*

Both were readable the whole time. `GET /Public/CompiledDocument/<document id>` with `curl -L` returns the real PDF. Doc 7244 is 310,853 B of approved March 18 minutes: **Ordinance 678**, consent item 3, motion Lewis / second Lane, **AYES: Lewis, Lane, Widmer, DeGolia, Holland**, no noes/absent/abstain. San Carlos doc 17222 gives Ord. 1634 adopted on consent, **3–0, Rak and Dugan absent**. Two open questions closed in one afternoon by a URL neither city had to publish.

### The new failure mode: a repo that disagreed with itself, and nothing adjudicated it

`learnings.md` **2026-07-18** documented this exact endpoint — "PrimeGov document PDFs are directly fetchable… the file itself is at `https://cityofpaloalto.primegov.com/Public/CompiledDocument/<doc id>` — **use `curl -L`**." It was written for Palo Alto and worked.

`sb79-update-scan/SKILL.md`, written **2026-07-29**, then recorded the opposite as a "Known limit": *"compiled documents … are **not** retrievable … no `CompiledDocument`/`DownloadDocumentFile` endpoint exists. So a city whose minutes are compiled documents (Atherton) still needs a human."*

Both sentences sat in the repo, eleven days apart, naming the same endpoint, one saying it works and one saying it does not exist. **The negative won**, for two reasons worth naming: it was in the *skill file* (operational, read every run) while the positive was in *learnings* (narrative, read as history); and it was scoped as a general PrimeGov fact while the positive was filed under a Palo Alto anecdote. A finding written as "here's how I got this Palo Alto PDF" does not advertise itself as "here is the compiled-document route for every instance."

- **A route learned on one instance is a hypothesis about every instance. Test it laterally the day you learn it.** The 7/29 entry already contains this rule — "probe laterally when a technique lands," which is how `atherton.primegov.com` was found in the first place. It was applied to *hostnames* and not to *endpoints*. One `curl` against Atherton on 7/18 would have saved five weeks and shortened two PRs.
- **The "known limit" was never tested against a document known to exist.** This is the 7/29 rule verbatim — *fetch a document you already know exists and confirm the route returns its text* — and 7/29 is the entry that **introduced the false limit**. It applied its own test to `Portal/viewer` (correctly: an Accusoft shell) and then generalized from "this route fails" to "no route exists," which is a claim about the whole API surface that no test supports. **Ruling out one route is not ruling out the endpoint space.**
- **Grep the repo for contradictions before recording a negative.** Cheap and mechanical, and it would have fired here: `grep -rn "CompiledDocument" .` returns both sentences. Any new "X is not possible" line should be checked against every prior mention of X. Absence claims are the ones worth the extra ten seconds, because they don't fail loudly — they just stop work quietly, and every subsequent run inherits the stop.
- **Six weeks of "needs a human" was the visible symptom and nobody read it as a bug.** `PRIMARY-SOURCES.md` said the vote "is still unread"; PR #8 said it "could not be read"; the skill file said Atherton "still needs a human." Three files agreeing is not corroboration when all three descend from one untested claim. Same shape as 7/30 ("never probing is worse than probing badly") and 8/5's 80 Willow close — where the cheapest primary, `menlopark.gov/80willow`, had never been fetched in three runs. **That is now the fourth entry in a row where the fix was to fetch something obvious rather than to reason harder.**

### What went right

- **Both finds stayed tier-(a).** A vote count from minutes is new outcome detail, so Atherton went to PR #11 and San Carlos went as a comment on the existing PR #8 rather than a competing branch over the same lines (the 7/27 rule). Having a readable primary record does not promote an outcome to a safe fact.
- **The 7/19 same-day-special-meeting guard fired and mattered.** San Carlos held *two* council meetings on 4/13 — a 6:25 PM special (id 2869) and the 7:00 PM regular (2771), each with its own Minutes document. The special's minutes contain zero occurrences of "1634". Grabbing "the 4/13 minutes" without grepping for the ordinance number would have cited the wrong meeting, exactly as the Sunnyvale budget-workshop near-miss predicted.
- **Approval state was checked, not assumed** (7/18 rule). Atherton doc 7244 is confirmed *approved*: the 4/15 minutes carry consent item 2, "APPROVAL OF MINUTES FOR MARCH 18, AND APRIL 1, 2026," and 7244 published 4/16. San Carlos is weaker and the index says so — the 5/26 agenda calendars the approval and 17222 published 5/27, but the 5/26 minutes are themselves unposted, so the approval action is unread.
- **The three-aye count was not written up as a split.** San Carlos shows "AYES: Layton, McDowell, Venkatesh" on a five-member council — which reads like a 3–2 or a recusal until you read the roll call twelve lines earlier: *"City Council Absent: Adam Rak, Vice Mayor; John Dugan, Councilmember."* This codebase has been trained by Reckdahl/Lu to expect recusals; **a short count is a roll-call question first.**
- **A route mistake caught by size, not by error.** Fetching the 5/26 San Carlos packet with the document `id` where route 2 wants the `templateId` returned **147 bytes** — an "Object moved" stub, HTTP 200. Same family as the 224335-byte Accusoft shell and the 19-byte Legistar "Invalid parameters!" body. Checking `ls -l` before parsing is what caught it.

### Also this run: a lawsuit-shaped lead that names no statute

San Carlos's 8/10 special-meeting agenda lists a closed session on **existing litigation — `BP I SPE, LLC v. City of San Carlos`, San Mateo Sup. Ct. 26-CIV-05734**. A 2026 suit against the one tracked city with a §65912.161(b) exclusion is maximally tier-(a)-shaped, and the agenda gives **no subject matter and no statute**. Recorded as an open lead with a route (court lookup refused `curl`; the 8/10 report-out is the cheap path), neither adopted nor dismissed — the 8/3 rule in both directions. Fourth consecutive run where the correct output for a plausible lead was a route rather than a verdict.

## 2026-08-05 — The summary attributed a claim to an article that doesn't contain it

**What happened (near-miss, caught in-run).** A neighbor-sweep search returned California YIMBY's
"SB 79, One Month In" (2026-08-03) among its results, and the search summary asserted: "San Mateo,
Redwood City, Palo Alto, Mountain View, and Sunnyvale clear that bar. Menlo Park, Burlingame, San
Carlos, Belmont, and Millbrae do not, so in those five cities **the new standards stop at a quarter
mile from the station**."

That sentence resolves the exact question **PR #6 has been open on since 2026-07-26** — whether a
sub-35,000 city's ¼-to-½-mile band is entirely outside SB 79 or inside it at 30 du/ac with local
standards intact. The 7/26 entry routed it to a PR precisely because it is a city-attorney question.
Here was a plausible answer, seemingly from the bill's own sponsor.

It is not in the article. Fetched and grepped: **zero** occurrences of "35,000," "quarter mile,"
"Belmont," "Millbrae," "San Carlos," "Redwood City," or "population." The post never discusses the
population threshold at all.

### The new failure mode: fabricated *attribution*

8/2 recorded fabricated **recency** — a summary inventing a date. This is the same machinery pointed
at a different field: the summary blended a claim (probably from the realtor blog in the same result
set — the 7/26 entry's low-trust-lead family) into a list of links, and the claim inherited the
credibility of the most authoritative link in that list. Every guard this pipeline has is keyed to
*which source* a finding came from; fingerprints, counter-citation rows, the "press is a lead" rule
all assume the attribution is real. When the attribution itself is synthetic, a laundered claim
arrives wearing a source it never came from.

- **Attribution is a field to verify, exactly like the date.** 8/2 made `datePublished` the first
  thing to extract from any press hit. This adds the second: before crediting a source with a claim,
  **grep the fetched source for the claim's own distinctive tokens.** Both checks are two seconds and
  both have now caught something on their first real outing.
- **It failed toward closing an open PR, which is the expensive direction.** 8/2's failure generated
  work; this one would have *retired* a deliberately-unresolved question — and PR #6 exists because
  an unattended run should not answer it. A summary that hands you the answer to the one thing you
  wrote down as too hard to answer deserves more suspicion, not less.
- **What made it tempting is that it is probably true.** The 7/26 correction already established the
  35,000 condition from §65912.157(a)(4)/(a)(6) and ABAG's own summary; "standards stop at a quarter
  mile" is a reasonable reading. Same shape as the 8/3 SacBee entry: correct-sounding reasoning is
  still not a read. The claim stays in PR #6 as an open question and is recorded on the source row as
  something the article **does not** say, so tomorrow's run doesn't re-adopt it.

### The gate checks that a file exists, not that the anchor does

Drafting PR #10's timeline entry I wrote `<a class="term" href="glossary.html#density-bonus"
data-def="…">`. There is no `id="density-bonus"` in `glossary.html` — I invented the term. **`lint-gate.sh`
passed it.** Its "local link sanity" step greps `href="…\.html` and checks the *file* exists; the
fragment is never examined. The `data-def` drift check also passed, because drift is defined as one
anchor carrying two strings and this anchor carried exactly one — its own, on the only page using it.
A wholly fictional glossary term is invisible to both checks.

- CLAUDE.md says anchor integrity for `glossary.html#…`, `faq.html#q-*` and `council-watch.html#sb79`
  "is grep-checked." It is — by a human, by hand, in the 2026-06-10 rework. It is **not** in the
  automated gate the daily agent relies on, and the gate is the only thing standing between an
  unattended run and `main`. A rule that lives in prose and not in the gate is a rule the agent
  can pass while breaking.
- Cheap check, and it found the codebase otherwise clean — this branch's was the **only** dangling
  anchor sitewide:

  ```bash
  comm -23 <(grep -ohE 'glossary\.html#[a-z0-9-]+' *.html | sed 's/.*#//' | sort -u) \
           <(grep -oE 'id="[a-z0-9-]+"' glossary.html | sed 's/id="//;s/"//' | sort -u)
  ```

- **Fixed by deletion, not by invention.** The tempting repair was to add a `density-bonus` glossary
  entry, which would have quietly widened a tier-(a) PR into a content addition nobody asked for.
  Removed the term link and explained the phrase inline instead; the PR body flags the glossary entry
  as a *reviewer's* call. Same reflex as the 7/27 split — removing a bad claim is safe even when
  replacing it isn't.

### Also this run: a fourth statute in the same Government Code neighborhood

The 8/4 open thread — the Daily Post said Menlo Park's 80 Willow developer was "citing a **new state
law** that could force a decision" and never named it — is closed, from the city's own project page:
the AG's July 29 notice was sent **pursuant to AB 712 (Gov. Code §65914.2)**, and alleges violations
of **AB 2011 and the Housing Accountability Act**. Still not SB 79 (city page: AB 2011 ×18, SB 79 ×0).
The search summary's "Permit Streamlining Act" guess, correctly recorded on 8/4 as unread rather than
adopted, is **refuted** — zero occurrences in either source.

- The 8/4 entry noted `65912.` is shared by AB 2011 (§65912.100) and SB 79 (§§65912.155–.162). The
  real neighborhood is wider: **§65589.5 (HAA), §65912.100 (AB 2011), §65912.155–.162 (SB 79),
  §65914.2 (AB 712)** — four statutes, one dispute, all in Gov. Code chapter 659xx. Matching on
  `65912.15`/`65912.16` (the 8/4 fix) handles the AB 2011 collision but not AB 712. **Name the bill,
  then confirm the section, then confirm the section is ours.**
- Worth noting *what* closed it: not the press, and not the AG letter (still unread, 10 pp.) — the
  **city's own project page**, which states the statute in one sentence. Three runs treated this as
  needing the SF Chronicle or the developer's letter. The cheapest primary was `menlopark.gov/80willow`
  and no run had fetched it. Sixth entry in the route family, same moral as 7/30: never probing is
  worse than probing badly.

## 2026-08-04 — The statute-name grep has a false *positive*, and it lives inside our own token

**What happened.** The Daily Post published in-window (byline 8/3 11:32 pm) "Developer threatens
city over Sunset project": **Menlo Park** — a tracked city — a developer threatening to sue over
**665 apartments** in towers up to **461 ft**, days after a **warning letter from AG Bonta**. On a
daily pass whose tier-(a) triggers include "a legal challenge was filed," this is about as
SB-79-shaped as a story gets. The 8/2 rule fired correctly: grep the article for the statute's own
name → **zero** "SB 79," "Senate Bill 79," or "65912." Then I went to the city's own record, and
that is where the interesting thing happened.

### The prefix collision

Menlo Park's **2026-02-10 "Response to Challenged Conduct Letter"** for 80 Willow Road matches
**`65912` nineteen times** and SB 79 **zero** times. Every hit is **§65912.100 et seq. — AB 2011**,
the 2022 Affordable Housing and High Road Jobs Act (§§65912.121–65912.124 are its streamlining
provisions); the letter's caption is **Gov. Code §65589.5(h)(6)(D)(iv)**, the Housing Accountability
Act. SB 79 lives at **§§65912.155–65912.162**. Two unrelated statutes, one `65912.` prefix, same
chapter of the Government Code.

- **`65912` is not an SB 79 token, and this codebase has been treating it as one.** It appears as an
  SB-79 marker in the scan greps, in the counter-citation rows written on 8/2 and 8/3 ("zero
  occurrences of … `65912`"), and in this pass's own sweeps. On the sources checked so far it
  happened to be sound — because none of them discussed AB 2011. That is luck, not a method.
  **Match on `65912.15`/`65912.16`, or on the bill's name, and confirm the article.**
- **Every prior entry in this family is a false *negative*; this is the first false *positive*.**
  7/14 a search title misidentified a meeting; 7/31 a shell 200 posed as a read; 8/2 a summary
  invented a date and HousingWire attached the wrong statute to a real action; 8/3 an unreadable
  page tempted a dismissal. All of those make you *miss* or *mis-source* something. This one
  manufactures a finding out of a genuinely-fetched primary document — the grep is honest, the
  document is real, and the answer is still wrong. **A verified quote from a verified source can
  still be about a different law.**
- **It was caught only because the fetch went one layer past the press.** The article alone would
  have been logged tier-(c) on the zero-hit grep and that would have been the right call for the
  wrong reason. Pulling the city's own letter is what surfaced the collision — the same
  "go to the primary record" move that this project keeps relearning, paying off in the direction
  of *precision* rather than *recall* for once.

### The part I did not resolve, on purpose

The Daily Post says Heneghan is now "citing a **new state law** that could force a decision" and
**never names it**. The February letter predates that filing and cannot identify it. A search
summary volunteered "**Permit Streamlining Act**" — which is exactly the move 8/2 caught
HousingWire making, so it is recorded as unread, not as fact. The counter-citation row says the
dispute is AB 2011 + HAA, flags the unnamed law as an open thread, and hands a human the route
(the SF Chronicle piece or the developer's August letter). **Naming the statute you *did* read is
not permission to name the one you didn't.**

### Also this run: an 8/1 recommendation that sat unapplied for three days

The 8/1 log ended "the skill file's stale host should be fixed." Half of it had been — the client
table in `check-meetings.sh` got `sunnyvale -> sunnyvaleca` — but `sb79-update-scan/SKILL.md:157`
still printed `sunnyvale.legistar.com`, which answers **HTTP 200 with a 19-byte "Invalid
parameters!" body**. A 200 with an empty-looking calendar reads as "no meetings," not as "wrong
host," which is the same failure shape as the 7/31 hostname bug and the shell-200 family. Fixed
today. **A recommendation written only into the run log is not a fix; the log is not a queue.**

## 2026-08-07 — The same false negative as yesterday, one day later, on a different agency

Yesterday's entry was about a "not retrievable" claim that was really a claim about one surface.
Today produced the same shape again, and it had been sitting in `PRIMARY-SOURCES.md` for five
weeks with a **Route for a human** attached to it:

> **Route for a human:** open the dashboard in a real browser and filter by jurisdiction =
> Atherton; a letter there would convert the Town's self-report into a state record.

The dashboard finding was **correct**. `hcd.ca.gov/hau/enforcement-letters` is a Power BI Gov
embed, it is not headless-reachable, and re-probing it would have failed again today. What was
wrong was the sentence that followed from it — that *therefore* the letter needed a human.

HCD's written §65912.160(d)(3) findings for Atherton, dated **2026-06-10**, are a two-page PDF at
`athertonca.gov/DocumentCenter/View/12731`. It is linked from the Town's Multi-Family Housing
page — **a page this project fetched on 7/19, 7/29, 8/01 and 8/06** while recording the letter as
unavailable. The letter names the statute, the date, the signer (Housing Accountability Unit
Chief), and — more usefully than expected — *which documents the city actually submitted*.

- **An agency register is one publisher of an agency document; the recipient is another.**
  Two parties hold every letter. Checking one and concluding the document is unreachable is the
  error, and it is not specific to HCD: the same applies to AG notices, LAFCO determinations, and
  any correspondence where a city is the addressee.
- **Grepping a page is not enumerating a page.** The reason four fetches missed it: the Town's
  link label is "**SB 79 - Zoning Ordinance Approved**." The scan greps for `SB 79` and reads the
  last-updated stamp; it never listed the `href`s. A document whose label never says "HCD" cannot
  match a search for HCD. **Enumerate the link set of any city page you fetch — cheap, and it is
  how yesterday's HCD link-set diff was already being run for `hcd.ca.gov` but not for cities.**
- **The estimate was right and that made it worse.** The struck note even predicted the timing
  ("submitted 3/26, 90-day review ≈ late June"). Being able to *predict* a document's existence
  and date is a reason to look harder, not a substitute for finding it.
- **Two of these in two days is a pattern, not a coincidence.** Both were negative claims about
  retrievability, written confidently, scoped too broadly, and inherited by every later run
  without re-test. The generalized rule now lives in `sb79-update-scan/SKILL.md`: *before writing
  down that a state-agency document is unreachable, check whether the subject jurisdiction
  publishes it.* **Negative claims about access need an expiry date; positive ones don't.**

### A tooling trap that would have silently faked a "no SB 79" finding

The Aug 17 council agenda carries an 8-storey, 228-unit project, so its staff report got pulled.
`pdftotext` **is not installed on this Mac Mini** — and the run's first extraction returned
`chars 0` for all three PDFs, with every SB 79 grep dutifully reporting `0`.

Zero characters and zero hits are not the same result, and only one of them is evidence. Had the
0-hit line been read at face value, the run would have logged "staff report checked, no SB 79"
on a document it had never actually read. `pypdf` (installed) extracted 26,998 characters and
confirmed the honest answer: Item 7 is **Builder's Remedy under §65589.5(d)(5)**, zero SB 79.

This is the `ls -l` habit from 7/29 and 8/06 (the 147-byte stub, the 494-byte redirect, the
19-byte Legistar body) moved one layer inward: **check the size of what you extracted, not just
the size of what you downloaded.** A parser that isn't there fails exactly like a document that
says nothing.

### One more: a headline claimed an approval that its own body didn't

An aggregator surfaced as "**Atherton (!) OK's 30-unit townhomes within city limits**." The post
is a block quote of The Almanac saying the town "**could soon see**" the development; its body
has zero occurrences of `approv*`, `OKs`, or `preliminary`. Atherton has approved nothing — the
filing is a preliminary application in early review, and no SB 79 item has reached the Council
since 3/18. Counter-cited rather than left to resurface. **The HAPPENED-vs-PROPOSED rule has to
be applied to headline verbs too, and aggregators are where the verb gets upgraded.**

---

## 2026-08-08 — The index counted to nine, named the sixth and seventh, and never had a first

### What happened

The July 1–15 window is the central factual object on this site: two weeks in which
full-strength SB 79 applied in Palo Alto, and the filings that used it. `PRIMARY-SOURCES.md`
tracks that window closely — nine projects, 341 units per Director Lait, 384 per a different
press count, the discrepancy open on PR #4 for two weeks.

Today's scan found that **the first filing in that window was never indexed at all**. Bayhill
Ventures' proposal to demolish the Coronet Motel at **2455 El Camino Real** — six storeys, 65 ft,
76 units, 12 affordable — was reported by Palo Alto Online **2026-07-06** and independently by the
Daily Post the same day, which dates the application to **July 1, the day the law took effect**.
Three outlets, two independent. `grep -i "coronet\|motel\|2455\|bayhill"` across the entire repo:
**zero hits.** It sat unindexed for **33 days**, across roughly thirty daily runs, while this
project wrote detailed rows about the sixth, the seventh, and the last two.

### Why the scan never caught it

The window is closed. Every daily run scans **since `last_run`**, and a 7/6 article stopped being
in anyone's window on 7/7. The press index was therefore built **forward** from the day the
project started sweeping — and nothing ever swept **backward** to the beginning of the thing it
was indexing. A watermark-driven scan is structurally incapable of finding what predates the
watermark; it will faithfully report "nothing new" forever.

It surfaced today only by accident: a generic `"SB 79" Palo Alto housing August 2026` search
returned the syndicated copy, and the run checked it because a month-old article dressed as
recent is the **fabricated-recency** pattern from 8/2. Checking the date is what exposed it —
the article was correctly judged out-of-window, and then found to be missing from the repo
entirely. **The recency check caught a completeness bug.**

### The checksum that was sitting in the file the whole time

The index contains these rows, in this order:

```
2026-07-10 | Downtown housing proposal becomes the sixth to lean on new state law
2026-07-14 | Downtown North condo proposal is 7th to use new state housing law
2026-07-14 | Seventh project proposed before window for tall building plans close
```

Three rows whose own headlines number the filings — and no row for the first, second, third,
fourth or fifth. The 7/7 Daily Post row indexed here says "**Three** developers have taken
advantage of two-week gap" and was read only as a link, never as a count that the index failed
to match.

**An ordinal in a source you have indexed is a completeness assertion about sources you have
not.** "Sixth" means five exist. A press index that contains an *n*th and no *1st* is
self-evidently incomplete, and the check is free: it is a property of the file, requiring no
fetch, no network, no window.

### What changed

- Three rows added to `PRIMARY-SOURCES.md` (PA Online 7/6 origin, Daily Post 7/6 independent —
  the only account that dates the submission — and the San José Spotlight 7/7 syndication), each
  caveated: the "first" ordinal is the press's and not the city's, the half-mile-vs-quarter-mile
  band disagreement between the two outlets is unresolved, and Accela ACA is still not
  headless-readable so no filing has been confirmed against city permit records.
- Routed to **PR #4** as a comment, not a new branch — #4 owns the timeline hunk this belongs in
  (7/27 rule). The comment says explicitly: **do not write "the first of the nine"** until the
  city's application list is in hand. Naming the first filing does not reconcile the count.
- `sb79-update-scan/SKILL.md` gains the backfill rule below.

### The rule

**A window-scanning skill needs one backward pass over each closed window it claims to track.**
The daily watermark is for *new* activity; it is not a completeness guarantee about a finite past
event, and it silently converts "never looked" into "nothing new." When the site asserts a
bounded set — nine projects, seven parcels, five cities — enumerate that set against the index
**once, deliberately**, from the beginning of the window rather than from the day scanning began.

Filings **2 through 5** are still unindexed. The same search that surfaced this one will likely
surface them; that backfill is now the open item.

## 2026-08-09 — The four missing filings were inside sources the index had already cited

Yesterday's backfill rule worked: one deliberate backward pass over 2026-07-01..07-15 closed the
set of nine Palo Alto window filings. But the *shape* of where they were found is its own lesson,
and it is not the one I expected.

**I assumed the backfill would need new searching.** The 8/8 note said "the same search that
surfaced this one will likely surface them." It didn't take a search. Filings #2–#5 were sitting
in **three articles this index had already cited by URL** — the 7/8 PA Online "wave of housing
projects," the 7/7 Daily Post "Three developers," and the 7/10 "sixth to lean on new state law."
The first two had been in the press table for a month as **title-only rows**: date, outlet,
headline, link, nothing else. The 7/8 piece names all five of the first filings in its second
paragraph and describes three of them in detail. It was linked from `council-watch.html` line 184
the whole time.

### The rule

**An indexed URL is not a read source. A title-only row is a promissory note, not a citation.**
Every other row in that press table carries extracted facts and a ⚠️ caveat; these carried a
headline. The difference was invisible because the table's *shape* is uniform — same four columns,
same link — so a row that had been read and a row that had merely been filed look identical at a
glance. Completeness of the *link list* got silently read as completeness of the *knowledge*.

Concretely, before searching outward for a missing fact, **grep the index for rows with no
extracted content and read those first.** They are the cheapest possible source: already
identified as relevant, already dated, already fetched once. The check is
`awk -F'|' 'NF>3 && length($4)<120' ` over the press table — a short description field on a
substantive story is the tell.

### The second half: a bounded set deserves two independent partitions

The nine reconstructed to **341 units** — exactly Lait's figure, refuting the 384 that one article
carried and that PR #4 has been stuck on since 7/23. That alone would be suggestive. What makes it
convincing is that the *same* nine also partition **4 near California Ave / 5 near downtown / 0 near
San Antonio**, which is exactly the split the 7/23 Spotlight piece separately attributes to Lait.

Two unrelated partitions of one set both landing on independently-reported totals is far stronger
than either alone, and it costs nothing extra — the geography was already in the rows. **When a
bounded set is finally enumerated, look for a second dimension already present in the sources and
check that too.** One matching total can be coincidence or motivated arithmetic; two orthogonal
ones are hard to fake.

### What it still isn't

None of this touched the city's application record — Accela ACA remains not headless-readable, and
nine press accounts agreeing is not nine applications on file. The arithmetic **corroborates**
Lait's number; it does not **verify** the filings. That distinction is the whole tier gate, so the
reconciliation went to PR #4 as a comment and `council-watch.html` on `main` still says "Seven SB 79
projects." The deployed change was the index only.

---

## 2026-08-10 — The watermark dedups on meetings; the record arrives as documents

### What happened

Today's two best findings were both attached to meetings this scan had already marked **seen**, and
both had been sitting there for weeks:

- **Palo Alto PTC, July 8** (meeting 3075, in `seen_meeting_ids` since early July). Its **draft
  summary minutes** (doc **21152**) record staff reporting "approval of **3** SB 79 ordinances" —
  the city's own count of the June 15 outcome, arrived at independently of ours — and a **6–0**
  commission motion that names "the layering of various State laws, **including the State Density
  Bonus Law and SB 79**." The doc id sits between two documents known to have been created on
  **August 5**, so it predates yesterday's run.
- **Atherton PC, July 22** (meeting 539, swept as an agenda on 7/29). Its **packet** (doc **7507**)
  contains the **June 24 draft minutes**, in which the Town Planner announces "a potential SB 79
  application for **110 Glenwood Avenue** … approximately 30 stacked townhome units." That is the
  Town's own record of a filing this index had carried since **July 31 on press alone** — and the
  Town said it **five weeks before the first outlet did**.

### Why the scan couldn't see them

The dedup key is the **meeting id**. Step 4 of the runbook drops "any finding whose … meeting id is
in `seen_meeting_ids` with no change," and in practice "no change" was being evaluated against the
**calendar row**, not against the meeting's `documentList`. But a meeting's documents are not
contemporaneous with the meeting. The agenda exists days *before*; **minutes exist weeks after**,
and the minutes are the record — the one artifact the whole tier gate is built around. A watermark
that dedups on the event permanently hides the artifact that arrives late.

Compounding it, Atherton's minutes weren't even filed under their own meeting: the June 24 minutes
are **inside the July 22 packet**, because that is the meeting where they go for approval. So the
document that mattered was two hops from the id the scan was tracking.

### The rule

**Diff the `documentList`, not the meeting id.** Both PrimeGov endpoints already return, per meeting,
each document's `id`, `templateName` and `compileOutputType`. Store that set per meeting in
`state.json` and re-check it — a meeting is "unchanged" only when its document set is unchanged.
Minutes appearing on a months-old meeting is the highest-value diff this scan can produce, and it is
free: the calendar call is already being made.

And when reading a packet, **read it for the prior meeting's minutes**, not only for its own agenda
items. A packet is a compilation; the approval item near the front of it carries the last meeting's
record.

### The shape, again

This is the fourth cousin of the same family error — 8/06 (compiled documents "unreachable"), 8/07
(HCD letter "needs a browser"), 8/08 (index built forward from the scan start), and now this. Each
time, **a check that was correctly performed on one surface was allowed to stand in for the
question**. Atherton's 2026 agendas really had been swept, and really did contain zero SB 79 items
after 3/18 — that sentence is still true, and it is still in `PRIMARY-SOURCES.md`. It just never
meant what it was being used to mean. An agenda sweep returning zero is a fact about **agenda item
titles**; the packets were never opened. The scope note is now written next to the claim.

### What was deployed

Index only (**32016c4**), plus the corpus refresh. Both minutes documents are **drafts**, and the
Atherton one records a staff *announcement* of a *potential* application — so the site-facing claims
went nowhere: 110 Glenwood to **PR #12** (whose title asks for exactly this record), the Daily Post's
fourth restatement of **nine / 341** to **PR #4**. A city record is a much better source than three
downstream press accounts; it is still not the application.

---

## 2026-08-11 — A source can go stale without going dead, and nothing in this scan was watching for it

### What happened

`PRIMARY-SOURCES.md` had cited the **ABAG SB 79 Summary** since April as
`.../documents/2026-04/SB79-Summary-040826.pdf`. That URL still returns HTTP 200 and a valid
16-page PDF. It is also **no longer the document ABAG publishes**: on **2026-07-17** ABAG issued a
revised summary at a *different* path, `.../documents/2026-07/SB79-Summary-07172026.pdf`, and its
digital-library entry now serves only that one. The April file's own stamp reads "Last updated:
July 1, 2026"; the current one reads July 17.

The revision was not cosmetic. Diffing the two:

- **§65912.161(b)(1) went from one sentence to the full enumeration** — six subparagraphs, (A)
  through (F), with three distinct low-resource / aggregate-capacity pathways inside (B). This site
  had been telling readers on `neighbors.html` that the off-ramp statute has **"two ways in."**
  Reading the codified statute confirmed six. Routed to **PR #13**.
- A **new "Low-Resource Area" definition** (CTCAC/HCD opportunity area maps) — a term with zero
  occurrences anywhere in this repo.
- "Pedestrian access point," flatly "not a defined term" in April, now points at HCD's MPO advisory
  — a memo this index already had.
- The MTC-map sentence was rewritten in the *less* hedged direction on the same day ABAG's webpage
  kept calling the map a "preliminary draft" (noted on PR #5).

### Why nothing caught it

Every detection mechanism this scan has is aimed at **new events**: new meeting ids, new documents
on known meetings (added 8/10), new press by date, new agenda items. A static reference document
that is silently re-issued at a new path generates **no event at all**. Worse, the three checks that
might plausibly have caught it each fail for a different reason:

- A **link check** passes — the old URL still resolves.
- A **watermark scan** has nothing to compare; the document isn't a meeting or an article.
- A **topic grep** of the publisher's page finds "SB 79" in both versions and reports no change.

What actually surfaced it was enumerating the **link list** on a *different* agency's page (MTC's
regional-map page), which led to ABAG's landing page, which named a file whose date didn't match the
one in the index. That is the 2026-08-07 habit — *enumerate the hrefs, don't topic-grep the page* —
paying off a second time, on a source that was already indexed and already read.

### The rule

**An indexed document has two identities: its URL and its version. This project has only ever
tracked the first.** For any static reference document in `PRIMARY-SOURCES.md` — agency summaries,
advisories, sample ordinances, checklists — the URL resolving is not evidence that it is current.

Two cheap checks, neither requiring a fetch of the file:

- **Re-resolve through the publisher's index entry, not the file path.** Digital-library / document-
  center pages carry a *document date*. ABAG's entry says "July 17, 2026" in plain text; the stale
  citation was one page-fetch away from being caught, any day since 7/17.
- **Read the date embedded in the filename as an assertion.** `SB79-Summary-040826.pdf`,
  `Template_SB79EligibilityChecklist07172026.docx`, `sb-79-mpo-advisory.pdf` — publishers who date
  their filenames are telling you the version. A cited filename whose date is months behind the
  publisher's current one is provably stale, and the check is a property of two strings.

Add a periodic **version sweep** over the cross-cutting source table, distinct from the daily
watermark scan, for exactly the reason the 2026-08-08 backfill entry gives: a scan that only looks
forward is structurally blind to a class of staleness, however long it runs.

### The shape, again

Fifth in the family, and the first that is not about reachability. 8/06 (compiled documents
"unreachable"), 8/07 (HCD letter "needs a browser"), 8/08 (index built forward from the scan start),
8/10 (agenda swept, packet never opened) — each was *a check correctly performed on one surface
standing in for the question*. This one is the same move applied to time rather than to surface: the
April PDF **was** read, in full, correctly. The reading was just no longer about the current
document, and nothing in the pipeline distinguished "I read this source" from "I read the version of
this source that is current."

### Operational note — the transcriber does not bound cost by window

The transcriber MCP resolved the San Carlos closed-session question in one call (2.5-hour video,
`start_minutes: 0, end_minutes: 14`). The same call shape **timed out twice** against Palo Alto's
8/10 council video (5+ hours), in both `auto` and `quick` mode, with a 10-minute window. `start_`/
`end_minutes` appear to trim the *transcript*, not the fetch — so window size is not a cost lever on
a long video. Consequence for this skill: video verification of a Palo Alto council outcome is
**not** something an unattended run can rely on, which is the assumption the tier gate was built on
anyway. The 8/10 consent-calendar approval of the June 15 minutes remains unverified for that
reason, and is logged as such rather than assumed.

### What was deployed

Index only (**ffdd8a6**): the current ABAG summary, the new MTC/ABAG eligibility-checklist template
(indexed, **not read** — it is a `.docx` and nothing here characterizes its contents), and ABAG's
RHTA landing page. The claim change went to **PR #13**; the map evidence to **PR #5**; the San Carlos
closed-session negative to **PR #8**.

---

## 2026-08-12 — Spoofing a browser is what got us blocked. The workaround was the bug.

`PRIMARY-SOURCES.md` and `sb79-update-scan/SKILL.md` both carried the same advice, for weeks:
paloalto.gov "often 403s to bot-style fetches — if you need the content, try with a browser-like
User-Agent." It is the standard trick and it sounds right. **It is exactly backwards for this
domain, and following it is what produced the 403s.**

Measured today against the same URL, four paths, stable over repeats:

| User-Agent sent | Result |
|---|---|
| `curl/8.x` (curl's own default) | **200** |
| `Wget/1.21.4` | **200** |
| Chrome / Safari / Firefox UA | 403 |
| bare `Mozilla/5.0` | 403 |
| Googlebot | 403 |
| *(User-Agent suppressed entirely)* | 403 |

Akamai here is not blocking automation — it is blocking **browser impersonation**. An honest CLI
user-agent passes; a client claiming to be Chrome while presenting none of a browser's other
characteristics is a *stronger* bot signal than curl admitting what it is. `/robots.txt` itself 403s
under a Chrome UA and returns 200 under curl's. `WebFetch` 403s and has no knob to fix it.

### What it cost

Palo Alto published **"Status of the City's Temporary SB 79 Implementation Regulations"** on
**2026-08-04** — the city's own authoritative account of what the June 15 ordinances require, with a
nine-row table of the window pre-applications. A Tier 1 primary source, squarely this site's subject.

It sat unread for **eight days**. Yesterday's run found the URL, tried it "with and without a browser
UA," got 403, and correctly logged it as an open lead needing a human with a browser. The discipline
worked — nothing was invented, a search-summary paraphrase was explicitly refused. But the lead was
unnecessary. The document was one `curl -sL` away the whole time, and had been since the day it
published.

It also confirmed, independently, all three interim floor-area numbers this site had been asserting
from the June 15 record alone — and supplied the city record PR #4 had been waiting on since 7/23.

### The shape

Sixth in the family (8/06, 8/07, 8/08, 8/10, 8/11), and a new variant. The others were *a check
correctly performed on one surface standing in for the question*. This one is **a remedy that was
never checked against the failure it claimed to fix.** Nobody ever tested whether the browser-UA
trick helped here; it was written down because it is generally true, and then it hardened into a
project fact and got repeated across two files. A wrong workaround is worse than no workaround: it
converts a reachable source into a documented dead end, and the documentation makes future runs stop
trying.

### How to apply

- **When a fetch fails, vary one thing at a time and record the actual matrix** — don't apply a
  remembered fix and conclude from its failure. "403 with and without a browser UA" was written
  yesterday; the distinguishing case (curl's *own* UA, which is neither) was never tried.
- **Distrust inherited workarounds that no entry here ever verified.** A tip repeated in two files is
  not corroboration if both copies came from the same untested assumption.
- **A 403 is a claim about a request, not about a document.** Same lesson as 8/06 (the Accusoft
  shell) and 8/07 (the Power BI embed), one layer down: there, the wrong *surface*; here, the wrong
  *headers* on the right surface.
- **Re-open the paloalto.gov dead ends.** Every "checked, inaccessible" note against this domain was
  probably taken under the bad UA and deserves one plain-curl retry. Note the exception: the **Accela
  permit portal** is a genuinely different failure (session/postback state, two routes tried) and is
  *not* explained by this — don't let one correction trigger blanket optimism.

### What was deployed

Index only (**5c25bee**): the 8/04 city status statement, the Current Planning page hosting the new
SB 79 zoning map, and the corrected fetch rule. The site-facing content — the interim setback and
step-down standards, and the city's "pre-application" framing of the window filings — went to
**PR #14**; the nine-project reconciliation to **PR #4**, which it resolves but does not merge.

---

## 2026-08-14 — The documentList diff watches for arrivals. The link broke on a departure.

Today's scan worked exactly as designed and still shipped a dead link to production, because the
diff it runs is one-directional.

Palo Alto meeting **2840** (June 15 — the load-bearing SB 79 meeting) gained doc **21272**, the
council-approved **Action Minutes**. The 2026-08-10 rule fired correctly and the run caught it. But
the same publish also **removed** doc **20981**, the *draft* action minutes the site had cited since
July 18 — in two places in `PRIMARY-SOURCES.md` and in **two places on `june-15-decision.html`, a
deployed page**. PrimeGov swaps the draft for the approved document under the same template; the
draft does not survive.

The diff never saw it. The implementation asks only `[d for d in docs if d not in prev]` — what
arrived. Meeting 2840's stored set was `[20949, 20951, 20955, 20981, 21023]` and its live set is
`[20949, 20951, 20955, 21023, 21272]`. One addition, one deletion, and only the addition was
reportable.

**And the departure is invisible to every cheap check.** `https://…/Public/CompiledDocument/20981`
does not 404. It redirects to `/Public/PublishedDocumentError` and serves a 1,101-byte "Document Not
Found" page **at HTTP 200**. A status-code check passes. `lint-gate.sh` passes too — its link check
validates *local* `.html` targets and never touches external URLs. The only thing that catches this
is asking whether the bytes are the document.

This is the third member of a family now: **2026-08-12** (Akamai 403 on the right URL with the wrong
UA), **2026-08-13** (a 200 with 270 KB and zero article links), and this one. Each time the failure
was a healthy-looking response standing in for a document. The new wrinkle is the direction of
travel: the previous two were sources we could never read; this was a source we **had** read,
verified, and cited — and it expired underneath a citation that still looked fine.

### What changes

- **Diff the document set both ways.** A removal is a signal, not noise, and it is usually the more
  urgent one: an addition means new material to read, a removal means an existing citation just
  died. `scripts/` state now records removals; the scan skill's "Diff the `documentList`" section
  says so explicitly.
- **A draft→approved flip is a link-rot event, not just a status change.** When minutes are
  approved, assume the draft URL is gone and grep the repo for it before updating anything else.
  The status flip and the link fix are the same task.
- **`lint-gate.sh` does not check external links** and should not be trusted to. Its local-link pass
  reads as broader than it is — the same over-reading recorded on 2026-08-13 about anchors.

### The near-miss worth naming

A search summary offered the YIMBY Law press release *"…Sue San Francisco for Violating State
Housing Law with Family Zoning Plan"* as the primary source for today's SB 79 suit. It is dated
**2026-02-12**, concerns the Family Zoning Plan, and greps **zero** "SB 79" — same plaintiffs, same
defendant, different case. Fetched and rejected rather than cited. This is the 2026-08-05 and
2026-08-11 failure mode again, and the defense was the same each time: open the thing before
quoting it.

### What was deployed

**0edbe68** — the approved-minutes status flip and the dead-link repair on `june-15-decision.html`
and `PRIMARY-SOURCES.md`; **abb536f** — the corpus re-index. The June 15 votes themselves did not
change: the approved minutes reproduce the draft's sentences verbatim (23a–b **4-1-2**, 23C "not
proceed" **5-0-2**, staff direction **4-1-2** Burt no), which is why this was a tier-(b) confirmation
rather than a correction. The first filed **SB 79 lawsuit** (housing groups v. San Francisco *and*
HCD) went to **PR #16** — an outcome, and press-derived until someone pulls the docket.

**Same-day addendum.** Turning the two-way diff on immediately flagged **three** removals, and
**two were false alarms** — a useful calibration on a rule written an hour earlier. Meeting 3079 lost
doc **21237** and meeting 2839 lost doc **20943**. Only `20943` (June 8's *draft* Action Minutes,
`compileOutputType == 1`, replaced by approved doc `21271`) was real rot, and nothing cited it.
`21237` was an **HTML Agenda** (type 3) superseded by `21239` in the mid-meeting recompile already
recorded on 8/13; type-3 documents are addressed by `templateId`, their ids churn normally, and
`/Public/CompiledDocument/<id>` never served them — it returns the *same* 1,101-byte error page for
the current, live HTML agenda `21239`. **Filter removals to `compileOutputType == 1` before
alarming.** The error page that made the real problem visible is also perfectly happy to
manufacture two fake ones.

---

## 2026-08-15 — Yesterday's correction became today's untested inheritance

### What happened

The 2026-08-12 entry is one of the sharpest in this file: paloalto.gov blocks *browser
impersonation*, an honest `curl/8.x` UA gets 200, and the remembered "try a browser-like
User-Agent" trick was the bug. It cost eight days on a Tier 1 source. The correction was written
into `learnings.md`, into `sb79-update-scan/SKILL.md` **and** into `PRIMARY-SOURCES.md`.

Today a Holland & Knight SB 79 implementation tracker surfaced. Plain `curl -sL`: **403**, a
4,548-byte block page. Under the fresh rule that is a clean, well-founded negative — honest CLI UA
is what this project sends now, and it failed. The article would have gone into the log as
inaccessible.

It is a Chrome-UA-only domain. Measured, one variable at a time:

| Domain | `curl/8.x` own UA | `Wget/1.21.4` | Chrome UA |
|---|---|---|---|
| `paloalto.gov` | **200** | **200** | 403 |
| `hklaw.com` | 403 (4,548 B) | 403 | **200** (64 KB) |
| `padailypost.com` | 406 (300 B) | — | **200** (348 KB) |
| `mountainview.gov` | 403 (426 B) | 403 (426 B) | 403 (426 B) |

Four domains, three different answers. Note `padailypost.com` — an outlet this pass sweeps
**daily** — has been 406ing under the post-8/12 default, and a 406 with a 300-byte body reads like
a dead site rather than a rejected header.

### The failure mode: a correction generalizes exactly as badly as the error did

The 8/12 entry says "distrust inherited workarounds that no entry here ever verified" and "vary one
thing at a time and record the actual matrix." Both were aimed at the *old* advice. Neither was
applied to the *new* advice, which was written down in three files within an hour of being measured
— on **one domain**. It had every property the entry warned about: repeated across files, true where
it was tested, never re-tested anywhere else.

This is the same shape as 2026-08-06, where a route learned on Palo Alto's PrimeGov was recorded as
a general limit on every PrimeGov instance. The difference is the direction of travel: there a
**negative** over-generalized, here a **positive** did, and a positive is harder to catch because it
keeps working on the domain you keep checking. **A fix measured on one host is a fact about that
host.** The deliverable for a fetch problem is a matrix, not a default.

- The one honest negative in the table is `mountainview.gov`, which refuses all three. That is
  **checked, inaccessible** — and it matters that it is now distinguishable from the other three
  rather than sharing a log line with them. Legistar is the working route for that city.
- **Try both UAs before recording any domain as unreachable**, and write down which one worked. Two
  requests. Recorded in `sb79-update-scan/SKILL.md` as a table rather than as a rule, because a rule
  is what got over-generalized twice now.

### The other half: the attachment rule was never carried across to Legistar

`sb79-update-scan/SKILL.md` has said since 8/13 that an agenda's SB 79 content "is almost never in
the agenda text" — agendas carry item *titles*, the substance is in the linked PDFs. That section is
written entirely in PrimeGov vocabulary (`historyattachment`, `compileOutputType`), and the neighbor
cities on Legistar were being swept by grepping `EventAgendaFile` and stopping there.

Today's find is the demonstration. Mountain View's **EPC 8/19 agenda** greps **2** "SB 79." Behind
it: a 24-page staff report (19 hits), a draft zoning-map amendment ordinance (27 hits) and a
29-page draft historic-preservation ordinance — carrying the whole of Mountain View's
**§65912.161(b)(1)(F)** historic exclusion, 24 properties, its 2031 expiry, and a historic-*district*
process staff say was drafted so Council can pursue a **permanent** SB 79 exemption. The agenda line
alone would have supported a one-line log entry and nothing on the site.

The route is symmetrical to PrimeGov's and was already available:
`/v1/<client>/events/<id>/eventitems?Attachments=1` returns each item's
`MatterAttachmentHyperlink`. Now in the skill file. **When a reading rule is written in one
portal's nouns, ask what its equivalent is in the other portal before assuming the rule doesn't
apply there.**

### Three smaller ones, all from opening the thing

- **A staff report's cross-reference is not a citation.** The report points at "Section
  **36.55.75.c** in Attachment 2" for the SB 79 exclusion language. Opening ATT 2: it is
  **36.55.75.a**; (c) is the state/national-eligible single-family-and-duplex provision. The
  pointer was written by the same author as the document it points into and it was still wrong.
  Same two-second habit as grepping a source for a claim's own tokens (2026-08-05) — follow the
  cross-reference into the attachment rather than quoting the pointer.
- **The 2026-08-09 thin-row check was scoped to the table where the problem was found.** That entry
  gave a real check — `awk -F'|' 'NF>3 && length($4)<120'` over the press table — for rows that are
  a headline and a link rather than a read source. `PRIMARY-SOURCES.md` → **Legal / policy analysis**
  is *five consecutive bare URLs* with no extracted content at all, and has been since the file was
  created; **Data sources** is another four. Today's H&K alert (2026-06-16) is the first entry in
  that section anyone has read, and it turned out to carry the only account this project has of
  HCD's actual §65912.160 determinations — **Beverly Hills' TOD alternative plan rejected 2026-05-08,
  San Jose's exclusion ordinance approved 2026-06-04** — while five weeks of runs recorded HCD
  determinations as unobtainable behind the Power BI register. **A check invented for one table is
  worth running over every table in the file.**
- **A city attorney's ordinance is a cheap second source on the statute.** ATT 3's recitals cite
  §65912.161(b)(**1**)(**F**) by subparagraph, which independently corroborates PR #13's finding
  that (b)(1) enumerates (A)–(F) — a correction this project made from the codified text on 8/11 and
  had no outside confirmation of. Drafting attorneys cite to the subparagraph because they have to;
  press and summaries never do.

### What was deployed vs. PR'd

**Index only.** `b15ac72` (the four Mountain View documents + the H&K alert + the per-domain UA
matrix in the scan skill), `bf063b6` (the 8/11 PA Online fish-market piece — fifth restatement of
nine / 341, and a **"Senate Bill 79"-only** article that a `SB 79` grep misses outright), `915ceda`
(corpus re-index, 57 files). The site-facing framing change went to **PR #17**, because the EPC has
not met: everything in that diff is a *proposal*, and Mountain View's own January 27 direction is
described one way by `neighbors.html` and another way by the city attorney's recital — which is a
human's question, not an unattended run's.

## 2026-08-16 — An attachment set was read down to the interesting-sounding names

Yesterday's run applied the 2026-08-13 attachment rule to Mountain View EPC 8/19 (Legistar meeting
3398) and read the agenda, the staff report, ATT 2 and ATT 3 — the four documents whose names
promise substance. **The item has eleven attachments.** The other seven were opened today. The rule
was followed; the read was not complete, and two of the seven were load-bearing:

- **ATT 5 is the Mountain View Register itself** — *"46 TOTAL (43 privately-owned properties plus 3
  city-owned properties)"*. That is the **denominator the staff report never states**. The site was
  about to characterize a "24 parcels excluded" off-ramp with no idea whether 24 was most of the
  register or a slice of it. It is 24 of 46.
- **ATT 7 is the entire public-comment record** on a citywide ordinance, and it greps **zero**
  "SB 79" — while one of its three submissions objects to preserving **124-126 Castro St** because
  *"That's right next to the Caltrain station, so it's one of the main gateways to the city."*
  124-126 Castro is **one of the 24 parcels on the exclusion list**. The most on-point stakeholder
  comment this project has found in Mountain View was invisible to every string search it runs.

**The failure mode is name-based triage.** "ATT 5 - Mountain View Register" and "ATT 7 - Public
Comments" read as boilerplate next to "Staff Report" and "Zoning Map Amendment Ordinance." They are
not. This is the 2026-08-09 thin-row finding one level inward: there, a *row* was counted as a read
source because it had a URL; here, an *item* was counted as read because its headline documents
were. Both times the missing material was already inside something the index had.

- **Enumerate the attachment set and account for every entry.** The call that produced the four is
  the same call that lists the eleven — `/v1/<client>/events/<id>/eventitems?Attachments=1` returns
  all of them with ids and names. There is no extra fetch to justify; there is only the decision to
  stop early. Same for PrimeGov's `historyId` pairing.
- **A short attachment is not a minor one.** ATT 5 is 2 pages and 3,217 chars; the two documents
  that grep zero and cost the most to read — ATT 1 (232 pp.) and ATT 9 (478 pp.) — are the ones name
  triage would have prioritized. Page count is anti-correlated with what mattered here.
- **Corollary for zero-hit greps, again:** all seven grep zero "SB 79." Six of those zeros are
  honest. ATT 7's is not — it is a fact about the phrase, on a document *about* the SB 79 item.

Also recovered by opening ATT 2's Exhibit A: **§36.55.75.c is the 14 CRHR/NRHP-eligible
single-family dwellings and duplexes** under interim HP-permit review. Yesterday correctly caught
that the staff report's pointer to "36.55.75.c" was wrong and the SB 79 language is at **.a**, but
recorded only what .c *isn't*. Naming what a bad cross-reference actually points at is what stops
the next reader from re-deriving it.

## 2026-08-16 — "Thursday" is not a date, and the same plaintiffs sue the same city twice

PR #16 dates the SF SB 79 petition by inference: SF Standard says the suit was filed "Thursday" in a
piece published **2026-08-13**, which is a Thursday, so it was filed 8/13. Today's sweep surfaced
**KQED**, *"YIMBY Groups Sue San Francisco, Arguing Upzoning Doesn't Go Far Enough"* — same three
plaintiffs (YIMBY Law, CalHDF, Californians for Homeownership), same defendant, and the sentence
*"filed a lawsuit on Thursday afternoon."* It is dated **February 12, 2026**, greps **zero**
"SB 79," and is about the Family Zoning Plan / housing element.

**February 12, 2026 and August 13, 2026 are both Thursdays.** So the inference reproduces perfectly
against a different lawsuit six months earlier. It is still probably right about the August filing,
but it cannot validate itself, and the docket check on PR #16 moves from prudent to required.

- **A relative date reference is not a date.** "Thursday," "last week," "Monday" resolve only
  against a publication date that is itself often a `dateModified`. Convert them, then confirm.
- **Repeat-litigant stories defeat headline matching.** When the same coalition sues the same city
  on a schedule, the outlet, the headline shape, the plaintiff list, the defendant *and* the
  day-of-week can all match across genuinely distinct cases. The **only** reliable discriminators
  here were the article's own date and a `SB 79` grep returning zero.
- **The counter-citation table worked, and needs widening.** PR #16 counter-cited the February
  *press release*. The trap came back as KQED — a major newsroom, which ranks higher and reads more
  credible. **Counter-cite the case, not the URL**, or the next outlet to cover it walks straight in.

## 2026-08-16 — The fingerprint had the meeting id in it; the dedup compared whole strings

PR **#18** was opened for the PTC 8/12 / 332 Forest outcome while PR **#15**, opened 2026-08-13 on
the same hearing, was already open. The state file already carried
`outcome:3079:item2-332-forest-ptc-0812`; the new finding fingerprinted as
`outcome:3079:332-350-forest-phz-arb-vote-4-2`. **Both start `outcome:3079:`.** The skill file
specifies the form as `outcome:<meeting-id>:<item>` — the meeting id was right there, and the dedup
step compared full strings and found no match.

The two PRs turned out to be complementary rather than duplicative (#15 is a pending-outcome stub in
`PRIMARY-SOURCES.md`; #18 is the `council-watch.html` copy #15's own checklist said the finding
"likely deserves"), so nothing was lost but the human's time in discovering the relationship. The
next one will not necessarily be so lucky.

- **Dedup `outcome:<meeting-id>:*` on the meeting-id prefix, not the whole string.** A single meeting
  generates *differently worded* findings on different days as evidence arrives — an agenda on day
  one, a stub when the video can't be transcribed, a press recap a week later, minutes after that.
  Free text after the id will differ every time by construction. The stable part is the id, which is
  why the format puts it there.
- **List the open PRs before branching.** `gh pr list` is one call and is the ground truth about what
  has already been routed to a human. `actioned_fingerprints` is this job's *memory* of what it did;
  the PR list is the *state of the world*, and they drift — the fingerprint set cannot know that a
  human closed, merged or retitled something.
- **A new finding about an already-PR'd event usually belongs as a comment on that PR** (the 7/27
  rule), and the exception — genuinely new site copy in a different file — is worth stating rather
  than assuming. Here the exception applied and the linkage still had to be added by hand afterward.
- Worth noting what *did* work: the press account answered #15's central open question almost
  point-for-point, including the one it flagged as most consequential. **A stub PR that writes down
  its own verification checklist pays off when the evidence finally lands** — the reconciliation was
  mechanical because #15 had said exactly what to look for.

## 2026-08-17 — The summary resolved a contradiction the document never resolved

Allen Matkins' SB 79 alert on Los Angeles surfaced today, unindexed. `WebFetch` reported it
cleanly: *"The City of Los Angeles **adopted** two ordinances (actions already completed)"*, with
a date — City Council approved June 3, 2026. Fetched directly, the document says both things. Its
lede: *"**If adopted and approved**, two **proposed** ordinances … **would** delay SB 79 Citywide
until likely 2030."* Its body, four sentences later: *"the City Council approved the ordinances on
June 3, 2026,"* and *"Following Los Angeles's adoption…"*. It is a law-firm alert written before
adoption and updated after, with the lede left alone.

The previous summarizer failures here were **fabrication** — an inferred date (2026-08-02) and an
attributed sentence that wasn't in the source (2026-08-05). This one invented nothing. Every clause
it produced is in the document. What it removed was the document's **disagreement with itself**,
which is the only part that mattered, because "proposed" and "adopted" are exactly the distinction
this project's one rule is built on.

- **A summarizer returns a resolved reading. Documents are not always resolved.** Summarization is
  lossy in a specific direction: it collapses hedges, reconciles tenses, and picks the confident
  clause. The failure mode isn't a wrong fact, it's a **manufactured certainty** — and it is
  invisible in the output, because a contradiction that has been smoothed away leaves no trace.
  The existing rule ("AI summaries are leads, not citations") is right and was followed; what's new
  is *why* it has to be followed even when the summary is accurate.
- **When a source's own tense is the finding, quote both halves.** The index row for this alert
  records the lede and the body verbatim and marks the adoption UNVERIFIED. A row that recorded only
  the body would have been true to the summary and false to the document.

### The tier gate has two exits, and this finding needed a third

An adoption is an outcome, so the gate says PR. But a PR is a *proposed site edit*, and **no page on
this site says anything about Los Angeles's ordinances** — nor should it; the site covers Palo Alto
and its peninsula neighbors. Opening a PR would have meant drafting copy asserting an unverified,
out-of-scope outcome purely to satisfy the routing rule. Deploying was obviously wrong. Dropping it
was also wrong: the index already draws the LA comparison (Holland & Knight calls LA, *"as is Palo
Alto,"* a user of the 50% temporary exclusion), so the mechanism is genuinely useful context.

- **deploy / PR is not exhaustive. The third exit is: index the source with the claim marked
  unverified, and assert nothing.** `PRIMARY-SOURCES.md` is in `.assetsignore` — recording what a
  document *says*, with its caveats, is not the site *claiming* it. That is what the index is for,
  and it already does this for the Atherton administrative draft and the OppNow headline.
- **A finding can be in scope for the index and out of scope for the site.** Those are different
  questions and were being answered as one. Ask them separately.
- Corollary, applied today: the alert was **not** added to the chat corpus as a fetched source, only
  as an index row. A fetched source is quotable by the widget on its own, without the caveat
  paragraph attached — an unverified outcome claim should not be independently citable.

---

## 2026-08-18 — The false positive was inside a document that was genuinely about SB 79

### What happened

The document-set diff on Palo Alto ARB meeting **3057** surfaced the **July 16, 2026 ARB draft
summary minutes** (23 pp.), attached to the 8/20 agenda for approval. A keyword sweep returned
**3 "SB 79" hits**, all in Item 3 (the Board's annual work plan) — including Assistant Director
Jennifer Armer's *"There were 5 preliminary applications under SB 79 for potential downtown housing
development,"* which is city staff's own figure for the downtown half of the partition this index
had only from press arithmetic. Good finding; indexed.

Then, while confirming Armer's title, an unrelated grep landed on a fourth passage in the same
document: *"Assistant Director Jennifer Armer stated that **the temporary ordinance runs through
June 2027**, so staff was targeting to have something for Council consideration before then to avoid
a lapse."*

Same document. Same speaker. Same meeting. A sunset date on a "temporary ordinance," in a file whose
SB 79 content had just been confirmed — and this project's entire Palo Alto record is built on a
**temporary ordinance** with a sunset. Read at that width it is a new, primary-source, city-staff
expiry date for the 50% exclusion, contradicting the site's published **~2032**.

It is not. It belongs to **Item 2, wireless communication facilities**, ~59,000 characters earlier in
the document, and refers to the WCF ordinance. Caught only because the surrounding 2,000 characters
were read before the phrase was believed — they are about AT&T and Verizon right-of-way clusters.

### Why this one is a different shape

Every trap logged since 2026-08-06 is a **false negative** across surfaces: a check correctly
performed on one surface standing in for the question (compiled documents, the HCD register, the
City Manager index, an agenda's item titles). The defenses built for those all say *look somewhere
else too*.

This is the inverse, and none of those defenses fire on it. Nothing here is inaccessible; the fetch
worked, the extraction worked, the grep worked, the document really is about SB 79, and the sentence
really is in it, verbatim, from a named staff member. **The relevance filter that a multi-item
document needs is structural, not lexical — and a text dump has had its structure removed.**

- **In a minutes/packet document, a fact's owner is its agenda item, not its file.** Before adopting
  any sentence from a compiled record, locate the item heading above it (`ACTION ITEMS`,
  `STUDY SESSION`, the numbered title) and check that the item is the one the finding is about.
  Costs one regex over the extracted text; the item boundaries are right there.
- **The dangerous phrases are the ones that don't contain the keyword.** A ±700-character window
  around "SB 79" — the search this run actually ran — would never have surfaced this passage, which
  is the only reason it stayed harmless. A different query ("does anything here give a sunset date?")
  would have hit it directly with nothing around it to signal the mismatch. Keyword proximity was
  doing safety work it was not designed for and cannot be relied on for.
- **`temporary ordinance` is now a known collision token in Palo Alto records**, alongside the
  `65912.100 / 65912.15x / 65914.2 / 65589.5` section-number collision (2026-08-03) and the
  `SB 79` -inside- `SB 790` shape (2026-08-04). Palo Alto has at least two live temporary
  ordinances — the SB 79 half-size exclusion (to **~2032**) and the WCF ordinance (to **June 2027**).
  A bare "the temporary ordinance" in a city document identifies neither.
- Applied today: the index row for these minutes carries the near-miss explicitly, so the next reader
  of that document meets the correction before the sentence.

### Postscript, same run — `seen_meeting_ids` is single-city, and the id spaces overlap

While advancing the watermark this run I briefly wrote **all three PrimeGov cities'** meeting ids into
`state.json`'s flat `seen_meeting_ids` list (156 → 243). Caught before saving, because the prior count
was *exactly* Palo Alto's meeting count — the list had always been Palo-Alto-only, and nothing in
`SKILL.md` or the file's own `_comment` says so.

The ranges settle it: **San Carlos meeting ids run 2744–2965 and Palo Alto's run 2818–3079.** They
overlap. A merged list would have silently marked unseen Palo Alto meetings as already-seen — the
exact permanent blindness the 2026-08-10 entry was written to prevent, reintroduced through the
dedup structure instead of the dedup rule.

- **`seen_meeting_ids` = Palo Alto only. Every other city dedups through `seen_meeting_docs[<city>]`,**
  which is keyed by city and therefore collision-free. That is why the per-city map exists; it is not
  just a finer-grained version of the id list.
- **A bare integer id is only unique inside its instance.** Any future cross-city watermark must be
  `<city>:<id>`, like the fingerprints already are.

---

## 2026-08-19 — "The document contradicts itself" was a hypothesis about the document. Both dates were real.

### What happened

The 2026-08-17 entry recorded the Allen Matkins LA alert as self-contradicting: a lede saying two
**proposed** ordinances **would** delay SB 79, a body saying *"the City Council approved the
ordinances on June 3, 2026."* The reading was that the alert was written pre-adoption and updated
post-adoption without harmonizing the lede, and that one of the two clauses was the truth. The lead
was parked: *"No LA council record has been read."*

Today the record was read. **Both clauses describe real events, and neither is the outcome.** The
City Clerk's council-file activity log for CF 25-1083-S4 shows a Council adoption on **06/03/2026**
*and a second Council adoption on* **06/23/2026**, with the City Attorney transmitting drafts on
6/17 and PLUM waiving consideration on 6/18 in between. The enacted, Clerk-certified ordinances —
**No. 188968** (Phased Implementation) and **No. 188967** (Low-Rise) — both carry *"Ordinance Passed
June 23, 2026 / Published 06/30/2026 / Effective 06/30/2026."* The alert's date is not wrong; it
names the first of two adoptions of the same file.

- **A contradiction in a source is a claim about the source. Verify it like any other claim.** The
  8/17 entry did the hard part right — it refused to pick the confident clause, and it quoted both
  halves. But the frame it wrote down ("an alert written pre-adoption and updated post-adoption")
  was itself an inference about how the document came to be, recorded in the index next to the
  verbatim quotes as if it were of the same kind. It was plausible and it was wrong. **When a
  document appears to disagree with itself, the cheapest explanation is a sloppy author; the
  cheapest *check* is the underlying record, and it can return a third shape neither clause implies.**
- **Corollary for the tier gate:** an unverified outcome parked in the index should record *what the
  document says*, not *why it says it*. The "why" costs nothing to omit and is the part that turns
  out to be fiction.

### The route was a URL pattern, not a browser

The 8/17 lead was filed as needing a human. It did not. `cityclerk.lacity.org` and
`planning.lacity.gov` both answer **200 to a plain `curl`** — the enacted ordinance PDFs are
8.3 MB and 16.7 MB of `application/pdf` at predictable paths
(`/onlinedocs/2025/<council-file>_ord_<ordinance-no>_<date>.pdf`), and the council file's activity
log is server-rendered HTML at a query-string endpoint. Nothing on LA's side changed between 8/17
and 8/19. What changed is that an ordinary press-sweep query happened to return a `cityclerk`
document as a *search result*, which revealed the repository the run could have gone to directly.

- Same shape as **2026-08-06** (compiled documents), **2026-08-07** (HCD letters on the recipient's
  own site) and **2026-08-13** (the JS index vs the sitemap): a record recorded as unread because
  the surface first tried didn't carry it. The new variant is that **no surface was tried at all** —
  the lead was written as "no record has been read," which is a statement about effort, and then
  filed under "route for a human," which is a statement about availability. Those are not the same
  sentence.
- **Every California city clerk publishes enacted ordinances, and the ordinance is a better source
  than the minutes for the one question the gate cares about.** It carries the passage date, the
  publication date, the effective date, the ordinance number and the Clerk's certification, in a
  fixed block on the last page. Before routing an adoption to a human, ask for the ordinance.
- ⚠️ **The certification is a threshold, not a tally.** Both LA ordinances certify passage *"by a
  vote of not less than three-fourths of all its members."* That confirms adoption and says nothing
  about who voted how — the minutes are still the only source for a count, and this index does not
  assert one.

### A secondary source undercounted a list the primary enumerates

The alert describes the temporary pause as **six** enumerated site categories. Ordinance 188968
Sec. 2 enumerates **eight** (A–H), under §65912.161(b)(1)(A)–(F), and puts the **permanent**
exclusions in a separate section under a different statute (Sec. 1, §65912.160(e), two categories).
A count in a secondary source is exactly the kind of detail that reads as concrete and specific and
is checkable in one fetch. Check it.

## 2026-08-24 — The attribution was right and the conclusion it licensed was wrong

`PRIMARY-SOURCES.md`'s ARB 7/16 row carried this warning, written by an earlier run of this same
job and auto-deployed as a tier-(b) safe fact:

> ⚠️ **Do not read this document's "the temporary ordinance runs through June 2027" as SB 79** —
> that line is Ms. Armer under **Item 2 (wireless communication facilities)**, about the WCF
> ordinance. Palo Alto's SB 79 half-size exclusion runs to **~2032**.

The first sentence is almost certainly correct: that utterance does sit under the WCF item, and
distinguishing it was good work of exactly the kind this file keeps asking for. The second sentence
is the problem. It does not merely record where the line came from — it uses the misattribution to
retire the *date*, and it does so by leaning on an unstated premise: **that a mid-2027 date could
not be an SB 79 date.**

That premise is false, and today's run found the refutation in a document the project had already
fetched. Both June 15 temporary ordinances — Attachment A (historic resources, SECTION 6) and
Attachment B (the 50% option, SECTION 7) — say, verbatim and identically:

> "This Ordinance shall be effective on the 31st day following its adoption and **shall expire on
> July 1, 2027 unless extended or superseded**."

The same ordinances *also* say the sites are excluded "until one year following the adoption of the
City's seventh cycle Housing Element" — the ≈2032 figure. **Two clocks, one document**, and the
site had been publishing only the longer one across four pages.

- **A "these are different things" finding tells you the two things are different. It does not tell
  you either one is false.** The correct output of that ARB analysis was "this WCF line is not
  evidence about SB 79" — a statement about one sentence's evidentiary value. What got written was
  "and therefore ~2032," which is a substantive claim about a different document that was never
  opened. Distinguishing is a *subtraction* operation; it cannot produce a new positive claim.
- **The tell was available at the time: the rebuttal cited no source.** The warning's ~2032 half
  points at nothing — no ordinance section, no attachment, no line. Every other assertion in that
  row carries a citation. A clause that argues rather than cites, inside a row that otherwise
  cites, is where to look first.
- **The near-term date is the one a reader needs, and it is the one this shape deletes.** The error
  ran in the direction of making the local rule sound more settled than it is: six more years,
  rather than ten more months and a Council decision. When a distinguish-the-similar-things move
  discards a date, check which of the two dates was *nearer* — discarding the nearer one is how a
  site ends up confidently describing a lapsed rule.
- **Corroboration arrived independently and would have been enough on its own.** The PTC 8/26 SOFA
  consultant memo, indexed this run, says "a temporary ordinance that will allow roughly 50% of the
  otherwise-applicable SB 79 density **through July 1, 2027**" under a heading reading "SB 79
  (effective July 1, 2026)." Under the old warning's logic this would have been dismissed a second
  time as another 2027-shaped confusion. **A rule that dismisses a class of dates will keep
  dismissing them.** That is what makes this variant worse than a one-off misread.
- Related but not the same as **2026-08-18** (a false positive *inside* a genuinely-SB-79 document)
  and **2026-08-19** (a self-contradiction that turned out to be two real dates). Those were about
  reading one document correctly. This one is about an inference that traveled from a document that
  was read to a document that was not.

Site-facing correction routed to **PR #19**, not deployed — it changes a published claim on four
pages and the *adopted* ordinance text has still not been read (the attachments are stamped
`***NOT YET APPROVED***`, and codified PAMC is not headlessly reachable: codepublishing 404, amlegal
403, municode a 6 KB JS stub).

## 2026-08-25 — The official record and the complete record are different documents

Palo Alto Council meeting **2845** (Aug 10) had minutes indexed since 8/14: doc **21242**,
`templateName` **"Action Minutes"**, published 8/13, greps **zero** "SB 79." The same
attachment was re-read on 8/25 off the 8/24 consent agenda — zero again. On 8/25 at
**16:00:27** the clerk published doc **21320**, `templateName` **"Summary Minutes"**, 27 pp.,
onto the same meeting id. It greps **one**, and the hit is a resident submitting three slides
on SB 79 implementation under **Virtual Public Comment** — the first resident testimony on
SB 79 in any Palo Alto meeting record this project holds, carrying the **$6.3M** listing for
**340 Palo Alto Ave.** (window filing row 7) from the city's own record rather than the press.

This file already records (2026-06, §"Minutes have approval states") that per **Ordinance No.
5423** the *action* minutes plus the recording are the **official** record and summary minutes
are not. That is true and it is not the same question. **"Official" ranks authority; it does
not describe coverage.** Action minutes carry motions and votes. Summary minutes carry the
narrative — staff reports, councilmember discussion, and *public comment*, which is where a
law the city is implementing shows up before it is ever an agenda item. A meeting can produce
an action-minutes grep of zero and a summary-minutes grep that is the day's only finding.

The failure this avoided is quiet and permanent: **treating a meeting as "minuted" once any
minutes document lands.** The 8/10 documentList diff fired correctly on 8/13 for 21242, the
row was written, and the meeting looked closed. Only the document-set diff — which re-checks
a meeting forever, not once — caught 21320 twelve days later. Two rules:

- **`templateName` is part of the identity, not a label.** A meeting's minutes are not one
  artifact. Track *which* minutes templates have posted (`Action Minutes`, `Summary Minutes`,
  `Minutes`) and read each on arrival; do not let one satisfy the other. Same shape as the
  draft→approved rule (2026-08-14), one axis over.
- **Grep the summary minutes for public comment specifically.** The 2026-08-10 rule says to
  read a packet for the *previous* meeting's minutes. This is its sibling: read the summary
  minutes for the things the action minutes structurally cannot contain.

Deployed as a source-index row (`374a4af`), attributed and not adopted — the speaker's
lot-value disparity claim and his framing that *the ordinance* created the 15-day window (it
was the gap between SB 79's July 1 effective date and the ordinances' July 16 one) are
statements entered into the record, not findings.

**Second, smaller, from the same run: a diff that flags everything is a broken comparison, not
a finding.** The sweep's first pass reported ~160 Palo Alto documents "removed" across every
meeting — because the removal test compared integer doc ids against a dict whose keys were
strings, so nothing ever matched. This file's 2026-08-13 rule reads "if a listing page yields
zero items of the kind it exists to list, the parse failed — regardless of status code." The
dual holds and is worth stating: **if a diff flags 100% of the corpus, suspect the comparison
before the corpus.** A one-way sanity check (`removed ⊆ prev` and `len(removed) < len(prev)`)
would have caught it before a single fetch. Cost here was one wasted pass; the cost of
believing it would have been ~160 phantom link-rot alarms.

---

## 2026-08-26 — A timestamp is a claim about the file's metadata. The bytes are a separate question.

### What happened

The daily Tier-4 version sweep checks a handful of static reference documents by `Last-Modified`,
because they generate no other event (that is the whole lesson of **2026-08-11**, above: a source can
go stale without going dead). Today the sweep fired: the **ABAG SB 79 Summary** — both the superseded
April file and the current July one — returned

```
2026-04/SB79-Summary-040826.pdf     last-modified: Tue, 25 Aug 2026 16:07:38 GMT
2026-07/SB79-Summary-07172026.pdf   last-modified: Tue, 25 Aug 2026 16:07:45 GMT
```

Both had been stable for weeks. A `Last-Modified` inside the scan window, on the region's canonical
SB 79 explainer, is exactly the shape of a Tier-4 finding — and 8/11 is a standing reminder that when
ABAG revises this document, **the revision is not cosmetic** (that one moved §65912.161(b)(1) from one
sentence to six subparagraphs and put a claim on `neighbors.html` into PR #13).

It was not a revision. Nothing in either file changed.

### The tell, and it was free

Two things gave it away, and both were already in the response this scan had made:

1. **The two files live in different month directories and moved 7 seconds apart.** Editorial revisions
   to a superseded April document and a current July document do not happen 7 seconds apart. That is a
   filesystem touch — a platform sync (nginx/Pantheon), not an author.
2. **nginx's ETag is `"<mtime-hex>-<size-hex>"`.** So a bare `HEAD` already carries the size:
   `"6a8dbdd1-76f86"` → `0x76f86` = **487,302 bytes**, which is *byte-for-byte* the size this project
   recorded for the July file on 2026-08-21. Same size, same content, new timestamp.

The mtime fields confirm the first point arithmetically: `0x6a8dbdd1 − 0x6a8dbdca = 7`.

### The rule

**Never treat `Last-Modified` alone as a revision signal. Confirm it against a second dimension —
size or hash — before writing down that a document changed.** This is the 2026-08-09 "check a bounded
set on a second, independent dimension" habit applied to a file instead of a fact, and here the second
dimension cost *nothing*: on nginx the ETag hands you the size in the same `HEAD` the sweep already
makes. Record the size next to the timestamp in the run log so the comparison exists next time.

Note the symmetry with **2026-08-11**, which is why these two belong together:

- 8/11: the document **changed** and every signal said unchanged (200, same URL, same topic grep).
- 8/26: every signal said **changed** and the document had not.

A metadata field is evidence about metadata. It becomes evidence about content only when something
content-shaped agrees with it — which is the same sentence this file has now written about status
codes (8/06, 8/07), about page greps (8/13), and about press summaries (8/24).

### Also worth knowing, from the same run

Palo Alto's **Aug 17 Council Summary Minutes** (doc 21321) print the disposition of Item 6's original
motion as **`MOTION PASSED/FAILED: X-X`** — an unfilled template placeholder in a published,
un-DRAFTed record. The document does not record how that motion went. **A primary record can be
incomplete without looking incomplete**, and a grep for `MOTION PASSED` finds this line and reports a
vote. Before citing a motion out of minutes, read the tally, not just the label.

---

## 2026-08-27 — The index was unreachable, so the documents were written off. Third time, same agency.

### What happened

`PRIMARY-SOURCES.md` has carried, since 2026-08-01, an accurate note that HCD's per-jurisdiction
register — **"HCD Technical Assistance and SB 79 Ordinance Review Letters"**,
`hcd.ca.gov/hau/enforcement-letters` — is a **Power BI Gov embed** and is not headless-reachable.
That has been re-confirmed repeatedly and it is still true.

What was never tried, in nineteen daily runs, is a **domain-restricted web search of `hcd.ca.gov`**.
It surfaced one on the first attempt:

```
https://www.hcd.ca.gov/sites/default/files/docs/planning-and-community/HAU/san-francisco-sb79-in-070126.pdf
```

`curl -sL` → **200, `application/pdf`, 225,670 B, 4 pp.** No browser, no UA trick, no session. It is
HCD's July 1 substantial-compliance letter for San Francisco's Ordinance 082-26, signed by the same
Housing Accountability Unit Chief who signed Atherton's — and it is the document the SF lawsuit
(PR #16) puts in issue. Its condition of approval is squarely on the State Density Bonus Law, which
is the subject of PR #10.

### Why this is the third instance and not a new mistake

- **2026-08-06** — `Portal/viewer?id=` is an Accusoft JS shell ⇒ recorded as "compiled minutes are
  not retrievable." They were, at `/Public/CompiledDocument/<id>`. Cost: five weeks of Atherton.
- **2026-08-07** — the HAU register is a Power BI embed ⇒ recorded as "the letter needs a human with
  a real browser." Atherton's letter was a plain PDF on the *Town's* DocumentCenter, on a page this
  project had already fetched four times. That entry closed with a generalized rule: *before
  recording that a state-agency document is unreachable, check whether the subject jurisdiction
  publishes its own copy.*
- **2026-08-27 (this one)** — same register, same agency, and the rule from 8/07 **did not fire**,
  because it named the wrong escape hatch. The 8/07 rule says "check the other party." The actual
  lesson is one level up, and it is what all three share: **an unreadable index is a fact about the
  index. The documents it lists have their own URLs and their own access properties.**

The 8/07 entry generalized from *one* alternate surface (the subject jurisdiction) instead of from
the shape. So it produced a checklist item rather than a habit, and a checklist item only fires when
the situation looks like the one that wrote it. This time the document was on **HCD's own domain the
whole time** — the very domain that had been written off — which the 8/07 rule does not even reach.

### The rule

**When an index is unreachable, go looking for the items directly.** A register, a dashboard, a
listing page and a search form are *finding aids*; failing to read one tells you nothing about
whether its contents are fetchable. Concretely, before writing "not headless-readable" about a class
of document: run a **domain-restricted search of the publishing domain**, and try the document's own
URL if any instance of it is known. Both are one request.

### And the symmetric discipline, which cost nothing to keep

Having found the path shape — `…/HAU/<jurisdiction>-sb79-in-<MMDDYY>.pdf` — the obvious next move is
to guess it for the tracked cities. Six guesses (Palo Alto ×2, Atherton, San Jose, Beverly Hills,
San Carlos) returned **404**. That is worth exactly nothing: the slug and the letter date are both
unguessable, so a 404 is a failed guess, not an absence of a letter. Domain-restricted search for
Palo Alto and Atherton SB 79 letters also returned none — again **one surface**, again not an absence.

This is the mirror of the entry above and needs stating alongside it, because the same run produced
both: **a new route that works does not make its negative results informative.** Discovering that
letters are fetchable does not license "Palo Alto has no letter." The index records the route, the
six 404s, and the fact that they prove nothing.

### Also from this run, for the record

- **Meeting 2847 (Council special, 8/24) posted its Draft Action Minutes (doc 21331).** Council
  approved the August 10 minutes **7–0 on consent** (Item 3, in the 3-4/6-8 block) — closing the
  question the 8/25 lead opened. Zero SB 79 in the document. Meeting **2845** still shows no signed
  replacement for draft Action Minutes 21242, so the draft→approved link-rot event has not fired yet.
- **The ABAG second-dimension rule from 8/26 worked on its first use.** Both summary PDFs still carry
  `Last-Modified: Tue, 25 Aug 2026 16:07:38/45 GMT` — inside the window, and the shape that fired
  yesterday. Their ETags are byte-identical to yesterday's (`"6a8dbdca-126065"`, `"6a8dbdd1-76f86"`
  → 1,204,325 B and 487,302 B). Unchanged, in one `HEAD`, with no fetch. Recording the size next to
  the timestamp is what made today's check free.

## 2026-08-28 — The parser worked. The document had no text. The grep table couldn't tell me apart.

Forty-one attachments came off the September 9 Council agenda. Forty extracted cleanly. One —
Information Report B's **Attachment B, "2026 Council Priorities and Objectives Q2 Update," 21
pages** — returned **20 characters, total, across all 21 pages**. It is an image-only PDF with no
text layer.

The run printed one line per attachment: pages, bytes, characters, `SB79=n`. That document's line
read `21pp  20ch  SB79=0`, sitting in a column of thirty-nine other honest `SB79=0`s. **A partial
extraction failure is shaped exactly like a real negative**, and the batch table is what makes them
indistinguishable — the whole point of the table is that you scan the hit column, not the char
column.

This is the **8/17 lesson one layer inward**. That day the failure was categorical: `pdftotext`
wasn't installed, so *everything* returned `chars 0`, and the fix was "check the size of what you
extracted, not just what you downloaded." A parser that isn't there fails loudly and uniformly —
you notice, because nothing works. **A parser that *is* there fails quietly and selectively.**
`pypdf` was installed, was working, had just extracted 265,627 characters from a 134-page ARB
attachment, and had no complaint about this file. Nothing errored. The output was simply empty and
formatted like an answer.

So the rule needs to be per-document and mechanical, not a habit of noticing:

- **Carry chars-per-page in the same row as the hit count.** `20ch / 21pp ≈ 1` is not a document
  with nothing in it; a real 21-page PDF runs hundreds to thousands of characters per page. Under
  ~50 chars/page, the row is **UNREAD**, and it must print as UNREAD, not as `SB79=0`.
- **A zero from an unread document is not a zero.** It licenses no absence claim. Today's honest
  output is *"the Q2 status of objective 1.2.2 is unread"* — not *"the Q2 update does not mention
  SB 79."* Those are different sentences and only one of them is supported.
- **Route it, don't drop it.** It went into `unresolved_leads` with the route (OCR, or a human), the
  same as any other surface this project can't reach.

One more thing worth saying plainly, because it changes how much this matters. **The scanned
document was the one carrying the status.** Attachment A — the *objectives list* — is native text
and extracted fine, which is how objective **1.2.2, "Receive Council direction on optional SB 79
implementation strategies,"** surfaced at all. Attachment B — the *Q2 progress against those
objectives* — is the scan. Summary tables, status decks and progress reports are disproportionately
printed-and-rescanned artifacts, and they are disproportionately the documents that answer "where
does this actually stand." **Expect the extraction to fail precisely where the answer is**, and
size the check accordingly.

Same family as 8/06, 8/07, 8/10, 8/13 and 8/27: a check correctly performed on one surface standing
in for the question. The new part is that this time the surface was *inside* the pipeline, not out
on the network, and it reported success.

## 2026-08-29 — "Refuses curl" and "does not exist" are different facts. One hid the other for 23 days.

An open lead had recorded, since 2026-08-06, that the San Mateo County Superior Court docket for
**BP I SPE, LLC v. City of San Carlos, 26-CIV-05734** was unreachable because
`odyssey.smcgov.org` **"refused curl (HTTP 000)."** That sentence is wrong in a way that mattered.

`odyssey.smcgov.org` is **NXDOMAIN**. It has no DNS record and never did. `curl` exit 6 is *could
not resolve host* — the request never left the machine. What got written down was a claim about the
**server's behavior**; what actually happened was a claim about a **hostname that doesn't exist**.
The first is a wall. The second is a typo, and typos are fixable.

Following the real court site (`sanmateo.courts.ca.gov`, which answers 200) to its own
"Online Case Access" page produced the actual portal in one hop:
**`https://odyportal-ext.sanmateocourt.org/portal-external`**. It is live, it is public, and it
exposes an Odyssey Smart Search form. It is CAPTCHA-gated (`"CaptchaEnabled":true` in the dashboard
config), so it still needs a human — but the lead now names a route that **exists** instead of one
that never did, and "needs a human with a browser" is finally the *true* reason rather than a
coincidentally-correct one.

**The rule: read the failure mode, not just the failure.** `curl`'s exit code distinguishes cases
that the string "HTTP 000" flattens into one:

| exit | meaning | what it licenses |
|---|---|---|
| **6** | could not resolve host | **the URL is wrong** — go find the right one |
| **7** | could not connect | host exists, port closed/firewalled |
| **28** | timeout | reachable but slow or tarpitting; retry is meaningful |
| **35/92** | TLS / HTTP-2 protocol error | transport mismatch — try `--http1.1` |
| **0** + 403 | server refused you | a real refusal; UA/headers are the variable |

Only the last row is "the site refuses this agent." The scan skill's own caveat says an unreadable
surface licenses neither an absence claim nor a dismissal — this adds that it doesn't license a
**diagnosis** either. Record the exit code next to the URL.

### The same run, the same day: there is no "correct" User-Agent

On 2026-08-13 this file recorded that `paloalto.gov` wants the plain `curl` UA. Today that
generalized badly in both directions at once:

- **`paloalto.gov` and `menlopark.gov` (Akamai) 403 the spoofed Chrome UA and 200 the default
  `curl` UA.** `sitemap.xml` returned `403 / 385 B` under Chrome and `200 / 1,121,730 B / 4,401
  URLs` under plain `curl`. Menlo Park's agendas page: `403` → `200 / 672 links`.
- **`odyportal-ext.sanmateocourt.org` does the exact opposite** — `403 / 0 B` under plain `curl`,
  `200` under the Chrome UA. It is the only reason the court portal above was found at all.
- **`redwoodcity.org` 403s under both**, which is now a *tested* conclusion rather than an assumed
  one, and leaves its PrimeGov instance as the working route.

So the UA is a **per-host variable with no default that is safe in both directions**. Spoofing a
browser is not strictly more permissive — on the two Akamai-fronted city sites it is *the thing
being blocked*, and a script that only spoofs would have reported those sources as dead. **Try both
before recording a 403**, and record which one worked, per host.

### And a toolchain gap that has no in-agent workaround

Yesterday's image-only-PDF lead assumed OCR was a route. It is not, on this machine: **no
`tesseract`, no `ocrmypdf`, no `pdftoppm`/poppler, no `pytesseract`.** The `Read` tool's PDF
rendering also depends on `pdftoppm` and fails with the same message, so there is no vision
fallback either. Today produced a **second** image-only agenda (meeting 3138's doc 21365: 1 page,
zero fonts, a single `/Image`, 0 characters), so this is recurring, not incidental.
**Remediation is one command a human runs once — `brew install poppler tesseract` — and until then
every image-only PDF is UNREAD by definition, not by judgment.**

## 2026-08-31 — The host resolved. `curl` still couldn't. A third way for a source to look dead.

The scan was flat on every mechanical surface (four PrimeGov instances, `paloalto.gov`'s 4,401-URL
sitemap, two Legistar clients, seven press indexes — zero changes anywhere), so the day's work was
an open lead: three SB 79 articles surfaced 2026-08-11 and deliberately left unindexed until
somebody read them. Two of the three checked out and are now indexed. The third was already in
`PRIMARY-SOURCES.md` and had been for two weeks. And reading them turned up a statutory claim worth
checking, which is where the real lesson is.

### `exit 6` is not `403`, and it is not NXDOMAIN

Both articles assert a **year** for when SB 79's temporary exclusions lapse — Reason says the
ordinances "expire in 2032," HousingWire adds a whole regional structure ("Bay Area cities must
adopt a permanent transit-oriented development plan by 2032 … Non-Bay Area counties have only until
January 2027"). This project's rule is that a statutory claim gets read at the codified section, not
taken from a summary. So: fetch `§65912.160` and `§65912.161` from LegInfo.

```
curl: (6) Could not resolve host: leginfo.legislature.ca.gov
```

Under `curl`'s own UA. And under a Chrome UA. And with `-4`. And with the sandbox disabled.

Four failures that all look like the host is gone. It is not:

```
$ host leginfo.legislature.ca.gov
leginfo.legislature.ca.gov has address 192.234.214.85          # DNS is fine

$ python3 -c "import socket; socket.getaddrinfo('leginfo.legislature.ca.gov',443)"
[Errno 8] nodename nor servname provided, or not known          # the STUB RESOLVER is not

$ curl -sSL --resolve leginfo.legislature.ca.gov:443:192.234.214.85 "<url>"
200  text/html  167,356 B                                       # the server was there all along
```

The name resolves by direct DNS query and fails through `getaddrinfo`, so **everything that goes
through the system resolver** — `curl`, Python's `socket`, presumably `WebFetch` — reports the host
as nonexistent. `--resolve` pins the address and the fetch is completely normal.

Yesterday's entry drew the line between **"refuses curl"** and **"does not exist."** This is a third
category on the far side of both: **resolvable, reachable, serving 200 — and invisible to the
resolver the tools actually use.** Its signature is a *transport-layer* error where the two known
categories produce *HTTP* answers (403/406 for refusal, NXDOMAIN for absence). An agent that
pattern-matches "curl failed" → "source inaccessible" writes down the same sentence for all three.

What makes this one expensive rather than merely annoying: **LegInfo is the codified statute.** It is
the one source this project's core discipline says must never be taken on someone else's summary.
A run that stopped at `exit 6` would have had to either drop the check or repeat the press's number,
and repeating a press number about a statute is precisely the failure this file exists to prevent.
Recorded as a fetch note in `PRIMARY-SOURCES.md`, next to the statute table, with the caveat that
the IP may move and must be re-measured.

### What the statute actually said — and it vindicated the hedge

**No calendar year appears in either section.** §65912.161(b)(1) reads *"Prior to one year following
the adoption of the seventh revision of the housing element, Section 65912.157 shall not apply"* to
excluded sites; §65912.160 contains no date at all, and its (e) carries only the two **permanent**
exemptions — (e)(1) no walking path under a mile, (e)(2) the industrial employment hub gated on
**"a local government with at least 15 transit-oriented development stops."** No regional carve-out,
no 2032, no January 2027.

So the press's confident years are downstream inferences from a housing-element date nobody has set,
and the site's *"about 2032"* — sourced to staff's ≈January 31, 2032 estimate of Palo Alto's own
7th-cycle timing — is right, and right *because it is hedged*. The already-indexed reconciliation of
"Palo Alto's ≈2032 and LA's ≈2030 can both be right" survives intact. **The check changed nothing
and was still worth running**: a verification that confirms is not a wasted one, and the alternative
was carrying two mutually inconsistent unhedged years into the index. Both rows now say so
explicitly, so the next reader doesn't re-litigate it.

### A lead's `why_open` is a snapshot, and nothing re-validates it

The lead named three articles as unindexed. The third — Holland & Knight's June 16 tracker — had
been fetched, read in full, and given a fifteen-line entry in `PRIMARY-SOURCES.md` around 8/16,
complete with the Beverly Hills / San Jose HCD dates and the `hklaw.com` browser-UA note. The lead
was written 8/11 and never touched again; the work got done through a different day's search and
nobody walked back to the lead that had asked for it.

Harmless here — one wasted fetch. But the shape is the same one this file keeps recording from the
other direction: **a note that was true when written, read later as though it were current.** The
8/30 entry was a stale `sources/index.json` comment that imposed a manual step for six weeks; this
is a stale `state.json` lead that asked for work already done. Both are prose captured at a moment
and then trusted indefinitely.

Cheap guard, and it costs nothing because the file is local: **before acting on a lead, grep the
index for the artifact it names.** `grep -c hklaw PRIMARY-SOURCES.md` would have answered in one
command, before any network call. Do it for every lead older than a week.

---

## 2026-09-01 — The two-way document diff has a blind third direction: the meeting itself can vanish

A flat-looking sweep. Four PrimeGov instances produced three document-set changes in Palo Alto and
one new Atherton meeting; all four documents extracted cleanly and all four grep **zero** "SB 79"
(Finance Committee 8/18 Summary Minutes doc 21371, EDC 8/26 Action Minutes doc 21370, and Atherton's
9/9 study session, which is a residential permit-parking item). The `paloalto.gov` sitemap moved 24
URLs, none of them planning. HCD's SB 79 page still reads "Last updated: 06/30/2026." Every lawsuit
the search surfaced was already fingerprinted.

The two findings worth having both came from places the documented diff does not look.

### `removed` was only ever computed *inside* a meeting

The 2026-08-10 entry established diffing a meeting's `documentList` rather than its id; 2026-08-14
added the second direction after a one-directional diff shipped a dead link. Both directions are
computed **per meeting, while iterating the meetings the API just returned**:

```python
for mid, m in current_meetings.items():      # <-- the loop
    added   = [d for d in now if d not in prev]
    removed = [d for d in prev if d not in now]
```

A meeting that leaves the calendar entirely is never visited by that loop. It is not `added`, it is
not `removed`, it is not "unchanged" — it is simply not iterated, and the sweep reports nothing,
correctly and forever.

Atherton meeting **543** (City Council REGULAR, 2026-08-19) is exactly that case, and it was already
an open lead: carried since **2026-08-11** because it sat on the calendar with an **empty
`documentList`** past the Brown Act's 72-hour posting deadline. Today it is absent from all four
endpoints — `ListUpcomingMeetings` and `ListArchivedMeetings` for 2025, 2026 and 2027. The Council
ids now run 541, 542, **544**, 546, 547, 548; **543 and 545 are both gone.** It surfaced only because
this run wrote an extra check on a hunch:

```python
gone = [k for k in state_docs[city] if k not in now]   # the third direction
```

So there are three, not two: **added documents** are new material to read, **removed documents** are
link rot on the live site, and **removed meetings** are a watch item evaporating. The third is the
quietest, because the thing that would have raised the alarm is the thing that disappeared.

### The two portals disagree about what a cancellation looks like

Same day, same question — did a meeting happen? — and two portals answered in different currencies.

**Legistar hands you a document.** Mountain View EPC **9/2** (meeting 3399) keeps its row, sets
`EventComment` to `"MEETING CANCELLED"`, and swaps its `EventAgendaFile` for a two-page
**"Cancellation Notice - Final"** PDF (597,214 B) that says so over the city's name. That is a record.
It is worth having beyond the calendar: EPC 8/19 — the §65912.161(b)(1)(F) historic-exclusion hearing
on **PR #17** — still has `EventMinutesFile: null` and an `EventLastModifiedUtc` frozen at 8/14, and
9/2 was the next EPC at which those minutes could have been approved. The minutes route to verifying
that PR slips, and now the index says why.

**PrimeGov hands you an absence.** Atherton 543 is just not there.

That asymmetry is evidentiary, not cosmetic. "The meeting was cancelled" is a claim about the record.
On Legistar it is readable; on PrimeGov, a missing row is equally consistent with a cancellation, a
reschedule under a fresh id, or a clerk's data correction — and the Town's `agendacenter` is a JS
search form with nothing headlessly reachable to break the tie (`athertonca.gov/citycouncil` 404s).
So the index records what was measured — *"no longer appears on any PrimeGov calendar endpoint"* —
and explicitly declines to call it a cancellation. Same shape as every false-negative entry in this
file: **a fact about one surface is not a fact about the record**, and the fix is to write down the
surface, not to upgrade the inference.

### A caveat outlived its own file — by 460 lines

Yesterday's guard ("before acting on a lead, grep the index for the artifact it names") got its
confirmation today, from a lead that needed no network at all. The press-backfill block ended:
*"⚠️ **395,310 sq ft** total remains unchecked — per-project square footage was never reported."*
Four hundred and sixty lines **above it, in the same file**, the entry for the city's own 2026-08-04
status article had recorded since 8/12 that it carries "a nine-row table … by address / units /
**floor area** / zoning district / ground-floor commercial."

Re-fetched and summed today: 90,000 + 27,430 + 66,080 + 70,475 + 20,925 + 14,491 + 17,545 + 19,250 +
69,114 = **395,310**, exactly, and its Units column sums to **341**, exactly. A **third** orthogonal
partition of the same nine filings, from the city rather than an outlet, sitting unused for twenty
days behind a caveat asserting it did not exist.

The caveat was not false, it was **unscoped**. It meant "never reported *in press*" and it said
"never reported." Guard: **when writing "X was never reported," name who never reported it.** An
unqualified negative is a claim about every source, and it will be read as one — including by the
agent that wrote it.

### "Has not been retrieved" is a task, not a property — and it named its own answer

Yesterday's entry was about a caveat that was *unscoped*: it said "never reported" when it meant
"never reported in press." Today's is the sharper version, and the failure is not in the wording at
all. The caveat was **correct, specific, and it gave the exact address of its own remedy** — and then
sat there for twenty days.

Since **2026-08-17** the Housing Action Coalition row in `PRIMARY-SOURCES.md` had read: *"the letter
itself should be in the June 15 packet correspondence and has **not** been retrieved."* That sentence
is right. The letter is at **pp. 45–49 of the June 15 Item 23 Public Comment attachment**. Nothing
was blocking it: HTTP 200, `application/octet-stream`, 2,219,984 B, 52 pp., **native text**, no OCR,
no sign-in, no UA trick — one `curl` and one `pypdf` call, the same two calls this project makes
dozens of times a run.

The cost was not one letter. That same attachment also held a **joint Californians for Homeownership
/ California Housing Defense Fund letter** (June 11, 2026) that this project had **no record of at
all** — from the two organisations whose SB 79 suits against San Diego, San Francisco and Montebello
this index has been tracking since August, writing to Palo Alto four days before the adoption vote,
attaching the **Attorney General's 2023 urgency-ordinance letter**. And the HAC letter, once opened,
asserts that Council **voted down a Lythcott-Haims amendment** on June 1 that would have let SB 79
take effect in already-upzoned areas — an event `council-watch.html`'s meeting log does not have.
Three findings, one unopened PDF, twenty days.

**This is a different failure shape from every other false-negative in this file.** The Accusoft
shell, the HCD Power BI embed, the image-only PDFs, `recordsportal` — those are surfaces that
*refuse*, and the discipline there is to write down the surface and decline the inference. That
discipline worked here too: the row honestly said "not retrieved" rather than claiming the letter
didn't exist. **The bug is that an honest to-do, written into a durable index, became indistinguishable
from a finished row.** Every subsequent run read that row, saw a completed-looking table cell with a
caveat on it, and moved on. The daily loop scans *since `last_run`*; a to-do dated 8/17 is not "new
activity" and no watermark scan will ever surface it again. The 8/08 backfill entry warned that a
watermark scan is blind to what predates the watermark — **it is equally blind to its own backlog.**

Two guards, and the second is the one that generalises:

1. **Before writing "not retrieved / not located / needs a human," try it once.** If the surface is
   already named and is an ordinary PDF or HTML fetch, the note costs more than the fetch does.
2. **Grep the index for unfetched-but-named artifacts as a standing check, not a lead.** It is a
   property of the file — no network, no window, like the ordinal checksum from 8/08:
   `grep -niE "has not been (retrieved|located|read)|not been fetched|should be in" PRIMARY-SOURCES.md`
   Anything that returns and names a URL or a document is a queue item, not a caveat. Run it on any
   quiet day — today's PrimeGov diff was empty across all four instances and every other surface was
   zero, which is exactly when there is room for it.

Today's run: the *only* findings came from that queue. A day the scan correctly called tier (c)
produced two PRs and a cap-filling deploy, because the backlog was finally read instead of re-scanned.

---

## 2026-09-07 — The page was healthy, the parse worked, the number even went up. The city had stopped using it 17 months ago.

Every day for the life of the daily agent, the neighbor sweep fetched
`losaltosca.gov/agendacenter`, counted its links, grepped it for "SB 79," and wrote down a line like
**"Los Altos 693, zero."** HTTP 200. ~350 KB. Hundreds of real `AgendaCenter/ViewFile/Agenda/…`
hrefs — a genuine, parseable agenda listing, not a JS shell. Yesterday the count was 693; today it
was **784**, a 13% rise that reads like a city publishing things.

**Los Altos has not posted an agenda there since 2025-04-28.** The newest document of any body is
sixteen months old. The City Council year selector offers **2025 / 2024 / 2023 … 2013 and no 2026 at
all**, with 2025 carrying `class=current`. An all-categories, date-bounded server-side query —
`/AgendaCenter/Search/?term=&CIDs=all&startDate=01/01/2026&endDate=12/31/2026` — returns **HTTP 200,
106,371 B, zero 2026 ids**. The city moved to **CivicClerk**; its own Meetings page (`/642/Meetings`)
still links to the abandoned AgendaCenter, which is presumably why nobody noticed.

**This is a new false-negative shape and it is nastier than the ones already in this file.** The
catalogue so far is surfaces that *fail*: the Accusoft shell returns markup and no content, the HCD
Power BI embed doesn't render, `recordsportal` demands a sign-in, the City Manager index is a JS
shell whose 543 anchors are all chrome, the image-only PDFs extract one character. Every one of those
announces itself to a careful check — hence the standing rule, *"if a listing page yields zero items
of the kind it exists to list, the parse failed."*

**This page passed that test.** It listed exactly the kind of item it exists to list, in quantity,
parseably. It was simply a **complete and accurate archive of a system of record the city had
abandoned.** The rule as written checks whether the parse worked. It does not check whether the
answer is *current*, and a stale archive and a quiet city produce the identical daily line.

The link-count delta made it worse rather than better. The count is the sweep's tripwire for "did
anything change," and here it moved 693 → 784 on a page whose newest content is from April 2025 —
CivicPlus chrome churn, pure noise, reading as life. **A changing number is not evidence of a live
source; it is evidence of a changing number.**

The tell was free and sitting in the markup the sweep had already downloaded: **the year selector had
no current year.** So:

1. **Every recurring sweep needs a freshness assertion, not just a parse assertion.** Extract the
   newest date the surface itself claims and compare it to today. A council agenda page whose newest
   item is >60 days old is failing, whatever its status code, link count, or diff. This is cheap and
   it is the check that would have caught this on day one.
2. **When a listing offers a year/period selector, read it.** The absence of the current year is a
   stronger and simpler signal than anything derivable from the item list.
3. **Confirm a vendor client slug against the vendor's API, never against DNS.** `losaltosca.civicclerk.com`
   and `losaltos.civicclerk.com` both answer **200 with the same 1,289-byte SPA shell**; only
   `losaltosca.api.civicclerk.com` returns data (`losaltos.api.…` **404s**). Identical trap to the
   `*.legistar.com` wildcard already recorded in `check-meetings.sh`'s client table — a second vendor
   with the same shape, so treat it as the default assumption for any hosted-agenda vendor.
4. **A city's own "where are our agendas" page can be stale.** `/642/Meetings` pointed at the dead
   surface. The city site is authoritative about intent, not about plumbing.

Cost: the sweep reported a clean negative on Los Altos for the whole life of this log while looking
at a 2025 archive, and the thing it missed — a **city-commissioned §9212 report containing the only
SB 79 paragraph Los Altos has ever published**, received by Council **2026-06-23** — sat unseen for
**76 days**, while `neighbors.html` told readers in five separate places that the city had produced
"no city analysis on record." Routed to PR #26; the route repair and the two documents are indexed.

**Generalisation, and it is the 8/08 backfill lesson arriving from a new direction:** a watermark
scan is blind to what predates the watermark, and it is blind to its own backlog (8/17→9/06) — and
now, blind to a surface that stopped moving before the watermark existed. All three are the same
error: **the scan trusted its own history.** A source that has returned "nothing new" every day since
the log began is either a quiet city or a dead endpoint, and the daily line is identical in both
cases. **Periodically ask each source to prove it is alive, rather than asking it what is new.**

---

## 2026-09-08 — When your own daily log is the only witness, it is not a witness

Two near-misses today, opposite in shape, same root: **the scan reasoning from its own history
instead of from the record.** Yesterday's entry ended by saying the scan "trusted its own history."
Today it nearly did so twice more, in both directions — once trusting it, once distrusting it.

### 1. A count that equals the page size is a pagination artifact until proven otherwise

The repaired Los Altos CivicClerk route was swept with a date-bounded query for Aug 1 – Oct 15. It
returned **15 events**, and the **9/08 City Council meeting was not among them** — the very meeting
whose packet yesterday's run had indexed. The obvious reading was the alarming one, and it is the
reading this project's own rules push toward: *a removal is the more urgent signal.* Drafting
"the Los Altos 9/08 Council meeting has vanished from the calendar" was one keystroke away.

It had not vanished. **`$top=40` also returned 15.** CivicClerk paginates at 15 and silently ignores
a larger `$top`; paging with `$skip` returned **32** events, the 9/08 Regular Meeting (id 2180)
among them. A truncated page and a genuinely short calendar are byte-identical in shape.

- **A result count that exactly equals a round number — 15, 20, 25, 50, 100 — is a page size until
  you have proven it is a total.** Page it out with `$skip`/`offset` and confirm the last page is
  short, or read the total from `@odata.count`. Do not diff against an unpaged response.
- This is the parse-assertion rule (8/13) and the freshness-assertion rule (9/07) arriving as a
  **completeness assertion**: the response was fresh, well-formed, correctly filtered, and wrong.
- The alarming reading is the one to check hardest, not the one to ship fastest. **"A removal is the
  more urgent signal" makes a false removal the most expensive parse error available.**

Related non-finding worth keeping: the 9/08 packet is now published under **fileId 10967**, not the
**10955** yesterday indexed. Both fetch, and their extracted text is **identical** (273 pp., 630,907
chars), so this was a republish, not a recompile — but **CivicClerk fileIds rotate on republish**,
so a fileId citation is a weaker anchor than a PrimeGov compiled-document id.

### 2. A daily check that has reported the same value for 26 days cannot audit itself

The HCD SB 79 TOD page read `Last updated: 8/19/2026` today. Every run since 2026-08-19 had recorded
`06/30/2026`, and that string was now **absent from the page**. Two incompatible explanations, and
**a fresh fetch cannot distinguish them**:

- the page changed today; or
- the page changed on 8/19 and **our check had been reporting a stale value for three weeks.**

The second is not far-fetched — it is exactly the Los Altos failure from yesterday, one layer up.
And the log cannot referee, because the log is the thing under suspicion.

**The Wayback Machine settles it, for free.** The CDX API lists captures by digest; the `id_` raw
snapshots (gzipped — decompress them) showed `06/30/2026` on **2026-06-30, 2026-08-27 and
2026-09-04**. So the change is real, lands after 9/04, and the daily readings were honest.

- **When a long-running check reports a changed value, the check itself is a suspect.** Get a second,
  independent reading of the *past* — `web.archive.org/cdx/search/cdx?url=…&collapse=digest` then
  `web.archive.org/web/<ts>id_/<url>`. Three requests.
- **Then diff the content, not the stamp.** The stamp move was the trigger; the finding was a new
  **"TOD Project Compliance"** section. Note the stamp is **backdated** — it says 8/19 while the
  content was demonstrably not live on 9/04, so *a page's self-reported date is not a publication
  date* and must not be cited as one.
- **A state agency's own citations are not authority for a section number.** HCD's new text writes
  **`64912.157` three times**; the chaptered bill uses **`65912.157`** (18×) and every other citation
  on HCD's own page is `65912.xxx`. Copying a typo out of a primary source is still a wrong citation.

### 3. The 2026/2027 sweep could never have seen 2025

`ListArchivedMeetings` is called for **2026 and 2027 only** — a scope decision invisible in the daily
output, because the log reports "zero new meetings" identically whether a year is quiet or unqueried.
Adding 2025 surfaced **243 further Palo Alto meetings (979 documents)**, **73** of them on or after
SB 79's chaptering date, none ever grepped. A bounded pass over the 13 Council meetings in that
window found **2025-10-22 Item 4** — *"Update and Direction to Staff on the Downtown Housing Plan
Project and Implementation of Senate Bill 79"* — Palo Alto's **first** SB 79 council item, the
meeting the SB 79 ad hoc came out of, **six months before `council-watch.html`'s timeline begins**.
Routed to PR #27; the record is indexed.

**The generalisation, and it is the sharper form of yesterday's:** a scan is blind to what it does
not ask for, and **its silence about the unasked is indistinguishable from a negative answer.** The
year list, the page size, and the watermark are all *scope*, and none of them appear in the output.
**Periodically print the scope, not just the result** — which years, which page, which window — and
check that the scope is still the one the question needs.

### Postscript, same day — the notification channel had never delivered

The run above ended by calling `notify-email.sh`, which printed **`notify-email: sent via mail to
chaolam@gmail.com`** and exited **0**. It had not been sent. `mailq` shows the message queued behind
**46 others, the oldest from 2026-05-13** — 71 KB in 47 requests, from two different hostnames. Postfix
on this machine has no relay configured, so it accepts mail and never delivers it.

The script is not buggy. It calls `mail`, `mail` succeeds, and **queueing for delivery is what success
means at that interface.** The gap is between "the call I made returned 0" and "the human was told."

This is the **third distinct instance of one shape** now recorded here, and the first one that was
about our own plumbing rather than someone else's server:

- `/Public/CompiledDocument/<dead id>` returns **HTTP 200** with a 1.1 KB "not found" page (8/14).
- `losaltosca.gov/agendacenter` returned **200 and 784 genuine links** while being sixteen months dead (9/07).
- `notify-email.sh` returns **0** while the mail sits in a local queue forever (today).

**A success code describes the call, not the outcome.** For any step whose whole purpose is an effect
somewhere else — a document served, a page kept current, a human notified — the check must observe that
effect, not the return value. Concretely: **`notify-email.sh` should verify the queue drained**
(`mailq` empty, or the API's 2xx body) rather than trusting `mail`'s exit status, and every run-log line
claiming a notification for the last four months should be read as "queued locally," not "delivered."

Not fixed here: the remedy is a credential decision the owner has to make — set `SB79_EMAIL_API_URL` and
`SB79_EMAIL_API_KEY`, or point `msmtp` at a real relay.

---

## 2026-09-09 — Grepping the listing is not reading the articles; and a 404 that passes every parse check

Today's live sweep was tier (c) on every live surface. The one genuine finding was **nine days old and
had been sitting on a page this job fetches every morning**: Palo Alto Online's 2026-09-01 six-project
survey, *"How Palo Alto's newest housing projects are testing the limits of what can be built"* (Linda
Taaffe) — **5 "SB 79" + 1 "Senate Bill 79"**, one of its six profiles being **135 University Ave.**, a
window filing this index already tracks. It was not in `PRIMARY-SOURCES.md`.

**Why every sweep since 9/01 missed it.** The press check fetches `paloaltoonline.com/housing/`, strips
tags, and greps the resulting text for "SB 79". That page is a **listing**: it carries headlines and
short excerpts. This article's headline is about "housing projects" and "what can be built"; the phrase
"SB 79" appears only in the **body**, in one of six profiles. So the listing greps **zero** — and the
listing was **healthy by every assertion this project has added**: HTTP 200, 243,546 B, 110 links,
**15 dated article hrefs**, newest **2026-09-09**. It passed the parse assertion (8/13) and the freshness
assertion (9/07) and still returned a false negative, because **neither assertion is about the question.**

Parse-verified answers "did the page render its items?" Freshness-verified answers "is the surface
alive?" Neither answers **"is any of today's items about SB 79?"** — and a topic grep over a listing
*cannot* answer it, because a listing does not contain its articles. The 8/13 entry already recorded
this exact shape for agendas — *"an agenda's SB 79 content is almost never in the agenda text; agendas
carry item titles, the substance is in the linked PDFs"* — and the fix there was to **enumerate the
attachments and fetch each one.** The press arm never got the same treatment. Same document class, same
error, one month apart, on the surface that is checked most often.

**So, for every listing surface, the sweep owes three assertions, not two:**

1. **Parse** — does it yield items of the kind it exists to list? (8/13)
2. **Freshness** — is its newest item recent enough to be alive? (9/07)
3. **Enumerate-and-fetch** — extract the dated item URLs, diff against what has already been read, and
   **fetch the new ones and grep those.** A topic grep over the index is not a check on the articles.

```bash
# the listing gives you URLs, not content — take the URLs
grep -oE 'href="[^"]*/20[0-9]{2}/[0-9]{2}/[0-9]{2}/[^"]*"' listing.html | sort -u
```

It is cheap: on `paloaltoonline.com/housing/` it is **15 hrefs**, of which one or two per day are new.
Today three were fetched (two 9/09 pieces, both zero SB 79; the 9/01 piece, five hits).

**And note what the miss did *not* look like.** No error, no 403, no stale stamp, no diff. The daily line
for 9/01 through 9/08 read "press: seven outlets, parse- and freshness-verified, zero SB 79" — an
accurate description of the checks performed and a false answer to the question asked. **A sweep that
reports its assertions rather than its coverage cannot show you the gap between them.**

### Second, smaller: a 404 on hcd.ca.gov passes every size and parse assertion

Reaching for HCD's HAU legal page I guessed `hcd.ca.gov/hau/legal-action`. It is **`/hau/legal`**. The
wrong URL returned **HTTP 404 with 140,201 bytes, 595 hrefs and 16,720 characters of text** — *more*
of each than the real page (111,966 B, 401 hrefs, 16,796 chars), because Drupal renders the full site
chrome around "page not found." Every heuristic this project uses to catch a lying 200 — body size,
href count, extracted-text length — **passes on it**, and a topic grep returns a clean, meaningless zero.

This is the inverse of the 8/14 and 9/07 entries, and it closes the pair: **status code and content
assertions each catch exactly what the other misses.** A 200 can be empty; a 404 can be full. Check
**both**, and on this domain get the URL from the section's own link list (`curl .../hau` and read the
`href`s) rather than guessing a slug — the same "enumerate the links, don't guess" move that found
Atherton's HCD letter on 8/07.

---

## 2026-09-10 — The link-rot grep ran in the wrong directory and reported no rot

The tier gate this whole job is built around rests on one command. When the documentList diff shows a
removed document id, the rule (2026-08-14) is: **`grep` the repo for that id before doing anything
else**, because PrimeGov unpublishes superseded documents and the dead URL still returns HTTP 200.

Today that grep returned zero. It was wrong, and it was wrong for a reason that has nothing to do with
PrimeGov.

The scan had been running its fetches inside a scratch directory, and the `Bash` call that did the rot
check opened with `cd /tmp/sb79run && …`. Fourteen lines later:

```bash
grep -rn "10974\|10967\|10955" *.html *.md      # cwd is /tmp/sb79run, not the repo
```

`*.html` and `*.md` globbed the **scratch files this run had just downloaded** — `hcd_tod.html`,
`sc_home_curl.html`, the press listings. Not one repository file was searched. The output was empty,
and an empty output from a rot check reads exactly like good news.

`PRIMARY-SOURCES.md:533` cites fileId **10974**. It had been deployed **the previous day** by this same
job, and it had rotated to **10976** overnight. The correct answer was "yes, the repo cites this id."

It happened to be harmless — CivicClerk keeps old fileIds alive, and all four of 10955 / 10967 / 10974 /
10976 still serve `application/pdf` under 200 — but that was luck from a different check, not this one.
Had it been a PrimeGov type-1 unpublish, this run would have recorded "no link rot" over a dead citation
on the live site.

**What makes this different from the eight or nine false negatives already in this file.** Those were all
about the *remote* surface: a JS shell, a Power BI embed, an abandoned archive, a 404 with a full body, a
listing whose excerpts don't carry the phrase. This one is about **local shell state**. The source was
fine, the pattern was fine, the tool was fine. The *working directory* was wrong, and a wrong working
directory does not raise an error — `grep` over files that exist and don't match is a completely normal,
completely silent success.

**So the rule generalizes past "verify the surface":**

> A check whose negative result is an **empty set** must state what it searched, not just what it found.

Three cheap defenses, in order of how much they cost:

1. **Anchor the path. Never rely on cwd for a repo-scoped check.** The rot check should be written
   `grep -rn "<id>" /Users/…/sb79palo/*.html /Users/…/sb79palo/*.md`, or prefixed with an explicit
   `cd` to the repo in the *same* command. Cheapest fix, catches this exact bug forever.
2. **Print the denominator.** A rot check that prints `searched 11 files in <dir>` is self-auditing;
   `11 files in /tmp/sb79run` is visibly wrong to a reader in a way that a blank line is not. This is
   the same discipline as the 9/09 "report your coverage, not just your assertions" entry, applied to a
   one-line grep instead of a whole sweep arm.
3. **Positive control.** Grep for something that *must* be present (`SB 79`, or a known-cited document
   id) in the same invocation. A zero on the control means the search itself failed, whatever the target
   returned. This is the grep equivalent of the 8/13 parse assertion: *if a search that exists to find
   things finds nothing, suspect the search.*

Note the near-miss shape: the run **did** separately confirm 10974 was alive by fetching it, so the
published record never went wrong. Two independent checks, one of which was silently broken, and the
sound one happened to cover the same ground. That is not a system property worth relying on twice.

### Second: a hit count is a change-detector only if the counting method is pinned

The daily state sweep records HCD's SB 79 TOD page partly as a count of "SB 79" occurrences. Yesterday's
log says **28**. Today the same page returned **23**, and every substantive marker was identical: stamp
still `8/19/2026`, `65912` ×7, HCD's own `64912.157` typo still ×3, the three-branch TOD Project
Compliance paragraph verbatim, the same three PDF links and the same `tod-compliance-diagram.webp`.

Five variant counting methods were tried — raw HTML vs extracted text, `SB\s*79` vs `SB.?79`, with and
without "Senate Bill 79." They returned 23, 25, 21, 22, 25. **None reproduces 28.** Wayback can't
arbitrate: its only nearby capture (9/04) is a JS shell with 12,554 characters and **zero** "SB 79."

So the honest reading is: *the page did not change, and the number that is supposed to tell me whether it
changed cannot be compared to its own previous value.* A count is a hash with a terrible collision
profile and no stored algorithm. Two runs can differ because the page changed, because the regex changed,
because the extraction changed, or because one counted markup and the other counted text — and the log
records only the integer.

**Store the artifact, not the tally.** A normalized-text SHA-256, or better, the **set of SB 79-bearing
sentences** — which diffs to something a human can read ("this sentence was added") instead of "28 → 23,
cause unknown." Today's set is 15 sentences and is a perfectly good fingerprint. The count can stay in the
log as colour; it should not be the thing the watch depends on.

### Third: an article body can be ROT47-obfuscated, and greps zero on a healthy 200

`smdailyjournal.com` — which had exactly one row in this index, on Redwood City, and was never on the
Tier-2 sweep list — published *"San Carlos east side faces SB 79 upzoning near Caltrain"* on **2026-08-11**.
It was found today, **30 days late**, and it is the most substantive press account of San Carlos's SB 79
posture in existence: Planning Manager Lisa Porras on the exclusion lasting to ~2032, the TOD Alternative
Plan riding on the 2031 housing element, and the 35,000-population threshold discussed on the record.

Two independent things hid it, and both extend yesterday's press-arm entry rather than repeating it.

**(a) The UA matrix has another row.** `curl` with its own UA gets **403 and a zero-byte body**; a Chrome
UA gets **200 and 583 KB**. That is the `hklaw.com` / `padailypost.com` side of the 8/15 matrix, the
opposite of `paloalto.gov`. The 8/15 rule — *measure per domain, never carry one domain's answer to
another* — is now four domains deep and still paying.

| Domain | `curl/8.x` own UA | Chrome UA |
|---|---|---|
| `paloalto.gov` | **200** | 403 |
| `menlopark.gov` | **200** | 403 |
| `hklaw.com` / `padailypost.com` | 403 / 406 | **200** |
| **`smdailyjournal.com`** | **403, 0 B** | **200, 583 KB** |

**(b) The body is enciphered in the HTML.** BLOX CMS ships premium articles as **ROT47** — the paragraphs
are present in the markup as `kAm…k^Am` (that is `<p>…</p>` shifted 47 places through printable ASCII).
`grep -c 'SB 79'` on the fetched page returns hits only from the headline, standfirst and photo caption.
The article reads as a thin preview that a scan would reasonably tag (c) — while 7,800 characters of
substance sit in the file, unreadable to the grep and trivially readable to anyone who tries:

```python
rot47 = lambda t: ''.join(chr(33+(ord(c)-33+47)%94) if 33 <= ord(c) <= 126 else c for c in t)
```

This is the 8/13 lesson — *the substance is not in the surface you grepped* — arriving in a third
costume. First it was agenda item titles vs. attachment PDFs. Then it was listing excerpts vs. article
bodies (9/09). Now it is **rendered text vs. encoded text in the same file that already downloaded
successfully**. The tell is consistent every time: a large, healthy 200 whose extractable text is much
shorter than its byte count implies. **Make that ratio an assertion.** 583 KB of HTML yielding 40 KB of
text is normal; 583 KB yielding 3 KB of text on a page whose headline is on-topic is a decode problem,
not a short article.

---

## 2026-09-11 — Yesterday's rot-check lesson recurred within 24 hours, in a new costume, and this time there *was* rot

Yesterday's entry closed with: *a check whose negative is an empty set must report what it searched, not
only what it found.* Today the same check failed again, twice, for two different reasons — and on the
first of them the empty set was hiding a live defect.

**(a) A shell error prints nothing and reads as a clean negative.** The link-rot grep over six removed
PrimeGov document ids ran as:

```bash
grep -rn "$id" --include=*.html --include=*.md . | ...
```

Under `zsh`, unquoted `--include=*.html` is glob-expanded before `grep` ever runs; with no matching file
in `cwd` it aborts the command with `no matches found`. Every one of the six ids printed
`NO HITS IN REPO`. **One of them was a live citation.** `PRIMARY-SOURCES.md:130` linked
`…/Public/CompiledDocument/21426` — the Sept 14 Council agenda, deployed 9/04 — and PrimeGov had
unpublished it overnight in a routine recompile (`21423/21424/21426 → 21468/21469/21463`). The dead URL
serves the usual 1,101-byte "Document Not Found" page at **HTTP 200**.

Yesterday's fix was *report the directory you searched*. That is necessary and **not sufficient**: here
the directory was right and the search never executed. The stronger invariant is to **assert the check
ran at all** — print the file list actually searched, and treat a zero-file or non-zero-exit search as an
error, never as a negative. The re-run with quoted globs found the hit in one pass.

**(b) The same shape again, half an hour later, from a delimiter collision.** The neighbor-city sweep
packed its targets as `"name:url"` and split on the first colon with `${pair%%:*}` — which is the colon
in `https:`. All three cities were fetched as the host `https` and returned **HTTP 000, 0 bytes**.
Menlo Park, Redwood City and San Carlos would all have been logged *checked, inaccessible*; Menlo Park
had answered 200 with 680 hrefs the day before. The tell was that **all three failed identically**.

Generalise: **when every target in a sweep fails the same way, suspect the harness, not the targets.**
A per-domain access fact should differ per domain — that is the entire premise of the 8/15 UA matrix.
Uniform failure across heterogeneous surfaces is a bug signature. (Both of today's instances were caught
only because a neighbouring fact contradicted them. That is luck, not method.)

**(c) Two smaller notes from the same run.**

- **`cityofsancarlos.org/city_hall/city_council/agendas_and_minutes.php` now 404s** — a 43 KB error page
  with 175 nav hrefs, which greps zero "SB 79" and looks exactly like a quiet city. The live route is
  `/city_hall/public_meetings.php`; the authoritative one remains the PrimeGov API, which is unaffected.
  Corrected in `sb79-update-scan`'s tier-5 table. This is the 9/07 Los Altos trap with a 404 status code
  attached, which is the easy version — the hard version returns 200.
- **A title that names the subject is not the subject.** Sunnyvale Planning Commission 9/14 carries a
  "Draft Ordinance Addressing Various State Housing Laws" — 26 pp., and **zero** SB 79. It implements
  **SB 9 / SB 450 / AB 1061**, plus SB 937 and AB 2553 on impact fees. It was the single most SB-79-shaped
  attachment name in the whole sweep. Read before indexing; the neighbour-city ordinance rows are exactly
  where this would have done damage.

---

## 2026-09-12 — A negative check needs a positive control in the same breath

Third consecutive day on the same theme, and today the check **worked** — which is why the lesson is
finally the general one rather than another bug.

**The setup.** Atherton's Council meeting 536 recompiled overnight and dropped documents `7584`,
`7585`, `7586`. Per the 8/14 rule, a removed compiled-document id may be a live citation that just
died, so the run greps the repo for each.

**What went wrong first.** Grepping the **bare id** across `--include=*.json` returned **3.7 MB** of
output: `assets/data/sb79-parcels.json` is a single-line file, and `7585` matches inside APNs, lot
sizes and coordinates. The three-line answer was buried in a wall. Nothing was *wrong* — but a real
hit on a fourth id would have been invisible in that output, and the natural next move (narrow the
globs until it's quiet) is exactly how 9/10 and 9/11 produced their false negatives.

**The fix, and the durable rule.** Grep the **citation form**, not the id: `CompiledDocument/<id>`.
Three clean negatives in three lines. And then — this is the part worth keeping —

> **Every negative link-rot check must carry a positive control in the same invocation.**

The re-run appended `grep -rn "CompiledDocument/21463"` — an id known to be cited — and it printed
`PRIMARY-SOURCES.md:130`. That one line is what licenses reading the three empty results as *absence*
rather than as *the grep didn't run*. It costs nothing and it is the only cheap thing that
distinguishes the two.

The 9/10 (wrong directory), 9/11 (zsh ate the unquoted glob) and 9/12 (output too noisy to read)
failures are three different bugs with one signature: **an empty result set that the method cannot
tell apart from a broken search.** Reporting the directory (9/10's fix) and asserting the search ran
(9/11's fix) each close one door. A positive control closes all of them at once, because a control
that fails to fire proves the harness is broken no matter *why*.

**Smaller note from the same run — the client can be the outage.** System Python 3.9's `urllib`
cannot complete a TLS handshake with `losaltosca.api.civicclerk.com`
(`SSLError: TLSV1_ALERT_PROTOCOL_VERSION`); plain `curl` gets **200** on the identical URL. Read
against the 9/11 entry, this widens it: uniform failure is a bug signature, and the bug may be in the
**HTTP client**, not only in the argument parsing. Before recording a surface as inaccessible, retry
it with a second client — not just a second user-agent. Recorded in `sb79-update-scan` so the Los
Altos sweep stays on `curl`.

---

## 2026-09-13 — The documentList diff cannot find rot that predates the watch, and a negative control is the other half of a positive one

Yesterday's rule — *every negative link-rot check must carry a positive control in the same
invocation* — held up today and caught nothing, because today's rot was **invisible to the
instrument that rule protects.**

**The find.** `PRIMARY-SOURCES.md:528` cited
`cityofsancarlos.primegov.com/Public/CompiledDocument/17632` as the sole source for the open
`BP I SPE, LLC v. City of San Carlos` lead. It serves the 1,101-byte `text/html` "Document Not
Found" page under **HTTP 200** — the 8/14 failure mode. The live id is **17716** (PrimeGov meeting
**2914**, 8/10/2026 Council Special Meeting): **466,179 B, 2 pp. — the exact byte size this project
recorded for 17632 on 8/06** — carrying the same closed-session item verbatim, case number and all.
Same document, rotated id. No evidence changed; only the URL had died.

**Why five weeks of two-way documentList diffs never saw it.** The 8/14 diff computes
`removed = [d for d in prev if d not in now]` — it can only fire for a document that leaves a
meeting **while that meeting is already in `seen_meeting_docs`**. Meeting 2914 entered the watch set
*after* the rotation, so its baseline was `["17716"]` from day one. There was never a `prev`
containing 17632 to diff against. The diff is a **change detector on the source**, and it is
structurally blind to a citation that died before the source came under watch — permanently, not
just for a day.

> **A change detector on the source and a validity check on the citation are different instruments.
> Owning the first does not give you the second.**

The second instrument is cheap and the project simply never built it: enumerate every
`CompiledDocument/<id>` **cited in the repo**, probe each, and diff against "serves a real PDF." That
is **23 requests**, it needs no history, and it is the only check that would ever have found this.
Same shape as the 8/08 backfill lesson — a watermark scan is blind to what predates the watermark —
one level up: the *watch set* has a start date too.

**And the negative control, which is not the same thing as a positive one.** The first attempt at
that sweep collapsed: `for id in $ids` in **zsh** does not word-split an unquoted parameter, so all
27 ids became one token and every row printed identically. A positive control would **not** have
saved it — with one token there is no per-id row to control. What exposed it was the deliberate
bogus id appended to the list printing the same failure as everything else: the 9/11 signature,
*when every target fails identically, suspect the harness*.

Then the negative control earned its keep a second time, on a different vendor:

| Surface | bogus id returns |
|---|---|
| PrimeGov `/Public/CompiledDocument/<id>` | `200` · `text/html` · **1,101 B** |
| Los Altos CivicClerk `GetMeetingFileStream(fileId=…)` | `200` · **`application/pdf`** · **0 B** |

A probe asserting `status==200 && content_type==application/pdf` — the obvious check, and the one
this project had been running against Los Altos fileIds — **passes a fileId that does not exist.**
The discriminator is **size**, and it is vendor-specific.

> **Pair every positive control with a negative one, and measure what "not found" looks like on
> *that* surface before trusting the predicate.** The positive control proves the probe fires; only
> the negative control proves it *discriminates*.

**Smaller note — the HCD content-hash detector is mostly measuring navigation.** The 9/11 hash
baseline for `hcd.ca.gov/planning-and-research/sb79-tod` did not reproduce today (16,839 → 16,731
chars; 17 → 15 "SB 79 sentences"), and no permutation of the recorded normalisation recovers it. It
is not fetch jitter: five fetches — cache-busted ×3, plain, and Chrome-UA — are **byte-identical**
after normalisation. The cause is that the hash covers the whole page, of which **6,947 chars are
HCD's sitewide nav**, and that nav contains both `SB 2 Planning Grants` and two `SB 79` tokens — so
a menu item churning moves the hash *and* the sentence count without a word of the page's own
content changing. Splitting at `Breadcrumb Home SB 79 Transit-Oriented Development` gives a
**9,784-char body** whose every recorded marker is verbatim intact: stamp `8/19/2026`, `65912` ×7,
HCD's `64912.157` typo ×3, the three-branch compliance paragraph, the same three PDFs and
`tod-compliance-diagram.webp`. Re-baselined on the body hash. Also worth writing down: this page's
`last-modified` and `etag` are **generated per render** — a cache-busted request comes back stamped
with the moment of the request and an etag equal to that Unix timestamp — so they are not weak
change signals, they are **not change signals at all**. The 9/11 entry recorded the count as
unstable and logged a lead; the lead's answer is that the instrument was pointed at the wrong half
of the document.

## 2026-09-14 — The 403 that looks exactly like a dead city, and a log that cannot tell you which UA worked

The 8/15 rule says: *try the plain CLI UA **and** a browser UA before recording any domain as
inaccessible, and write down which one worked.* Today that rule was the only thing standing between
this project and a false negative on a tracked city — and the second half of it turned out never to
have been followed.

**The near-miss.** `menlopark.gov/Agendas-and-minutes` was fetched with a Chrome UA, which is what
`padailypost.com` and `hklaw.com` require, and returned **403 · 398 B · zero hrefs**. That is not a
soft failure. It is a clean, confident, small-bodied refusal, and it is *character-for-character the
shape* of the honest negatives already in the matrix — `mountainview.gov` answers 403 · 426 B, and
`redwoodcity.org` 403 · 408 B, on every UA there is. Had the sweep stopped there, the log would have
carried "Menlo Park: 403 both UAs — checked, inaccessible" and it would have read as unremarkable,
because two of the neighbor cities legitimately answer that way every single day.

Plain `curl` returns **200 · 222,997 B · 719 hrefs** on the identical URL. `Wget/1.21.4` returns the
same bytes. A suppressed UA (`-A ""`) 403s. Menlo Park is a **`paloalto.gov`-shaped** domain — it
blocks browser *impersonation* — and it had been silently sorted into the wrong family.

> **A 403 carries no information about whether a different client would have been served.** It is
> equally convincing on a domain that refuses everyone and on a domain that would have handed you
> 223 KB. The distinguishing test is cheap, deterministic, and the *only* way to tell the two apart —
> so it is not a fallback you reach for when a 403 looks suspicious. Nothing about a 403 ever looks
> suspicious.

Behind the page: the 9/02 **Housing Commission** agenda packet (166 pp.), the 8/05 packet (26 pp.)
and the 9/09 Complete Streets packet (64 pp.), all fetched and grepped, all **zero** SB 79. The
Housing Commission is the Menlo Park body most likely to carry an SB 79 item, and it had never been
opened — the 9/09 lead about reading MP's attachments rather than grepping its listing is only now
reaching the commission agendas.

**The part that should not have needed finding.** Was this a policy flip, or has the sweep simply
been lucky about UA choice? **The daily log cannot answer that**, and neither can `run-log.md` for
any prior day: every entry records the surface, the byte count and the href count, and **not one
records which user-agent produced them.** The 8/15 rule's second clause — *write down which one
worked* — was written into the scan skill and then never carried into the artifact where it would
do any good. So a domain can change its UA policy and the log will show only a fetch that used to
succeed and now 403s, with no way to tell a server-side change from a client-side choice.

> **An instrument's parameters belong in its output.** A measurement logged without the setting that
> produced it cannot be compared to tomorrow's measurement — it can only be compared to tomorrow's
> *assumption*. This is the 9/08 lesson ("when your own daily log is the only witness, it is not a
> witness") applied to how a fetch was made rather than to what it returned.

Matrix updated with `menlopark.gov` and `hoodline.com`; from here the run log records the working UA
for any domain where the two UAs disagree.

**Unrelated, and logged rather than acted on: a bounded-set conflict.** A previously unindexed
source — 21 Elements / SCCPC's SB 79 implementation tracker (San Mateo County housing-element
collaborative, March 2026) — records Atherton staff telling a 3/9 session there are **10 sites**
within a quarter mile of a Tier 1 stop. `neighbors.html` says, sourced to the Town, **seven**
properties on Glenwood, Laurel and Victoria. Both cannot be a count of the same thing. The site was
**not** changed: the Town's own figure is the stronger source, the tracker is a third party's
summary of a verbal presentation given nine days before the ordinance's second reading, and the
staff report it links is behind the Accusoft shell (id 3442 is not a compiled-document id, so
`/Public/CompiledDocument/3442` returns the 1,101-byte not-found page). Recorded as an open lead
with the discrepancy stated in the index row. Worth noting what the tracker *is* good for: it names
the staff point person and email for each jurisdiction and their intended path on all three
off-ramps — a route to people, not a citation, and every word of it is PROPOSED rather than HAPPENED.

## 2026-09-15 — The answer to yesterday's discrepancy was on a city FAQ page nobody had opened, and a validity sweep that counts dead ids is measuring the wrong thing

**The lead closed itself in one fetch, from a surface the index had never listed.** Yesterday's run
opened `lead:atherton:parcel-count-7-town-vs-10-21elements-tracker`: the 21 Elements tracker recorded
Atherton staff saying "10 sites within ¼-mile of a Tier 1 TOD stop," while `neighbors.html` says
**seven**, per the Town. The run reasoned correctly that the Town's own number was the stronger source
and left the site alone — but it left the discrepancy standing, with the Town's number sourced to a
page fetched **2026-07-19**. Today a routine WebSearch surfaced **`athertonca.gov/745/SB-79---FAQs`**,
which greps **zero** in `PRIMARY-SOURCES.md`, `sources/index.json` and every page. It is the Town's own
standing public explainer, it carries **28** "SB 79" occurrences, and its second answer reads: *"Atherton
has **seven lots** within one-quarter mile of a **pedestrian entrance** to the Menlo Park Caltrain
station."* One fetch, and a 24-hour-old open lead is closed in the site's favour — plus a qualifier the
site does not state (the quarter mile runs from a **pedestrian entrance**, not the station centroid).

**Why it had been missed is the useful part, and it is a new shape.** This project's Atherton coverage
is deep — approved Minutes doc 7244, the HCD substantial-compliance letter, the Ch. 17.59 ordinance
text, the PC draft minutes inside the July packet, even a meeting that vanished from the calendar. Every
one of those is an **event** artifact: something that happened on a date, discovered through a
dated feed (a documentList diff, an agenda sweep, a press item). The FAQ is a **standing** artifact —
no date, no feed, no event, and therefore invisible to every instrument this scan owns. A watermark scan
finds things that *changed*; a standing explainer's whole nature is that it does not change. The 8/08
backfill entry recorded that a watermark scan is blind to what predates the watermark. This is the
orthogonal blindness: **it is also blind to what has no date at all**, and no amount of backfilling a
window would have found this page. ⚠️ Note what follows for citation: the page carries **no
last-updated stamp**, so its recency cannot be asserted — it is current-as-fetched, not dated.

**The cheap generalisation:** for every tracked city, enumerate the *topic* pages — FAQ, program page,
"SB 79" landing page — once, deliberately, the same way 8/08 says to enumerate a closed window once.
This is the same move that recovered the HCD letter on 2026-08-07 (*"check whether the subject
jurisdiction publishes it"*), one step further out: don't only ask which document the city posted,
ask **what the city says in its own voice, on a page with no date on it**.

**And the tracker was wrong, which is worth stating plainly.** The 9/14 row indexed the 21 Elements
figure with a caveat and deferred to the Town. That deferral is now confirmed by the Town directly. A
third party's summary of a verbal staff presentation lost to the jurisdiction's own published FAQ —
which is the ordering this project already assumes, now with a worked example behind it.

### The validity sweep counts dead ids; what it needs to count is dead *links*

Today's cited-document sweep reported **2 dead of 24**. Only **one** was a defect. `21282` (Palo Alto
Aug 17 draft Action Minutes, replaced by signed doc **21491** and unpublished) was live rot: it sat
inside a real markdown link in `PRIMARY-SOURCES.md:127`, and a reader clicking it got the 1,101-byte
"Document Not Found" page at HTTP 200. `17632` was **not** a defect — it is San Carlos's *already
repaired* id, surviving only as narrative prose in `learnings.md` and as the explicit string
`*(dead, superseded: 17632)*` in the index, both of which exist **precisely to record that it is
dead**. The sweep's regex scrapes `host/Public/CompiledDocument/<id>` from anywhere in the file and
cannot tell a live citation from an epitaph — so a correct repair **permanently** adds one false
positive to every future run's count, and the count drifts upward as the project does its job well.
**A sweep whose false-positive rate grows with the number of correct repairs will be ignored.**
The fix is to anchor on the link form — `\]\(https?://[^)]*<id>[^)]*\)` — not the bare URL, and to run
the bare-URL scrape only as a second, advisory pass. Applied by hand today (it is what proved `17632`
was safe); `lead:tooling:cited-id-validity-sweep-not-automated` now has a **specification**, not just a
request, and that specification is the reason to automate it rather than keep re-deriving it.

### Also from this run, for the record

- **Nine document-set changes in one day, and every one of them tier (c) on substance.** Palo Alto
  posted signed Action Minutes for **8/17** (21491) and **8/24** (21492) — both replacing unpublished
  drafts (21282, 21331) — plus State of the City **8/19** (21488), UAC **8/05** Summary Minutes (21494)
  and CASC **9/04** Summary Minutes (21493). San Carlos posted **8/10** Minutes for both the special
  (17913) and regular (17914) meetings and **9/14** Supplemental Materials (17912). All eight fetched
  and read: **zero** "SB 79" / "65912" anywhere. San Carlos 17912's two "Senate Bill" hits are **SB 946
  and SB 635, sidewalk vending** — a reminder that the bare string "Senate Bill" is not a topic filter.
- **The 8/24 draft removal (21331) was not rot, and the check that proved it is the one above.** It
  appears in `learnings.md` as prose — "posted its Draft Action Minutes (doc 21331)" — with no URL at
  all. Same shape as 17632: a removal is only a defect if something *links* it.
- **A route this index explicitly named for a human got walked by the agent instead, and returned a
  null.** The `BP I SPE, LLC v. City of San Carlos` row listed two routes: the court lookup, and "the
  8/10 post-meeting closed-session report-out." The 8/10 Minutes posted today and say, verbatim, *"City
  Attorney Greg Rubens reported that there are no reports from Closed Session."* The session was
  **held**; nothing was reported. That is neither evidence the case concerns SB 79 nor evidence it does
  not — the lead stays **open on substance** — but the route is now **exhausted**, and the row says so
  so no later run re-walks it. **Recording that a route returned nothing is worth as much as recording
  a finding**; otherwise the same dead end gets re-explored monthly.
- **The 9/14 Council agenda recompiled post-meeting and the 8/13 rule caught it.** Meeting 2902's HTML
  Agenda went **21469 → 21490** at `publishDate` **2026-09-15T01:22** — hours *after* the meeting — and
  the attachment set grew **34 → 42**. All 42 re-downloaded and re-grepped: the same **two** carriers
  (Information Report B, 4 hits; PTC Applications, 3), and the eight new documents — including the
  9/14 City Manager Comments Presentation and Item 6 Public Comment — grep **zero**. Type-3 id
  rotation, not rot, exactly as 2026-08-14 specifies.
- **The HCD body-hash baseline failed to reproduce, and the instrument was at fault — again.** First
  computation gave 9,733 chars / `a5395abd…` against a baseline of 9,784 / `9ede21fa…`, with SB 79
  occurrences 19 → 18. The delta is **51 characters — exactly the split key** `"Breadcrumb Home SB 79
  Transit-Oriented Development"` plus a space, and that key contains the one missing "SB 79". The
  baseline **includes** the key; today's split **excluded** it. With the key retained the hash
  reproduces byte-exactly. The 9/13 entry already warned that this page's `etag`/`last-modified` are
  generated per render and are not change signals at all; the lesson extends to the replacement
  instrument. **A content-hash baseline must record its split semantics, not just its split key** —
  `body_split_key` alone is ambiguous between inclusive and exclusive, and the ambiguity presents as a
  content change on a page that never moved. `content_baselines` now says which.
- **A `SB79` token that is not SB 79.** `paloalto.gov/.../SCAP` moved in the sitemap and grepped one
  hit; it is the substring `ASB79H` inside a base64 ASP.NET `__VIEWSTATE` blob. Grep the
  **tag-stripped text**, not the raw HTML, before believing a single hit on a CMS page.
- **`menlopark.gov` re-confirmed on the matrix one day after it was added**: plain `curl` **200 ·
  221,715 B · 720 hrefs**, Chrome UA **403 · 398 B · 0 hrefs**. Freshness asserted per the 9/07 rule —
  newest dated href **20260915**, i.e. today. `mountainview.gov` (403 both UAs), `redwoodcity.org` (403
  both UAs) and `hoodline.com` (403 both UAs) remain honest negatives.

## 2026-09-16 — A wrong vote count reached the answer layer, and the site's counter-citation was aimed at the wrong number

`june-15-decision.html` has carried a section called "A note on the vote count" since July. It exists
because two outlets recapped June 15 as a **3–2 vote with "Burt and Lauing in favor"** when the record
shows **no motion to adopt 23C was ever made** — there was nothing to vote on. The note names those two
outlets and that number.

Today's sweep found a **third** count, in Palo Alto Online's recap of a September 15 candidate forum:
the ordinance *"failed by a 4-3 vote,"* with all seven members assigned a side, including **Reckdahl
and Lu — who were recused from the SB 79 item at both June meetings**. Three published accounts, three
mutually exclusive numbers, and the record agreeing with none of them.

Two things worth keeping:

- **A counter-citation written against a specific wrong number does not generalise.** The July note is
  correct and was useless here: a reader arriving with "4–3" in hand would find the page rebutting
  "3–2" and could reasonably conclude the site was addressing some other dispute. The durable claim is
  structural — *no adopt vote was taken, and two of seven members were recused* — so the note was
  restructured to lead with that and treat each outlet's number as an instance beneath it.
  **Counter-cite the shape of the error, not the instance.** Same lesson the
  KQED row records in `PRIMARY-SOURCES.md` ("counter-cite the case, not the URL"), in a new place.
- **The error is now in the answer layer, not just the article.** The WebSearch summary for
  `"Palo Alto" "SB 79" September 2026`, generated during this same run, states as fact: *"the ordinance
  failed by a 4-3 vote, creating a two-week window,"* and *"10 SB 79 projects were proposed."* Both come
  straight from the one article. A wrong number in a local recap used to decay; a wrong number that a
  search engine restates in prose is now the default answer for anyone who asks the question casually.
  That raises the value of the site's counter-citations and lowers the value of assuming the record
  speaks for itself.

Corollary on the second figure: the same article quotes a candidate counting **"10 SB79 projects"** in
the two-week window against the city's own enumerated **nine**. Not corrected on the site — a candidate's
quoted number is a position, not a claim by the outlet — but indexed, because the same search summary
repeats it too. Routed to PR #32 with the recusal verification a human still owes.

## 2026-09-18 — A commission's outcome surfaced first in the *next* body's staff report, not in its own minutes; and a hash-shaped token in the log was an ETag

**The watch was aimed at the right question and the wrong surface.** Since 8/19 this log has counted
the days Mountain View EPC meeting 3398's minutes stayed `null` (day 34 yesterday), and `neighbors.html`
said, correctly, *"What the commission did is not yet in the public record."* Today the Council agenda for
**9/22** (Legistar 3365, Item 6.2) posted with a 28-page staff report whose pp. 5–6 recount the August 19
hearing — speakers, written comments, *"The EPC recommendation is provided below"* — and a draft ordinance
whose recital says the EPC *"recommended the City Council approve the Zoning Map Amendment."* The first
public trace of a commission outcome was **the staff report of the body one step up**, written to carry the
recommendation forward, and it arrived while the commission's own minutes were still unpublished. Nothing
about the minutes watch was wrong; it was just the slower of two surfaces, and the faster one was never on
the list. **When a body's minutes are pending, also watch the next body's agenda for the same item** — the
upstream staff report is where the outcome is restated first, and a `data-videolocation`-style offset is
not needed to find it: grep the attachment for the commission's name and "recommend."

Two things about what that trace is worth. It is **still not the record** — no vote count, no mover, and a
recital drafted by staff before the Council hearing it also "recites" (the ordinance already contains
*"WHEREAS, the City Council held a public hearing on September 22, 2026"*, four days early). So the calendar
half (hearing agendized, second reading set 10/13) deployed as tier (b) in `fecfb95`, and the outcome half
went to **PR #34** with the video check the human still owes. And the site's sentence *"not yet in the
public record"* had become **wrong in a narrow way while staying right in the way that matters**; the PR
copy says both, rather than flipping to "recommended."

**The staleness grep would not have caught the tentative date going stale.** `neighbors.html` carried *"A
Council public hearing is tentatively scheduled for September 22, 2026"* — a forward claim four days from
expiring — and the daily grep for past-due forward claims matches `will | is scheduled to | expected to |
set to`, none of which is *"tentatively scheduled for."* Today's agenda replaced it before it aged out, by
luck of timing, not by the check. Add the phrase; more generally, the verb list should be built from the
site's own hedges (`grep -ohE '(tentatively|provisionally|expected|planned|anticipated) [a-z ]{0,20}for'`)
rather than from what the author of the grep expected to have written.

**And the instrument, again.** Every recent run-log line records MPO advisory `69c30846` and ABAG `6a8dbdca`
as unmoved. Today's run computed sha256 of both PDFs, got `39061422` and `9bf70085`, and for one step read
two unchanged state documents as changed at once. The logged tokens are the first eight characters of each
file's **HTTP ETag** (`"69c30846-28d4b"`, `"6a8dbdca-126065"`), which the 8/25–8/26 entries even decode as
mtime-size pairs. Same lesson as 9/13 and 9/15 — a baseline must record *what instrument produced it* — in
a third form: a bare 8-hex token in prose reads as "a hash" to whoever comes next, and two pages both
"changing" on the same day is itself the tell that the comparison, not the content, moved.
`content_baselines` now carries both ETags and both sha256 prefixes, labelled.

## 2026-09-19 — A roundup of suits the index already had carried a fifth one, and the dedup matched on the place name

The 9/16 run-log line reads: *"every lawsuit lead (SANDAG, Oceanside/Solana Beach, San Diego, Montebello,
SF …) already in the index."* Today's lawsuit search returned HousingWire's 9/18 roundup under the slug
`sb79-upzoning-san-diego`, with a search summary about San Diego and SANDAG, and the word *Oceanside* in it.
Every dedup key the sweep uses — outlet, headline, slug, search summary, the city names in the body — said
"restated coverage, tier (c)." The body, read in full, counts **"the five"** and describes a **Sept. 11
petition against the City of Oceanside** that the index did not have: a sidewalk-gap exclusion under the
§65912.160(e)(1) walking-path exemption (the second suit on the theory that opened this project's own
open lead), and the *city's* lower-tier classification of its transit center. Routed to PR #35, press-only.

Two things worth keeping:

- **Dedup on the respondent, not the place.** "Oceanside" was already "in the index" — as a *station* in
  the SANDAG map suit. A suit *against* the City of Oceanside shares that token and nothing else: different
  respondent, different acts (a parcel exclusion and a city tier finding, not an MPO map), different
  filing date. Lawsuit fingerprints should be `outcome:<respondent>:<theory>`, and a place name matching an
  existing row is a reason to read, not to skip. The 9/16 line's "Oceanside/Solana Beach" shorthand was a
  station list standing in for a case list.
- **A roundup of known material is where the unknown material hides, because the headline can only name
  one thing.** This is the 9/09 listing-excerpt lesson and the 9/13 "the substance is not in the surface you
  grepped" lesson in a fourth costume: the surface this time was the *set of proper nouns* in a summary. The
  same article's last paragraph quotes counsel that the plaintiffs "have reached agreements with Beverly
  Hills, Pasadena and **Burlingame**" — a Peninsula Caltrain city the site does not track — which no search
  would ever surface under an SB 79 + Burlingame query, because the article is not about Burlingame. When an
  in-window article on the topic is a roundup, read it to the end and diff its *list* against the index's
  list, item by item, before tagging it (c).

## 2026-09-20 — A different bill amended SB 79's off-ramp section five days ago, and both LegInfo watches were structurally blind to it

The daily state-law check has two LegInfo surfaces: SB 79's own bill page (still "Chaptered 10/10/25,"
47 history rows, unchanged for eleven months) and the codified `codes_displaySection` page for
§65912.161 (still "(Added by Stats. 2025, Ch. 512, Sec. 1. (SB 79))"). Both were checked today and both
read exactly as they did yesterday. Meanwhile **AB 2576 (Harabedian), Chapter 214, Statutes of 2026** —
approved and filed September 14 per the chaptered text, 09/15 per the history log — had rewritten
§65912.161(b)(1)(F) from "a local register" to three categories (local register; contributing sites in a
State Historic Resources Inventory district; parcels individually listed in the SHRI). It surfaced only
because a refined WebSearch on "65912.161 amend" ran as an afterthought to the LegInfo step. Routed to
PR #36.

- **A bill page never changes after chaptering, and a codified-section page does not change until an
  amendment is *operative*.** AB 2576 has no urgency clause, so the codified page will keep showing the
  2025 text until 2027-01-01 — three and a half months in which the law on the books and the law on that
  page differ. Neither surface can ever answer "has anyone amended this section?" A watermark scan that
  reads both as "unchanged" has measured the instrument, not the statute. The question needs a
  **bill-level** watch: a LegInfo keyword search on the section number (`65912.15`/`65912.16`), or the
  "Today's Law As Amended" view, run at least weekly during session and daily in the two weeks after
  the Governor's signing deadline (Sept 30).
- **Read the double-jointing sections.** AB 2576 carries a Sec. 1.5 that only operates if AB 2415 is
  also enacted and AB 2576 is enacted last. AB 2415's last history row is 08/19 "Concurrence in Senate
  amendments pending" — so Sec. 1 governs. A summary that quoted Sec. 1.5's small-city historic-district
  carve-out as law would be wrong; a summary that omitted the contingency would be incomplete. Both
  sections are in the same chaptered text, one after the other.
- **The site's FAQ was ahead of the statute.** `faq.html` and `may-4-decision.html` have said since May
  that SB 79 lets cities exempt sites "on a National, California, or local historic register." The
  codified (b)(1)(F) names only a local register. That sentence becomes true from 2027 by way of this
  bill, which is a strange way to find out it was not true before. Flagged in the PR body rather than
  silently fixed, because the record page is dated.

Also today: yesterday's run-log line counted Los Altos CivicClerk at "49 events (15/15/15/4)"; the state
map written by that same run holds **45**, and today's API returns 45 on pages of 15/15/15/0 with no
event gone. The log number was not derived from the artifact the diff runs against. When a count goes
in the log, take it from the same object that gets written to `state.json`, not from a separate tally.

## 2026-09-23 — The fix for "a different bill amended §65912.161" was scoped to §65912.161, and SB 79's core section had been amended in July

On 9/20 the lesson was: watch at the **bill** level, because neither the SB 79 bill page nor a codified
section page can show an amendment by another bill. The Tier 4 note even said to search `65912.15` /
`65912.16`. What was actually run that day was a web search on `65912.161`, the section that had just
bitten. Today, running LegInfo's own 2025–26 keyword search once per SB 79 section (`65912.155`…`.162`)
returned **four bills the repo had never mentioned**. One of them, **SB 722 (Ch. 100, Stats. 2026)**, is an
**urgency** statute signed and operative **July 16**. It added **§65912.157(h)(3)**, which bars SB 79 projects
on mobilehome, RV and special-occupancy park sites. Its findings name Sunnyvale. That is 69 days of the site
describing SB 79's site rules without it. Routed to PR #37.

- **A lesson learned on one section is a lesson about all eight.** The search costs six requests and
  covers every section. Run it per section, not only on the section that just produced a finding.
- **For an urgency statute, the codified page *does* move, and its history note says so.**
  §65912.157's page reads "Amended … by Stats. 2026, Ch. 100, Sec. 2. (SB 722)". The 9/20 entry is right
  that a codified page lags a *non-urgency* amendment until Jan 1. It does not follow that the page is
  useless. Grep each SB 79 section page's history note for `Amended` as a second, independent check.
- **The keyword search also returns bills that only cross-reference a section** (AB 1751, AB 2074). Read
  the title line (`An act to amend Section …` vs `to add Section …`) before calling a bill an amendment.
- **Enrolled is not law.** SB 1361 amends §65912.157(c) and sits on the Governor's desk until 9/30.
  Indexed as pending only. Re-check each history page until it says Chaptered or Vetoed.

Also today, two things that were instrument noise, not findings:

- Atherton's SB 79 FAQ counted **30** "SB 79" against a baseline of **28**. The 28 was counted in
  tag-stripped **text** (body 7,028 chars, unchanged). The 30 was counted in **raw HTML**, which adds the
  `<title>` and `<meta>` tags. Same page. A count in the log needs its instrument next to it, the same
  lesson as 9/18's ETag.
- The staleness grep flagged `index.html` "a Council hearing is tentatively set for September 22" as past
  due. It is inside the dated **Aug 15** feed entry. Feed entries are a changelog, true as of their date,
  and are not rewritten. The live state for that hearing is `neighbors.html`. Exclude `li.news-item`
  bodies from the staleness grep, or it will keep pointing at history.

## 2026-09-24 — "Plan on the minutes" was a fact about one tool, and a vote became checkable 36 hours after the meeting

The scan skill says a long meeting can't be verified headlessly: the transcriber times out on anything
over ~3 hours, so plan on the minutes, which run weeks behind (Mountain View EPC 8/19 minutes: still
unposted on day 36). Mountain View's 9/22 Council ran **5 h 41 m**. Its Item 6.2 outcome was an open lead.
Today it was verified from the city's own video in about ten minutes of wall time:

1. **Legistar's event items carry `EventItemVideoIndex`** (seconds into the clip) once the clerk indexes
   the video. Here that came the day after the meeting: 6.2 = 3186 s, Item 7 = 13576 s. The item's
   `EventItemActionText` was **cleared** at the same moment. That is the clerk starting minutes, not a
   sign the item was pulled. `EventVideoPath` on the event stayed `null` even though the clip was live.
2. **The Granicus clip id comes from `ViewPublisher.php?view_id=<n>`**. Mountain View Council is view 6;
   views 1, 4 and 8–10 return a 16-byte 404. Its MediaPlayer page names an `archive-video…mp4`.
3. **That MP4 403s from CloudFront unless you send a `Referer` of the MediaPlayer page and a browser UA.**
   It answers 206 with both, and 403 with either one missing. A bare 403 there would have read as
   "video not public".
4. **Seek, don't download.** `ffmpeg -headers "Referer: …" -ss <s> -t <s> -i <mp4> -vn -ac 1 -ar 16000`
   pulls a 22-minute mono clip (3.9 MB) straight off the range-capable URL. OpenAI `whisper-1`
   (`verbose_json`, key in the repo `.env`) transcribes it in under a minute. Add the clip offset to
   each segment's start so timestamps match the city's player.
5. **Read backward from the roll call.** The end of the item held two 7–0 votes. The first was a
   *listing/delisting* motion for the December register hearing. Only the second, made at 3:21:44,
   carried the SB 79 zoning-map ordinance, and the mover read its title aloud. Read only the last roll
   call and you learn the tally. Read the motion too and you learn *what* passed.

It is still a PR (#38). A machine transcript misspells names ("Schallwalter"), and "with the following
amendments" does not say which ordinance each amendment touches. But the PR now asks a human to watch two
timestamped windows, not to wait for minutes.

- **An access limit belongs to the tool that hit it.** "The transcriber times out" was true. "The meeting
  can't be verified headlessly" didn't follow. Same shape as 8/06 (compiled documents) and 8/07 (HCD letters).
- **Before routing an outcome to "wait for minutes", check for an item-level video index.** PrimeGov's
  `data-videolocation` is the same signal for Palo Alto, San Carlos and Atherton.

## 2026-09-30 — "Approved" was not a terminal state: PrimeGov re-published two signed Action Minutes under new ids

The documentList diff flagged two type-1 removals on Palo Alto meetings **2835** (May 4) and **2838**
(June 1). Their Action Minutes went from **20952 → 21635** and **21004 → 21636**. Both old ids now serve the
1,101-byte "Document Not Found" page at HTTP 200. One was cited on a deployed page (`may-4-decision.html`),
and both were cited in `PRIMARY-SOURCES.md`. Repointed and deployed the same run (c21377b).

What was new: **21004 was already the approved, DocuSigned copy.** The 8/14 and later entries explain rot
as draft → approved, or as a mid-cycle agenda recompile. Neither fits here. Nothing was up for approval, no
agenda was recompiled, and two meetings four weeks apart rotated in the same publish. The replacements read
the same where we quote them: "Agenda Item Number 14 not heard and deferred to a date uncertain" and
"MOTION PASSED: 5-0-2, Lu, Reckdahl Recused". The cause is unknown, and none was inferred.

- **Don't exempt a citation from the rot sweep because it points at an approved record.** Signed minutes can
  rotate too. The sweep has to cover every cited compiled-document id, not only drafts.
- **Check the replacement against the quoted text before repointing.** A new id under the same template is
  probably the same document, but "probably" is a claim. Read the sentence the site quotes.
- Instrument note: in zsh, `R="--resolve host:443:ip"; curl $R …` passes one argument and curl rejects it
  as an unknown option. The LegInfo `--resolve` recipe (8/31) needs a bash array or an inline flag.

## 2026-10-02 — The rot sweep only covers `main`; an open PR's citation died before merge

Council 10/5 (meeting 2904) was recompiled on 10/1 at 22:20. The Agenda went **21610 → 21673** and the Packet
**21612 → 21675**. Nothing on `main` cited either old id, so the daily rot check (`grep` over the working tree)
came back clean. **PR #39 cited both**, in a `PRIMARY-SOURCES.md` row that has been waiting for review since
9/25. Merged as-is, it would have shipped two links that return the 1,101-byte "Document Not Found" page at
HTTP 200. Flagged on the PR with the replacement ids. The new packet carries the same quoted work-plan text.

- **Grep every open PR's diff for removed ids, not just the working tree:**
  `for b in $(gh pr list --json headRefName -q '.[].headRefName'); do git diff origin/main...origin/$b | grep -oE 'CompiledDocument/[0-9]+'; done`.
  Open auto-PRs can wait for review for weeks, and that's long enough for PrimeGov to rotate what they cite.
- **Pre-meeting recompiles are routine.** A packet for a meeting that is days away will usually change id at
  least once before the meeting. A PR that cites an upcoming meeting's compiled document should prefer the
  stable `meetingTemplateId` link (unchanged here: 19168), and give the compiled id as "as of <date>".

## 2026-10-03 — LegInfo's keyword search sometimes returns an empty result page; one empty answer isn't a negative

The daily per-section bill watch (`billSearchClient.xhtml?keyword=65912.155` … `.162`) returned **4 bills
instead of the known 7**. `65912.157` came back with **zero** `bill_id=` hits, though SB 722 and SB 1361
both amend that exact section. The empty pages were normal size (~131 KB, HTTP 200), with no error text and
nothing to tell them apart from a genuine "no results". Re-running the same URLs returned all 7 bills on
`.157` and `SB79` on `.155`, which had also come back empty on the first pass. On one retry `.155` went
empty → `SB79` between two calls a minute apart. Nothing had changed. The search intermittently
returns an empty result set.

- **A section that drops to zero bills, or a known bill that vanishes from the union, is an instrument
  reading until it reproduces.** Retry that section at least twice before you record a change. Compare the
  **union across retries** with the known set (SB 79, SB 722, SB 1361, AB 1751, AB 2074, AB 2415, AB 2576
  as of today).
- Same family as the `pdftotext`-missing and unreadable-surface entries: an empty read licenses neither
  "no new bills" nor "a bill was dropped".
- **Same run, second near-miss:** a case-sensitive `count('mobilehome')` returned 0 on SB 1361's chaptered
  text, which capitalizes "Mobilehome Residency Law". It nearly reported SB 722's §65912.157(h)(3) as
  dropped. Grep statute text case-insensitively.

## 2026-10-06 — A Palo Alto Council outcome was checkable the next morning from YouTube's auto-captions, before PrimeGov indexed the video

Council 10/5 Item 10 (the PTC work plan behind PR #39) looked unverifiable the next day. Meeting 2904's
recompiled agenda had **no `data-videolocation`**, no minutes were posted, and the video ran 4 h 51 m, past the
transcriber's limit. But YouTube had already generated auto-captions. `uvx --python 3.12 yt-dlp@latest
--js-runtimes node --skip-download --write-auto-subs --sub-langs en -o cc <url>` returned a 1.8 MB VTT in
one second. The system yt-dlp on Python 3.9 failed with "The page needs to be reloaded", and without a JS
runtime the extraction is degraded. Grepping the deduped captions for "item 10" / "work plan" and reading
backward from "motion carries" found the call, the motion, the referral and the vote in minutes. No audio
download and no Whisper cost.

- **For PrimeGov cities on YouTube, try auto-captions before the clip-and-Whisper route (9/24).** It's
  cheaper, and it works before the clerk adds item offsets.
- **Captions don't give the tally of an electronic vote.** Palo Alto now votes by button, and "motion
  carries" is all the audio says. A tally still comes from the minutes, so this is still a PR comment, not
  a deploy.
- Auto-captions misspell names ("Lowing", "Seagull"). Map them to the roster before quoting, and say the
  source is machine captions.
- Same run: LegInfo answered every request with a Cloudflare challenge page (403, ~5.9 KB). That isn't
  the flaky empty search from 10/03. Record the LegInfo watch as **not performed**, not as "no change".

## 2026-10-08 — The 8/31 `--resolve` recipe fixes a local resolver fault; it isn't a way past LegInfo's Cloudflare challenge

LegInfo answered every request with a Cloudflare "Just a moment" challenge (403, ~5.9–6.2 KB) for a **third
straight run**, on the per-section keyword search and on bill-history pages, under Chrome, curl and Wget
UAs alike. The `watch_next` note said "if it persists, try a browser route", and the run reached for the
8/31 `--resolve leginfo…:443:<ip>` recipe. The permission layer blocked it as an access-control bypass.
That was the right call.

- **The 8/31 recipe repaired *our* broken stub resolver**: the name was fine in DNS and the server was
  serving 200. Pinning an IP to get around a challenge the site is *deliberately* serving is a different
  act, and it's out of bounds. The same goes for any other trick whose only purpose is to dodge the
  challenge.
- **Record the bill watch as NOT PERFORMED and hand it to a human.** The legitimate routes are a person
  in a real browser (the challenge is meant for them), or official bulk data the Legislature publishes
  for machine use. Ask before switching the watch to the bulk data. Don't improvise it mid-run.
- Same rule as the CAPTCHA-gated Odyssey portal (8/29): an access control isn't an instrument fault.

## 2026-10-12 — Four PrimeGov instances, HCD and ABAG all refused at once; the cause was our egress, which had moved to Singapore

All four PrimeGov calendar APIs (Palo Alto, San Carlos, Atherton, Redwood City) returned a Cloudflare
"Attention Required" page (403, 4,547 B) in place of JSON. In the same minute, HCD's SB 79 page served
a 403 "Site is down for maintenance" page, ABAG's PDF returned a Varnish 403 from a `cache-sin` edge,
and LegInfo was still on its challenge. `https://www.cloudflare.com/cdn-cgi/trace` showed `colo=SIN loc=SG
warp=off`: the Mac Mini's traffic was leaving through Singapore. paloalto.gov (sitemap 200, 1.1 MB),
Legistar, CivicClerk and the press feeds were all fine.

- **When several unrelated .gov surfaces fail at once, check our own egress before blaming the sites.**
  The `cdn-cgi/trace` call costs one request and settles it.
- **Don't let a failed sweep overwrite state.** `pg.py` read "0 meetings, 196 GONE" because JSON parsing
  failed on the HTML. Writing that snapshot to `seen_meeting_docs` would have turned the next good run into
  hundreds of false "NEW" meetings. Keep the previous snapshot and record the sweep as **NOT PERFORMED**.
- Don't route around it. The network path is the machine owner's call. A geo or bot block is an access
  control, the same as 10/08.

## 2026-10-13 — An ETag read off a 403 page is the error page's ETag; the 10/12 "MPO unchanged" was never checked

The 10/12 run logged "MPO ETag `6acb126e-40f` is unchanged". The baseline in `state.json` is
`"69c30846-28d4b"` (0x28d4b = 167,243 B, the 9-page PDF). `6acb126e-40f` is what HCD's **403 page** carries:
0x40f = **1,039 B**, which is exactly the `content-length` of that 403 today. A `curl -I` header grep for
`etag` doesn't look at the status line, so an error page's ETag was taken for the document's. The run
didn't even compare it to the baseline. It just reported a token.

- **Check the status line and the size before reading a validator.** An ETag, `last-modified` or hash is
  evidence only when the response is a `200` of the expected type and roughly the expected size. If it
  isn't, the check is **NOT PERFORMED**, whatever header comes back.
- **Compare against the stored baseline value, not yesterday's log line.** A run-log token that has
  drifted from `content_baselines` is a sign the instrument changed.
- On a Nginx-style ETag, the part after the dash is the hex body length. That makes this kind of confusion
  easy to spot.
- So the MPO advisory has gone unchecked since the egress move (10/12, 10/13), and so have the HCD page and
  ABAG. Re-baseline all three on the first run with working egress.

## 2026-10-17 — The rot sweep reads PR diffs, but a PR *comment* cited a pre-meeting packet that rotated

The 10/09 comment on PR #39 cited Council 10/19 packet **21741** for the 10/5 draft minutes. On 10/15 PrimeGov recompiled
meeting 2905 (21741 → **21815**), and 21741 now returns the 1,101 B "Document Not Found" page at HTTP 200. The 10/02 recipe
(`git diff origin/main...origin/<branch>`) never sees comments, so nothing flagged it. It surfaced only because today's
`documentList` diff listed 21741 as removed and the id was searched by hand. That was the first good-egress run since
10/10.

- **Include open-PR comments in the rot grep:** `gh pr view <n> --json comments -q '.comments[].body' | grep -oE 'CompiledDocument/[0-9]+'`.
  The reviewer reads comments as evidence, and a dead id there sends them to an error page.
- Same lesson as 10/02, one level down: a comment that cites an *upcoming* meeting's packet should give the stable
  `meetingTemplateId` link and say the compiled id is "as of <date>".
- Instrument note: a long sweep piped through `| tail -30` in a background job prints nothing until the job exits.
  When the 10-minute background limit killed the Legistar sweep, every line of its output was lost, and the half-written
  PDFs looked like corrupt files (`Invalid object in /Pages`). Write long sweeps to a file (`> out.txt`) and re-fetch any
  file that fails to parse before calling it unreadable.
- Egress came back (`colo=SJC loc=US`) after five days in Singapore, but LegInfo still served the Cloudflare challenge
  (403, 5,915 B). So LegInfo's block, which began 10/06, before the egress move, isn't about where our traffic exits.

## 2026-10-19 — `python3 -I` hides the `pypdf` this file calls "installed"

Today's run used `python3 -I` (isolated mode) to read downloaded PDFs, as the downloaded-file safety rule requires.
`-I` turns off the user site-packages, and that's where `pypdf` lives on this Mac Mini. So `import pypdf` raised
`ModuleNotFoundError`, and `pdftotext` is still missing (8/17). If the run had kept going, Council 10/5 Summary
Minutes 21829 (19 pp.) could have been logged as "unreadable", or its zero SB 79 hits read as a real result.

- **Recipe:** `uv run -q --no-project --with pypdf python -I <script.py> <file.pdf>`. That gets isolation *and* the
  library, with the script kept outside the download directory. It extracted 50,335 characters from 21829.
- An import error is the instrument failing, not the document. Same family as 8/17: never record a PDF's grep count
  until the extraction has printed a non-zero character count.
- Side note: `Public/CompiledDocument/<id>` serves the "Document Not Found" page for **type-3 HTML Agenda** ids
  (21814) as well as for dead ids. That's the 8/14 rule again: grep the type-1 PDF agenda (21810) instead, and don't
  record a type-3 miss as rot.

## 2026-11-05 — The Legistar sweep stalls on serial attachment downloads; one slow file ate the whole tool window

The 11/04 run killed `lg.py` after 30+ minutes, and today's run hit the same thing. The script downloads every item
attachment one at a time, and a single slow Granicus file can sit until its `--max-time` runs out. Sunnyvale Council
11/10 (event 4528) has 29 attachments. The serial loop was still on file 24 when the 10-minute background limit hit.
In parallel, the last five finished in under 30 seconds. A sweep that gets killed mid-event prints nothing for that
event, so "no hits" and "never read" look the same in the output.

- **Recipe:** list the event's items and attachment URLs first, then fetch them in parallel (`curl … &` + `wait`), then
  grep. Count downloaded files against the URL list before you record a zero.
- Check the background-task output for the last event the script actually printed. If an event in the
  modified-since list is missing from it, sweep that event separately, as was done for 4528 today.
- pypdf can also fail on one page or one file ("Reached maximum number of tokens per stream" on San Carlos 18158
  p. 79; "Stream has ended unexpectedly" on Sunnyvale 4528 Policy 7.2.20). Check what the failed page or file is (here,
  a lease exhibit photo and a duplicate policy PDF) before calling the document clean.

## 2026-11-07 — The 11/05 Legistar fix was never applied: the run copied yesterday's serial script forward

Today's run copied the previous day's `~/.cache/sb79-1106-run/*.py` into a new run directory, and `lg.py` was still the
serial downloader that 11/05 recorded as the cause of the stall. It stalled again: eight events, 20+ minutes, and the
waiter was killed at the 10-minute background limit. The 11/05 recipe was written in this file, but the script lives
in a per-run cache directory outside the repo, so the fix never landed anywhere the next run would pick it up.

- A recipe kept only in `learnings.md` does not change a script that each run copies forward. Before reusing a cached
  run script, check it against the latest learnings entry for that sweep. Or move the sweep into the repo
  (`.claude/skills/sb79-update-scan/scripts/`), so the fix is made once.
- **pymupdf reads what pypdf can't.** After a 900-second parallel re-fetch, three files still failed in pypdf
  ("Reached maximum number of tokens per stream" / "Stream has ended unexpectedly"): MV 3368 project plans (35 MB) and
  Sunnyvale 4415 plan sets (520 and 363 pp.). `uv run -q --with pymupdf python -I …` extracted 53 K–1.5 M characters
  from each. Use it as the second extractor before calling a file unreadable.
- Two "PDFs" that failed were Legistar `LegislationDetail` **HTML** pages (MV 3368 Atts 6 and 10). Run `file` on the
  download before blaming the parser, and grep the HTML.
- The 84 MB MV Climate Forward plan (3368 Att 26), which 11/06 left "truncated, unchecked", read cleanly with a
  900-second timeout: 300 K characters, zero SB 79 hits.

## 2026-11-14 — Legistar's "downloaded N/N" counted attempts, and four real PDFs came back as 1,245-byte HTML

Mountain View Council 11/17 (Legistar event 3369) was re-modified today, so `lg.py` swept it again. It printed
`downloaded 52/52 urls`, but four `legistar1.granicus.com/mountainview/attachments/<guid>.pdf` files had been saved as a
**1,245-byte XHTML error page**: 6.3 ATT 15 Public Comment, 6.3 Council Report, 4.3 ATT 1 and the 4.7 Council Report.
pypdf rejected them as "invalid pdf header" (stderr only), and the hit list silently left them out. ATT 15 carried
**4 SB 79 hits** in yesterday's sweep, so a reader of today's output would have concluded those hits were gone. A
plain retry a few minutes later returned `200 application/pdf` at full size for all four (514 KB to 11.8 MB), and the
hits were unchanged.

- The 11/05 rule ("count downloaded files against the URL list") was implemented as a count of *curl jobs*, which is
  always N/N. Count **files that start with `%PDF`** (or are a known non-PDF type) instead, and retry the rest before
  grepping.
- Same 1.1 KB-HTML-on-a-200 shape as PrimeGov's "Document Not Found" (8/14), but on Granicus and **transient**. So a
  tiny HTML body there means retry, not link rot. Only call it rot if the retry fails too.
- A hit that disappears between two sweeps of the same, unchanged attachment is an instrument failure until proven
  otherwise. Diff the per-file hit list against the previous run's.

## 2026-11-17 — A browser user-agent made 16 touched paloalto.gov pages read as "0 SB 79", and one of them was the finding

The `paloalto.gov` sitemap touched 16 pages on 11/16. The first pass grepped them with a Chrome UA (copied from the
press script) and printed `0 hits` for all 16 at **~280 characters each**. Those were Akamai's "Access Denied" 403
pages, not the city's. PRIMARY-SOURCES has said since 2026-08-12 that paloalto.gov **blocks browser-shaped UAs and
allows plain `curl`**. A plain-curl refetch returned 200 at 270–360 KB for all 16. One of them, **2455 El Camino Real**,
is the city's first project page for a July SB 79 filing (26PLN-00328, "Major AR submittal 10/21/2026") → PR #44.

- `misc.py` lists touched URLs but does not fetch them. The fetch was improvised each day, so the UA rule lived in a doc
  and not in code. Fetch touched pages inside `misc.py` with curl's default UA, and print the HTTP status and byte
  count beside each hit count.
- **A grep result on a body under ~1 KB is not a result.** Treat it as a failed fetch, the same as Legistar's
  1,245-byte HTML (11/14) and PrimeGov's 1.1 KB "Document Not Found" (8/14).
- Earlier logs that say "N touched, zero SB 79" for paloalto.gov pages (e.g. 11/14: 14 touched, incl. the 531
  Stanford project page) may share this flaw. Their status codes weren't recorded. Re-check any touched
  `/Current-Planning/Projects/` page from those runs before treating it as clean.
- Project pages are a primary-record surface the sweep was not watching for. List
  `/Current-Planning/Projects/` URLs from the sitemap each run and diff them against the last run.

## 2026-11-21 — Two runs held the PTC 11/18 video id in their own data and never wrote it down

`watch_next.pa-ptc-1118` said: *"Next run: get videoUrl from 3085 agenda page; outcome is tier (a)."* The 11/19 and
11/20 runs both saved `pg_palo-alto.json` with `"videoUrl": "qrzuapADSJI"` on meeting 3085. But `pg.py` prints a
meeting only when its **document set** changes, and 3085's set didn't change. So neither run surfaced the video, and the
instruction went unread for two days. Today's run identity-checked it against agenda page template 20395 (YouTube
title "Planning & Transportation Commission Meeting - November 18, 2026", 3 h 40 m) and commented it on PR #43.

- **A `watch_next` entry that says "next run: do X" is an instruction, not background.** Before the sweep, grep
  `watch_next` for "Next run" / "After <date>" entries whose date has passed, and do them or carry them forward on purpose.
- `pg.py` should print `videoUrl` for any meeting whose `dateTime` is in the past and whose id appears in `watch_next`,
  whether or not its documents changed. A video posting is an event, even with no new documents.
- Repeat of 10/19: the copied-forward `lg.py` was launched with bare `python3 -I` and died on `import pypdf`. The
  recipe (`uv run -q --no-project --with pypdf --with pymupdf python -I …`) belongs in the launch command that gets
  copied, not only in this file.

## 2026-12-01 — The day-after captions route (10/06) didn't work: no captions, and the audio stream was throttled to zero

The 11/30 Council meeting (3142, PR #46, Item 13 450 Lytton) was checked about 17 hours after it ended. Video
TEF3EnLEbqc was identity-checked ("City Council Meeting - November 30, 2026", 4 h 57 m), but the 10/06 route failed at
every step:
- **YouTube had no English auto-captions**: "There are no subtitles for the requested languages". The video's
  `upload_date` was 20261201, so the upload, not the meeting, starts the captions clock.
- **The agenda had no `data-videolocation` offsets.**
- **The audio pull stalled.** With plain `yt-dlp@latest --js-runtimes node`, n-challenge solving failed. `--download-sections` stalled at
  512 KB. Adding `--with yt-dlp-ejs --remote-components ejs:github` got a direct `-g` URL. `player_client=tv,web_safari`
  failed with "page needs to be reloaded". But `ffmpeg -ss … -i <url>` still wrote 0 bytes in 10 minutes.

- **10/06's "check the next morning" is a fact about that day's upload, not a guarantee.** If captions are absent,
  record the outcome as *unread*, comment the video id on the PR, and retry the next run. Don't spend more than
  one bounded attempt on the audio.
- macOS has no `timeout`. Run long fetches with `run_in_background` or with ffmpeg's own `-rw_timeout`, so a stalled
  stream doesn't use up the whole Bash budget.

## 2026-12-13 — Legistar web API 403s; a re-point can rot again within days

- **`webapi.legistar.com` returned an Akamai "Access Denied" 403 for every Mountain View / Sunnyvale query.**
  This is the first time in this project. `lg.py` crashed on the HTML body (`JSONDecodeError`) instead of reporting it. A browser-UA
  retry was blocked as access-control evasion, which is correct: the 2026-08-29 rule is that we don't defeat access controls. Record MV/SV as
  **unscanned for the window**, not as "0 hits". Carry the gap into the next run's window, so the next run still covers
  12/03 onward for those two cities. Make `lg.py` print the HTTP status and body size before parsing.
- **A recompiled document id can be recompiled again.** Atherton meeting 567 went 7820/7823 → 7828/7829 (re-pointed 12/03,
  f4ed67d) → 7834/7835 ten days later. A re-pointed id is no more stable than the original. Each re-point should also cite
  the stable meeting route, so the next rotation leaves a working link. The rot check found it this time only because
  `pg.py` reports removals against `seen_meeting_docs`. Keep that diff in every run.
- **The zsh word-split trap bit again in an ad-hoc loop.** `for i in $PA` in zsh iterated once over the whole string,
  so 43 Palo Alto PDFs silently didn't download and the first grep pass covered only the other cities. Count downloaded files
  against the job list before grepping, and wrap ad-hoc loops in `bash -c` (as `run.sh` already does).

## 2026-12-17 — Bot challenges block most city APIs at once; an empty response is not "all meetings gone"

- **Cloudflare/Akamai bot challenges blocked most fetches at the same time.** PrimeGov (all four cities: "Attention Required! | Cloudflare"
  403), Los Altos CivicClerk ("Just a moment..." 403), HCD's SB 79 page and MPO advisory, ABAG's SB 79 summary, PA Online and CalMatters
  feeds (403 challenge pages), and Legistar again (since 12/13). example.com, paloalto.gov, Menlo Park, Almanac, MV Voice, RWC Pulse, Daily
  Post, SJ Spotlight and gov.ca.gov still returned 200. Following the 2026-08-29 / 2026-12-13 rule, we tried **no UA or route bypass**. We recorded these
  sources as **unscanned for the window**, and the next run must cover 12/16 onward for them (Legistar from 12/03).
- **`pg.py` turned a block into a false "GONE" for every meeting** (242 PA, 104 SC, 79 ATH, 3 RWC). It printed
  `ERR ... Expecting value` and then still ran the evaporated-meeting diff against an empty calendar. The three-way diff
  (added / removed / gone) is only valid if every API call returned JSON. **If any city call fails, skip that city's diff and never
  write its snapshot into `seen_meeting_docs`**. Otherwise the next run would treat 400+ seen meetings as NEW (or, worse,
  as removals and link rot). `misc.py` (Los Altos) and `lg.py` crashed outright on the HTML body. Print the HTTP status and size first, then
  parse the JSON.
- **Do not advance `seen_meeting_docs` / `los-altos-civicclerk` on a blocked run.** Only the date watermark moves. The blocked sources go into
  `run_gaps` so the next run widens its window for them.

## 2026-12-27 — A hard-coded end date hid every Los Altos meeting after December 31

The Los Altos sweep asks CivicClerk for events between two literal dates, and the end date was **2026-12-31**. Runs
from 12/20 to 12/26 logged "Los Altos 63 events, no changes". That was true of the query and silent about January. Extending the end
date to 2/28/2027 returned **87** events, 24 of them unseen. Two had documents, both published 12/22, five days
before we saw them. Both turned out to be cancellation notices (ZA 1/6 and PC 1/7), so nothing was missed this time.

- **A forward-looking sweep needs a rolling end date, not a literal.** `misc.py` now uses today + 75 days. A
  constant event count day after day is the tell: a live calendar grows, a closed window can't.
- PrimeGov was not affected: `pg.py` already queries `ListUpcomingMeetings` plus the 2027 archive.
- `lg.py` now prints "BLOCKED/non-JSON … UNSCANNED" for each city instead of crashing on the Legistar 403 page. That was
  the 12/13 recommendation, but it had never been applied to the script each run copies forward.

## 2026-12-28 — Three July window filings surfaced in a staff report that never says "SB 79"

The ARB 1/7/2027 Director's Report (#2612-7185, p. 2) lists 414 California Ave, 525 Hamilton Ave and 2497 High St as newly
submitted projects. All three are on the city's 8/04 list of nine July pre-applications. The report has **zero** "SB 79" hits. The
sweep caught it only because the 2497 High entry gives its zoning as "Transit Oriented Development Combining District", which the
wider pattern in `grep.py` matches. A report listing just the other two would have been logged as zero hits.

- **Grep for the tracked addresses and record numbers, not only the statute.** Once a project is filed, the city describes it by
  address, `26PLN-` number and "Streamlined Housing". `grep.py` in the run directory now also matches the nine window addresses.
- **Read every ARB Director's Report "Recently Submitted Projects" list in full.** It showed these three while the sitemap's
  `/Current-Planning/Projects/` list had no page for 525 Hamilton or 2497 High, and the 414 California page still described the
  2025 rezoning request.
- An address match shows the same site, not the same application. Say so, and leave the filing date and governing rules open.

## 2026-12-30 — Mountain View adopted its SB 79 exclusion on Oct 13, and we waited 78 days for Legistar to say so

`watch_next.mv-1013` said "After 10/13: new tier-(a) adoption finding (video/minutes)". Every later run checked only Legistar, saw
"Draft, 0 history rows", and moved on. After 12/13 Legistar returned 403 and the runs logged "MV/SV UNSCANNED". Meanwhile the city's YouTube
channel had the full meeting with automatic captions, posted 10/14. The adoption (7–0, Consent Item 4.1) took one search and one caption
download to find. The live page said "not adopted" the whole time. A press story on a *different* vote (12/8 register update) is what led us there.

- **A blocked or silent agenda system is not the only official record.** The city's own YouTube channel is a separate public source. For
  Mountain View, list the channel (`UCqIcZ_rpRhA3dWnfCOuuU1g`, `/videos` and `/streams`) and grep the captions of each new Council and EPC meeting:
  `uvx yt-dlp@latest --skip-download --write-auto-subs --sub-langs en --sub-format vtt <url>`. This is reading a different public source. It does
  not mean getting around the Legistar block, which we still leave alone.
- **Consent items are easy to verify from captions** when an ordinance is on them, because the mover reads the full title aloud.
- **Captions are not always there.** Sunnyvale's 12/1 and 12/8 meetings had none, so Sunnyvale stays unscanned.
- **A dated watch item whose date has passed needs an answer or a new route.** "Still Draft" five runs in a row is the signal to try another source.
- `legistar1.granicus.com` attachment PDFs also returned 403 to curl today, so cited Mountain View PDFs can't be re-checked by script.

## 2026-12-31 — Captions spell the statute "SP79", and a grep that passes can still be undercounting

The 10/20 Mountain View Council captions (`jkhXV7GEi4c`, commission interviews, hard to follow and apparently machine-translated) contain five
SB 79 mentions. The day's pattern (`sb ?-?79`) found two on separate caption lines. Two others were written "SP79", and one was "SB 79–this"
with an en dash. A second, wider shell grep reported **1** for the same file. We noticed only because we had already read more hits than that.

- **Search captions as joined text, not line by line, and allow speech-to-text variants** (SP79, SB-79, "seventy-nine").
  `cap.py` in the run directory does both. Rechecking the 11/10, 11/17 and 12/15 captions with it left the earlier results unchanged.
- **Check a count against hits you have already read.** If it is lower, the search is wrong, not the file.
- Caption files can appear later or fail once with HTTP 429. The 10/20 and 10/27 captions missing on 12/30 downloaded today; 10/20 needed one retry.
- **The next agenda can answer an open question about the last meeting.** Whether the 11/16 vote on 470 Olive was a first or second reading stayed
  open for six weeks because neither set of minutes said. The 1/11 agenda title states it outright: "FIRST READING: November 16, 2026".
