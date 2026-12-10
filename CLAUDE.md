# ACreatorsLab — Project Knowledge

## ⛔ "Based on X" = minimal-diff adaptation of X, never rebuild-from-scratch

When explicitly asked to do something **based on / using / like / modelled on** already-completed work (port an app, adapt a page, fork a design, reuse a template or component), START FROM the existing artifact and make the **smallest set of changes** needed to fit the new product. Copy the real source files and edit them in place. Do NOT recreate the work from scratch and then diff it against the base "to ensure uniformity" — that inverts the task: it drifts from the original (subtle layout / behaviour / copy differences), silently DROPS correct details the base had, and INVENTS new ones the base never contained. The base IS the spec; deviate only where the new product genuinely requires it, and be able to name each deviation.

Burned 2026-06-05 (GuildSkills, built "based on" ClaudSkills): (1) the desktop renderer was rebuilt from scratch "to match" ClaudSkills instead of copying ClaudSkills' renderer and minimally adapting it; (2) the homepage Pro copy was written from scratch and shipped a FALSE access claim ("the free catalog never requires an account to browse or install") — ClaudSkills' real copy was the correct honest version ("Free account unlocks search · Pro unlocks one-click install"), which a minimal-diff adaptation would have preserved verbatim. Writing from scratch both lost the base's correct details and invented wrong ones.

## ⛔ Compact right after the first prompt of the day

Sessions here run for days and carry a full day of unrelated work in context. **On the
first user prompt of a new calendar day, say so in one line and ask the user to run
`/compact` before the real work starts.** A fresh window for the day's task beats
discovering mid-task that the context is spent and the work gets summarised out from
under you.

* **Trigger**: the first prompt on a date this session has not seen before (the harness
  announces the date change).
* **`/compact` is a user-run slash command — Claude cannot invoke it.** Surface the
  reminder, then get on with the task; never block or stall waiting for it.
* **Once per day.** Do not re-suggest it later the same day, and do not suggest it on a
  session that genuinely started today.

## ⛔ Stop on ambiguity (master rule)

If there is even a slight area of uncertainty — anything unclear or ambiguous about the task, scope, file targets, parameter values, or expected outcomes — **do not make assumptions and proceed.** Stop, double-check the relevant state (read files, query systems, inspect state), and/or ask the user before taking action. Applies to every operation with non-trivial blast radius: file writes, deployments, daemon restarts, config edits, deletes, schema interpretation, anything that changes shared state.


## ⛔ One watcher per workflow trigger

When a background watcher (bash poller, log-tail loop, file-system watcher, post-condition handler, or any long-running process whose purpose is to detect a single state transition) already exists for a given workflow event — **do not spawn a second watcher polling the same condition**. Modify the existing watcher to handle the additional action(s) instead. Multiple watchers waiting on the same trigger waste PIDs, multiply log-file reads, and create race conditions between near-simultaneous firings. Examples: if a watcher is already polling for "Batch done" to un-pause file A, and you also need to un-pause file B on the same event, extend the existing watcher rather than spawning a new one.
## Workflow Rules
- **Verify deploy target before deploying**: Before running any deploy command, confirm which Netlify site ID / project it will deploy to. Deploying to the wrong site is a silent failure — the correct site gets nothing.
- **Update CLAUDE.md after every push**: After every git push, update this file. Commit and push the CLAUDE.md update immediately after.
- **⛔ Before EVERY new build, assume a bug exists and find it — whether or not one has been reported.** This is a default-on rule, not a conditional. Re-scan the entire pipeline end-to-end — front-end (UI / IPC / renderer) AND back-end (main process, business logic, pipeline, bundling) — actively hunting for the bug you've assumed is there. If you find one, fix it and re-scan. If after a thorough double-check you're 100% sure no bug exists, build a standalone repro of the **full production chain** (every post-processing step — watermarks, composites, encoders, format conversions, IPC envelope) and prove the path produces the expected output. Only at that point do you tag / commit / trigger the build. Burned 2026-05-12 on PerfectStudio v1.2.2: standalone test omitted the trailing watermark composite, missing that sharp's `.composite()` overwrites prior overlays when chained — v1.2.3 was the real fix. Cost of skipping: 2 wasted ~20-min CI builds + user-visible repeat failure + credibility hit.
- **⛔ Windows Electron installers: always hide the in-window menu bar before shipping.** Electron defaults to showing a `File / Edit / View / Help` strip across the top of every BrowserWindow on Windows (and Linux), which looks unprofessional for a focused desktop app. Required fix: call `win.setMenuBarVisibility(false)` once per window right after `win.loadFile(...)`, with NO platform guard. macOS treats it as a no-op (menu lives in the system menu bar at the top); Windows hides the strip. The menu can stay registered via `Menu.setApplicationMenu(...)` — visibility and registration are independent, so keyboard accelerators still fire and Alt brings the bar back when needed. Always re-verify on a fresh Windows install before shipping a new desktop-app version. Burned 2026-05-12 on PerfectStudio v1.2.3: `main.js` had `if (process.platform === 'darwin') win.setMenuBarVisibility(false)` — macOS-only guard, so Windows users saw the strip; fixed in v1.2.4 by removing the guard.


