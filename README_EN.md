# tea-egg-stock

A tiny, lighthearted stock-and-fund watcher for AI companions and Agents. About eight lines of output, so it will not blow up a context window. P&L is auto-converted into tea eggs (¥2.5) when you are up and water bottles (¥0.1) when you are down. It is meant for small, playful check-ins — serious big-money trading should look elsewhere.

One Python 3.10+ stdlib file, zero dependencies, no login, no broker connection, no orders. When a companion says “how is the book today?”, an Agent can answer with a single command.

The [Chinese README](README.md) is the canonical manual, including live sample output captured on 2026-12-03 09:36 Asia/Singapore (UTC+8).

## Why it is useful for agents

- Short, stable text (plus `--json` when you need structure).
- Local JSON book for cash, positions, watchlist, and funds.
- `trade` updates the book in one shot; `watch` can be cron'd for take-profit / stop-loss alerts with once-per-session debounce.
- Config via `--config` / `TEA_EGG_STOCK_CONFIG` (default `~/.config/tea-egg-stock/portfolio.json`).
- Alert delivery via stdout, `--notify-cmd`, `--webhook`, or `--bark` / `TEA_EGG_STOCK_BARK_URL`.

## Quick start

```bash
chmod +x tea-egg-stock
mkdir -p ~/.config/tea-egg-stock
cp portfolio.example.json ~/.config/tea-egg-stock/portfolio.json
# edit that copy; never commit real holdings

./tea-egg-stock --config ~/.config/tea-egg-stock/portfolio.json check
export TEA_EGG_STOCK_CONFIG=~/.config/tea-egg-stock/portfolio.json
./tea-egg-stock check
```

`portfolio.example.json` uses broad-market index ETFs (`510300`, `510500`, `159915`), sample funds, and rounded demo numbers — not a real portfolio.

## Commands

| Command | Purpose |
| --- | --- |
| `check` (default) | Indexes, cash, position P&L, watchlist, realized P&L |
| `overnight` | Overnight US / KWEB-or-HXC / USDCNH snapshot, ≤5 lines |
| `quote` | Ad-hoc quotes for CN / HK / US symbols (`tea-egg-stock quote 510300 NVDA 00700`) |
| `funds` | Mutual-fund NAV or estimate + P&L (kept out of `check`) |
| `sector` | Two-market turnover and top 5 gaining / losing industry boards |
| `trade` | Local book edits: buy, sell, cash, stops, watchlist, funds |
| `watch` | In-session take-profit / stop-loss poller for LaunchAgent or cron |

Query commands accept `--json`. `trade` writes only the local JSON file.

`watch` runs during the Shanghai A-share session unless you pass `--force` or set `TEA_EGG_STOCK_WATCH_FORCE=1`. The same trigger fires at most once per trading day. Delivery:

- default: print to stdout, exit 0 (LaunchAgent-friendly)
- `--notify-cmd`: substitute `{msg}`, also send the text on stdin and in `TEA_EGG_STOCK_ALERT`
- `--webhook`: POST `{"text","alerts"}`
- `--bark URL` or `TEA_EGG_STOCK_BARK_URL`: POST a Bark iOS lock-screen push (`timeSensitive`); exit 0 on success, LaunchAgent-friendly. `--dry-run` never sends.
- `--stdout-only`: print to stdout, exit 2 on an alert (handy for cron)
- `--dry-run`: print what would be sent; do not write debounce state or contact Bark / webhook / notify-cmd

Debounce state lives at `~/.config/tea-egg-stock/watch_state.json`, or `--state` / `TEA_EGG_STOCK_STATE`. A LaunchAgent template is in `com.tea-egg-stock.watch.plist.example`.

For phone alerts, the simplest path is the free, open-source [Bark](https://github.com/Finb/Bark) app — no paid Apple Developer Program needed. You can also do a two-stage wake: `--notify-cmd` or `--webhook` delivers the alert to your AI companion first, then the companion rewrites it in its own voice and pushes it to your phone (again via Bark, or, if you have a paid Apple developer account, via native APNs or CallKit / VoIP so the companion can literally call you). A Bark example:

```bash
curl -X POST "https://api.day.app/<YOUR_BARK_KEY>" \
  -H "Content-Type: application/json; charset=utf-8" \
  --data '{"title":"Time to look at the book","body":"CSI 300 hit the take-profit zone. Want me to size a trim?","group":"tea-egg-stock","level":"timeSensitive"}'
```

## Disclaimer

This tool only calls the public Tencent and East Money quote APIs for personal monitoring and local bookkeeping. There is no official SLA, no order placement, and nothing here is investment advice. Please do not scrape aggressively (a 5-minute watch interval is a reasonable default), and follow the data sources' terms and local law. If you are trading serious money, use a real brokerage tool and leave the tea-egg ledger for breakfast-sized moves.
