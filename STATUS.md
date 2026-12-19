# FairDraw — status

Last updated 2026-11-01.

A provably-fair winner picker. Static page, zero dependencies, works offline
from `file://`. Commit–reveal: publish `SHA-256(serverSeed)` plus a Draw ID
pinning the roster before the draw; reveal the seed after; anyone replays it.

## Run it

```bash
node test.js
```

```bash
node verify.js beacon-receipt.json
```

Open `index.html` directly, or serve the folder. **121/121 tests pass** (`npm test` runs tests, selftest and both sample receipts).

## Files

| File | What it is |
|---|---|
| `engine.js` | single source of truth — SHA-256, HMAC, the byte stream, all three games. Pure, synchronous, no dependencies, no network |
| `index.html` | the app: setup, three animated draws, verifier |
| `easy.js` / `wizard.js` / `wizard.css` | default 3-step easy setup (pure helpers / UI driver over the classic controls / mobile-first styles) |
| `verify.js` | independent CLI verifier (`node verify.js receipt.json`) |
| `test.js` | 121 tests including chi-square uniformity and NIST vectors |
| `PROTOCOL.md` | byte-level spec for reimplementing the verifier elsewhere |
| `README.md` | operator guide |
| `research/` | four research passes + `00-SYNTHESIS.md` (the build plan) |

## Done

**Core.** Commit–reveal with a Draw ID pinning roster, mode, winner count,
alternates, the one-prize-per-person rule, the draw budget and the entropy
source. Three animated draws (wheel, royal rumble, RPG hit points) plus a
ticket odometer for large fields.

**Entry modes.** Names; numeric ranges (committed as `range:1-10000`, not the
expansion); tickets (`Ada, 5`), committed one record per person. CSV import
with a review line.

**Ranking.** Winners plus ranked alternates. Adding alternates provably cannot
change who won — the K-winner result is a stable prefix of any deeper draw.

**Beacon entropy.** The client seed can be a future drand round, pinned into
the Draw ID ~90s before that round exists. Verified live end to end against
four independent mirrors; a forged seed fails with exit 1.

**Exports.** Receipt (.json), results (.csv), roster (.csv).

## Not done

- **Merkle roots** for very large *named* rosters. Compact ticket and range
  specs absorbed most of the pressure (50,000 tickets = 36 KB), so this only
  matters for a large roster of distinct names with privacy needs.
- **Permanent shareable result page** — mostly a hosting decision.
- Integer weights were deliberately **dropped**: tickets deliver proportional
  odds with no weighting code, no float hazard, and a cleaner legal position.

## Known limits, stated honestly

- A beacon check compares against what drand *serves*. It is not a BLS
  signature verification — that needs pairing crypto and would cost the engine
  its zero-dependency property. It defeats an invented seed or a swapped
  round; it does not defeat someone controlling every mirror queried.
- Without the beacon, the draw budget makes a suppressed draw *conspicuous*,
  not impossible. Nothing forces publication.
- The commitment proves the number was not steered. It does not prove the
  roster was complete or that entrants are distinct real people.

## Legal, before shipping anything with paid entry

Extra entries must be **earned, never sold**. Prize + chance + consideration is
a lottery, illegal for a for-profit in most US states. Under $5,000 total prize
value avoids NY/FL/RI registration; Maine exempts raffles under $2,500.
Keeping FairDraw separate from CyberDice matters — CA AB 831 and Maine LD 2007
extend liability to platform providers for casino-style sweepstakes.
See `research/02-legal-compliance.md`. General information, not legal advice.

## Development note

`engine.js` is loaded as `engine.js?v=2`. Browsers cache subresources
aggressively; a stale copy once made a test pass against code no longer on
disk. The dev server sends no-cache headers for this reason.


## 2026-12-18 — launch blockers (branch `fix/launch-blockers`)

