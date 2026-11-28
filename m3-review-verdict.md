# M3 Ammo Review — Verdict (Groq gpt-oss-120b, 28 Nov 2026)

Raw reply: `m3-review-groq.md` (also `m3-review-groq.json`).
Groq verdict: **APPROVE-WITH-FIXES**.

## Rejected with evidence (1)

1. **High — tx-link format `$help&func=` should be `$help?func=`.**
   REJECTED: the official GnoConnect docs
   (docs.gno.land/resources/gnoconnect) show exactly
   `$help&func=Foo`, `/r/path/to/realm$help&func=Foo`. The `&` form is
   correct. Also verified live: the tx link returns HTTP 200 from
   gnoweb and the page contains the CheckIn form. Groq fabricated the
   `?` variant. Kept `$help&func=`.

## Accepted + fixed (5)

2. **Medium — ABCI error detection.** Partly right: the live tm2 response
   shape is `result.response.ResponseBase.Error` (verified via curl —
   bank error came back as `Error: {@type: /std.UnknownRequestError}`),
   not a `Code` field. Fix applied as a combined check:
   `resp.Error || (resp.Code && resp.Code !== 0)`.
3. **Medium — meta tags updated too late for `?env=local`.** Valid in
   principle. Fixed: the env switch moved into an inline `<script>` in
   `<head>`, right after the meta tags, so values are final before any
   wallet content script reads the DOM.
4. **Low — `className = "error"` overwrites `muted`.** Fixed with
   `classList.add("error")`.
5. **Low — `window.open(..., "noopener")`.** Switched to a temporary
   `<a>` with `rel="noopener noreferrer"` + `.click()`.
6. **Low — greedy quest regex.** Anchored to `^Today's quest:\s*(.*)$`m
   (`.` never crossed newlines anyway, but the anchored form is exact).

## Verified live (local gnodev)

- `vm/qrender` home + `balance/<addr>` via curl with base64 `data`
  (plain text `data` is rejected: "illegal base64 data") — matches the
  page's `btoa()` call.
- Frontend serves HTTP 200 (8.8 KB) via a static server.
- Tx link `$help&func=CheckIn` returns 200 from gnoweb with the
  CheckIn form.
- Write path (Adena signing) NOT testable from this VM — needs a
  browser; will be verified after the testnet deploy (M2).

## Result

M3 frontend skeleton complete, review fixes applied. Full end-to-end
check (real wallet + live testnet realm) waits on M2 unblocking.