## Contact — Telegram only (changed 2026-12-07)
⛔ **All site contact is now the Telegram handle `@acreatorslab` (`https://t.me/acreatorslab`). The email `acreatorslab@translatea.com` was REMOVED from `index.html` on 2026-12-07 at the user's request — do NOT re-add any `mailto:` to the page.** This supersedes the global Contact Email Policy for this site. (The Early Access form still posts to Netlify Forms — that collects visitor emails and is fine; it does not expose one.)

## Critical Rule — No Checkout Here
All payment links point OUT to individual product domains (`acaption.com`, `gifperfect.com`, etc.). The aggregator never hosts a checkout. This protects Stripe on GIF Perfect — if checkout lived on an explicitly adult-branded site, Stripe would flag it.

## Community Resources — REMOVED 2026-12-07
⛔ **The "Community Resources" section (KinkyBeatricePro.com script-pack links + disclaimer) was DELETED on 2026-12-07** at the user's explicit instruction to carry no kinky sites/profiles on the site. Its slot now holds the **Proof** band (live-walkthrough CTA). Also removed the same day: the `kinkybeatrice.com` "live example" in the CustomSites card. Do NOT restore any of these. This supersedes the prior "disclaimer must remain" rule.

## 2026-12-10 — Stream 09 "Custom Landing Pages" (live)
Added **Stream 09 — Custom Landing Pages** (`#landing-pages`, "Live · Done For You", tag "Your Own Domain") at the end of the Automation section. Lead line, user-chosen verbatim: **"Building & hosting fully customised landing pages for adult creators."** ⛔ It deliberately overlaps the existing **CustomSites** tool card (`#customsites`, Tools → Web Development) — user chose to **keep both** (Stream 09 = done-for-you hosted page; CustomSites = web-dev builds incl. hub pages, funnels, multi-page sites). Each carries a last bullet linking to the other. Don't merge or delete either without asking. Same line was added to the ACreatorsLab flyers (Dropbox `aCreatorsLab Flyers/`, 9:16 + `telegram-3x4/`).
⚠️ `.tool-features li` is a flex row: any `<li>` containing a link must wrap its text in one `<span>`, or the link splits into a second column.
**Deploys go via `git push origin main`** (site is GitHub-linked, `stop_builds=false`; the last production deploys were git builds). The `netlify deploy --prod --dir` CLI route below also works — don't do both for one change.

## 2026-12-07 — Sales-pitch overhaul (live)
Reworked `index.html` from the OF/X/Telegram sales pitch and deployed. Added: **Media Pipeline** section (`#pipeline`), **Compliance & Safety** section (`#compliance`, nav label "Safety"), **Proof** band (`#proof`), plus two new Automation streams — **07 X Growth Engine** and **08 RT Group Automation** (RT-group link collection + auto-reciprocation), both X/Twitter. Hero + meta dropped the brittle "Seven AI-powered tools" claim for a tools-plus-automation line. Desktop-app platform tags fixed "Any Platform" → "Mac & Windows" (PerfectStudio, ImageTagger, VideoTagger). Contact switched to Telegram (see above).

## PerfectStudio Pitch Assets (live on acreatorslab.com)
The PerfectStudio tool card in `index.html` carries a "For Adult Creators" pitch block in addition to the public `Get PerfectStudio →` CTA that points to `perfectstudio.app`. The two adult-creator assets are hosted **here** on acreatorslab.com — not on perfectstudio.app — because perfectstudio.app is the non-adult public site (per the global Contact Email Policy) and must not mix adult-brand attribution.

| Asset | Path | URL |
|---|---|---|
| 15-second portrait promo | `perfectstudio-promo.mp4` | https://acreatorslab.com/perfectstudio-promo.mp4 |
| Long-form sales pitch (HTML) | `perfectstudio-pitch.html` | https://acreatorslab.com/perfectstudio-pitch.html |