- In-page verifier (JSON and fields), OBS replay and winner badge now check the client seed against the drand round, using the same `engine.judgeBeacon` as `verify.js`. A draw only reads VERIFIED once drand mirrors confirm the seed; if none answers it says the seed was not checked. Mirror requests time out after 8 s.
- Ticket lines: the `x` form needs a space before it ("Ada x 5"), so names like "alex2024" or "Rex 3" stay whole names. Same rule in easy.js, the classic ticket box and `paramsFromFields`.
- `verify.js` report now recomputes the Draw ID with the seed source, so drand receipts show the right ID.
- Opening the verifier or raw fields from the wizard no longer makes classic mode stick; only "Classic / advanced mode" is remembered.
- Version 1.2.2 (service worker cache), `engine.js?v=4`. Tests: +7 (134 total).
- Known gaps: not run in a real browser; the live drand check was only exercised with mocked mirrors (drand unreachable from the dev box).


## 2026-11-01 — fix-first polish

- drand beacon is now the default seed source; typed seeds show a "announce publicly first" warning and are locked after the first run (change requires *Start over*).
- Manual verifier form now builds params via `engine.paramsFromFields` (same path as receipts): roster type, one-prize-per-person and seed source/drand round are inputs, so honest ticket/one-prize and drand draws verify.
- Copy button falls back to a visible, pre-selected text box with "Copy failed — select and copy manually".
- GitHub Pages ready (`.nojekyll`, relative paths, README "Verify online"); MIT LICENSE; `package.json` test script.


## 2026-11-01 — fun pack (branch `feature/fun-pack`)

- New visual modes over the wheel engine: Horse Race, Battle Royale, Plinko, Slot Machine, Claw Machine, Bracket. Protocol unchanged; `visual.js` derives elimination order / commentary / bracket from a domain-separated stream (PROTOCOL.md "Presentation layer"); `verify.js --show`.
- Suspense (countdown, final two, slow-mo near miss), Web Audio SFX + mute, confetti, optional speech hype.
- Themes (Retro Arcade, Casino, Winter Cabin, RuralDegen) via picker / localStorage / `?theme=`.
- Twitch anonymous read-only `!enter` roster join with lock.
- Winner card PNG; footer with free-entry note, share/copy/QR, PWA install (manifest, icons, `sw.js`), OBS `?obs=1` transparent mode with verified receipt replay.
- Tests: +6 show tests (115 total). Headless Chrome smoke: all 9 modes × 7 and 40 entrants from file://, no console errors.
- Known gaps: Twitch join not tested against live chat; service worker/install not tested on the deployed site; sounds/speech not listened to; mobile layout only lightly checked.

## 2026-11-01 — easy setup (branch `feature/easy-setup`)

- Default flow is now a 3-screen wizard: Add names → Pick a game → Start. Classic UI is one tap away ("Classic / advanced mode", `?classic=1`, remembered).
- Start does lock → commit → drand round about 45 s ahead → "Post this in chat" + Copy → countdown → fetch (3 tries) → run + animation → auto-reveal → re-verify → winner screen (confetti, card, Draw again, Show proof).
- If drand fails it shows a Retry plus the typed-seed option; it never switches source silently.
- Advanced (collapsed): typed seed, nonce, draws, alternates, one-per-person, links to raw fields and the verifier.
- Protocol unchanged. The wizard sets the same classic inputs and presses Lock / Run / Reveal. The only engine-adjacent change is `S.drandLead` (seconds ahead for the pinned round; classic still uses 90, wizard 45).
- Remembers roster/range/Twitch channel/game/winners (`fd.wiz`) and theme (`fd.theme`).
- Tests: +6 easy.js tests (121 total). Headless Chrome e2e at 375×667 and 1366×900 for wheel and horse race (plus plinko with drand failure → retry), using real drand and a mocked drand. Every receipt verified in-page; real-drand receipts verify with `node verify.js`, including the beacon check. Mocked ones fail the beacon check as expected and pass with `--no-beacon`. No console errors apart from the deliberately aborted drand requests.
- Known gaps: not tried on a real phone; Twitch toggle not tested against live chat; the clipboard Copy needs a secure context (falls back to select/execCommand); typed-seed path through the wizard not covered end-to-end in headless.
