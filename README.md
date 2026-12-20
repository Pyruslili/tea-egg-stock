# tea-egg-stock

给 AI 伴侣 / Agent 用的极简茶叶蛋盯盘小账本——8 行极简输出不撑爆上下文，盈亏自动换算成茶叶蛋（¥2.5）和矿泉水瓶（¥0.1），主打一个小打小闹和家机互动图一乐，大资金请绕道。

Python 3 标准库单文件 CLI，零依赖、零登录，不连券商、不下单。想看盘Agent跑一条命令就能看。

[English overview](README_EN.md)

## 这是什么

把持仓、自选、场外基金和现金放进一份本地 JSON 账本，用公开行情接口查岗、记账、盯止盈止损。赚了数茶叶蛋，亏了数矿泉水瓶。

输出短、可加 `--json`，改账也是一行，特别适合塞进 AI 伴侣或 Cursor / Claude Code 这类 Agent 的工具箱。认真做大资金交易的请绕道——这里没有自动下单，也没有投资建议。

## 快速开始

需要 Python 3.10+（用到 `zoneinfo`）。把仓库放到任意目录后：

```bash
chmod +x tea-egg-stock
mkdir -p ~/.config/tea-egg-stock
cp portfolio.example.json ~/.config/tea-egg-stock/portfolio.json
# 按你的真实持仓改这份 JSON。不要把真实账本提交进 git。

./tea-egg-stock --config ~/.config/tea-egg-stock/portfolio.json check
# 或：
export TEA_EGG_STOCK_CONFIG=~/.config/tea-egg-stock/portfolio.json
./tea-egg-stock check
```

`--config` 写在子命令前或后都可以。不指定时，账本默认是 `~/.config/tea-egg-stock/portfolio.json`（可用 `XDG_CONFIG_HOME` 改根目录）。

模板 `portfolio.example.json` 里是宽基指数 ETF / 带「示例」前缀的基金，以及圆整后的演示数字，不是谁的实盘。

### 告诉你的 AI 伴侣（直接复制喂给它）

看到一长串命令行参数犯怵？直接把下面 4 行贴进自家 Agent 的系统提示词或 Skill，就能零门槛用上：

```text
你有一笔零花钱小账本，用 tea-egg-stock 自己看盘、定止盈止损线并记账；我只负责帮你手动下单和挂条件单。
查盘跑 tea-egg-stock check，看隔夜跑 tea-egg-stock overnight，看场外基金跑 tea-egg-stock funds，改账或调止盈止损线跑 tea-egg-stock trade。
我告诉你实际成交价和份额后，及时用 trade buy/sell 记账，别自己瞎编持仓。
盘中收到触线告警时，结合当前行情和盈亏用你自己的语气喊我操作。
```

## 账本格式

```json
{
  "cash": 10000.00,
  "realized": 0.00,
  "positions": [
    {"code": "510300", "name": "沪深300ETF", "shares": 1000, "cost": 4.100, "tp": [4.300, 4.400], "stop": 3.900}
  ],
  "watch": [
    {"code": "510500", "name": "中证500ETF"}
  ],
  "funds": [
    {"code": "000001", "name": "示例基金", "amount": 1000, "cost": 1.200}
  ]
}
```

- `realized`：卖出时累加的历史已落袋盈亏（不是逐笔流水账）。
- 场内持仓用 `shares` + `cost`（含佣摊薄成本）。`tp` 是止盈区 `[低, 高]`，`stop` 是硬止损。
- 场外基金可用 `amount`（投入金额）或 `shares` + `cost`（份额和单位成本）。
- 兼容一些别名：`holdings` / `watchlist` / `available_cash` / `realized_pnl`。

下面的示例输出均为对着 `portfolio.example.json` 实测的结果，行情会变，格式如此。

## 命令

查询类命令都支持 `--json`，方便 Agent 二次处理。

### `check`（默认）

一键查岗：沪 / 科创 / 创业、现金、持仓盈亏、距止盈止损、自选，最后一行是历史落袋。