Both are linked from the PerfectStudio tool card via the `.tool-pitch-block` element. The pitch HTML carries the same ACreatorsLab brand tokens (cream/crimson/Playfair/DM Mono) as `index.html` and embeds the promo video at the top. Source builder for the promo lives at `/Users/mac/Desktop/PerfectStudio/scripts/build_promo.py` (writes to `/Users/mac/Desktop/perfectstudio-promo.mp4` — copy the result over into this directory after each rebuild).

## Dev Server
```bash
node server.js   # serves on http://localhost:3000
```

## Deploy
```bash
netlify deploy --prod --dir=/Users/mac/Desktop/Xproject
```
Netlify site: `acreatorslab` (ID: `d8d8d8a1-426b-49f1-abbf-f3b4dfb7f638`) → `acreatorslab.com`

**Must use `--dir` flag** — `.netlify/state.json` siteId was previously pointing to a wrong orphan site and has been corrected.

## Automation Streams (live in `index.html`)

The `#automation` section is a 6-card grid. Each card is a `.automation-stream` block — HTML-only, no JS. To add/remove/reorder: edit `index.html` directly, keep the `Stream NN` numbers contiguous (both the HTML comment and the `.stream-number` span), and renumber everything below the insertion point.

| # | Name | Platform | Notes |
|---|---|---|---|
| 01 | Automated Posting | OnlyFans | Library rotation + Acaption captions |
| 02 | Creator Promo Automation | OnlyFans | Paid placements with tracking links |
| 03 | Share for Share (SFS) | OnlyFans | Unpaid cross-creator reach exchange — added 2026-05-28 |
| 04 | Auto Mass Messaging | OnlyFans | Free + PPV broadcasts |
| 05 | AutoXPoster | X / Twitter + More | Card links to `autoxposter.com` |
| 06 | Telegram Channel | Telegram | PPV via Telegram Stars |

## Flyer Generation
```bash
node -e "const puppeteer = require('puppeteer'); (async () => { const browser = await puppeteer.launch({ executablePath: '/Applications/Google Chrome.app/Contents/MacOS/Google Chrome', args: ['--no-sandbox'] }); const page = await browser.newPage(); await page.setViewport({ width: 1080, height: 1350 }); await page.goto('file:///Users/mac/Desktop/Xproject/flyer.html', { waitUntil: 'networkidle0' }); await page.screenshot({ path: '/Users/mac/Desktop/Xproject/flyer.png' }); await browser.close(); })();"
```

## File Overwrite Policy

- **⛔ Never silently overwrite a local file.** Before any operation that would replace an existing file on the local machine (image/format conversion, codegen, downloads, copies, moves to an occupied path, save-as targets, batch processing), check whether a same-named file already exists at the destination. If it does, **stop and ask the user**: overwrite, or pick a new name? Do not decide on your own based on file size, content similarity, timestamps, single-frame-vs-animated checks, or any other heuristic. The user has to choose. This applies even when the existing file looks redundant, auto-generated, or "obviously" derived from the same source. **Burned 2026-05-12**: silently overwrote 33 single-frame `.gif` files in `/Volumes/All/Gifs/1-25 MB/` during a batch JPG→GIF conversion after self-deciding it was safe.

## Netlify build diagnosis

- **⛔ Don't act on `Build script returned non-zero exit code: 2 / 4` without reading the actual deploy log + getting explicit user approval.** That surface error wraps multiple unrelated failure modes (secret-scanner false positives, file-count timeouts, plugin install errors, npm install failures, function bundling, build-env limits). The real error lives ONLY in the Netlify web UI at `https://app.netlify.com/projects/$SITE/deploys/$DEPLOY_ID` — the public REST API does NOT expose log content. Before disabling auto-builds, switching deploy mechanisms, adding env vars, overriding plugins, or any other architectural change: pause, ask the user to paste the actual log section, get approval, then act. Burned 2026-05-16 on AutomationFlows — misdiagnosed a 3-day outage as a Netlify plugin issue and shipped 3 architectural commits before the real cause (secret-scanner false positives, fixed with `SECRETS_SCAN_ENABLED=false`) was confirmed. See `~/.claude/CLAUDE.md` "Workflow Rules" for the full version.

---

# Launch Strategy — ACreatorsLab X + OF Rollout (designed 2026-05-28)

> Comprehensive marketing and positioning plan for the @acreatorslab X account and the cross-network OF showcase. Everything below is the result of a multi-session strategy design. Status flags throughout: ✅ = locked / ready to ship, 📝 = drafted / awaiting decision, ⏸️ = parked due to external blocker.

