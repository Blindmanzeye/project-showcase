# Project Showcase — Shafat Sayed

Backend software engineering projects, written up as case studies where the
source repository is private. No client code, credentials, customer data, or
course assignment code is included here — the point is the engineering
decisions, trade-offs, and verification, which are mine to describe.

- [Leisurely Shopping Store](#leisurely-shopping-store) — Django e-commerce
  store for a real client (private client project, pre-launch)
- [Chess Engine](#chess-engine) — C++ group project, team lead (private team repo)
- Public code: [Card Predictor](https://github.com/Blindmanzeye/card-predictor)
  · [YouTube Tracker](https://github.com/Blindmanzeye/youtubeTracker)
  · [GitHub profile](https://github.com/Blindmanzeye)

---

## Leisurely Shopping Store

**Django e-commerce store built for a real client · Python, Django,
Stripe Checkout & Webhooks, django-allauth, Cloudflare Turnstile**

Status: pre-launch, in hardening. The repository is private because it is a
client's store; product media is placeholder until deployment, managed through
the Django admin so real images can be added without code changes.

### What it does

A complete storefront: product catalogue with sale pricing and admin-managed
images, cart, guest and signed-in checkout, Stripe payment, and order
creation. The interesting work is not the CRUD — it is what happens when
payments, stock, and bots interact.

### Decisions I can defend in an interview

**Orders are created only by a verified Stripe webhook.**
Checkout first creates a short-lived checkout attempt, not an order. The order
is created only after Stripe confirms payment through a signature-verified,
idempotent webhook, so duplicate webhook deliveries change nothing and
abandoned or spammed checkouts never become orders. This was the architectural
fix for bot order spam: gate the expensive, state-changing step, not just the
form.

**Stock is reserved, not just checked.**
A separate reserved-stock count, with product rows locked at checkout,
prevents two buyers from paying for the last item. Reservations convert on
payment and release exactly once on expiry or failure. A paid-but-short edge
case — for example, stock lowered in admin after reservation — fails safely
for a manual refund rather than overselling or silently clamping stock to
zero. Sold-out and "only N left" display follow *available* stock
(physical minus reserved), so the UI and the server agree.

**Checkout abuse defences are layered and server-side.**
Rate limits per session, user, and IP; Cloudflare Turnstile verified on the
server and fail-closed; a honeypot field; and a minimum checkout time. No
stock is touched until payment. Enterprise bot tooling and forced-account
checkout were considered and rejected as overkill at this scale — guest
checkout stays.

**Checkout email does not leak account existence.**
Checkout never reveals whether an email is registered. Signed-in users check
out with their verified account email enforced server-side; guests check out
without an account, with a confirm-email field as a typo check only.

**One pricing rule, everywhere.**
Sale price if set, otherwise list price — the same display price on the
product page, in the cart, at checkout, in the amount sent to Stripe, and in
the price recorded on each order item. That sounds trivial until each layer
computes it separately; making it a single rule removed a whole class of
"charged a different price than shown" bugs.

### Verification — stated honestly

Features were verified end-to-end through manual testing against a written
specification, including two-buyer reservation, paid conversion, expiry
release, duplicate-webhook resend, and paid-but-short handling. Some
abuse-path checks (forged country, bad webhook signature, amount mismatch)
are code-reviewed rather than manually tested, and I keep that distinction
explicit. There is no automated test suite yet — building one is part of the
deployment/CI-CD phase, along with shipping the store live. Local testing on
SQLite also cannot prove row-locking under true concurrency; that claim rests
on the locking code itself.

### What I would do next

Deploy with production settings, add automated tests for cart totals, order
creation, and webhook idempotency/signature rejection, then replace
placeholder media at launch.


---

## Chess Engine

**C++ group project, team lead · CSCB07 Software Design, University of
Toronto Scarborough · Submitted December 2026**

Status: finished course project. The repository is private because it is a
team assignment; this write-up describes the design and my role without
publishing assignment code.

Team of three. I led the team and owned game logic, undo, players, and
computer levels 1–3, plus reviewing every pull request to keep `main`
compilable. Teammates owned interface/display and physical board/piece logic.

### What it does

A complete chess program: full move legality including castling, en passant,
and promotion; check, checkmate, and stalemate detection; setup mode for
custom positions; human and computer players; cross-game scoring; and
optional undo.

### Decisions I can defend in an interview

**Board owns pieces; Game owns rules.**
The board is the source of truth for where pieces are. Pieces are stateless
and answer questions given a starting square and the board, which keeps
sliding-piece blocking, pawn captures, and check detection consistent instead
of duplicating position state in two places.

**Check detection is one primitive, reused.**
`attacksSquare` — movement pattern plus blocking, ignoring the target
occupant's colour — underpins square-attacked checks, king-in-check,
castling legality, and capture generation. A capture is then "attacks the
square *and* an opponent piece is there," and pawn attacks correctly differ
from pawn moves.

**Undo is a record stack, not snapshots.**
Every move records what is needed to reverse it — captured piece, castling
rights, en-passant target — on a LIFO stack. Undo is one ply at a time,
unlimited, works against computer players, and is barred after terminal
states such as checkmate or resign. It is off by default and enabled by a
command-line flag, so normal play and automated tests are unaffected.

**Computer players are layered by judgement, not search depth.**
Level 1 plays random legal moves, Level 2 prefers captures and checks, and
Level 3 adds safety-aware move selection. A deeper search level and a GUI
were scoped, then deliberately cut to protect the core rules and submission
deadline — a trade-off I would make again, and can explain.

**Process was part of the design.**
Headers were frozen early, work happened on branches, and pull requests were
reviewed for "does main still compile and behave as intended" before merging.
That caught real bugs, including a check-detection error that only appeared
when the test harness ran, not when the code compiled.

### Verification — stated honestly

The program was smoke-tested end to end: human vs human, human vs computer,
fool's mate, setup flows, resign, undo scenarios including castling,
en passant, and promotion, and final scoring. Manual and harness testing,
not a formal test suite.
