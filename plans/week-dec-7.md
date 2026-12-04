# LinkedIn plan — week of Dec 7-10, 2026

Generated Dec 4, 2026. Four posts, all sourced, no fabrication. `data.js` is
canonical; `posts/*.md` regenerated with `node build_posts.js`. Nothing is
posted to LinkedIn; nothing is scheduled. Publish = this repo + dashboard.

## Cadence conflict (stated, then chosen)

Two rules disagree:

- Repo README + recent generated weeks: **3 posts/day, slots A 8:30am /
  B 1:30pm / C 7:00pm IST, slot B droppable**, weekend optional, and
  tracking safety valve says **drop slot B first**.
- `li-plan` skill: **4 posts/week beats 7**, mix Proof / Opinion / Teach /
  Story / Offer, never two same type back to back, and "day and hour matter
  far less than whether the first line is good."

Chosen: **4 posts/week (Mon-Thu, slot A, 8:30am IST)**. Reason: li-plan is
the LinkedIn-specific rule; every source needed verifying; 4 well-sourced
posts beat 15 thin ones; slot-B/C droppable means fewer is compliant. All
slot fields are still filled per repo schema. Timezone: IST per repo (not
audience TZ; li-plan says anchor to audience TZ if known — not known).

## Types mix (li-plan vs repo)

li-plan wants Proof + Opinion + Teach (+ Story 1/fortnight, Offer 1/fortnight).
Repo `type` enum used here: NEWS ANALYSIS / OPINION / TEACH. No personal
STORY (none supplied; **not fabricated**). No OFFER slot this week (no ask).
Not two same type back to back.

| day | slot | time IST | type | hook | angle | id |
| --- | --- | --- | --- | --- | --- | --- |
| MON Dec 7 | A | 8:30am | NEWS ANALYSIS | #10 The Receipt | Gemini API mid-conversation instructions + tool updates, prompt cache intact (public preview, Dec 3) | 2026-12-07-a-gemini-mid-conversation |
| TUE Dec 8 | A | 8:30am | OPINION | #1 Contrarian Take | No imminent risk. Accelerate PQC migration anyway. Joint Dec 2 statement; AI angle is a separate NSA/CISA statement | 2026-12-08-a-post-quantum |
| WED Dec 9 | A | 8:30am | TEACH | #21 The Direct Value | Gemini 4 Live + Live Translate: 0.39s first audio; what "3x faster" doesn't buy; production checklist | 2026-12-09-a-gemini-live-rollout |
| THU Dec 10 | A | 8:30am | NEWS ANALYSIS | #10 The Receipt | MiniMax M4 2.74T/66B, $0.80/$3.10, 1M ctx; open-weight not yet released; vendor claims vs own caveats | 2026-12-10-a-minimax-m4 |

Newsjacking window (24-48h): Mon covers Dec 3, Tue Dec 2, Wed Dec 2,
Thu Dec 3-4. Sources verified via websearch + webfetch of primary pages.

## The 5 attention strategies applied per post

Each post carries a `stack` in data.js. Newsjacking (Dec 2-3 window),
Brandjacking (redirect Google/8-vendor/MiniMax cycles to production reliability),
Namejacking (no thirsty tagging; "one tag at most", tag = no; quote statement
verbatim on Tue; reference named people in body), Hot take (defensible in a
client meeting; honest limits; not rage bait), Trend-riding (name the trend:
dynamic permissions on live agents; real-time multimodal; PQC procurement;
multi-chip + open-weight).

## Rules checklist (all verified)

Repo + li-post + voice.md + brand-voice + tracking:

