# Daily Quest Streak

On-chain daily quests with streaks, GRC20 rewards and a leaderboard — a
Gno.land realm built for the **Gnome Tavern Hackathon** (DoraHacks).

- **Prize target:** Builder Award ($500 in GNOT)
- **Realm:** `gno.land/r/g1wfzjrfyvysgj6y76lrh2c8zu6xj5df9s4gyuvr/dailyquest`
- **Network:** Gno.land testnet (Onyx)
- **Deadline:** 18 Dec 2026

## How it works

- **Check in daily** — `CheckIn()` mints **10 QALE** ("Quest Ale", a GRC20
  token) and extends your streak. One check-in per address per day.
- **Streak bonuses** — 7-day streak pays **+50 QALE**, 30-day streak pays
  **+200 QALE** (each once per streak run).
- **Hodler quest** — hold at least 100 QALE and claim **+25 QALE** once a
  day via `HodlerQuest()`.
- **Rotating quests** — one quest text per day; the admin can update texts
  with `SetQuest()`.
- **Leaderboard** — the realm's `Render()` shows the top-5 streaks, plus
  totals; `/balance/<addr>` and `/streak/<addr>` paths show one address.

## Layout

```
dailyquest/
  dailyquest.gno       realm (quests, streaks, GRC20 token, Render)
  dailyquest_test.gno  17 unit tests (happy path, failure, boundary)
  gnomod.toml          module gno.land/r/g1wfz.../dailyquest, gno 0.9
frontend/
  index.html           static page (GnoConnect + qrender reads + tx links)
```

## Development

Requires `gno` v1.8.0 (`GNOROOT` pointing at the v1.8.0 source checkout).

```sh
cd dailyquest
gno fmt ./...
gno lint ./...
gno test ./...
```

All 17 tests pass (check-in, double check-in abort, streak continue/reset,
7-day and 30-day bonuses, milestone-once-only, milestone re-arm after a
gap, day-31 no-bonus, Hodler quest, admin-only SetQuest + validation,
Render paths incl. malformed input, leaderboard ordering, quest of day,
totalMinted accounting).

## Status

- M0 setup: repo + realm skeleton + dev key + toolchain — done.
- M1 realm core: done. **17/17 tests pass**, `gno fmt/lint` clean, Groq
  ammo review APPROVE-WITH-FIXES — 2 valid findings fixed (milestone
  flags reset on streak break; `totalMinted` accounted in `mustMint`),
  4 rejected with evidence (see `m1-review-groq.md` + verification
  notes). Realm renders live on local `gnodev` (verified).
- M2 testnet deploy: **blocked — faucet needs a browser + reCAPTCHA**
  (faucet.gno.land is a JS SPA with Google reCAPTCHA/hCaptcha + GitHub
  OAuth; no API path found — checked the faucet-hub README + JS bundle).
  Dev address `g1wfzjrfyvysgj6y76lrh2c8zu6xj5df9s4gyuvr` currently holds 0
  ugnot (verified via RPC ABCI query). Deploy needs testnet GNOT for gas
  + storage deposit (~0.7–1.3 GNOT for the realm bytes; faucet drips
  100+ GNOT, so one claim covers it). Deploy command is prepared
  (`gnokey maketx addpkg`, see research file §4 status).
- M3 frontend: skeleton done. Static `frontend/index.html` (GnoConnect
  meta + `vm/qrender` reads + `$help&func=` tx links + CLI fallback).
  Read path verified live against local gnodev; tx-link shape returns
  200 from gnoweb; JS syntax checked. Groq review APPROVE-WITH-FIXES —
  5 fixes applied, 1 rejected with docs evidence (see
  `m3-review-verdict.md`). Full end-to-end check (real wallet + live
  testnet realm) waits on M2 unblocking.

## License

MIT
