# Mockup 1 ("Connected"): independent reviews
*13 Dec 2026. Two reviewers worked separately from screenshots at 1440, 1366, 1024, 768 and 390 px. Neither saw the other's notes or the designer's rationale.*

- **Reviewer A: UI/UX engineer.** Visual design, conversion UX, motion, accessibility, responsiveness and performance.
- **Reviewer B: potential customer.** A sceptical general manager of a 120-staff distributor and light manufacturer in Shah Alam, who has been burned by a vendor before. They looked on a phone first, then a laptop.

Screenshots: `scratchpad/review-ux/` and `scratchpad/review-customer/` (session scratchpad).

---

## Where both reviewers agree

1. **No proof of results.** The two case studies have no numbers, no client quote, and none looks like a distributor or manufacturer. The logo line promises "manufacturers", but the first logo is a yoga chain, and CloudMile may be a partner rather than a client (the live site labels the row "Collaborations").
2. **The buyer's real questions are unanswered.** Price or first step (is the first call free?), reply time, support after go-live, who owns the code and data, data safety and PDPA, which accounting software they integrate with, and how big and established the firm is.
3. **The hero's "before → after" story is too fast and too small.** At 1440 the diagram is scaled to 0.82, so card text is 9–11 px. The "before" labels ("Every Monday, 3 hours") flip within about 1 s. On a phone, the lower cards flip before the visitor scrolls to them.
4. **Dead buttons.** "Approve" and "Review" in the example tiles look real and do nothing.
5. **Services list is too long; order works against conversion.** 18 numbered items (2,100 px on mobile) come before the proof. There are no calls to action between the hero and the end of the page.
6. **People section undercuts trust.** Photo styles are mismatched, only Calvin has LinkedIn, there are no surnames, and the bios use big-company jargon (FinOps, ITSM).
7. **Copy tics.** "Honest" appears four times, "No pitch, no pressure" twice. "Pillars", "journeys", "engagement" and "walked alongside" read as consultant fluff.

## Reviewer A: UI/UX engineer (full findings)

**Verdict:** On-brand and more believable than most AI-consultancy pages; the concept is right. But the "wow" is drawn too small to land, and the conversion path leaks: no proof, no data-safety reassurance, a rough WhatsApp hand-off on desktop, no navigation under 1080 px. Nothing Critical; 9 Major, most fixable in a few lines.

| # | Sev | Where | Finding | Fix |
|---|---|---|---|---|
| 1 | Major | Stories / People / How we start | No outcomes or quote, nothing on PDPA or data, no engagement shape, vague reply time; CloudMile labelled "Clients" | One number and quote per story; "Your data" line; first-step terms; "reply within 1 working day" |
| 2 | Major | Hero visual | Stage scaled to 0.82: cards 9.8–11.4 px; before state visible about 1 s; assistant appears at 1.9 s | Give the visual more width, at least 13 px effective text, hold "before" 1.5–2 s, make the assistant the focal point |
| 3 | Major | Hero CTA | `wa.me` opens in the same tab; desktop users without WhatsApp Web hit a QR wall | New tab on desktop plus a "scan to chat" QR; a different pre-filled text per entry point |
| 4 | Major | Nav ≤1080 px | Links hidden, no menu (1024 laptops, tablets, phones) | Keep links to about 900 px, then a disclosure menu |
| 5 | Major | Hero JS | Phone layout chosen once; rotating or resizing across 560 px detaches lines | Re-layout on a `matchMedia` change |
| 6 | Major | Forms / tabs | Windows High Contrast removes box-shadow edges, so inputs and selected states vanish | Transparent borders plus `forced-colors` outlines |
| 7 | Major | Skip link | Never becomes visible on focus | `.sr:focus-visible` style |
| 8 | Major | Animations | SMIL pulses, typing loop and caret never stop, even off-screen (about 3 s CPU per 10 s); fails WCAG 2.2.2 | Pause when the hero is off-screen; stop after one EN→BM→中文 cycle |
| 9 | Major* | Hero text | H1 and lede start at `opacity:0`, so LCP is 2.5–4.4 s (0.8 s with reduced motion). *Verify on a real device | Render text statically; animate only the visual |
| 10 | Minor | Services tabs | Press and click both fire, so the fade plays twice; no Home/End keys | Click only; skip if already selected |
| 11 | Minor | Assistant | Two typing loops can run after a background-tab open | Store the first timer; clear before rescheduling |
| 12 | Minor | Example tiles | Focusable dead buttons; screen readers read the fake rows | Make "Approve" flip to "Approved ✓", or `inert` + summary |
| 13 | Minor | Controls | Input, chip and button borders 1.4–1.6:1; teal focus ring 2.98:1 on white | Borders around #8A94A8; `--teal-ink` focus on light sections |
| 14 | Minor | Mobile | Tap targets under 44 px (screen tabs, chips, links); tab label wraps | `min-height:44px`; shorter mobile label |
| 15 | Minor | Page order | Services before proof; contact 11,195 px down on mobile | Stories and People before Services; accordion on mobile; mid-page CTAs |
| 16 | Minor | People | Mismatched photos; LinkedIn only for Calvin; low-res on 2x screens | One photo treatment; LinkedIn for all; 2x images |
| 17 | Minor | Head / meta | No Open Graph tags (no WhatsApp link preview); no analytics hooks; `中文` lacks `lang="zh"` | og: tags, tracking attributes, `lang` |
| 18 | Minor | Reveal | Everything below the hero invisible if JS fails or the page is printed | Scope to `html.js .reveal` |
| 19 | Nit | Polish | Assistant card height jumps; node cards resize; retired spreadsheet still has a bright line; email wraps at 1024; radius scale is scattered | — |
| 20 | Nit | Type | System font differs per OS from the wordmark; h1 (62 px) vs h2 (53 px) too close; long page | One self-hosted variable font; bigger H1 step; less section padding |

