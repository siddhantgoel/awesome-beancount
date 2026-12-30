# Awesome Beancount [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of resources for Beancount, an open-source double entry bookkeeping
system — ideal for plain text accounting users and Python software developers.

![](images/awesome-beancount.png)

---

## Plain Text Accounting

- [Plain Text Accounting](https://plaintextaccounting.org)
- [Accounting for the simple minds with plain text accounting](https://dustri.org/b/accounting-for-the-simple-minds-with-plain-text-accounting.html)
- [Command line accounting: From mint.com to Ledger](https://muehe.org/posts/2016-11-19-command-line-accounting/)

## Official Resources

- [Homepage](https://beancount.github.io/)
- [Source Code](https://github.com/beancount/beancount)
- Documentation
    - [Google Docs](https://docs.google.com/document/d/1RaondTJCS_IUPBHFNdT8oqFKJjVJDsfsn6JEjBG04eA/edit)
    - [GitHub Pages](https://beancount.github.io/docs/) ([generated](https://github.com/beancount/docs) from Google Docs)
- [External Contributions to Beancount](https://beancount.github.io/docs/external_contributions/)

## Alternative Implementations

- [rustledger](https://github.com/rustledger/rustledger) - Pure Rust implementation, drop-in replacement, 10x faster

## Books

- [Tracking Personal Finances using Python](https://personalfinancespython.com)

## User Interfaces

- [BeanDesk](https://github.com/SuperDaniel-cn/BeanDesk) - Modern desktop financial workbench for Beancount & Fava built with Tauri 2 and React 19
- [Fava](https://beancount.github.io/fava/) - Web interface for Beancount
- [Fava-GTK](https://github.com/johannesjh/favagtk) - GNOME Desktop app for Fava and Beancount
- [Beancount Mobile](https://github.com/xuhcc/beancount-mobile) - Data entry app for Beancount plain-text accounting system
- [Beanbook](https://github.com/pintofi/beanbook) - Android app that runs the real Beancount and Fava on the phone, on your own plain-text files, with no account or telemetry
- [SQL queries for Beancount](http://aumayr.github.io/beancount-sql-queries/) - Example SQL queries for Beancount
- [Beancount Telegram Bot](https://github.com/LucaBernstein/beancount-bot-tg) - Telegram bot to track Beancount transactions on the go
- [Beancount Telegram Bot](https://github.com/blinkstu/beancount-telegram-bot) - Telegram bot powered with llm to record any complex transactions with multiuser and web interface
- [beancount-gs](https://github.com/BaoXuebin/beancount-gs) - Self-hosted multi-user Beancount web service (React + Go) with AI assistant and MCP

## Importers

### China

- Alipay / 支付宝
    - [deb-sig/double-entry-generator](https://github.com/deb-sig/double-entry-generator)
    - [wzyboy/awesome-beancount](https://github.com/wzyboy/awesome-beancount/blob/master/importers/alipay_acclog.py)
    - [Beancount-Trans/Beancount-Trans](https://github.com/Beancount-Trans/Beancount-Trans)
- China Merchants Bank (CMB)
    - [Debit](https://github.com/wzyboy/awesome-beancount/blob/master/importers/cmb_debit_cards.py)
    - [Credit](https://github.com/wzyboy/awesome-beancount/blob/master/importers/cmb_credit_cards.py)
- [WeChat Pay / 微信支付](https://github.com/deb-sig/double-entry-generator)
- [FinancialBeancount](https://github.com/CacinieP/FinancialBeancount) - China-focused Beancount importer and deduplication pipeline for Alipay, WeChat Pay, and bank statements.
- [BeanBridge](https://github.com/fatsheep2/beanBridge) - Browser-based rule importer (Alipay/WeChat/banks/crypto → Beancount or Ledger) powered by double-entry-generator WASM ([live demo](https://fatsheep2.github.io/beanBridge/)).

### Germany

- [Commerzbank](https://github.com/siddhantgoel/beancount-commerzbank)
- [Deutsche Kredit Bank](https://github.com/siddhantgoel/beancount-dkb)
- [ING](https://github.com/siddhantgoel/beancount-ing)
- [N26](https://github.com/siddhantgoel/beancount-n26)
- [Volksbank & GLS-Bank](https://github.com/Fjanks/beancount-importer-volksbank)

### France

- [Caisse d'Epargne](https://github.com/ArthurFDLR/beancount-ce)
- [Boursorama, Amex, ... ](https://github.com/grostim/Beancount-myTools)
- [Fortuneo, Crédit Mutuel](https://github.com/vrischmann/beancount-importers)

### India
- [SBI/BOI/PAYTM/HSBC/ICICI](https://github.com/dumbPy/beancount-importers-india)

### The Netherlands
- [ABN AMRO Bank](https://github.com/deepakg/beancount-abnamro)

### Switzerland
- [BCGE](https://tariochbctools.readthedocs.io/)
- [Finpension](https://github.com/Dr-Nuke/drnuke-bean?tab=readme-ov-file#finpension-importer)
- [Neon](https://tariochbctools.readthedocs.io/)
- PostFinance
    - [tariochbc/beancounttools](https://github.com/tarioch/beancounttools/blob/main/src/tariochbctools/importers/postfinance/importer.py)
    - [Dr-Nuke/drnunke-bean](https://github.com/Dr-Nuke/drnuke-bean?tab=readme-ov-file#postfinance-importer-swiss)
- [Raiffeisen](https://tariochbctools.readthedocs.io/)
- [ZKB](https://tariochbctools.readthedocs.io/)

### UK
- [Monzo](https://github.com/Evernight/beancount-importers/)
- Revolut
    - [Evernight/beancount-importers](https://github.com/Evernight/beancount-importers/blob/main/src/beancount_importers/import_revolut.py)
    - [tariochbctools](https://tariochbctools.readthedocs.io/en/latest/importers.html#revolut)
- Wise:
    - [Evernight/beancount-importers](https://github.com/Evernight/beancount-importers/blob/main/src/beancount_importers/import_wise.py)
    - [tariochbctools](https://tariochbctools.readthedocs.io/en/latest/importers.html#wise-formerly-transferwise)

### US

- [Amex](https://gist.github.com/mterwill/7fdcc573dc1aa158648aacd4e33786e8#file-importers-amex-py)
- [Amazon](https://github.com/redstreet/beancount_reds_importers/tree/main/beancount_reds_importers/importers/amazon) (GDPR Download order data, gift card. pip-installable)
- [Capital One](https://github.com/mtlynch/beancount-capitalone) (Credit, pip-installable)
- [Chase](https://github.com/mtlynch/beancount-chase-bank) (Checking, Credit, pip-installable)
- [Chase](https://github.com/ArthurFDLR/beancount-chase) (Checking, pip-installable)
- [Chase](https://gist.github.com/mterwill/7fdcc573dc1aa158648aacd4e33786e8#file-importers-chase-py) (Checking, Credit)
- [Citi](https://gist.github.com/mterwill/7fdcc573dc1aa158648aacd4e33786e8#file-importers-citi-py)
- [Clipper](https://git.sr.ht/~goorzhel/beancount-clipper)
- [Fidelity](https://tariochbctools.readthedocs.io/)
- [IBKR](https://github.com/redstreet/beancount_reds_importers/tree/main/beancount_reds_importers/importers/ibkr) (Flex Query importer and downloader)
- [Mercury](https://github.com/mtlynch/beancount-mercury)
- [Schwab](https://gist.github.com/mterwill/7fdcc573dc1aa158648aacd4e33786e8#file-importers-schwab-py)
- [Red's Importers](https://github.com/redstreet/beancount_reds_importers/tree/main/beancount_reds_importers/importers) (Including Ally, Chase, Citi, Fidelity, Schwab, Vanguard, pip-installable)

### Blockchain Transactions

- [tariochbctools](https://tariochbctools.readthedocs.io/en/latest/importers.html#blockchain)

### Misc

- [Beancount importers for the F-Droid Budget app and for a bank CSV](https://github.com/jamatute/beancount-importer)
- [Web UI for semi-automatically importing external data into beancount](https://github.com/jbms/beancount-import)
- [Augment Beancount importers with machine learning](https://github.com/beancount/smart_importer)
- [Red's Importers: Collection of simple importers and a framework to write your own](https://github.com/redstreet/beancount_reds_importers)
- [Importers, plugins and price-fetchers for Beancount](https://github.com/tarioch/beancounttools)
- [yabci - yet another beancount importer](https://codeberg.org/privatize-koala/yabci)
- [open-banking.io](https://github.com/open-banking-io/clients/tree/main/beancount): beangulp importer syncing EEA & UK bank transactions over PSD2, decrypted client-side; no eIDAS certificate and no per-account daily rate-limit (`pip install beancount-openbanking-io`)
- [ledgerbridge](https://github.com/MugenLab/ledgerbridge): converts OFX 1.x/2.x/QFX, QIF, CAMT.053 and CSV to beancount with balance assertions; verifies opening + transactions == closing and refuses to write output when they disagree (Python 3.10+, stdlib only)

## Exports

How to export (the "inferred" _extended form_ of) `*.beancount` to other formats:

- JSON
    - <https://gist.github.com/xiaoruoruo/3fdf8d0f92b3fd85f259b35f888e4257>
    - <https://github.com/LaunchPlatform/beancount-exporter>
- RDBMS
    - [Postgres](https://github.com/gerdemb/beanpost)

## Commercial Services

- [Beancount.io](https://beancount.io/): Out-of-box Beancount and Fava SaaS that you can use instantly
- [BeanHub](https://beanhub.io/): A modern accounting service based on Git and Beancount

## Commercial Apps

- [Beancount.io iOS App](https://apps.apple.com/us/app/id1527950512): Visualizes and connects to your Beancount.io ledger on iOS
- [Beancount.io Android App](https://play.google.com/store/apps/details?id=io.beancount.android): Visualizes and connects to your Beancount.io ledger on Android
- [Cocono](https://cocono.app/) ([App Store](https://apps.apple.com/app/cocono-beancount-made-easy/id6497061011)): Privacy-first iOS Beancount client with on-device AI (screenshot/voice entry, BQL dashboards, Siri/Shortcuts)
- [WalletFeed](https://walletfeed.app/guides/apple-card-to-github/) ([App Store](https://apps.apple.com/us/app/id6827429675)): iPhone app that writes Apple Card, Apple Cash and Savings transactions from Wallet to Beancount (or hledger) files in a private GitHub repository and keeps them up to date

## Community

- [Mailing List](https://groups.google.com/g/beancount)
- [IRC](https://web.libera.chat/gamja/?channels=%23beancount)
- [Chinese discussion group on Telegram](https://t.me/beancount_zh)

## Editor Support

- [Beancount Language Server](https://github.com/polarmutex/beancount-language-server)
- [Emacs](https://github.com/beancount/beancount-mode)
- [Sublime Text](https://github.com/norseghost/sublime-beancount)
- [Tree-Sitter](https://github.com/polarmutex/tree-sitter-beancount)
- [VSCode](https://marketplace.visualstudio.com/items?itemName=Lencerf.beancount)
- [Vim](https://github.com/nathangrigg/vim-beancount)
- [Zed](https://github.com/zed-extensions/beancount)

## Plugins

### Beancount

- [autobean.include](https://github.com/SEIAROTg/autobean/tree/master/autobean/include): Includes external beancount ledgers without disabling their plugins
- [autobean.narration](https://github.com/SEIAROTg/autobean/tree/master/autobean/narration): Generates transaction narration from posting narration and posting narration from comments
- [autobean.share](https://github.com/SEIAROTg/autobean/tree/master/autobean/share): Expense split, joint bookkeeping, and debt management for personal use cases
- [autobean.sorted](https://github.com/SEIAROTg/autobean/tree/master/autobean/sorted): Checks that transactions are in non-descending order in each file
- [autobean.truelayer](https://github.com/SEIAROTg/autobean/tree/master/autobean/truelayer): Imports transactions from banks via [TrueLayer](https://truelayer.com/), a bank API aggregator
- [autobean.xcheck](https://github.com/SEIAROTg/autobean/tree/master/autobean/xcheck): Cross-checks against external ledgers
- [beancount-balancechange](https://github.com/daniel-wells/beancount_balancechange) - Checks _change_ in balance between two dates
- [beancount-balexpr](https://github.com/w1ndy/beancount_balexpr) - Check balances against simple expressions combining accounts in Beancount
- [beancount-checkclosed](https://github.com/daniel-wells/beancount_checkclosed) - Automatically insert a 0 balance check for closed balance sheet accounts
- [beancount-lazy-plugins.filter_map](https://github.com/Evernight/beancount-lazy-plugins/blob/main/docs/filter_map/README.md) - apply operations to group of transactions selected by Fava filters
- [beancount-lazy-plugins.valuation](https://github.com/Evernight/beancount-lazy-plugins/blob/main/docs/valuation/README.md) - track total value of the opaque fund over time
- [beancount-lazy-plugins.tag_from_continuous_events](https://github.com/Evernight/beancount-lazy-plugins/blob/main/docs/tag_from_continuous_events/README.md) - apply tags to transactions based on Events
- [beancount-lazy-plugins.balance_extended](https://github.com/Evernight/beancount-lazy-plugins/blob/main/docs/balance_extended/README.md) - adds extended balance assertions (full, padded, full-padded)
- [beangrow](https://github.com/beancount/beangrow) computes investment returns on a variety of assets
- [metadata-spray](https://github.com/seltzered/beancount-plugins-metadata-spray) use a regex pattern to add metadata to entries
- [portfolio_allocation](https://github.com/ghislainbourgeois/beancount_portfolio_allocation) reports on portfolio asset allocations; useful for risk analysis and for rebalancing purposes.
- [portfolio-returns](https://github.com/hoostus/portfolio-returns) calculates money-weighted and time-weighted returns for a portfolio
- [reds capital_gains_classifier](https://github.com/redstreet/beancount_reds_plugins/tree/main/beancount_reds_plugins/capital_gains_classifier#readme): rebooks capital gains into separate long and short accounts, and separate gains and losses accounts
- [reds effective_date](https://github.com/redstreet/beancount_reds_plugins/tree/main/beancount_reds_plugins/effective_date#readme): enables per-posting dates (each posting in a transaction can have a different date)
- [reds opengroup](https://github.com/redstreet/beancount_reds_plugins/tree/main/beancount_reds_plugins/opengroup#readme): Inserts open statements for sets of accounts based on specifiable rules.
- [reds rename_accounts](https://github.com/redstreet/beancount_reds_plugins/tree/main/beancount_reds_plugins/rename_accounts#readme): rename arbitrary accounts on the fly (eg: move Taxes from Expenses to Income when you temporarily want to view all your Expenses except taxes)
- [reds zerosum](https://github.com/redstreet/beancount_reds_plugins/tree/main/beancount_reds_plugins/zerosum#readme): find matching pairs of postings that sum up to zero. Useful in de-duplication, and tracking things such as reimbursements, rebates, etc.
- [beancount-mortgage](https://github.com/mclate/beancount-mortgage): Plugin to simulate loan/mortgage schedule and payments.
- [beanbuckets](https://github.com/Couchguylabs/beanbuckets) - Split an account into savings buckets in memory, from metadata, without changing the ledger
- 
### Fava

- [fava-envelope](https://github.com/polarmutex/fava-envelope) - Beancount Fava extension for envelope budgeting
- [fava-dashboards](https://github.com/andreasgerstmayr/fava-dashboards) - Additional fully custom dashboards
- [fava-portfolio-returns](https://github.com/andreasgerstmayr/fava-portfolio-returns) shows portfolio returns
- [fava-portfolio-summary](https://github.com/PhracturedBlue/fava-portfolio-summary) grouped portfolio view; also calculate MWRR (Money-Weighted Rate of Return) or TWRR (Time-Weighted Rate of Return)
- [fava-classy-portfolio](https://github.com/seltzered/fava-classy-portfolio) displays a list of different portfolios, with breakdowns using metadata labels
- [fava_investor](https://github.com/redstreet/fava_investor) reports, analyses, and tools for investments
- [fava_budget_freedom](https://github.com/Leon2xiaowu/fava_budget_freedom) provide flexible and powerful budget management and visualization features
- [fava-currency-tracker](https://github.com/Evernight/fava-currency-tracker) - Currency exchange rate dashboard for Fava
- [fava-git](https://github.com/Evernight/fava-git) - simple Git integration for Fava
- [beantab](https://github.com/Evernight/beantab) - Beancount Fava extension for balances editing visualization
- [beancount-plugin-tax-uk](https://github.com/Evernight/beancount-plugin-tax-uk) - UK tax reporting for Beancount (capital gains and more)
- [beancount-zakat](https://github.com/WildeBeast2521/beancount-zakat) - Zakat calculation against the gold and silver nisab, as a Fava dashboard and a CLI

## Tools

- [Importer from YNAB to Beancount](https://github.com/hoostus/beancount-ynab)
- [CSV to Beancount](https://github.com/PaNaVTEC/csv2beancount)
- GnuCash to Beancount
    - <https://github.com/henriquebastos/gnucash-to-beancount/>
    - <https://github.com/dtrai2/gnucash-to-beancount/>
- Ledger to Beancount
    - <https://gist.github.com/travisdahlke/71152286b0a8826249fe>
    - <https://github.com/beancount/ledger2beancount>
    - <https://github.com/glasserc/ledger-to-beancount/>
- [Beancount - Import and Sync](https://gitlab.com/alex_ford/beancount-ins)
- [Moneywiz3 to Beancount](https://github.com/zhangzhishan/beancount_importer)
- [Costflow](https://www.costflow.io/docs/) - Convert one line message to beancount/ledger format
- [bean-add](https://simonvolpert.com/bean-add/) - Easily add transactions to your Beancount journal
- [Beancount Bot](https://github.com/StdioA/beancount-bot) - Telegram / Mattermost bot to generate new transactions with few words
- [Beancount Categorizer](https://github.com/bratekarate/beancount-categorizer) - Automatically categorize your transactions using simple regex-based rules
- [ofxtools](https://github.com/csingley/ofxtools) - Python library for working with Open Financial Exchange (OFX) data
- [double-entry-generator](https://github.com/deb-sig/double-entry-generator) - Rule-based double-entry bookkeeping importer (from Alipay/WeChat/Huobi to Beancount).
- [beancount-parser](https://github.com/LaunchPlatform/beancount-parser) - Standalone Lark based Beancount syntax parser (not relying on Beancount library)
- [beancount-black](https://github.com/LaunchPlatform/beancount-black) - Opinionated code formatter, just like Python's black code formatter but for Beancount
- [beanhub-web-react](https://github.com/LaunchPlatform/beanhub-web-react) - React components for beancount entry input forms and [beanhub-forms](https://github.com/LaunchPlatform/beanhub-forms)
- [beanhub-forms](https://github.com/LaunchPlatform/beanhub-forms) - Data types and processors of custom beancount forms for inputting repeating similar entries easily
- [beanhub-cli](https://github.com/LaunchPlatform/beanhub-cli) - Beancount command line tools with features like formatter, [beanhub-import](https://github.com/LaunchPlatform/beanhub-import) and a [beanhub-forms](https://github.com/LaunchPlatform/beanhub-forms) web app
- [beanhub-extract](https://github.com/LaunchPlatform/beanhub-extract) - Simple Python library for extracting all kinds of bank export CSV files into standardized transaction data objects
- [beanhub-import](https://github.com/LaunchPlatform/beanhub-import) - Declarative idempotent rule-based beancount transaction import engine in Python consumes data extracted by [beanhub-extract](https://github.com/LaunchPlatform/beanhub-extract)
- [beanahead](https://github.com/maread99/beanahead) - Administer future transactions for a beancount ledger
- [beanquery-mcp](https://github.com/vanto/beanquery-mcp) - MCP (Model Context Protocol) server for Beancount Ledger files
- [Slashbooks](https://github.com/giltotherescue/slashbooks) - Local-first bookkeeping agent that can export Beancount for inspection in PTA tools
- [beancron](https://github.com/Couchguylabs/beancron) - Scheduled jobs (imports, commits, rules) defined as entries in your ledger and editable from Fava
- [beanbankrules](https://github.com/Couchguylabs/beanbankrules) - Bank rules, like QuickBooks or Xero, that categorize imported transactions using rules kept in the ledger
- [MT940 and CAMT.053 to CSV converter](https://github.com/traqx-factory/bank-statement-converter) - Browser tool that turns MT940 and CAMT.053 bank files into CSV for a CSV importer, and checks each statement against the bank's opening and closing balances ([live page](https://traqxsoftware.com/mt940-camt053-to-csv))
- 
## Price Sources

- [xuhcc/beancount-exchangerates](https://github.com/xuhcc/beancount-exchangerates) for [frankfurter.dev](https://frankfurter.dev/) or [exchangeratesapi.io](https://exchangeratesapi.io/) or other [fixer.io](https://fixer.io/)-like 💱 APIs
- [Cryptoassets](https://github.com/xuhcc/beancount-cryptoassets)
- [pricehist](https://gitlab.com/chrisberkhout/pricehist) - Multiple sources, for use via bean-price or independently
- [Interactive Brokers](https://tariochbctools.readthedocs.io/)

## Blog Posts

- English
    - [Accounting automation with Beancount](https://lyz-code.github.io/blue-book/beancount/)
    - [Counting beans - and more - with Beancount](https://lwn.net/Articles/751874/)
    - [Manage your personal finance with beancount](https://web.archive.org/web/20201020052006/https://panavtec.me/manage-personal-finance-beancount)
    - [Managing my personal finances with beancount](https://web.archive.org/web/20201206125102/https://alexjj.com/blog/2016/managing-my-personal-finances-with-beancount/)
    - [Managing Personal Finances using Python](https://sgoel.dev/posts/managing-personal-finances-using-python/)
    - [Moving on to Beancount](https://matze.bloerg.net/posts/moving-on-to-beancount/)
    - [No-Bullshit Beancount Introduction](https://web.archive.org/web/20221119110728/https://blog.leononame.dev/2019/08/beancount/)
    - [Using LLMs to turn scripts into applications](https://djharper.dev/post/2025/08/19/using-llms-to-turn-scripts-into-applications/)
    - [One Number I Trust: Plain-Text Accounting for a Multi-Currency Household](https://lalitm.com/post/one-number-i-trust/)
    - [Building Useful Agents Over Email](https://haulos.com/blog/building-agents-over-email/#accountant) - Pyry Haulos uses Claude Code to turn emailed receipts and bank statements into Beancount pull requests.
- French
    - [Beancount ou la comptabilité pour les hackers](https://cyril.deguet.com/blog/beancount-comptabilite-pour-hackers/)
- Chinese
    - [Beancount —— 命令行复式簿记](https://wzyboy.im/post/1063.html)
    - [使用 Beancount 记录证券投资](https://wzyboy.im/post/1317.html)
    - BYVoid
        - [Beancount复式记账（一）：为什么](https://byvoid.com/zhs/blog/beancount-bookkeeping-1)
        - [Beancount复式记账（二）：借贷记账法](https://byvoid.com/zhs/blog/beancount-bookkeeping-2)
        - [Beancount复式记账（三）：结余与资产](https://byvoid.com/zhs/blog/beancount-bookkeeping-3)
        - [Beancount複式記賬（四）：項目管理](https://byvoid.com/zht/blog/beancount-bookkeeping-4)
    - yishanhe
        - [复式借贷记账法 Beancount (0) - 先导](https://yishanhe.net/beancount-tutorial-0/)
        - [复式借贷记账法 Beancount (1) - 基础知识](https://yishanhe.net/beancount-tutorial-1/)
        - [复式借贷记账法 Beancount (2) - 环境设置](https://yishanhe.net/beancount-tutorial-2/)
        - [复式借贷记账法 Beancount (3) - 房产](https://yishanhe.net/beancount-tutorial-3/)
        - [复式借贷记账法 Beancount (4) - RSU](https://yishanhe.net/beancount-tutorial-4/)
    - [记账神器 Beancount 教程 - 少数派](https://sspai.com/post/59777)
    - [『Beancount指南』复式记账 - Fermi's Blog](https://fermi.ink/posts/2023/05/31/01/)
    - [复式记账工具：Beancount 入门 | val's Blog](https://gaoweix.com/beancount-getting-started/)

## Discussions

- [Another Ledger user's perspective](https://groups.google.com/g/beancount/c/QV4qgpFbtJ8/m/9fSgMw-XGC8J)

## Talks

- [Managing Personal Finances using Python - PyMunich October 2018](https://speakerdeck.com/siddhantgoel/managing-personal-finances-using-python)

## Misc

- [Budgets using Fava](https://fava.pythonanywhere.com/example-with-budgets/)
- [Beancount Oneliner](https://pythonhosted.org/beancount-oneliner/)
- [Reports on portfolio asset allocation in Beancount](https://github.com/ghislainbourgeois/beancount_portfolio_allocation/)
- [Lazy Beancount: Beancount and tools in Docker with an alternative use guide](https://github.com/Evernight/lazy-beancount)
- [jbeancount](https://github.com/jbeancount/jbeancount)
- [GraalPy GraalVM](https://bluetainer.nl/blog/a-graalpy-graalvm-project-with-gradle-beancount-pip-package-java)
