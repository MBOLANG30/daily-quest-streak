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
  dailyquest_test.gno  13 unit tests (happy path, failure, boundary)
  gnomod.toml          module gno.land/r/g1wfz.../dailyquest, gno 0.9
```

## Development

Requires `gno` v1.8.0 (`GNOROOT` pointing at the v1.8.0 source checkout).

```sh
cd dailyquest
gno fmt ./...
gno lint ./...
gno test ./...
```

All 13 tests pass (check-in, double check-in abort, streak continue/reset,
7-day and 30-day bonuses, milestone-once-only, Hodler quest, admin-only
SetQuest + validation, Render paths, leaderboard ordering, quest of day).

## Status

- M0 setup: repo + realm skeleton + dev key + toolchain — done.
- M1 realm core: done, 13/13 tests pass, `gno fmt/lint` clean.
- M2 testnet deploy: **blocked — faucet needs a browser + reCAPTCHA**
  (faucet.gno.land is a JS SPA with Google reCAPTCHA; no API path found).
  Dev address `g1wfzjrfyvysgj6y76lrh2c8zu6xj5df9s4gyuvr` currently holds 0
  ugnot. Deploy needs testnet GNOT for gas + storage deposit.

## License

MIT