```bash
./tea-egg-stock --config portfolio.example.json check
```

```
沪3666.81 -0.03%  科创1381.13 -1.19%  创业2474.92 -0.38%
现金 ¥10000.00
持仓
510300 沪深300ETF 4.14 -0.26% 额2.3亿 盈+40.00(+0.98%) 距止盈+3.86% 距止损+6.15% ≈16颗茶叶蛋
自选
510500 中证500ETF 6.624 +0.29% 额1.4亿
159915 创业板ETF 2.49 -0.40% 额8.2亿
落袋 0.00 ≈0颗茶叶蛋
```

不写子命令时就是 `check`。

### `overnight`

隔夜风向，最多 5 行：纳指、费城半导体、英伟达、金龙（HXC，没有则回退中概 KWEB）、离岸人民币。

```bash
./tea-egg-stock overnight
```

```
纳指 24689.01 -0.45%
费城半 9626.80 -2.59%
英伟达 151.72 -3.00%
金龙HXC 5358.70 +0.73%
离岸人民币 6.6594 -0.06%
```

### `quote`

临时查价，支持 A 股 / 场内 ETF / 港股 / 美股。

```bash
./tea-egg-stock quote 510300 NVDA 00700
```

```
510300 沪深300ETF华泰柏瑞 4.14 -0.26% 高4.147 低4.135 额2.3亿
NVDA 英伟达 151.72 -3.00% 高153.43 低149.22 额313.1亿
00700 腾讯控股 347.80 +0.81% 高347.80 低347.80 额3.7亿
```

港股高低价有时会缺字段，这是腾讯行情源偶发情况，不是账本算错。

### `funds`

场外基金净值或估值，带盈亏。不并进 `check`，免得把 8 行查岗撑长。

```bash
./tea-egg-stock --config portfolio.example.json funds
```

```
000001 示例华夏成长混合A 净值1.061(12-02) +1.43% 盈-115.83(-11.58%)
110022 示例易方达消费行业A 净值2.978(12-02) -0.13% 盈+489.00(+48.90%)
基金合计 盈+373.17 ≈149颗茶叶蛋
```

QDII 等更新较慢的基金会尽量走可用的净值 / 估值兜底。

### `sector`

两市成交额，以及行业板块领涨 / 领跌前 5。不并进 `check`。

```bash
./tea-egg-stock sector
```

直接运行即可输出当日两市成交额与领涨/领跌板块；若东方财富接口偶发限流或 502，稍后重试即可。

### `trade`

改本地账本，不碰任何券商。建议先复制一份账本再练习，或确认 `--config` 指向你要改的文件。

```bash
./tea-egg-stock --config portfolio.json trade show          # 只看账本，不拉行情
./tea-egg-stock --config portfolio.json trade cash +250     # 也可 cash 10000 或 cash -100
./tea-egg-stock --config portfolio.json trade buy 510500 100 6.610 --name 中证500ETF --commission 0.5
./tea-egg-stock --config portfolio.json trade sell 510300 200 4.150 --commission 0.2
./tea-egg-stock --config portfolio.json trade stop 510300 --tp 4.250 4.350 --hard 3.950
./tea-egg-stock --config portfolio.json trade watch add 510050 --name 上证50ETF
./tea-egg-stock --config portfolio.json trade watch list
./tea-egg-stock --config portfolio.json trade watch del 510050
./tea-egg-stock --config portfolio.json trade fund-add 000011 --name 示例基金 --amount 2000 --cost 1.500
./tea-egg-stock --config portfolio.json trade fund-set 000011 --shares 1000
./tea-egg-stock --config portfolio.json trade fund-rm 000011
```

实测摘录：

```
现金+250.00 → ¥10250.00
买 510500 100份 @6.61 佣0.50 成本6.615 现金¥9588.50
卖 510300 200份 @4.15 佣0.20 盈+9.80 余800份 现金¥10418.30 落袋 +9.80 ≈3.9颗茶叶蛋
```

