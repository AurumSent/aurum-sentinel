# Aurum Sentinel

**Aurum Sentinel** is an MT5 AI Expert Advisor, built in the open over a 6-month program (Dec 2026 – Jun 2027). Demo-first, free-only, evidence-led: every change is tested offline before it touches the live desk, and losing ideas are killed in public.

## Live track record

📈 **[AurumSent.github.io/aurum-sentinel](https://AurumSent.github.io/aurum-sentinel/)** — the paper trading desk, updated every 4 hours.

This is a Python paper simulation on end-of-hour market prices, not a broker account. No real funds are traded.

## Status — 9 Dec 2026

- Paper desk (Run 2): $10,000 re-base, 7 Dec 2026 – 5 Jun 2027.
- Balance $9,905.76, equity $10,021.58. 3 closed trades, 0 wins / 3 losses.
- No certified strategy yet. The desk runs on benchmark entries while new candidates are tested offline and killed when they fail.
- Cost model: no commission, 1bp slippage per fill, one fixed spread on non-stop exits.

## What lives here

- `index.html` + `data.json` — the live track record page and its data. The page loads `data.json` on every visit, so the link never goes stale.
- More to come as the program lands: EA source, docs, and validation work.

## Honest limits

- Paper results are not MT5 or broker results. Nothing here is financial advice.
- Past paper performance does not predict future performance.
- This record is not connected to Myfxbook or any broker.