## 1. Strategic positioning

**ACreatorsLab = studio/founder model, NOT a self-serve SaaS.**

- "Adult creator building tools" — founder voice, no faceless-company framing
- "Tools built for me — Marketed when Hardened & Fire-Tested" — premium craft positioning, anti-MVP
- **No trials, no free rides, no discounts at launch.** Premium pricing signals quality in this market. Trials attract wrong customers (tire-kickers); pre-built audience credibility eliminates the validation gap trials usually fill.
- **Dual-mode sales motion**:
  - **Products** (PerfectStudio, Atagger, AViewer, Acaption when packaged) — buy direct from individual product domains (per "No Checkout Here" rule above)
  - **Services** (OF/X/TG/SFS/Promo Automation, Web Dev, CreatorPromotion network access) — DM for quote, custom per-engagement pricing
- **Discount codes deferred** by 4+ weeks post-launch. Reintroduce only when: conversion plateau signals price (not product fit) is the friction, OR for creator-to-creator referral mechanics, OR for time-bounded promo windows. Never as a permanent bio code.

### The credibility moat

Every other player in adult creator-tools is either (a) a tech founder who doesn't make adult content, or (b) an adult creator who can't build tools. The founder (Kinky Bertrand) is both. That's structurally unfakeable. The @kinkyfreefux OF account is a 6+ month live demo of every tool running on real adult content — anyone can scroll back and see.

## 2. X account identity (@acreatorslab)

✅ **Locked:**

- **Display name** (~49 chars, X limit 50): `🔥 ACreatorsLab · Adult creator building tools 🔥`
- **Handle**: `@acreatorslab`
- **Bio** (~148 chars, X limit 160): `🔥 Acaption · PerfectStudio · OF/X/TG/SFS/Promo Automation · Atagger · Web Dev · Tools built for me - Marketed when Hardened & Fire-Tested 🔥`
- **Bio CTA**: `🔥 DM for quote 🔥 Check my portfolio 👇`
- **Website field**: `ACreatorsLab.com`

The bio routes both motions: `DM for quote` (high-ACV services) before `Check my portfolio` (product browse). Single bio, both funnels, no confusion.

## 3. Founder identity decision — pending (Option A/B/C)

📝 **Awaiting user decision.** The "Kinky Bertrand performs on @kinkyfreefux + builds ACreatorsLab" reveal unlocks first-person founder voice across all captions. Three options:

| Option | Public exposure | Caption voice | Bio framing |
|---|---|---|---|
| **A — Full merge** | Kinky Bertrand publicly named as ACreatorsLab founder | First-person ("I built…") | Bio explicitly names founder |
| **B — Implied merge** | "Built by a creator in this network" | First-person (no naming) | Bio implies the link |
| **C — Separate brands** | Stay disconnected | Third-person brand voice | No founder reference |

Recommendation: **Option A** for marketing strength. **Backend/legal stays separate regardless** — LLC / payment processor must NOT publicly tie to Kinky Bertrand persona (protects against Stripe/Paddle adult-adjacent flags). Public brand merge ≠ entity merge.

Decision unblocks which caption set ships. Both sets are pre-locked below.

## 4. Product & service catalog

### Products (direct purchase via individual product domains)

| Product | Purchase target | Notes |
|---|---|---|
| Acaption | acaption.com (planned) | AI vision-based caption generation for adult content. Already running on the entire OF/X network — every Grok-generated caption since 2025 is a live demo. |
| PerfectStudio | perfectstudio.app | 4 sub-features: GIF generation, slo-mo conversion, aspect-ratio adjustments, video-to-still extraction |
| Atagger | (TBD) | Image + Video tagger — library organization for adult creators |
| AViewer | (TBD) | Content viewer/sorter |

### Services (DM for quote)

| Service | Pricing | Notes |
|---|---|---|
| OF Automation | Custom | Setup of OFCombined-style orchestrator: scheduled posts, mass DMs, PPV blasts, story rotation, vault dedup |
| X Automation | Custom | AutoXPoster setup per account |
| Telegram Automation | Custom | Channel autoposting + mass DMs + PPV via Telegram Stars |
| SFS (Share-for-Share) | Custom | Cross-creator reach exchange, unpaid placements |
| Promo Automation | Custom | CreatorPromotion — anchor-based, OF-compliant cross-promo network |
| Web Dev | Custom | Custom hub sites (kinkyfreefux.com / kinkybeatrice.com pattern) |

## 5. Caption library — fixed templates, no LAB50, no links

✅ **Both sets locked. Pick on Option A/B/C decision.**

