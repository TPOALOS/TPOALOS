<div align="center">

<img src="assets/banner.svg" alt="TPOALOS: small, sharp command-line tools. Pure Python, zero dependencies." width="100%">

</div>

I build **small command-line tools that solve one real problem each**, in pure Python with **no dependencies**: nothing to
install, nothing to audit, nothing that phones home. They check, warn and report; none of them attacks anything.

**Browse everything in one place: [tpoalos.github.io](https://tpoalos.github.io)**

## Main projects

| | Project | What it does |
|---|---|---|
| 🕵️ | [**huntrange**](https://github.com/TPOALOS/huntrange) | Offline blue-team range: investigate made-up incidents, then write detection rules graded on days you have not seen |
| 🛡️ | [**hostguard**](https://github.com/TPOALOS/hostguard) | Read-only hardening audit for Linux and macOS: 76 checks, a score, an HTML report and drift detection |
| 🎯 | [**detectlite**](https://github.com/TPOALOS/detectlite) | Detection engineering: a Sigma-compatible rule engine for local logs with 42 tested rules mapped to MITRE ATT&CK |
| 🔍 | [**backtestlint**](https://github.com/TPOALOS/backtestlint) | Does my backtest peek into the future? Look-ahead and data-leakage lint for Python backtests |
| 📊 | [**riskmetrics**](https://github.com/TPOALOS/riskmetrics) | Is this Sharpe ratio real, or the luckiest of many tries? Deflated Sharpe, intervals, drawdowns |
| 🧪 | [**edgelab**](https://github.com/TPOALOS/edgelab) | Is this trading edge real? A trial ledger counts every variant, then checks the holdout and the cost |

## Quant research workflow

Testing a trading idea honestly, step by step:

| Question | Tool |
|---|---|
| Is the price data sane? | [**ohlcvlint**](https://github.com/TPOALOS/toolbox/tree/main/finance/ohlcvlint) |
| Is the code leak-free? | [**backtestlint**](https://github.com/TPOALOS/backtestlint) |
| Is the edge real? | [**edgelab**](https://github.com/TPOALOS/edgelab) |
| Is the Sharpe ratio real? | [**riskmetrics**](https://github.com/TPOALOS/riskmetrics) |
| Where does it die (cost, regime)? | [**costmap**](https://github.com/TPOALOS/toolbox/tree/main/finance/costmap) |
| What did the fills really cost? | [**slipcheck**](https://github.com/TPOALOS/toolbox/tree/main/finance/slipcheck) |
| How big can I trade? | [**ruinsim**](https://github.com/TPOALOS/toolbox/tree/main/finance/ruinsim) |
| Is picking the best variant skill or luck? | [**walkforward**](https://github.com/TPOALOS/toolbox/tree/main/finance/walkforward) |
| What would pure luck have done? | [**strategy-graveyard**](https://github.com/TPOALOS/toolbox/tree/main/finance/strategy-graveyard) |

## [toolbox](https://github.com/TPOALOS/toolbox): everything else

The smaller tools live together in one repository, one folder each, with their own README and tests.

| Folder | Tools |
|---|---|
| [**Bigger tools**](https://github.com/TPOALOS/toolbox/tree/main/apps) | [ctfhost](https://github.com/TPOALOS/toolbox/tree/main/apps/ctfhost) · [pcaplens](https://github.com/TPOALOS/toolbox/tree/main/apps/pcaplens) · [pocketledger](https://github.com/TPOALOS/toolbox/tree/main/apps/pocketledger) · [portlens](https://github.com/TPOALOS/toolbox/tree/main/apps/portlens) |
| [**AI assistants and agents**](https://github.com/TPOALOS/toolbox/tree/main/ai) | [cmdguard](https://github.com/TPOALOS/toolbox/tree/main/ai/cmdguard) · [ctxpack](https://github.com/TPOALOS/toolbox/tree/main/ai/ctxpack) · [injectscan](https://github.com/TPOALOS/toolbox/tree/main/ai/injectscan) · [mcpaudit](https://github.com/TPOALOS/toolbox/tree/main/ai/mcpaudit) · [tokcount](https://github.com/TPOALOS/toolbox/tree/main/ai/tokcount) |
| [**Things that quietly break**](https://github.com/TPOALOS/toolbox/tree/main/ops) | [backupcheck](https://github.com/TPOALOS/toolbox/tree/main/ops/backupcheck) · [certwatch](https://github.com/TPOALOS/toolbox/tree/main/ops/certwatch) · [cronnext](https://github.com/TPOALOS/toolbox/tree/main/ops/cronnext) · [diskwatch](https://github.com/TPOALOS/toolbox/tree/main/ops/diskwatch) · [dupefind](https://github.com/TPOALOS/toolbox/tree/main/ops/dupefind) · [expirywatch](https://github.com/TPOALOS/toolbox/tree/main/ops/expirywatch) · [jobwatch](https://github.com/TPOALOS/toolbox/tree/main/ops/jobwatch) |
| [**Privacy and leaks**](https://github.com/TPOALOS/toolbox/tree/main/privacy) | [envdrift](https://github.com/TPOALOS/toolbox/tree/main/privacy/envdrift) · [exifstrip](https://github.com/TPOALOS/toolbox/tree/main/privacy/exifstrip) · [githook-guard](https://github.com/TPOALOS/toolbox/tree/main/privacy/githook-guard) · [gitidentity-audit](https://github.com/TPOALOS/toolbox/tree/main/privacy/gitidentity-audit) · [logscrub](https://github.com/TPOALOS/toolbox/tree/main/privacy/logscrub) · [pwhash-audit](https://github.com/TPOALOS/toolbox/tree/main/privacy/pwhash-audit) · [pwlint](https://github.com/TPOALOS/toolbox/tree/main/privacy/pwlint) · [pwned-local](https://github.com/TPOALOS/toolbox/tree/main/privacy/pwned-local) · [secretscan](https://github.com/TPOALOS/toolbox/tree/main/privacy/secretscan) · [shellhist-scrub](https://github.com/TPOALOS/toolbox/tree/main/privacy/shellhist-scrub) |
| [**Security checks**](https://github.com/TPOALOS/toolbox/tree/main/security) | [authlog-summary](https://github.com/TPOALOS/toolbox/tree/main/security/authlog-summary) · [elfcheck](https://github.com/TPOALOS/toolbox/tree/main/security/elfcheck) · [fimcheck](https://github.com/TPOALOS/toolbox/tree/main/security/fimcheck) · [headercheck](https://github.com/TPOALOS/toolbox/tree/main/security/headercheck) · [iocgrep](https://github.com/TPOALOS/toolbox/tree/main/security/iocgrep) · [jwtlint](https://github.com/TPOALOS/toolbox/tree/main/security/jwtlint) · [listenwatch](https://github.com/TPOALOS/toolbox/tree/main/security/listenwatch) · [mailtriage](https://github.com/TPOALOS/toolbox/tree/main/security/mailtriage) · [pathaudit](https://github.com/TPOALOS/toolbox/tree/main/security/pathaudit) · [permaudit](https://github.com/TPOALOS/toolbox/tree/main/security/permaudit) · [sshcfg-audit](https://github.com/TPOALOS/toolbox/tree/main/security/sshcfg-audit) · [sshkey-audit](https://github.com/TPOALOS/toolbox/tree/main/security/sshkey-audit) · [sudoers-audit](https://github.com/TPOALOS/toolbox/tree/main/security/sudoers-audit) · [symlinkcheck](https://github.com/TPOALOS/toolbox/tree/main/security/symlinkcheck) · [systemd-audit](https://github.com/TPOALOS/toolbox/tree/main/security/systemd-audit) · [urlcheck](https://github.com/TPOALOS/toolbox/tree/main/security/urlcheck) |
| [**Cloud, APIs and DNS**](https://github.com/TPOALOS/toolbox/tree/main/cloud) | [apispec-lint](https://github.com/TPOALOS/toolbox/tree/main/cloud/apispec-lint) · [iamlint](https://github.com/TPOALOS/toolbox/tree/main/cloud/iamlint) · [planguard](https://github.com/TPOALOS/toolbox/tree/main/cloud/planguard) · [zonelint](https://github.com/TPOALOS/toolbox/tree/main/cloud/zonelint) |
| [**Web servers and e-mail**](https://github.com/TPOALOS/toolbox/tree/main/web) | [cookiecheck](https://github.com/TPOALOS/toolbox/tree/main/web/cookiecheck) · [dmarc-report](https://github.com/TPOALOS/toolbox/tree/main/web/dmarc-report) · [mailauth-lint](https://github.com/TPOALOS/toolbox/tree/main/web/mailauth-lint) · [nginxcheck](https://github.com/TPOALOS/toolbox/tree/main/web/nginxcheck) |
| [**Untrusted files**](https://github.com/TPOALOS/toolbox/tree/main/files) | [csvguard](https://github.com/TPOALOS/toolbox/tree/main/files/csvguard) · [trojansrc](https://github.com/TPOALOS/toolbox/tree/main/files/trojansrc) · [zipcheck](https://github.com/TPOALOS/toolbox/tree/main/files/zipcheck) |
| [**Developer hygiene**](https://github.com/TPOALOS/toolbox/tree/main/dev) | [dockerfile-audit](https://github.com/TPOALOS/toolbox/tree/main/dev/dockerfile-audit) · [gha-audit](https://github.com/TPOALOS/toolbox/tree/main/dev/gha-audit) · [npmscan](https://github.com/TPOALOS/toolbox/tree/main/dev/npmscan) · [repolint](https://github.com/TPOALOS/toolbox/tree/main/dev/repolint) · [reqpin](https://github.com/TPOALOS/toolbox/tree/main/dev/reqpin) · [signcheck](https://github.com/TPOALOS/toolbox/tree/main/dev/signcheck) |
| [**Finance**](https://github.com/TPOALOS/toolbox/tree/main/finance) | [costmap](https://github.com/TPOALOS/toolbox/tree/main/finance/costmap) · [ohlcvlint](https://github.com/TPOALOS/toolbox/tree/main/finance/ohlcvlint) · [ruinsim](https://github.com/TPOALOS/toolbox/tree/main/finance/ruinsim) · [slipcheck](https://github.com/TPOALOS/toolbox/tree/main/finance/slipcheck) · [strategy-graveyard](https://github.com/TPOALOS/toolbox/tree/main/finance/strategy-graveyard) · [walkforward](https://github.com/TPOALOS/toolbox/tree/main/finance/walkforward) |

## How I build them

- **Zero dependencies.** Python's standard library only, so there is nothing to install and nothing to audit.
- **Read-only by default.** The tools report; when one can change something (`--strip`, `--scrub`, `--append`) it previews
  first, keeps a backup or writes a copy, and never deletes on its own.
- **Honest about limits.** These are checks, not oracles: a clean result means "nothing found", never "proven safe", and the tools say so.
- **Tested like it matters.** More than 2,000 tests across the tools, including hostile inputs (paths with `$(...)`, newlines in
  file names, symlinks that point outside the folder, truncated archives). CI runs on Linux for every push, with actions
  pinned to commit SHAs.
- **Private by construction.** No network access, no telemetry, no accounts. Tools that must look at a network (`certwatch`,
  `headercheck`, `portlens`) only ever talk to hosts you name.

Issues and pull requests are welcome. If a tool saved you from a bad day, a star helps others find it.