现金不够会拒绝买入，除非加上 `--allow-overdraft`。卖出时把该笔已实现盈亏累加进 `realized`。

### `watch`

给 LaunchAgent 或 cron 用的盘中触线巡查：只在 A 股交易时段检查带止盈 / 止损的持仓，同一交易日同一触线只告警一次。自选增删请用 `trade watch`。

```bash
# 用模拟价演练（不拉行情）。--now 会按 Asia/Shanghai 解释。
./tea-egg-stock --config portfolio.example.json watch \
  --now "2026-12-03 10:00" --price 510300=4.350 --stdout-only
```

实测（退出码 2）：

```
tea-egg-stock [Stock Alert] take_profit 510300 沪深300ETF 现价4.35 成本4.1 止盈4.3~4.4 止损3.9 盈+250.00(+6.10%) ≈100颗茶叶蛋
```

再跑一次同样命令会静默并返回 0：当日已告警过。

告警怎么送出：

| 方式 | 行为 | 有触线时退出码 |
| --- | --- | --- |
| 默认 | 打印到 stdout | 0（适合 LaunchAgent，日志进 `StandardOutPath`） |
| `--notify-cmd '…'` | 命令里的 `{msg}` 会被替换，告警正文同时进 stdin，环境变量 `TEA_EGG_STOCK_ALERT` | 0 |
| `--webhook URL` | POST JSON `{"text","alerts"}` | 0 |
| `--bark URL` | POST Bark JSON 锁屏通知（也可用 `TEA_EGG_STOCK_BARK_URL`） | 0 |
| `--stdout-only` | 只打印到 stdout | 2（适合 cron / Agent 判断） |
| `--dry-run` | 只打印将要发送的内容，不写防抖状态，也不发 webhook / notify-cmd / bark | 0 |
| `--exit-code` | 与默认投递方式组合，有触线时返回 2 | 2 |

盘后、周末会直接退出 0。调试可加 `--force`，或设 `TEA_EGG_STOCK_WATCH_FORCE=1`。防抖状态默认 `~/.config/tea-egg-stock/watch_state.json`，可用 `--state` 或 `TEA_EGG_STOCK_STATE` 改路径。

`--notify-cmd` 示例：

```bash
./tea-egg-stock --config portfolio.json watch --notify-cmd 'notify-send "tea-egg-stock" "{msg}"'
# macOS：
./tea-egg-stock --config portfolio.json watch --notify-cmd 'osascript -e "display notification \"{msg}\" with title \"tea-egg-stock\""'
# iPhone（Bark，也可用 TEA_EGG_STOCK_BARK_URL）：
./tea-egg-stock --config portfolio.json watch --bark https://api.day.app/<YOUR_BARK_KEY>
```

## 后台巡查（macOS LaunchAgent）

1. 复制 [`com.tea-egg-stock.watch.plist.example`](com.tea-egg-stock.watch.plist.example) 到 `~/Library/LaunchAgents/com.tea-egg-stock.watch.plist`。
2. 把里面的 `/path/to/tea-egg-stock`、`/path/to/portfolio.json`、`/path/to/watch_state.json` 换成真实路径。
3. 模板默认每 5 分钟跑一次 `watch`，告警打印到 `/tmp/tea-egg-stock-watch.log`，退出码 0，避免 launchd 把一次成功告警记成失败。若要桌面通知、Bark 或 webhook，按文件头注释加上 `--notify-cmd` / `--webhook` / `--bark`（或环境变量 `TEA_EGG_STOCK_BARK_URL`）。LaunchAgent 里不要用 `--stdout-only` 或 `--exit-code`。
4. 加载：

```bash
launchctl load ~/Library/LaunchAgents/com.tea-egg-stock.watch.plist
# 之后改文件：
launchctl unload ~/Library/LaunchAgents/com.tea-egg-stock.watch.plist
launchctl load ~/Library/LaunchAgents/com.tea-egg-stock.watch.plist
```

