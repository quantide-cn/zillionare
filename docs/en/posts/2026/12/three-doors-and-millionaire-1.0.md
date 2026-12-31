---
title: "Tearing Down the Third Door: Millionaire 1.0 Goes Open Source"
date: 2027-01-01
slug: en/posts/2026/12/three-doors-and-millionaire-1.0
tags: [Millionaire, Quantitative Investing, Open Source, AI]
excerpt: "Retail investors passed the quotes door and the time-and-space door, but the quant door held. After two scrapped builds, Millionaire 1.0 pairs AI factor discovery with deterministic \"wind tunnel\" validation to open it."
lang: en
translation_of: posts/2026/12/three-doors-and-millionaire-1.0
auto_translated: true
source_sha: 5267ea6cd8427a1ff42abb5438adcf8b12e61dec
cover: "https://gcore.jsdelivr.net/gh/quantide-cn/imgbed2@main/images/2026/12/20261231152247649.png"
---

On the first day of 2027, we owe our long-time readers at Quantide an apology — and a piece of homework that is a full year overdue.

Early last year we previewed the release of **Millionaire** to a good number of students and readers. Then the calendar turned, and we were nearly twelve months behind schedule.

It wasn't for lack of work. Quite the opposite: we wrote Millionaire all year long. It's just that our coding speed could not keep pace with the speed at which the world was changing — we built two full versions, and scrapped both with our own hands. The **Millionaire 1.0** we are open-sourcing today (GitHub: `https://github.com/quantide-cn/millionaire`, website: `quantide.cn`) is already the third.

We steeled ourselves to start over twice because in the second half of this year we witnessed a historic moment firsthand: the "third door" standing between ordinary people and the trading world has finally begun to give way. And once that door starts to fall, quantitative software built for individual investors has to be rewritten from the ground up — it will look nothing like any quant framework of the past decade.

What fundamentally separates this third version of Millionaire from the two we scrapped? Why do we believe a new historic moment has arrived? To answer that, it helps to look back at the ChatGPT moments that have already belonged to investors.

## /01 The Three Doors of Trading

Compress the past thirty-odd years of ordinary people participating in the stock market, and you'll find it is essentially a short history of leveling the playing field, one barrier at a time. Three doors have stood in front of retail investors, one after another.

