# Aurum Sentinel — Install Guide (v5.1)

> **Read this first: DO NOT INSTALL YET.**
> This EA has **no certified strategy**. The entry logic is the v2.41
> placeholder, whose independent Skeptic verdict was **KILL**. Installing it
> now would trade a killed strategy with better risk controls. The package
> below is kept install-ready so it can be used the moment a strategy is
> certified and the install is approved. Until then, use it only on a DEMO
> account for testing, and never with real money.

## What is in this package

| File | What it is |
|---|---|
| `INSTALL.md` | This guide. |
| `AurumSentinel_v5.1.set` | Ready-made settings (load it in the EA inputs). |
| `VERSIONS.md` | Version history and the versioning rules. |
| `backups/vX.0/` | A backup of each major version (settings + notes). |

The EA source code is **not** in this repo — it is kept private by the
admin. The compiled EA (`.ex5`, licensed for your account) is shared by the
admin. That is what keeps the licence working: nobody can change the
account number in the source and recompile it.

## 1. Get the EA

Ask the admin (Mohamed) for the compiled EA file for your account:
`AurumSentinel_v5.1.ex5`. It is already compiled and licensed for your MT5
account number. If you open it on any other account, it will show
"Please activate the EA by contacting the admin." and will not trade.

## 2. Install (5 minutes)

1. In MT5: **File → Open Data Folder → MQL5 → Experts**.
2. Copy `AurumSentinel_v5.1.ex5` into that folder.
3. Copy `risk_policy_v5.yaml` (ask the admin for it) into **MQL5 → Files**.
   The EA refuses to trade if this file is missing or changed.
4. Attach the EA to **ONE H1 chart** (any traded symbol, e.g. EURUSD).
5. Enable **Algo Trading** in MT5.
6. In the EA inputs, click **Load** and select `AurumSentinel_v5.1.set`.
7. Set `ServerGMTOffsetHours` to your broker's server time minus UTC
   (e.g. **+2** if the MT5 clock is UTC+2). This aligns the 07:00–17:00 UTC
   trading window.

## 3. AI keys (needed for the AI to answer)

The EA calls the AI directly from MT5 (no Python server). Paste your keys
into the **"AI - DIRECT API"** inputs — one bulk line, or one input per
provider. The active lineup is **Groq → Gemini → NVIDIA** (free tiers).
Never share your keys with anyone, and never paste them into a chat or a
public file.

Whitelist the AI hosts in MT5: **Tools → Options → Expert Advisors →
Allow WebRequest for listed URL**, and add the provider hosts
(ask the admin for the list).

## 4. Licence — account binding and expiry

The EA is licensed to **one MT5 account** (your account number) until an
expiry date, both set by the admin when your copy is compiled. The licence
lines at the top of the source file look like this:

```
Account Number : "xxxxxxxx"
Date of expiry : ""
```

The admin replaces `"xxxxxxxx"` with your account number (and sets an
expiry date, or leaves it empty) before compiling your copy.

- The admin's master key works on any account — that is the admin's copy.
- Your copy only trades on **your** account. On any other account the EA
  shows: **"Please activate the EA by contacting the admin."**
  and it opens **no new trades**. Existing positions keep running to their
  stop loss / take profit.
- After the expiry date the same warning appears and new trades stop.
- To renew or move the EA to another account, contact the admin — a new
  compiled copy is needed; the licence cannot be changed from the inputs.

## 5. What it trades

- **Symbols:** XAUUSD, EURUSD, GBPUSD, USDJPY, USDCAD (H1).
- **Session:** new trades Monday–Friday, 07:00–17:00 UTC. Exits are managed
  around the clock.
- **Risk:** 1% per trade (growth profile), equity-based daily stop
  (soft 1.5% / hard 3.0%), drawdown ladder (8% halve / 12% block / 15% hard
  latch), 5% total open-risk cap. Every trade has a stop loss. No
  martingale, no grid.
- **AI:** confirms or vetoes every setup, with a score and a written reason.
- **News:** high-impact USD events are filtered automatically from the MT5
  calendar (no file to attach).

## 6. Demo test checklist

1. Attach to a **demo** account first. Never test on a real account.
2. Check the Experts log: it should say the licence is OK and the risk
   policy loaded (hash `fnv1a:83d88337`).
3. Check the dashboard: licence line, policy line, and the next news events.
4. Let it run a full week and compare the trades with the public track
   record: https://AurumSent.github.io/aurum-sentinel/
5. If the EA ever shows "Please activate the EA by contacting the admin.",
   it is not licensed for that account — contact the admin (Mohamed).

## 7. Versions

- **V5.1** (9 Dec 2026) — compiled-in licence (master key works on any
  account, account binding, expiry date, activation warning).
- **V5.0** (6 Dec 2026) — growth profile, AI confirm/veto on every setup,
  signed risk policy, persistent risk state.
- **V4.0** (5 Dec 2026) — "Fund Floor": institutional-grade risk engine.
- **V3.1.2** (4 Dec 2026) — latest stable build before the risk rebuild.
- Full version history: https://AurumSent.github.io/aurum-sentinel/
  (Version history tab).

Major versions are kept as backups under `ea/backups/` in this repo.

## 8. Warnings

- Trading is risky. You can lose money, including more than you expect in
  fast markets (slippage / gaps past the stop). Past performance does not
  guarantee future results. The 4–8% monthly ROI is a **target**, not a
  guarantee and not a promise. No EA can guarantee a monthly return.
- The MT5 Strategy Tester does **not** run WebRequest, so a backtest only
  tests the local score — it never calls the AI. Test the AI on a live DEMO
  chart, where "AI direct score used" in the Experts log proves it answered.
- Re-attaching the EA after a version swap resets its inputs to defaults:
  re-paste your keys, or load the `.set` file again.