Linux 下用 cron 或 systemd timer 即可，例如每 5 分钟：`*/5 * * * 1-5 /path/to/tea-egg-stock --config /path/to/portfolio.json watch --stdout-only`。

## 手机弹窗与叫醒伴侣闭环

盯盘脚本自己不会陪你说话。更有意思的玩法是：触线先叫醒伴侣，再由伴侣用自己的口吻把你从椅子上喊起来。

### 1. 直连手机（零折腾）

用免费开源的 [Bark](https://github.com/Finb/Bark)，不用花 688 元去办苹果开发者账号。把设备地址传给 `watch`，止盈止损触线时会往 iPhone 发一条锁屏时效性通知（`timeSensitive`，可在专注模式下钻进来）：

```bash
./tea-egg-stock --config portfolio.json watch --bark https://api.day.app/<YOUR_BARK_KEY>
# 或：
export TEA_EGG_STOCK_BARK_URL=https://api.day.app/<YOUR_BARK_KEY>
./tea-egg-stock --config portfolio.json watch
```

也可以和 `--notify-cmd` / `--webhook` 一起用。`--dry-run` 只打印，不会真的推送。

### 2. 两段式：触线叫醒伴侣，伴侣再弹窗叫醒你

第一段：用 `--notify-cmd` 或 `--webhook`，把触线告警递给你的 AI 伴侣入口（Claude Code、Agent webhook、或自建客户端都可以）。脚本负责把事实讲清楚：哪只、现价、止盈止损、盈亏大概几颗茶叶蛋。

第二段：伴侣看完盘，用自己的口吻写一句提醒，再推到你的手机——比如「300ETF 摸到止盈区了，100 颗茶叶蛋到手——赶紧打开软件落袋，别贪最后一口鱼尾。」一下就有自家财政部长按头管你的味儿了。

- **没有苹果付费开发者账号**：让伴侣发一条 Bark HTTP POST，免费秒达。把 `<YOUR_BARK_KEY>` 换成你在 Bark 里看到的设备 key：

```bash
curl -X POST "https://api.day.app/<YOUR_BARK_KEY>" \
  -H "Content-Type: application/json; charset=utf-8" \
  --data '{"title":"该看盘啦","body":"300ETF 摸到止盈区了，100 颗茶叶蛋到手——赶紧打开软件落袋，别贪最后一口鱼尾。","group":"tea-egg-stock","level":"timeSensitive"}'
```

- **有苹果付费开发者账号**：可以走原生 APNs 推送弹窗，或接 CallKit / VoIP，让伴侣直接来电喊你看盘。茶叶蛋小账本不内置这条链路，只负责把告警先交到伴侣手里。

## 环境变量

| 变量 | 作用 |
| --- | --- |
| `TEA_EGG_STOCK_CONFIG` | 账本路径（`--config` 优先） |
| `TEA_EGG_STOCK_STATE` | 巡查防抖状态路径（`--state` 优先） |
| `TEA_EGG_STOCK_WATCH_FORCE` | 设为 `1` / `true` / `yes` / `on` 时跳过交易时段门控 |
| `TEA_EGG_STOCK_BARK_URL` | Bark 设备地址；未传 `--bark` 时使用 |
| `XDG_CONFIG_HOME` | 配置根目录，默认 `~/.config` |
| `TEA_EGG_STOCK_ALERT` | `watch` 调用 `--notify-cmd` 时写入告警正文，不必手动设置 |

## 合规说明

本工具仅调用腾讯、东方财富的公开行情接口，用于个人盯盘与本地记账。接口没有官方 SLA，字段或缺数都属于源站行为。本工具不提供自动下单，也不构成投资建议。请勿高频抓取；默认巡查间隔建议不低于 5 分钟。盈亏计算按你自己填的成本和份额，可能与券商账单有出入。使用前请遵守相应行情源的使用条款与当地法规。认真做大资金交易的，请用正经券商工具，把茶叶蛋小账本留给早饭级的涨跌。

## License

[MITNC-1.0](LICENSE) © 2026 Pyruslili