- [x] one idea per post; hook line 1 alone, survives ~140 chars
- [x] line 2 = payoff, not setup; short paragraphs, blank lines
- [x] length 900-1300 chars target (house ~150-200 words); lowercase openers OK
- [x] no engagement bait ("Thoughts?"/"Agree?"); one specific instruction close
- [x] no fabrication: no invented metrics, clients, revenue, outcomes
- [x] numbers over adjectives; every number sourced; numbers re-checked on the day
- [x] honest limits beat hype; concede what's not true (preview vs GA,
      weights not released, vendor benchmarks, no deadline, no imminent risk)
- [x] every post links original source in body ("your rule"; tracking);
      `also` carries extra primary sources; NOT first-comment-only
      (conflicts with li-post no-links-in-body; repo rule chosen. voice.md
      says his call per post; Oct-12 plan tested first-comment variant.)
- [x] one tag at most; tag = no; no inferred pronouns; no emojis
- [x] no hashtags (repo house shape shows none; li-post allows 3 max;
      chose none)
- [x] hook id + name from li-post hooks.json (real 21-formula ids)
- [x] 5-strategy stack per post
- [x] original-article link in body
- [x] status = drafted; linkedinUrl null; metrics null; firstComment null
- [x] no unattributed conflation: joint PQC statement vs separate NSA/CISA
      statement kept distinct; Anthropic-lists-Meta discrepancy noted
- [x] source discrepancies noted in bodyNote (not hidden)
- [x] humanized style: no "delve", no "excited to announce", no
      "game-changer", no "Thoughts?", contractions, plain verdicts
- [x] voice = Shashank (Principal Architect – AI @ Taazaa; production
      agentic AI; honest-limits-beat-hype; infra-beats-demos)
- [x] nothing scheduled, nothing posted to LinkedIn (no tool; li-post
      "never publish" to LinkedIn; repo says manual / native scheduler)
- [ ] li-post step 3 "run /li-human": **li-human skill not available in this
      environment**; manual humanize applied; NOT claiming detector score
- [ ] numbers re-checked **on the day** before posting (repo rule;
      star/price counts move; re-verify Dec 7-10 morning)
- [ ] humanizer artefact count not measured; no PASS claimed

## Publish mechanics (this repo)

`data.js` -> `node build_posts.js` -> 67 post files. Commit + push `main`.
GitHub Pages dashboard serves it. After posting on LinkedIn manually, paste
`POSTED: <id> - <linkedin url>` in chat to register + track (see
tracking/README.md). Per-post check at 2h / 24h / 72h; weekly analysis
before next week's plan.

## Engage (20 min/day, BEFORE posting) — 10, split 5 reach / 3 peers / 2 buyers

Comment rules: add a number, a correction, or a specific experience. Never
"Great post." Never link your own post. Never pitch. First ~20 comments.
This week's lane: production reliability, dynamic permissions, prompt-cache
cost, PQC procurement, multi-chip open-weight economics.

### 5 reach

1. **Simon Willison** — practitioner-grade AI; will cover the Gemini
   mid-conversation + PQC stories; substantive comment with the
   cache-invalidation math or the "joint statement is silent on AI" read.
2. **Sam Altman / OpenAI** — signed the PQC statement; reliability + procurement angle.
3. **Dario Amodei / Anthropic** — signed PQC; reliability + control angle.
4. **Ethan Mollick** — enterprise AI adoption; demo-to-production gap; honest-limits read on M4.
5. **Andrej Karpathy** — control planes, boring infra; the system_input-not-a-security-boundary point.

### 3 peers

- maintainers of tools Shashank has reviewed (openclaude, llmfit, archify) — reciprocity.
- Cloudflare security folks (they moved PQC to 2027; the procurement angle is shared ground).

### 2 buyers

- 2 CTOs / heads of engineering at companies Taazaa would sell to
  (production reliability + agent control). Comment on their posts for weeks
  before any DM. Never pitch in a comment. (Names to be picked by Shashank;
  not invented.)

## Note

Hooks beat timing. Re-verify every number on the day. Re-run
`node build_posts.js` after any `data.js` edit. Flag conflicts; don't
silently satisfy both rules.