**Keep:** the hero concept (connected systems plus a trilingual assistant); the "ordinary Tuesday" product-UI tiles; the brief composer (one required field, honest hand-off, good validation); reduced-motion and contrast handling, CLS 0, 649 KB; real client screens in device frames.

## Reviewer B: potential customer (full findings)

**5-second test (phone):** "They connect systems and automate routine work with AI. 'Make your systems work as one' could be any IT vendor; the sub-line ('data entered once…') is what told me. It's for growing Malaysian businesses, so me, and BM and 中文 tells me they're local. They want me to WhatsApp. Gut feeling: modern and well made, but a young, small firm."

**Early doubts:** the email is `@terra-tech.io` but the company is called Terra Digital (and .io feels like a startup); "Sdn Bhd" in the logo is unreadable on a phone; nothing shows size or years in business.

**Section by section:**
- **Hero diagram:** "This is my problem list almost word for word." The leave-balance question in BM hit home. But the best lines ("Every Monday, 3 hours") had flipped before I scrolled to them.
- **Logo strip:** didn't recognise any. A yoga chain is not a manufacturer, and CloudMile might be a supplier. "The sentence promises more than the logos show."
- **Ordinary-Tuesday tiles:** best headline on the page; "you approve" is reassuring. But which accounting system? My stock problem is wrong warehouse counts, not an online store. Tapped "Approve" and nothing happened.
- **Services (12 + 6):** "Where I started scrolling fast." Jargon; 18 services from three people feels like jack of all trades.
- **Case studies:** a yoga booking site means nothing to me. ETD-TD's HR app is relevant. Neither has results, cost, timeline or a client quote, and there's no case showing the orders-into-accounting promise.
- **Leadership:** real faces and Accenture are good, but bios are big-company IT and Accenture worries me about price. Only one surname, one LinkedIn, mixed photo quality.
- **How we start:** reassuring, but doesn't say the first talk is free or how fast they reply, and stops at "a plan".
- **Contact:** a real address near Shah Alam is good. 016 is a mobile, not an office line. The form's example text "is literally my question."

**Would I contact them?** Maybe, leaning yes, but not on the first phone visit. I'd forward it to my director, check LinkedIn and Google, then WhatsApp. What stops me: no proof they've connected to software like mine, no price signal, no after-go-live promise, no sign of size or track record.

**Unanswered questions, most important first:**
1. Do you integrate with AutoCount, SQL Account, UBS or Million? For whom?
2. After go-live: support plan, response time, monthly fee, who owns the code and data, can someone else take over?
3. Rough cost and pricing model; is the first meeting free; a small starter project?
4. A case like my company, with numbers and a reference I can call.
5. Size, years operating, registration number.
6. Project length and staff time needed.
7. Data privacy: where data is stored, whether AI sends data overseas, PDPA.
8. Government digitalisation grants, and help with the paperwork?
9. On-site training in BM and Mandarin.
10. Barcode and stock-take, or only syncing?

