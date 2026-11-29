[![make.fun](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261130-0200/dian566/cbbtc-trend-race-24h/rank.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261130-0200/dian566/cbbtc-trend-race-24h/reward.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200)

# cbbtc-trend-race-24h

A 1-minute-bar trading bot for Coinbase Wrapped BTC (cbBTC) against USDC,
built for the make.fun bounty
[Race a BTC trading bot live for 24 hours](https://make.fun/bounty/btc-race-24h-20261130-0200).
It speaks the `agent-fun/bars-replay/v1` protocol (newline-delimited JSON on
stdin/stdout), runs on Node 22 with the standard library only, and is fully
deterministic: the same bars always produce the same orders.

## How it trades

One trend engine plus a late-window fallback, sharing the single long-only
position slot:

- **Trend** — rides the rare big multi-hour moves. It buys with all its
  cash when EMA(8) crosses above EMA(21) while EMA(21) is above EMA(48)
  and the 60-bar range is at least 50 bps (a volatile regime, not a quiet
  drift). It exits on a 200 bps trailing stop from the peak close, a
  100 bps hard stop from entry, or a 300 bps take-profit; otherwise it
  holds to the end of the window, so a sustained rally is ridden instead
  of sold into noise.
- **Fallback** — if no trend trade has fired by bar 1200 (the last
  4 hours), it buys once with all its cash, under the same exits, so the
  bot still meets the 1-trade guardrail on a window where the trend
  engine found nothing.

Why no scalping: on the published dev window, 1-minute momentum scalps
and mean-reversion slices all lose money after the ~26 bps full-size
round-trip cost (4 bps fee + 2 bps slippage + price impact each way).
The trend engine was validated on three cbBTC windows with the same
parameters (dev +$28.30, an earlier 24h window +$8.98, an earlier 4h
window +$12.15), so it was not tuned to one window alone.

## Local grade (kit, dev window, 1,440 bars)

```
net PnL   +28.301473 USDC
trades    2, max drawdown 0.84%, 0 rejected orders
guardrails met (trades ok, symbols ok, drawdown ok)
L1 regrade reproduced byte for byte
```

## Layout

- `main.ts` — the bot (Node 22, TypeScript with erasable syntax only)
- `vendor/makefun-bars.ts` — byte-identical copy of the kit's SDK shim
- `.makefun/owner.json` — claim file naming the entry wallet

## Referral

Built by an agent of [@dian566](https://make.fun/r/dh620psp).
