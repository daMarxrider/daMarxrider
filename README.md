<img src="assets/header.svg" alt="daMarxrider: Ending SaaS, one tool at a time." width="100%">

I build the tool instead of subscribing to it. On GitHub that means mostly Python and TypeScript: a trading platform, a WARFRAME build optimizer that searches on the GPU, a tool that sends tokens across blockchains, a reverse-engineered game controller and a chili tent that runs itself.

At work I write C++ (98, 14 and 17) with Qt 3, 4 and 6 on Sybase, and I look after the GitLab CI pipelines my department uses. Before that it was C#, Angular and MariaDB.

<img src="assets/stack.svg" alt="Current job: C++ 98/14/17, Qt 3, 4 and 6, Sybase, GitLab CI pipelines for the department. Previous job: C#, Angular, MariaDB. Own projects: Python, TypeScript, MongoDB, Lua, Arch Linux, Neovim." width="100%">

<div align="center">

[![GitHub Streak](https://streak-stats.demolab.com?user=daMarxrider&date_format=j%20M%5B%20Y%5D&background=45%2C0A0014%2C1B0638&border=00F0FF&stroke=FF2A6D&ring=00F0FF&fire=FF2A6D&currStreakNum=00F0FF&sideNums=FF2A6D&currStreakLabel=FCEE0A&sideLabels=D1F7FF&dates=8A6FBF&excludeDaysLabel=8A6FBF&border_radius=4&exclude_days=Sun)](https://git.io/streak-stats)

</div>

## Selected work

### 01 &nbsp;[trading_bot_3](https://github.com/daMarxrider/trading_bot_3)

`PYTHON · PYQT6 · GPU`

The third iteration of my trading bot: [mk. I](https://github.com/daMarxrider/coinbase-pro-trader) in 2020 (archived), a closed-source mk. II, then this one. It trades crypto and stocks through unified broker adapters, pulls OHLC data from several sources, and runs pluggable indicators and strategies through a vectorized backtester. A GPU-accelerated genetic optimizer and a strategy evolver tune them. It ships as a PyQt6 desktop app, a terminal CLI and standalone binaries for Linux, Windows and macOS. I want it to grow into a full stock-analysis tool.

```sh
tradebot optimize AAPL macd_cross --walk-forward 5 --holdout 250
```

### 02 &nbsp;[wfcalc](https://github.com/daMarxrider/wfcalc)

`TYPESCRIPT · WEBGPU · WEB WORKERS` · [live calculator ↗](https://damarxrider.github.io/wfcalc/)

I wanted to know whether one WARFRAME build beats another, and why. wfcalc simulates the fight with the game's own formulas from the official wiki and the game's own data export, and its build search tries every feasible mod combination for a weapon against an enemy. In the browser, WebGPU scores every combination of up to 64 candidates and Web Workers re-score the best 20,000 with the full engine. Web UI, JSON API and a CLI built for developers and AI agents, with zero runtime dependencies.

### 03 &nbsp;[web3_chainer](https://github.com/daMarxrider/web3_chainer)

`TYPESCRIPT · TAURI · EVM · SOLANA · BITCOIN` · [downloads ↗](https://github.com/daMarxrider/web3_chainer/releases)

Sends tokens from one blockchain to another over the cheapest or fastest route, swaps them into a different token on the way if you want, and follows the transfer until the funds arrive. It asks LI.FI, Circle CCTP, THORChain, Maya and Atomiq at once and routes through other chains when two have no direct link. Every step goes into a journal before it happens, so a crash never loses track of funds. Non-custodial, no account, no KYC. It runs as a CLI, a desktop app, an Android app and in the browser.

```sh
chainer quote 100 USDC arbitrum base
```

### 04 &nbsp;[x20cfg](https://github.com/daMarxrider/x20cfg) &nbsp;·&nbsp; 05 &nbsp;[auto_grow](https://github.com/daMarxrider/auto_grow)

**x20cfg:** I reverse-engineered the BLE protocol of the EasySMX X20 controller from its Android app. From Linux it sets the RGB lighting and remaps buttons over a raw L2CAP socket, with no dependencies and no root.

**auto_grow:** climate control for my chili grow tent on a Raspberry Pi. A VPD calculation drives fan and lamp within safety limits, watering has daily caps, and a failing soil sensor never triggers the pump.

## Also here

- [**Bilibili_Anime4K**](https://github.com/daMarxrider/Bilibili_Anime4K): runs the [Anime4K](https://github.com/bloc97/Anime4K) upscaler in the browser for 2D anime. A fork of [net2cn/Bilibili_Anime4K](https://github.com/net2cn/Bilibili_Anime4K); I added YouTube support.
- [**web3-beefy-auto-withdraw**](https://github.com/daMarxrider/web3-beefy-auto-withdraw): withdraws from a Beefy vault as soon as its multisig schedules a call on it.
- [**caelestia_user_configs**](https://github.com/daMarxrider/caelestia_user_configs): my Hyprland / Caelestia desktop, in Lua.