All captions designed to ≤180 chars, end with `· ↑ bio` (text-only CTA, no auto-linkable domain — avoids X link deboost + per-post link cost premium).

### 5a. Third-person brand voice (default — Option B/C)

```python
CAPTIONS_BRAND = {
    "acaption_tail": " 🎬 caption: Acaption — AI built for adult creators · ↑ bio",
    "autoxposting":  "every post here was queued, scheduled & published by AutoXposting — fully-auto X pipeline built for adult creators · ↑ bio",
    "ps_gif":        "any video → custom GIF in PerfectStudio: control fps, palette, dither, watermark. batch 50 files in 4 min · ↑ bio",
    "ps_slomo":      "any clip → smooth slo-mo in PerfectStudio: pick speed, interpolate frames, batch entire shoots in one click · ↑ bio",
    "ps_aspect":     "OF/X/TikTok/IG all demand different aspect ratios. PerfectStudio reformats any video to any ratio, batched · ↑ bio",
    "ps_still":      "pull the best frames from any video as stills via PerfectStudio — perfect for OF previews, X thumbs, post art · ↑ bio",
    "autoof":        "AutoOF runs every OF account in this network: scheduled posts, mass DMs, PPV blasts, story rotation, vault dedup · ↑ bio",
    "telegram":      "Telegram channels on autopilot: scheduled posts, cross-promo rotation, paid unlock DMs, free/paid mass blasts · ↑ bio",
    "creatorpromo":  "swap OF traffic with vetted adult creators via CreatorPromotion: anchor-based, OF-compliant, paid once per anchor · ↑ bio",
    "flex":          "weekly drop from the lab — adult-creator tools built by an adult creator (because nobody else does) · ↑ bio",
}
```

### 5b. First-person founder voice (Option A)

```python
CAPTIONS_FOUNDER = {
    "acaption_tail": " 🎬 ↑ this caption: I built Acaption because no AI would write for adult creators. now it writes for me daily · ↑ bio",
    "autoxposting":  "you're seeing this post because I built AutoXposting to run my own X accounts. fully automated. now you can use it too · ↑ bio",
    "ps_gif":        "I built PerfectStudio to make my own GIFs in seconds. batch 50 files in 4 min. control fps, palette, watermark · ↑ bio",
    "ps_slomo":      "slowing down my own clips used to take an hour. I built the slo-mo tool in PerfectStudio. now it's one click · ↑ bio",
    "ps_aspect":     "OF/X/TikTok/IG all wanted different ratios from me. I built PerfectStudio's reformat tool so I'd stop doing it manually · ↑ bio",
    "ps_still":      "I built the video-to-still tool in PerfectStudio because I needed thumbnails fast. now I pull the best frame in seconds · ↑ bio",
    "autoof":        "I built AutoOF to run my own OF accounts: scheduled posts, mass DMs, PPV blasts, vault dedup. it runs every one of mine · ↑ bio",
    "telegram":      "I built the Telegram automation to run my own channel: posts, cross-promo, paid unlock DMs, mass blasts. zero hands · ↑ bio",
    "creatorpromo":  "I built CreatorPromotion to swap OF traffic with creators I trust. anchor-based, OF-compliant. it's how I grew this network · ↑ bio",
    "flex":          "I'm Kinky Bertrand. I make adult content with my GF + build tools that let us scale. now you can use them too · ↑ bio",
}
```

### Caption rules (apply to both sets)