**Fluff and off-putting wording:** "walked alongside", "Journeys we have been glad to share", "two pillars", "in the room on every engagement", "AI agents take on the repetitive steps", "AI Platforms and Infrastructure", "FinOps, ITSM", "a new lease of life", "honest" ×4, "No pitch, no pressure" ×2, "Make your systems work as one" (the least specific line). The site promotes trilingual support but is English only.

**Top 5 changes:**
1. One distributor or manufacturer case study high on the page, with numbers and a named quote.
2. "Works with AutoCount, SQL Account, Xero…" right after the example tiles.
3. An "After go-live" block: support and response times, "you own the code and data", team size and years, registration number, an email on the company domain, an office line.
4. A price signal and first step: "free 1-hour assessment, then a fixed-price pilot from RM X, 6–8 weeks", plus grant eligibility.
5. Group the 18 services into 4–5 problems I recognise; drop the jargon; make the logo sentence match the logos; full names, LinkedIn and matching photos for all three leaders; keep the "before" labels on screen long enough to read.

---

## Status after the fix pass (13 Dec 2026)

**Fixed and checked in headless Chrome and the app's browser pane:**
- **Hero headline** is now "Less re-typing. Fewer spreadsheets. Faster answers." (the customer's pick).
- **Diagram is bigger:** text is 13–15 px at 1280–1440 px wide (was 9–11 px).
- **"Before" state** holds about 2.5 s. A Before / With Terra toggle lets visitors flip back.
- **Hero animation** starts only once it is on screen, and pauses when scrolled away.
- **Pause / play button** added; motion also stops by itself after one EN→BM→中文 cycle.
- **Hero text** is painted immediately; only the diagram animates.
- **Menu** below 860 px.
- **Rotation:** the diagram re-lays itself out when the screen crosses 560 px.
- **Skip link** is visible on focus.
- **Input and chip borders** are now 3:1; the focus ring is dark teal on light surfaces.
- **High Contrast mode** keeps field edges and the selected state.
- **Tap targets** are 44 px on touch screens.
- **Tabs** fade once; Home and End keys work.
- **Assistant** uses a single typing timer.
- **"Approve" / "Review"** in the example tiles now respond.
- **WhatsApp links** open in a new tab, each with its own opening line.
- **Link preview:** Open Graph tags added, so shared links show a card.
- **Tracking:** clicks push `lead_click` / `lead_brief` events to `dataLayer`.
- **Chinese text** is marked `lang="zh"`.
- **Content stays visible if JS fails.**
- **New page order:** Client work → People → Services, with calls to action after Client work and after Services.
- **Services** fold away on phones (phone page 12,827 → 11,213 px).
- **Leadership photos** share one greyscale treatment, with a compact row layout on phones.
- **Copy:**
  - "Honest" is down to 1 and "No pitch" to 1.
  - Pillars, journeys, engagement and "walked alongside" are gone.
  - The logo line now reads "Clients and collaborators across Malaysia".
  - FinOps and ITSM are explained in plain words.
  - Card sizes no longer jump; the retired spreadsheet's line is dimmed.

**Not done (low value or needs assets):**
- Desktop QR code for WhatsApp.
- A self-hosted brand font.
- Sharper 2x people photos (needs higher-resolution originals).
- A BM / 中文 version of the site (needs translation).
- At 1024 px and on 320 px phones, diagram status text is about 10–11 px.

## What can be fixed now vs. what needs facts from Terra

**Fixable in the mockup now (no new facts needed):** hero scale and before-state timing, nav menu ≤1080 px, rotation re-layout, skip link, pausing off-screen animation, static hero text for LCP, desktop WhatsApp new tab, high-contrast and focus contrast, tap targets, tab and typing bugs, "Approve" feedback, Open Graph tags and `lang`, JS-safe reveals, moving Stories and People above Services, services accordion on mobile, mid-page CTAs, cutting jargon and repeated "honest" / "no pitch" copy, rewording the logo line.

**Needs Terra to confirm (must not be invented):**
- Which accounting and ERP systems they have integrated.
- Whether the first consultation is free, and any starting price or pilot shape.
- Reply-time commitment.
- After-go-live support terms, and code and data ownership.
- PDPA and data-hosting statement.
- Team size and company registration number.
- Grant eligibility (e.g. SME digitalisation grants).
- Case-study numbers and client quotes (with client permission).
- Leaders' surnames, LinkedIn links and matching photos.
- Kai Sing's previous company.
- Whether CloudMile is a client or a partner.
- Whether an email on the company's own domain and an office number exist.