![](https://gcore.jsdelivr.net/gh/quantide-cn/imgbed2@main/images/2026/12/20261231152247649.png)

### Door One: The Quotes Door

In the early 1990s, China's stock market was just getting off the ground. Back then, ordinary investors had no way even to see what "real-time quotes" looked like.

Most people got their prices from the next day's newspaper, or by squeezing into a brokerage hall at dawn and craning their necks at a crowded electronic board. The slightly better off wore a stock pager on their belt and received a few delayed quotes. Only the very few with enough capital to swipe a card into the "big players' room" could see the live order book and enjoy a dedicated order lane.

![](https://gcore.jsdelivr.net/gh/quantide-cn/imgbed2@main/images/2026/12/20261231152410912.png)

A veteran who entered the market early and later built a well-known private fund once told a story that captures the era perfectly: he set out for the brokerage with the position still in profit on paper, but by the time he arrived, fought through the crowd, queued, filled out the ticket, and finally got his order executed, the market had turned and the trade was a loss.

That was the **quotes door**. The crudest inequality in the market back then wasn't about who was smarter; it was raw information segregation — a few could watch the market breathe in real time, while most could only bet against a stale afterimage.

### Door Two: The Time-and-Space Door

By the late 1990s and early 2000s, PCs and dial-up, then broadband, internet began reaching into cities. The brokerage halls slowly emptied and the first door came crashing down — but a second door appeared right behind it.

The dividends of that era belonged only to white-collar investors with a desk, a computer, and an internet connection at work. During trading hours they could tuck a quotes window into the corner of their screen and fire off orders the moment the tape moved.

And the "others" locked outside? They were the far larger part of society: blue-collar workers on factory lines and construction sites; salespeople and shopkeepers always on the road, chasing business, moving freight, minding a storefront; teachers at the podium, doctors rotating through consulting rooms, frontline staff who couldn't step away from a service window; retirees trading from home; and ordinary families in third- and fourth-tier cities, county towns, and rural areas where broadband had not arrived and no computer had been bought.

For all of them, the four hours of the trading session were a blind spot. They could only wait for the close, get home after work, sit in front of the TV for market commentary, leaf through the evening paper for a recap, or take half a day off the next morning to visit a brokerage.

That was the **time-and-space door**. Whether you could be chained to a desk during market hours became the invisible threshold deciding whether you had any right to participate in real time.

### Door Three: The Quant Door

In the 2010s, smartphones and 4G/5G mobile internet flattened time and space entirely. Today, whether you're on a packed subway at rush hour, on a high-speed train for a business trip, or at your desk during lunch, you can pull out a phone, watch quotes refresh in milliseconds, and submit an order in a second.

The first two doors vanished completely. But a harsher reality surfaced: **information is no longer scarce — it is severely in surplus.** Instead of gaining trading equality through information equality, ordinary investors found themselves lapped by institutions in the new era.

China A-shares now number more than five thousand, and every day they spew out enormous volumes of announcements, research reports, fund flows, and high-frequency price-volume slices. Professional quant shops stopped watching the tape with their eyes long ago: they ingest whole-market data through programs, mine reproducible strategy patterns with statistics and machine learning, and respond at speed with iron discipline.

If institutions used to harvest retail investors with a sickle, they have now climbed into a combine harvester: global markets interlock 24/7, news, massive datasets, and market sentiment are parsed by artificial intelligence, order throughput runs at 300 trades per second, ...

And ordinary people? They can't program, don't know algorithms, and have no engineering pipeline for data cleaning or overfitting control. All they can do is hold a phone and fight fully armed machines bare-handed, equipped only with their eyes, fragmented news, and emotions that can boil over at any moment.

That is the **quant door**.

Yet few people stop to ask: is this fair?

## /02 Quantopian's Unfinished Business

In fact, someone tried to tear down this third door long ago.

**Quantopian**, founded in 2011, was the first organization anywhere to put "**Democratize Finance**" front and center. They did something remarkable: they open-sourced the backtest frameworks and factor analysis tools that had been locked inside Wall Street hedge fund server rooms — Zipline, Alphalens, Pyfolio. Those names are still the primer of the quant world.

![](https://gcore.jsdelivr.net/gh/quantide-cn/imgbed2@main/images/2026/12/20261231153354040.png)

Quantopian did sharply lower the barrier to infrastructure, but it never pushed the door all the way down. The reason is practical: what Quantopian handed ordinary people was only **infrastructure** — like lending you a top restaurant's kitchen for free while you still write the recipes and control the heat yourself. How do you detect look-ahead functions hidden in the data? How do you handle China A-shares' T+1 and price limits? What do you do when the strategy is overfit? The professional barrier remained.

**As long as "writing a strategy" still means "writing a complete, bug-free financial engineering codebase yourself," ordinary people still have no shot.**

Look back at the first two doors and a simple historical pattern emerges: **equality in the trading world has never been granted by institutions suddenly growing a conscience; it has been forced open by leaps in underlying technology.** The internet and the PC tore down the big players' room; the smartphone tore down the office desk.

Today, with AI coming of age, it is finally the quant door's turn to fall. Millionaire may well be the first to do it, but even if we hadn't, this door would come down sooner or later.

## /03 Confession Time: Why Were We a Full Year Late?

It sounds straightforward in hindsight, but seeing it clearly cost us a full year of delays.

**Stage one was our own doing.** In the first half of the year we built version one along conventional quant framework lines, but the further we wrote, the more wrong it felt: the positioning was unclear, and ordinary users still had to wrestle with environments and write long scripts to get started. We didn't want to ship a half-finished product we weren't happy with ourselves, so we shelved it.

**Stage two was an external shock: the mid-year QMT rumors.** We had already finished a QMT-based live trading interface and launched it as a core Millionaire component. Not long after it went up, word spread that the retail-side interface would be restricted, and sure enough Mini-QMT stopped working, taking our hard-won module down with it.

That stretch was a real blow, but it forced us to stop and ask a more fundamental question: if the selling point of personal quant software is merely "hook into some broker's client and automate order placement," its foundation is far too fragile. Where should a personal quant tool's real moat actually stand?

**The real turning point came in the third quarter, with the release of DeepSeek 1014.**

The moment the model dropped, our team ran a live-fire test: we grabbed a broker's financial engineering research report at random and threw it at DeepSeek to reproduce the strategy logic inside. Honestly, we didn't expect much, but the output made all of us pause — it not only understood the report, it wrote code that looked genuinely respectable.

In that moment we realized: **a large model that ordinary people can actually use — and can more or less afford — has truly arrived.**

One more step of reasoning and the whole product architecture opened up: asking DeepSeek or a stronger model to write a "complete quant framework plus trading strategy" in one go is still not serious work — it goes off the rails on engineering details far too easily. But **if you ask AI only to write a single self-contained factor, only to translate the idea in a research report, and then wrap it in an extremely rigorous set of engineering constraints**, the path works perfectly well.

That changes how quant software has to work. Had we shipped the old version the old way, it would have been obsolete before launch. So we scrapped version two outright and redesigned Millionaire 1.0 around one central question:

**What exactly should that layer of "serious constraints" wrapped around AI look like?**

## /04 Separating the Invariant from the Variable

Why has it taken institutional teams of dozens of engineers to produce industrial-grade quant strategies? Not because ordinary people lack market insight, but because the complexity of the entire chain lands on one person's shoulders: you must simultaneously understand data governance, feature engineering, machine learning training, China A-share trading rules, and how to keep yourself from "fooling yourself" inside a backtest. When an ordinary person tries to write a complete strategy from scratch, they will almost certainly trip on one of those steps.

The first key decision in Millionaire 1.0 was to split the quant framework cleanly into two parts: the **invariant** and the **variable**.

**The invariant part is the engineering foundation, locked down once and for all by a professional team.** That covers data governance (price adjustment, suspensions, missing values), a backtest engine with China A-share rules built in natively (T+1, price limits, matching logic), and a unified multi-factor machine learning strategy skeleton (built on LightGBM gradient-boosted trees, with three preset multi-timeframe strategies on daily, 30-minute, and monthly bars).

In other words, we downgraded the extremely high bar of **"write an entire strategy"** to **"plug factors into a fixed skeleton."** The error-prone hard engineering — stock selection logic, model training, position matching — is all absorbed by the foundation. Swap in a different factor set and you have a new strategy.

**The variable part is where users' effort is genuinely worth spending: data sources, factors, and trading ideas.**

In the AI era, that exploration no longer requires six months of Python first. Your inspiration can come from something you noticed while watching the tape, from a broker research report or academic paper you read over the weekend, or from a distinctive dataset you stumbled on. You just state the idea in natural language, and the AI workshop translates it into a properly specified factor or data plugin and runs the exploration pipeline end to end.

Humans supply the insight, AI does the grunt work, and the engineering foundation holds the professional floor.

## /05 How Can Non-Coders Judge Whether AI-Written Code Is Right?

Once the invariant and the variable are separated, the sharpest question hits immediately: **if Millionaire is built for ordinary investors who don't read code, how do users know whether the AI got the factor or strategy right when they can't understand the code at all?**

Have the AI check its own work? Obviously not — large models excel at explaining themselves with a straight face. Have users audit the code by eye? That puts the barrier right back.

Millionaire 1.0's answer is to split validation strictly into **two layers**.

### Layer One: Is the Strategy Correct? Leave It to the Three Deterministic Wind Tunnels

This layer doesn't ask whether returns are high; it asks whether the code is compliant and honest, and **users are never expected to worry about it themselves.**

Downstream of AI code generation we erected three deterministic "wind tunnels": the **data wind tunnel, the factor wind tunnel, and the strategy wind tunnel.** Every AI-written factor plugin or newly connected data source is dragged into an isolated, controlled subprocess for a genuine, no-holds-barred physical:

- Whether the code runs reliably, and whether its output contains `NaN`, `Inf`, or warm-up-period garbage values;
- Whether it strictly obeys real China A-share trading rules such as T+1 and price limits;
- Whether it peeks at future data — the tunnel applies multiple time cutoffs and, at each one, forces future prices to zero, scales them up extremely, perturbs them randomly, or deletes them outright, then reruns both cold and warm branches; if a single digit of any pre-cutoff factor value changes, the code is executed on the spot;
- Whether data leaks across stocks (say, omitting the group-by-stock step in a time-series calculation), and whether it is severely collinear with the existing factor library or carries overfitting risk.

There is also an iron rule that may not occur to ordinary users at first, but shows how strict we are about engineering quality: **fourfold fingerprint tracking**, which we use in place of version control. Source code, configuration, market data, and audit rules are bound together into hash fingerprints. If you or the AI later change a single line of code or nudge the date range of the data, the previously green "passed" badge instantly goes `STALE` and the code must go back through the tunnels. We never allow ourselves to fudge it with "it passed last time."

### Layer Two: Is the Strategy Any Good — Does It Make Money? Let the User Judge

Once the wind tunnels have barred every code trap, look-ahead function, and compliance hole at the door, what's left for ordinary investors is the purest and most central judgment of all: **is this strategy actually any good, and does it make money?**

In Millionaire 1.0 this takes no command line at all. Click a button in the web UI to trigger a backtest, then watch a handful of classic metrics — **annualized return, Sharpe ratio, max drawdown** — alongside a clean grouped-return bar chart and SHAP attribution for a single stock-selection run.

Not reading code is fine. As long as you can read those numbers and judge whether the return-to-risk profile suits your appetite, you can drive the entire quantitative research loop.

***If annualized return, the Sharpe ratio, and SHAP attribution still leave you lost, we suggest signing up for our course, Factor Analysis and Machine Learning Strategies.***

### The Final Touch: Paper Trading and Shadow-Run

Clearing the wind tunnels and reading the backtest still leaves one last line of defense before real money — how do you escape the quant world's notorious trap: "backtest buys you the Earth, live trading loses the shirt"?

Millionaire 1.0 ships with **paper trading and shadow comparison (Shadow-Run)**. Once a strategy passes its physical, one click moves it to the paper account, where it follows the real market on live quotes. When the day's or period's historical data is ready, the system independently reruns a "shadow backtest" in the background, reconciling paper signals, account NAV, and backtest results side by side on the same screen, day by day or every 30 minutes. The moment the two curves diverge, the problem is exposed to daylight.

That way, a backtest simply cannot lie to you.

## Written on the Last Day of 2026

Look back over thirty-odd years: from the buzzing electronic boards in 1990s brokerage halls, to the desktop PCs on white-collar desks at the turn of the century, to the smartphone in every hand in the 2010s. Each generation of technology has pulled the financial markets one step closer to ordinary people.

Today, Millionaire 1.0 is officially open-sourced under the MIT license. We won't claim it is perfect, but it is the most sincere answer we could deliver in 2026: **make the invariant engineering rigorously strict, hand the variable exploration back entirely to human ideas and AI, and hold the final line with three wind tunnels and Shadow-Run.**

To keep the on-ramp as gentle as possible, Millionaire 1.0 ships native installers for macOS, Windows, and Ubuntu, and supports a **3-minute, token-free start** — even with no paid data API (the free tushare and baostock feeds work, with some features limited) and no LLM API configured, you can download free historical data and get your first multi-timeframe machine learning strategy running. Once DeepSeek, Qwen (Tongyi Qianwen), or a local model is configured, you can chat in Chinese inside the AI workshop and talk your first stock-selection factor into existence.

- **Open-source repository**: `https://github.com/quantide-cn/millionaire`
- **Website and documentation**: `https://quantide.cn`

Quantopian raised the banner of "democratize finance" fifteen years ago, but it stopped at the code barrier. Starting in 2027, we hope that with AI and the open-source community we can push this last door all the way down together — so that every ordinary person with a thought about the market and a real insight can practice quantitative investing with dignity and rigor.

Thank you to everyone who nudged us for updates, waited, criticized, and stayed with us this year. Happy New Year. See you above the wind tunnels in 2027.
