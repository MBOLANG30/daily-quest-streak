# M1 Ammo Review — Verdict (Groq gpt-oss-120b, 28 Nov 2026)

Raw reply: `m1-review-groq.md` (also `m1-review-groq.json`).
Groq verdict: **APPROVE-WITH-FIXES**.

## Accepted + fixed (2)

1. **High — milestone flags not reset on streak break.** Real bug, verified
   against `CheckIn`: the gap branch reset `count = 1` but left
   `claimed7`/`claimed30` true, so a rebuilt streak could never earn the
   bonuses again. Fixed: gap branch now resets both flags. New test
   `TestStreakResetClearsMilestoneFlags` covers the full cycle (break →
   rebuild to day 7 → bonus paid again).
2. **Low — `totalMinted` bookkeeping.** Hardened: the increment moved into
   `mustMint` (single accounting point), removed from `CheckIn` /
   `HodlerQuest`. New test `TestHodlerQuestTotalMinted` pins
   `TotalMinted() == TotalSupply()` after setup mint + claim.

## Rejected with evidence (4)

3. **Medium — use `cur.Origin()` for the admin check.** REJECTED: no such
   API exists for realm code. Grepped `gnovm/pkg/gnolang/realm.go` and
   `uverse.go`: `Origin` exists only internally (origin realm of the tx);
   no `Origin()` method is exposed to realms. The canonical pattern in
   every Gno example (foo20, atomicswap, boards) is
   `cur.Previous().Address()`. Kept as-is; admin must call `SetQuest`
   directly (documented behavior, not a flaw).
   **Correction after deeper check (28 Nov):** an origin-caller API DOES
   exist, but as `unsafe.OriginCaller()` from stdlib
   `chain/runtime/unsafe` (used by gnorkle) — NOT `cur.Origin()` as Groq
   wrote. Even so, switching to it would be WRONG for an admin gate:
   `OriginCaller()` lets any contract the admin happens to call exercise
   admin rights (confused deputy), while `Previous()` requires the admin
   to call directly. `Previous()` is the safer check. Rejection stands,
   now with the correct reasoning.
4. **Medium — `Render` panics on malformed address.** REJECTED, verified
   live: `Render("balance/!!!")` returns `"0\n"` and `Render("balance/")`
   returns `"0\n"` — `address()` conversion of an arbitrary string does
   NOT panic. Render is also a read-only view, not a tx, so it cannot
   DoS the chain. Matches foo20's canonical pattern exactly. Added
   `TestRenderMalformedPaths` pinning this behavior.
5. **Low — `time.Now()` nondeterministic.** REJECTED: in Gno,
   `time.Now()` inside a realm returns the block timestamp (deterministic
   per block), and it is fixed within a single tx — no mid-tx flip.
   Same pattern used by atomicswap/boards. `cur.BlockTime()` as suggested
   does not exist as a realm API.
6. **Low — Render "404" style.** REJECTED: `"404\n"` is exactly what
   foo20 returns. Kept for consistency with the canonical pattern.

## Test gaps closed

- Streak reset clears flags (finding 1) ✓
- Streak > 30 days: day 31 pays no bonus, count continues ✓
  (`TestStreakBeyondThirty`)
- Render malformed address / unknown path ✓ (`TestRenderMalformedPaths`)
- HodlerQuest increments `totalMinted` ✓ (`TestHodlerQuestTotalMinted`)
- Not added: "SetQuest via forwarding contract" (depends on the rejected
  Origin() idea) and "midnight day-boundary flip" (time is block-fixed,
  not flippable mid-tx).

## Result

17/17 tests pass, `gno fmt` + `gno lint` clean. M1 complete.