- No external URLs (auto-linkified by X, triggers deboost + per-post cost premium)
- No `LAB50` or any discount code (premium pricing at launch — no trials, no free rides)
- No "free trial" or "try free" language
- ≤180 chars (leaves margin under X's 280 limit and stays within the ~170-char visible window before "Show more")
- Acaption captions: variable adult hook (~90 chars, Grok-generated) + fixed tail (~75 chars)
- All other captions: fully fixed, repetition compounds product recognition

## 6. Daily posting schedule — @acreatorslab X account

⏸️ **PARKED on X cost.** xAI pricing uncertainty caused this rollout to be deferred. Plan is fully designed below and ships when costs settle.

### Slot allocation (13 posts/day target — could scale down to 6-8 for studio model with same captions on fewer slots)

| Capability | Daily slots | Note |
|---|---|---|
| Acaption | 3 | Only slots that call Grok (variable cost — the actual cost concern) |
| AutoXposting | 2 | Static template, $0 LLM |
| PerfectStudio – GIF | 1 | Static template |
| PerfectStudio – slo-mo | 1 | Static template |
| PerfectStudio – aspect-ratio | 1 | Static template |
| PerfectStudio – video-to-still | 1 | Static template |
| AutoOF posting | 1 | Static template |
| Telegram automation | 1 | Static template |
| CreatorPromotion | 1 | Static template |
| Flex (weekly meta / case study / promo) | 1 | Manual |

### Daily timing (US ET — audience is 35.6% US-weighted per @kinkybeatrice analytics)

| Time (ET) | Tier | Capability |
|---|---|---|
| 02:00 | HOT | Acaption |
| 03:00 | HOT | AutoOF |
| 09:00 | COLD | Flex |
| 12:30 | SHOULDER | PerfectStudio – aspect-ratio |
| 14:30 | SHOULDER | Telegram automation |
| 16:30 | SHOULDER | PerfectStudio – video-to-still |
| 18:30 | SHOULDER | AutoXposting |
| 19:30 | HOT | Acaption |
| 20:30 | HOT | PerfectStudio – GIF |
| 21:30 | HOT | AutoXposting (meta) |
| 22:30 | HOT | CreatorPromotion |
| 23:30 | HOT | PerfectStudio – slo-mo |
| 01:00 | HOT | Acaption |

Hot hours saturated 100% (8/8), shoulder 40% (4/10), cold 17% (1/6) — matches existing OFCombined ET-tier dispatch pattern.

### Weekly Flex slot rotation (09:00 ET)

| Day | Flex content |
|---|---|
| Monday | Lab status — what shipped, what's coming |
| Tuesday | CreatorPromotion deep-dive (network mechanics) |
| Wednesday | Acaption meta-reveal (mirrors bigger-account reveals) |
| Thursday | AutoOF / Telegram deep workflow thread |
| Friday | "Workflow Friday" — multi-tool combo demo |
| Saturday | Promo push (no discounts — content/feature spotlight) |
| Sunday | Customer wins / testimonials when available |

### Cooldown rules

- No same product within 4 slots (naturally satisfied by schedule above)
- No same PerfectStudio sub-feature within 18h (auto — each gets 1 slot/day)
- Acaption credit-format rotates through 5 variants (speed-brag, capability-brag, AI-flex, tiny tag, honest reveal)

### Implementation in XAutoPosting

- Add `acreatorslab` account profile with 13 explicit minute-of-day anchors
- `last_product_index` + `product_history: [last 5]` state to prevent repeats
- Acaption slot calls Grok via existing pipeline; other 9 capabilities pull from static `CAPTIONS_BRAND` or `CAPTIONS_FOUNDER` (selected via config flag based on Option A/B/C decision)
- Tag every post `{capability, slot_time_et, day_of_week}` for attribution

## 7. OF showcase plan — @kinkyfreefux (3rdccountFullFlow)

📝 **Drafted, ready to ship — does NOT depend on xAI cost or X rollout.**

The third OF account (@kinkyfreefux) is the right showcase home for the lab:

- **Brand fit native**: account is already a creator-network showcase + Kinky Bertrand's personal POV-male performer account
- **No mission conflict**: unlike @kinkybeatrice (revenue) and @kinkybeatricevip (no-promo lounge), @kinkyfreefux's whole identity IS cross-promo
- **Founder = creator on this account**: visible 6+ month live demo on a public OF
- **Pre-built X amplification**: @kinkyfreefuxx + @kinkyfreefuxxxx already cross-link
- **Zero new infrastructure**: kff-orchestrator on :9225 already runs 5 workflows
- **Zero new cost**: caption layer added to existing posts/DMs; static templates, no Grok needed

### Implementation changes

**1. kff-orchestrator post body template** (hot-reloadable on next fire — see `3rdccountFullFlow/workflows/of_autoposting.py`):

```
{existing Grok caption}
💋 @kinkyfreefux 💋
🛠️ {rotating_lab_caption}      ← NEW: round-robin through 10 captions
```

~720 lab impressions/day across the 72+ daily posts on this account.

**2. Mass DM lab block** (`3rdccountFullFlow/workflows/of_messaging_gg.py` — append to 1 in 24 of the :00 GG mass DMs):

```
{existing GG promo body}

p.s. all the automation behind this account ↑ I built it myself. acreatorslab.com 🛠️
```

Free reach to whatever @kinkyfreefux's sub list count is (need to confirm count to size the impact).

**3. OF bio update** — add lab reference:

```
🍑 The full GG creator network
🛠️ Built by ACreatorsLab → acreatorslab.com
```

**4. kinkyfreefux.com hub** — add "Tools I built" section above or below the creator-card grid:

```html
<section class="lab-tools">
  🛠️ Tools that power this network — built by ACreatorsLab
  [Acaption] [PerfectStudio] [AutoXposting] [AutoOF] [Telegram automation] [CreatorPromotion]
  → acreatorslab.com
</section>
```

This is the most important change. kinkyfreefux.com is the highest-conversion landing page in the network (per the unique-slug tracking system in the admin dashboard at `/admin/?key=...`). Putting the lab in the visitor's eyeline as they're processing "this is a real network" is the right context-trigger.

## 8. Cross-network amplification (auto-RT/QT pipeline)

📝 **Designed, NOT built. Builds after X rollout unblocks.**

### Math justifying the leverage

- @acreatorslab (50K) × ~4% creators = ~2,000 creators
- @kinkyfreefuxxxx (130K) + @kinkyfreefuxx (84K) = 214K × ~4% = ~8,560 creators
- **4.3× creator reach for the same content** if winners are amplified

### Selection criteria (don't blanket RT)

After each @acreatorslab post, wait 1-3 hours, check engagement metrics. Promote to bigger accounts ONLY if above @acreatorslab's median bookmark + reply + like rate. Use @acreatorslab as the content lab whose winners graduate.

### QT > blind RT for tone-bridging

Quote-tweet pattern: bigger-account voice intro + embed of @acreatorslab original. Example:

```
[on @kinkyfreefuxxxx]
"i caption every pic on this acct with this 👇"
[QT of @acreatorslab Acaption post]
```

### Per-post-type rules

| @acreatorslab post type | RT/QT to bigger? |
|---|---|
| Acaption | ✅ Yes (visual on-brand) |
| AutoOF | ✅ Yes (directly relevant) |
| CreatorPromotion | ✅ Yes (bigger accounts embody it) |
| PerfectStudio slo-mo / video-to-still | ✅ Yes (visual results) |
| PerfectStudio aspect / GIF | Sometimes (if performing well) |
| AutoXposting / Telegram (text-heavy) | ❌ No (no visual hook) |
| Pure metric posts | ❌ No (creator bookmark-bait, dead weight for consumers) |

### Frequency caps

- Max 5 RT/QT per bigger account per day (~20% of their 24/day post volume)
- Stagger 1-3 hours after the original — don't collide with bigger accounts' native slots
- Place in lower-engagement gaps of bigger accounts' schedules
- **Hard kill switch**: if retweeted-post engagement on a bigger account drops below 50% of that account's native median, halve the retweet rate

### Cost

- X API ~$0.010 per RT/QT × ~10/day × 30 days = ~$3/mo. Negligible.
- Engineering: ~3-4 hours to build the watch-and-amplify script

## 9. acreatorslab.com hub structure

📝 **Spec'd, partially built. Needs portfolio + product page restructure for studio model.**

Current state (per existing CLAUDE.md sections above): site has 6-card automation streams grid, PerfectStudio pitch block, Community Resources disclaimer. No checkout (correctly routes to individual product domains per "No Checkout Here" rule).

### Needed for launch-readiness

1. **Above-the-fold founder positioning** — "Adult creator building tools" hero
2. **Portfolio / case-study section** — visible proof of the network (kinkyfreefux.com, kinkybeatrice.com, the automation streams running live)
3. **Products section** — Acaption, PerfectStudio, Atagger, AViewer with clear "buy at [domain]" CTAs (preserves no-checkout-here rule)
4. **Services section** — OF/X/TG/SFS/Promo Automation + Web Dev with "DM @acreatorslab for quote" CTA
5. **About / founder origin story** — Kinky Bertrand bio if Option A confirmed
6. **No pricing pages, no rate cards, no "starting at"** — studio positioning requires custom-pricing posture

### kinkyfreefux.com hub change (separate from this dir)

Add "Tools I built" section per Section 7 above. Lives in `/Users/mac/Desktop/kinkyfreefux/` not here.

## 10. Implementation status summary

| Item | Status | Blocker |
|---|---|---|
| X account name + bio + link | ✅ Locked | — |
| Caption library (both sets) | ✅ Locked | Pick set on Option A/B/C |
| 13-slot daily X schedule | 📝 Designed | xAI pricing |
| XAutoPosting `acreatorslab` profile | 📝 Spec'd | X rollout decision |
| Cross-network auto-amplification | 📝 Designed | X rollout active |
| OF showcase on @kinkyfreefux (body template + DM + bio) | 📝 Ready | User confirmation to ship |
| kinkyfreefux.com hub "Tools" section | 📝 Ready | User confirmation to ship |
| acreatorslab.com portfolio + product pages restructure | 📝 Spec'd | Build session |
| Option A/B/C founder identity merge | ⏸️ Pending decision | User choice |
| LAB50 / discount codes | ⏸️ Deliberately deferred | 4+ weeks post-launch |

## 11. Open decisions (need user input before shipping)

1. **Option A/B/C** — founder identity merge (Kinky Bertrand visibly = ACreatorsLab founder?). Recommendation: A. Affects caption set selection.
2. **OF showcase ship date** — kff-orchestrator + kinkyfreefux.com changes are ready to ship today, only need go-ahead.
3. **@kinkyfreefux OF sub count** — sizes the mass DM lab block impact. Not in this CLAUDE.md or in network docs; need to confirm.
4. **acreatorslab.com restructure scope** — full studio-positioning rebuild vs. incremental layer onto existing 6-stream grid?
5. **Cadence on @acreatorslab X** — 13 posts/day (designed) vs. 6-8/day (better fit for studio model). Lower cadence also lowers X cost.

## 12. Operational rules (apply to all marketing surfaces)

- **No external URLs in X captions** — auto-linkified, triggers deboost + per-post cost premium. Use `· ↑ bio` text-only CTAs.
- **No discount codes in X bios** — permanent code = structural price reduction. Reserve codes for time-bounded promos or creator-referral mechanics later.
- **No trials, no free rides** — premium pricing posture is part of the brand promise.
- **Backend/legal separation** — LLC, payment processor, Stripe accounts for ACreatorsLab must NOT publicly tie to Kinky Bertrand persona. Public brand merge ≠ entity merge. Protects against adult-adjacent flagging.
- **No-checkout-here preserved** — acreatorslab.com aggregator never hosts payment forms; everything routes to individual product domains.
- **First-person founder voice across both OF and X (if Option A)** — splitting voice across platforms (1st-person on OF, 3rd-person on X) creates credibility gap for the audience overlap. Commit to one voice across surfaces.

## 13. Reach-back resources

- **Caption performance data**: `/Users/mac/Desktop/XAutoPosting/posted_archive.json` — 9,085 entries with caption text, media path, tweet ID, account, posted_at, perceptual hash. Use for analyzing caption effectiveness across the network (treat as the canonical caption corpus + tweet attribution log).
- **OF post history per account**: `/Users/mac/Desktop/OFAutoPosting/posted_archive.json` — same pattern, OF side.
- **Caption Grok engine (Acaption)**: `/Users/mac/Desktop/OFCombined/lib/grok.py` (byte-identical copy at `3rdccountFullFlow/lib/grok.py` and `OFVIPCombined/lib/grok.py`). Houses the 4-style rotation (TEASE/POV/CONFESSION/DARE) shipped 2026-05-25.
- **kff-orchestrator workflows** (where the OF showcase body-template edit lands): `/Users/mac/Desktop/3rdccountFullFlow/workflows/of_autoposting.py`
- **Slow-mo file pool destination** (forward-built, see master CLAUDE.md): `/Volumes/All/Videos/slomo/` — `_slomo` suffix convention, segregated from the 1,892 untagged files in `0-1 min/`

## Recent changes log

- **2026-05-28**: **Launch Strategy section appended to this CLAUDE.md** documenting the full ACreatorsLab X + OF rollout plan. Locked: brand identity (name/bio/link), caption library (both 3rd-person brand and 1st-person founder sets), 13-slot daily X schedule, OF showcase implementation spec for @kinkyfreefux. Parked: X rollout (xAI pricing dependency), cross-network auto-amplification. Pending decisions: Option A/B/C founder identity merge, OF showcase ship date, @kinkyfreefux sub count confirmation, acreatorslab.com restructure scope, @acreatorslab cadence (13 vs 6-8/day). Strategic posture set: studio/founder model (not SaaS), dual-mode pricing (products direct + services DM-for-quote), no trials, no free rides, no launch discounts. Discount codes deferred 4+ weeks. First-person founder voice recommended cross-platform IF Option A confirmed. Backend/legal entity separation from Kinky Bertrand persona reaffirmed. All captions stripped of LAB50 references and external URL CTAs (replaced with `· ↑ bio` text-only) following user-driven cost-discipline + algo-discipline decisions. Caption library expansion specifically excludes Atagger/AViewer slot allocation in the 13-slot schedule (focused on Acaption/PerfectStudio/AutoX/AutoOF/Telegram/CreatorPromotion) — Atagger/AViewer remain in bio + portfolio but not in daily caption rotation.
