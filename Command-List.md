<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `fw.py` 0.18.2, printed from the tool's own help.

| command | what it does |
|---|---|
| [`init`](#init) | create the data folder |
| [`check`](#check) | safety and freshness checks |
| [`account`](#account) | add, update or list accounts |
| [`balance`](#balance) | record a balance |
| [`import`](#import) | import files the user downloaded |
| [`monarch`](#monarch) | map Monarch account names to finwright accounts |
| [`holding`](#holding) | record one holding |
| [`flow`](#flow) | record a contribution or withdrawal |
| [`config`](#config) | valuation settings |
| [`bond`](#bond) | savings bonds |
| [`networth`](#networth) | net worth report |
| [`history`](#history) | snapshots over time |
| [`allocation`](#allocation) | asset allocation and drift |
| [`fees`](#fees) | weighted expense ratio and fee drag |
| [`returns`](#returns) | money-weighted (XIRR) and time-weighted return for an account |
| [`limits`](#limits) | contribution limits for a year |
| [`benchmark`](#benchmark) | SCF median net worth for an age |
| [`hunt`](#hunt) | track the search for old employer retirement plans |
| [`goal`](#goal) | goals with a target, a date window and a priority class |
| [`market`](#market) | read-only numbers for one ticker from a daily price CSV |
| [`rental`](#rental) | underwrite a rental purchase: NOI, cash flow, cap rate, cash-on-cash |
| [`mail`](#mail) | find retirement-account mentions in exported mail (mbox, eml, jsonl) |
| [`mortgage`](#mortgage) | payoff date, interest left and what a lump sum or extra principal saves |
| [`placement`](#placement) | after-tax result of holding stocks or bonds in the taxable account |
| [`compare`](#compare) | after-tax yield of places a sum could go (savings, Treasuries, I bonds, paying down a loan) |
| [`ipo`](#ipo) | a new listing in numbers: per-share price, market value, revenue multiple, dates after listing |
| [`forward-value`](#forward-value) | a young company's value from revenue years out: mature multiple, discount, survival |
| [`normalize`](#normalize) | a cyclical's operating income from its average margin over a full cycle |
| [`distress`](#distress) | a distressed firm's value weighted by its chance of failing |
| [`position`](#position) | what a single-stock buy would be against the records: concentration, emergency fund, a ladder of limit orders |
| [`redact`](#redact) | mask account numbers and SSNs in a text file |

## Options for every command

```text
usage: fw.py [-h] [--data DATA] [--version]
             {init,check,account,balance,import,monarch,holding,flow,config,bond,networth,history,allocation,fees,returns,limits,benchmark,hunt,goal,market,rental,mail,mortgage,placement,compare,ipo,forward-value,normalize,distress,position,redact} ...

finwright: personal net worth records and checks, kept locally, math in Decimal.

positional arguments:
  {init,check,account,balance,import,monarch,holding,flow,config,bond,networth,history,allocation,fees,returns,limits,benchmark,hunt,goal,market,rental,mail,mortgage,placement,compare,ipo,forward-value,normalize,distress,position,redact}
    init                create the data folder
    check               safety and freshness checks
    account             add, update or list accounts
    balance             record a balance
    import              import files the user downloaded
    monarch             map Monarch account names to finwright accounts
    holding             record one holding
    flow                record a contribution or withdrawal
    config              valuation settings
    bond                savings bonds
    networth            net worth report
    history             snapshots over time
    allocation          asset allocation and drift
    fees                weighted expense ratio and fee drag
    returns             money-weighted (XIRR) and time-weighted return for an account
    limits              contribution limits for a year
    benchmark           SCF median net worth for an age
    hunt                track the search for old employer retirement plans
    goal                goals with a target, a date window and a priority class
    market              read-only numbers for one ticker from a daily price CSV
    rental              underwrite a rental purchase: NOI, cash flow, cap rate, cash-on-cash
    mail                find retirement-account mentions in exported mail (mbox, eml, jsonl)
    mortgage            payoff date, interest left and what a lump sum or extra principal saves
    placement           after-tax result of holding stocks or bonds in the taxable account
    compare             after-tax yield of places a sum could go (savings, Treasuries, I bonds,
                        paying down a loan)
    ipo                 a new listing in numbers: per-share price, market value, revenue multiple,
                        dates after listing
    forward-value       a young company's value from revenue years out: mature multiple, discount,
                        survival
    normalize           a cyclical's operating income from its average margin over a full cycle
    distress            a distressed firm's value weighted by its chance of failing
    position            what a single-stock buy would be against the records: concentration,
                        emergency fund, a ladder of limit orders
    redact              mask account numbers and SSNs in a text file

options:
  -h, --help            show this help message and exit
  --data DATA           data folder (default $FINWRIGHT_DATA or ~/finwright-data)
  --version             show program's version number and exit
```

## init

Create the data folder

<details><summary>Usage and options</summary>

```text
usage: fw.py init [-h] [--allow-git]

options:
  -h, --help   show this help message and exit
  --allow-git
```

</details>

## check

Safety and freshness checks

<details><summary>Usage and options</summary>

```text
usage: fw.py check [-h]

options:
  -h, --help  show this help message and exit
```

</details>

## account

Add, update or list accounts

<details><summary>Usage and options</summary>

```text
usage: fw.py account [-h] {add,update,list} ...

positional arguments:
  {add,update,list}
    add              add an account; never a full account number
    update           rename, retype or re-home an account; --note appends a dated note
    list             list the accounts

options:
  -h, --help         show this help message and exit
```

</details>

## balance

Record a balance

<details><summary>Usage and options</summary>

```text
usage: fw.py balance [-h] {set} ...

positional arguments:
  {set}
    set       record what an account holds or owes on a date

options:
  -h, --help  show this help message and exit
```

</details>

## import

Import files the user downloaded

<details><summary>Usage and options</summary>

```text
usage: fw.py import [-h] {balances,monarch,bofa,ofx,holdings} ...

positional arguments:
  {balances,monarch,bofa,ofx,holdings}
    balances            CSV with date,account,value[,source,method,note]
    monarch             Monarch 'Download account balances' CSV (Date,Balance,Account)
    bofa                Bank of America checking/savings activity CSV (summary + Running Bal.)
    ofx                 QFX or OFX download: bank and card balances, brokerage positions
    holdings            broker or 401k positions CSV

options:
  -h, --help            show this help message and exit
```

</details>

## monarch

Map Monarch account names to finwright accounts

<details><summary>Usage and options</summary>

```text
usage: fw.py monarch [-h] {map} ...

positional arguments:
  {map}
    map       tie a Monarch account name to an account, or list the ties

options:
  -h, --help  show this help message and exit
```

</details>

## holding

Record one holding

<details><summary>Usage and options</summary>

```text
usage: fw.py holding [-h] {set} ...

positional arguments:
  {set}
    set       record one position of an account

options:
  -h, --help  show this help message and exit
```

</details>

## flow

Record a contribution or withdrawal

<details><summary>Usage and options</summary>

```text
usage: fw.py flow [-h] {add} ...

positional arguments:
  {add}
    add       record money put in or taken out, for the returns

options:
  -h, --help  show this help message and exit
```

</details>

## config

Valuation settings

<details><summary>Usage and options</summary>

```text
usage: fw.py config [-h] {set} ...

positional arguments:
  {set}
    set       change one setting, such as a target share or a rate

options:
  -h, --help  show this help message and exit
```

</details>

## bond

Savings bonds

<details><summary>Usage and options</summary>

```text
usage: fw.py bond [-h] {add,refresh,value,rates} ...

positional arguments:
  {add,refresh,value,rates}
    add                 add a savings bond by series, issue month and face value
    refresh             download Treasury values for a month
    value               value every bond for a month
    rates               list the known rates per issue period

options:
  -h, --help            show this help message and exit
```

</details>

## networth

Net worth report

<details><summary>Usage and options</summary>

```text
usage: fw.py networth [-h] [--as-of AS_OF] [--save] [--json] [--percent-only]

options:
  -h, --help      show this help message and exit
  --as-of AS_OF
  --save          write snapshots/DATE.json
  --json
  --percent-only  shares of assets only, no dollars or account names
```

</details>

## history

Snapshots over time

<details><summary>Usage and options</summary>

```text
usage: fw.py history [-h]

options:
  -h, --help  show this help message and exit
```

</details>

## allocation

Asset allocation and drift

<details><summary>Usage and options</summary>

```text
usage: fw.py allocation [-h]

options:
  -h, --help  show this help message and exit
```

</details>

## fees

Weighted expense ratio and fee drag

<details><summary>Usage and options</summary>

```text
usage: fw.py fees [-h] [--account ACCOUNT] [--project] [--growth GROWTH] [--admin-fee ADMIN_FEE]

options:
  -h, --help            show this help message and exit
  --account ACCOUNT
  --project             dollars lost to fees over 10, 20 and 30 years
  --growth GROWTH       assumed yearly return before fees for --project
  --admin-fee ADMIN_FEE
                        plan admin fees in dollars a year (404a-5 disclosure) for --project
```

</details>

## returns

Money-weighted (XIRR) and time-weighted return for an account

<details><summary>Usage and options</summary>

```text
usage: fw.py returns [-h] [--as-of AS_OF] account

positional arguments:
  account

options:
  -h, --help     show this help message and exit
  --as-of AS_OF
```

</details>

## limits

Contribution limits for a year

<details><summary>Usage and options</summary>

```text
usage: fw.py limits [-h] [--year YEAR]

options:
  -h, --help   show this help message and exit
  --year YEAR
```

</details>

## benchmark

SCF median net worth for an age

<details><summary>Usage and options</summary>

```text
usage: fw.py benchmark [-h] [--age AGE]

options:
  -h, --help  show this help message and exit
  --age AGE
```

</details>

## hunt

Track the search for old employer retirement plans

<details><summary>Usage and options</summary>

```text
usage: fw.py hunt [-h] {add,update,list} ...

positional arguments:
  {add,update,list}
    add              start a search for one old employer's plan
    update           record a status, a next step or a note of a search
    list             list the searches and what comes next

options:
  -h, --help         show this help message and exit
```

</details>

## goal

Goals with a target, a date window and a priority class

<details><summary>Usage and options</summary>

```text
usage: fw.py goal [-h] {add,list,check} ...

positional arguments:
  {add,list,check}
    add             add a goal: an amount, a date and the accounts that count towards it
    list            list the goals
    check           seeded Monte Carlo chance of reaching each goal

options:
  -h, --help        show this help message and exit
```

</details>

## market

Read-only numbers for one ticker from a daily price CSV

<details><summary>Usage and options</summary>

```text
usage: fw.py market [-h] {stats,bounce,range,sale,fetch,key} ...

positional arguments:
  {stats,bounce,range,sale,fetch,key}
    stats               returns, volatility, drawdown, gap, IPO distance, volume, moving averages
    bounce              how often a drop of X% was followed by up closes
    range               seeded bootstrap of next-N-day returns from the file's own history
    sale                holding period, gain and wash-sale window of selling a lot
    fetch               download daily prices from Tiingo (read-only, your own key) into the data
                        folder
    key                 save your Tiingo API token in the OS keyring (prompted, never echoed)

options:
  -h, --help            show this help message and exit
```

</details>

## rental

Underwrite a rental purchase: NOI, cash flow, cap rate, cash-on-cash

<details><summary>Usage and options</summary>

```text
usage: fw.py rental [-h] --price PRICE [--value VALUE] --rent RENT --rate RATE [--term TERM]
                    [--down DOWN] --tax-rate TAX_RATE [--repairs REPAIRS]
                    [--appreciation APPRECIATION] [--vacancy VACANCY] [--management MANAGEMENT]
                    [--leasing LEASING] [--maintenance MAINTENANCE] [--insurance INSURANCE]
                    [--utilities UTILITIES] [--hoa HOA] [--lease-rent LEASE_RENT]
                    [--min-dscr MIN_DSCR] [--discount DISCOUNT] [--reserve-months RESERVE_MONTHS]
                    [--financed FINANCED]

options:
  -h, --help            show this help message and exit
  --price PRICE         purchase price
  --value VALUE         fair market value from comps (default the price); cap rate uses it
  --rent RENT           gross monthly rent from rental comps
  --rate RATE           mortgage rate, yearly percent
  --term TERM           loan years (default 30)
  --down DOWN           down payment, percent of price (default 25)
  --tax-rate TAX_RATE   property tax, yearly percent of value
  --repairs REPAIRS     one-time make-ready repairs in cash
  --appreciation APPRECIATION
                        yearly appreciation percent for total return (default 0)
  --vacancy VACANCY     percent of gross rent (default 5)
  --management MANAGEMENT
                        percent of effective rent (default 10, even self-managed)
  --leasing LEASING     months of rent a year for leasing (default 0.5)
  --maintenance MAINTENANCE
                        percent of effective rent (default 5; 3 to 10)
  --insurance INSURANCE
                        yearly percent of value (default 0.5, dated: get a quote)
  --utilities UTILITIES
                        monthly vacancy utilities allowance (default 15, dated)
  --hoa HOA             monthly HOA and other
  --lease-rent LEASE_RENT
                        monthly rent on the signed leases, to check the stated --rent against
  --min-dscr MIN_DSCR   lender minimum debt service coverage (default 1.25)
  --discount DISCOUNT   target discount to value for the max offer (default 10)
  --reserve-months RESERVE_MONTHS
                        months of PITI a lender wants in reserve (default 6)
  --financed FINANCED   financed properties the reserves cover (default 1)
```

</details>

## mail

Find retirement-account mentions in exported mail (mbox, eml, jsonl)

<details><summary>Usage and options</summary>

```text
usage: fw.py mail [-h] {scan,sender,report} ...

positional arguments:
  {scan,sender,report}
    scan                read exported mail and keep what mentions a retirement account
    sender              name the institution behind a sender domain (kept in the data folder)
    report              mentions grouped by institution, with plans, account endings and links

options:
  -h, --help            show this help message and exit
```

</details>

## mortgage

Payoff date, interest left and what a lump sum or extra principal saves

<details><summary>Usage and options</summary>

```text
usage: fw.py mortgage [-h] --rate RATE [--payment PAYMENT] [--original ORIGINAL] [--term TERM]
                      [--balance BALANCE] [--account ACCOUNT] [--extra EXTRA] [--lump LUMP]
                      [--as-of AS_OF]

options:
  -h, --help           show this help message and exit
  --rate RATE          yearly rate in percent, e.g. 3.875
  --payment PAYMENT    monthly principal and interest, without escrow
  --original ORIGINAL  original loan amount, to work out the scheduled payment
  --term TERM          original term in months, e.g. 360
  --balance BALANCE    principal left (default: the mortgage account's latest balance)
  --account ACCOUNT
  --extra EXTRA        extra principal each month
  --lump LUMP          a one-time prepayment now
  --as-of AS_OF
```

</details>

## placement

After-tax result of holding stocks or bonds in the taxable account

<details><summary>Usage and options</summary>

```text
usage: fw.py placement [-h] --years YEARS --stock-return STOCK_RETURN --dividend DIVIDEND
                       --bond-return BOND_RETURN --cap-gains CAP_GAINS --income INCOME
                       [--shelter {deferred,roth}]
                       amount

positional arguments:
  amount                dollars on each side

options:
  -h, --help            show this help message and exit
  --years YEARS
  --stock-return STOCK_RETURN
                        yearly, with dividends, e.g. 0.07
  --dividend DIVIDEND   yearly dividend yield, e.g. 0.015
  --bond-return BOND_RETURN
                        yearly, e.g. 0.04
  --cap-gains CAP_GAINS
                        tax rate on dividends and gains, e.g. 0.15
  --income INCOME       tax rate on bond interest and deferred withdrawals, e.g. 0.22
  --shelter {deferred,roth}
```

</details>

## compare

After-tax yield of places a sum could go (savings, Treasuries, I bonds, paying down a loan)

<details><summary>Usage and options</summary>

```text
usage: fw.py compare [-h] --option OPTION [--years YEARS] [--federal FEDERAL] [--state STATE]
                     amount

positional arguments:
  amount

options:
  -h, --help         show this help message and exit
  --option OPTION    NAME=RATE[:none|full|federal|deductible], or ibond; repeat for each
  --years YEARS
  --federal FEDERAL  marginal federal rate (default: config after_tax_rate)
  --state STATE      marginal state rate, e.g. 0.05
```

</details>

## ipo

A new listing in numbers: per-share price, market value, revenue multiple, dates after listing

<details><summary>Usage and options</summary>

```text
usage: fw.py ipo [-h] [--valuation VALUATION [VALUATION ...]] [--price PRICE [PRICE ...]]
                 [--shares SHARES] [--revenue REVENUE] [--revenue-q REVENUE_Q] [--offer OFFER]
                 [--list-date LIST_DATE] [--lockup-days LOCKUP_DAYS] [--net-debt NET_DEBT]

options:
  -h, --help            show this help message and exit
  --valuation VALUATION [VALUATION ...]
                        company values: 1.5T 2T
  --price PRICE [PRICE ...]
                        per-share prices (the prospectus range: 120 140)
  --shares SHARES       shares outstanding after the offering, from the prospectus: 12.5B
  --revenue REVENUE     revenue for a year: 67B
  --revenue-q REVENUE_Q
                        latest quarter's revenue, annualised x 4: 16.8B
  --offer OFFER         the offer price, to show each price against it
  --list-date LIST_DATE
                        first trading day, for the quiet period and lock-up dates
  --lockup-days LOCKUP_DAYS
  --net-debt NET_DEBT   debt minus cash, from the prospectus (net cash: --net-debt=-20M), to add
                        enterprise value to revenue
```

</details>

## forward-value

A young company's value from revenue years out: mature multiple, discount, survival

<details><summary>Usage and options</summary>

```text
usage: fw.py forward-value [-h] --revenue REVENUE --multiple MULTIPLE [--years YEARS] --rate RATE
                           [--survival SURVIVAL] [--cash CASH] [--debt DEBT] [--shares SHARES]

options:
  -h, --help           show this help message and exit
  --revenue REVENUE    expected revenue in the forward year: 483M
  --multiple MULTIPLE  enterprise value to revenue of mature peers today: 1.55
  --years YEARS
  --rate RATE          yearly discount rate: 0.10
  --survival SURVIVAL  chance it survives to that year: 0.67
  --cash CASH          cash today
  --debt DEBT          debt today
  --shares SHARES      share count, for a per-share value
```

</details>

## normalize

A cyclical's operating income from its average margin over a full cycle

<details><summary>Usage and options</summary>

```text
usage: fw.py normalize [-h] --revenue REVENUE --margins MARGINS

options:
  -h, --help         show this help message and exit
  --revenue REVENUE  current revenue: 40B
  --margins MARGINS  yearly operating margins, oldest first: 0.12,0.08,-0.02
```

</details>

## distress

A distressed firm's value weighted by its chance of failing

<details><summary>Usage and options</summary>

```text
usage: fw.py distress [-h] --going-concern GOING_CONCERN --p-fail P_FAIL
                      --sale-proceeds SALE_PROCEEDS

options:
  -h, --help            show this help message and exit
  --going-concern GOING_CONCERN
                        value if it survives: 900M
  --p-fail P_FAIL       chance it fails: 0.3
  --sale-proceeds SALE_PROCEEDS
                        what a distress sale would fetch: 300M
```

</details>

## position

What a single-stock buy would be against the records: concentration, emergency fund, a ladder of limit orders

<details><summary>Usage and options</summary>

```text
usage: fw.py position [-h] [--symbol SYMBOL] [--monthly-spend MONTHLY_SPEND]
                      [--emergency-months EMERGENCY_MONTHS] [--price PRICE]
                      [--below BELOW [BELOW ...]] [--fractional] [--as-of AS_OF]
                      amount

positional arguments:
  amount

options:
  -h, --help            show this help message and exit
  --symbol SYMBOL       ticker, to add what is already held
  --monthly-spend MONTHLY_SPEND
                        monthly spending, to check the emergency fund after the buy
  --emergency-months EMERGENCY_MONTHS
  --price PRICE         reference price for the ladder
  --below BELOW [BELOW ...]
                        percents below --price, one limit order each: 0 10 20
  --fractional          the broker sells fractional shares
  --as-of AS_OF
```

</details>

## redact

Mask account numbers and SSNs in a text file

<details><summary>Usage and options</summary>

```text
usage: fw.py redact [-h] [--out OUT] file

positional arguments:
  file

options:
  -h, --help  show this help message and exit
  --out OUT
```

</details>

## account add

Add an account; never a full account number

<details><summary>Usage and options</summary>

```text
usage: fw.py account add [-h] --type TYPE [--name NAME] [--institution INSTITUTION]
                         [--last4 LAST4] [--notes NOTES]
                         id

positional arguments:
  id

options:
  -h, --help            show this help message and exit
  --type TYPE
  --name NAME
  --institution INSTITUTION
  --last4 LAST4
  --notes NOTES
```

</details>

## account update

Rename, retype or re-home an account; --note appends a dated note

<details><summary>Usage and options</summary>

```text
usage: fw.py account update [-h] [--type TYPE] [--name NAME] [--institution INSTITUTION]
                            [--last4 LAST4] [--note NOTE]
                            id

positional arguments:
  id

options:
  -h, --help            show this help message and exit
  --type TYPE
  --name NAME
  --institution INSTITUTION
  --last4 LAST4
  --note NOTE
```

</details>

## account list

List the accounts

<details><summary>Usage and options</summary>

```text
usage: fw.py account list [-h]

options:
  -h, --help  show this help message and exit
```

</details>

## balance set

Record what an account holds or owes on a date

<details><summary>Usage and options</summary>

```text
usage: fw.py balance set [-h] [--as-of AS_OF] [--source SOURCE] [--method METHOD] [--note NOTE]
                         account value

positional arguments:
  account
  value

options:
  -h, --help       show this help message and exit
  --as-of AS_OF
  --source SOURCE
  --method METHOD
  --note NOTE
```

</details>

## import balances

CSV with date,account,value\[,source,method,note\]

<details><summary>Usage and options</summary>

```text
usage: fw.py import balances [-h] [--source SOURCE] file

positional arguments:
  file

options:
  -h, --help       show this help message and exit
  --source SOURCE
```

</details>

## import monarch

Monarch 'Download account balances' CSV (Date,Balance,Account)

<details><summary>Usage and options</summary>

```text
usage: fw.py import monarch [-h] [--all] [--skip-unmapped] [--dry-run] file

positional arguments:
  file

options:
  -h, --help       show this help message and exit
  --all            every dated row, not just the newest per account
  --skip-unmapped
  --dry-run
```

</details>

## import bofa

Bank of America checking/savings activity CSV (summary + Running Bal.)

<details><summary>Usage and options</summary>

```text
usage: fw.py import bofa [-h] [--monthly] [--dry-run] file account

positional arguments:
  file
  account

options:
  -h, --help  show this help message and exit
  --monthly   also record each month's last running balance
  --dry-run
```

</details>

## import ofx

QFX or OFX download: bank and card balances, brokerage positions

<details><summary>Usage and options</summary>

```text
usage: fw.py import ofx [-h] [--account ACCOUNT] [--classes CLASSES] [--dry-run] file

positional arguments:
  file

options:
  -h, --help         show this help message and exit
  --account ACCOUNT  the account, when the file holds one statement and no last 4 matches
  --classes CLASSES  SYM=class,SYM=class for brokerage positions
  --dry-run
```

</details>

## import holdings

Broker or 401k positions CSV

<details><summary>Usage and options</summary>

```text
usage: fw.py import holdings [-h] --account ACCOUNT --as-of AS_OF [--symbol-col SYMBOL_COL]
                             [--value-col VALUE_COL] [--units-col UNITS_COL]
                             [--class-col CLASS_COL] [--classes CLASSES] [--set-balance]
                             file

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --account ACCOUNT
  --as-of AS_OF
  --symbol-col SYMBOL_COL
  --value-col VALUE_COL
  --units-col UNITS_COL
  --class-col CLASS_COL
  --classes CLASSES     SYM=class,SYM=class
  --set-balance         also record the sum as the account balance
```

</details>

## monarch map

Tie a Monarch account name to an account, or list the ties

<details><summary>Usage and options</summary>

```text
usage: fw.py monarch map [-h] [name] [account]

positional arguments:
  name
  account

options:
  -h, --help  show this help message and exit
```

</details>

## holding set

Record one position of an account

<details><summary>Usage and options</summary>

```text
usage: fw.py holding set [-h] --asset-class ASSET_CLASS [--units UNITS]
                         [--expense-ratio EXPENSE_RATIO] [--as-of AS_OF]
                         account symbol value

positional arguments:
  account
  symbol
  value

options:
  -h, --help            show this help message and exit
  --asset-class ASSET_CLASS
  --units UNITS
  --expense-ratio EXPENSE_RATIO
                        decimal, 0.0004 for 0.04%
  --as-of AS_OF
```

</details>

## flow add

Record money put in or taken out, for the returns

<details><summary>Usage and options</summary>

```text
usage: fw.py flow add [-h] --date DATE [--kind KIND] [--note NOTE] account amount

positional arguments:
  account
  amount       positive = money into the account, negative = out

options:
  -h, --help   show this help message and exit
  --date DATE
  --kind KIND
  --note NOTE
```

</details>

## config set

Change one setting, such as a target share or a rate

<details><summary>Usage and options</summary>

```text
usage: fw.py config set [-h] key value

positional arguments:
  key
  value

options:
  -h, --help  show this help message and exit
```

</details>

## bond add

Add a savings bond by series, issue month and face value

<details><summary>Usage and options</summary>

```text
usage: fw.py bond add [-h] --series SERIES --issue ISSUE --denomination DENOMINATION [--id ID]
                      [--note NOTE]

options:
  -h, --help            show this help message and exit
  --series SERIES
  --issue ISSUE         YYYY-MM
  --denomination DENOMINATION
  --id ID
  --note NOTE
```

</details>

## bond refresh

Download Treasury values for a month

<details><summary>Usage and options</summary>

```text
usage: fw.py bond refresh [-h] [--month MONTH]

options:
  -h, --help     show this help message and exit
  --month MONTH
```

</details>

## bond value

Value every bond for a month

<details><summary>Usage and options</summary>

```text
usage: fw.py bond value [-h] [--month MONTH]

options:
  -h, --help     show this help message and exit
  --month MONTH
```

</details>

## bond rates

List the known rates per issue period

<details><summary>Usage and options</summary>

```text
usage: fw.py bond rates [-h]

options:
  -h, --help  show this help message and exit
```

</details>

## hunt add

Start a search for one old employer's plan

<details><summary>Usage and options</summary>

```text
usage: fw.py hunt add [-h] --employer EMPLOYER [--years YEARS] [--plan PLAN] [--ein EIN]
                      [--recordkeeper RECORDKEEPER] [--next NEXT] [--note NOTE]
                      id

positional arguments:
  id

options:
  -h, --help            show this help message and exit
  --employer EMPLOYER
  --years YEARS         employment years, e.g. 2011-2014
  --plan PLAN
  --ein EIN
  --recordkeeper RECORDKEEPER
  --next NEXT           the next step, e.g. 'call Empower, ask for 1099-R'
  --note NOTE
```

</details>

## hunt update

Record a status, a next step or a note of a search

<details><summary>Usage and options</summary>

```text
usage: fw.py hunt update [-h]
                         [--status {cashed_out,closed,found,merged,no_plan,rolled_over,searching,to_search,unclaimed}]
                         [--years YEARS] [--plan PLAN] [--ein EIN] [--recordkeeper RECORDKEEPER]
                         [--account ACCOUNT] [--next NEXT] [--note NOTE]
                         id

positional arguments:
  id

options:
  -h, --help            show this help message and exit
  --status {cashed_out,closed,found,merged,no_plan,rolled_over,searching,to_search,unclaimed}
  --years YEARS
  --plan PLAN
  --ein EIN
  --recordkeeper RECORDKEEPER
  --account ACCOUNT     the fw.py account the money is now in
  --next NEXT           the next step; replaces the default hint
  --note NOTE
```

</details>

## hunt list

List the searches and what comes next

<details><summary>Usage and options</summary>

```text
usage: fw.py hunt list [-h]

options:
  -h, --help  show this help message and exit
```

</details>

## goal add

Add a goal: an amount, a date and the accounts that count towards it

<details><summary>Usage and options</summary>

```text
usage: fw.py goal add [-h] [--name NAME] --target TARGET --by BY [--earliest EARLIEST]
                      --class {essential,important,aspirational} [--accounts ACCOUNTS]
                      [--monthly MONTHLY] [--note NOTE]
                      id

positional arguments:
  id

options:
  -h, --help            show this help message and exit
  --name NAME
  --target TARGET       amount in today's dollars
  --by BY               latest date the money is needed
  --earliest EARLIEST   earliest date it may be needed (default --by)
  --class {essential,important,aspirational}
  --accounts ACCOUNTS   id[:share],... e.g. savings:0.5,brokerage
  --monthly MONTHLY     planned saving toward it per month
  --note NOTE
```

</details>

## goal list

List the goals

<details><summary>Usage and options</summary>

```text
usage: fw.py goal list [-h]

options:
  -h, --help  show this help message and exit
```

</details>

## goal check

Seeded Monte Carlo chance of reaching each goal

<details><summary>Usage and options</summary>

```text
usage: fw.py goal check [-h] [--paths PATHS] [--seed SEED] [--assume ASSUME]

options:
  -h, --help       show this help message and exit
  --paths PATHS
  --seed SEED
  --assume ASSUME  class=return:volatility, repeatable
```

</details>

## market stats

Returns, volatility, drawdown, gap, IPO distance, volume, moving averages

<details><summary>Usage and options</summary>

```text
usage: fw.py market stats [-h] [--symbol SYMBOL] [--ipo-price IPO_PRICE]
                          [--after-hours AFTER_HOURS]
                          prices

positional arguments:
  prices                CSV with date and close columns

options:
  -h, --help            show this help message and exit
  --symbol SYMBOL
  --ipo-price IPO_PRICE
  --after-hours AFTER_HOURS
                        an after-hours price to compare with the last close
```

</details>

## market bounce

How often a drop of X% was followed by up closes

<details><summary>Usage and options</summary>

```text
usage: fw.py market bounce [-h] --drop DROP [--benchmark BENCHMARK] [--symbol SYMBOL] prices

positional arguments:
  prices

options:
  -h, --help            show this help message and exit
  --drop DROP           percent fall in one day, e.g. 5
  --benchmark BENCHMARK
                        a second price CSV, e.g. a broad index fund
  --symbol SYMBOL
```

</details>

## market range

Seeded bootstrap of next-N-day returns from the file's own history

<details><summary>Usage and options</summary>

```text
usage: fw.py market range [-h] [--days DAYS] [--paths PATHS] [--seed SEED] [--symbol SYMBOL]
                          prices

positional arguments:
  prices

options:
  -h, --help       show this help message and exit
  --days DAYS
  --paths PATHS
  --seed SEED
  --symbol SYMBOL
```

</details>

## market sale

Holding period, gain and wash-sale window of selling a lot

<details><summary>Usage and options</summary>

```text
usage: fw.py market sale [-h] --bought BOUGHT --cost COST --shares SHARES --price PRICE
                         [--sold SOLD] [--bought-again BOUGHT_AGAIN [BOUGHT_AGAIN ...]]

options:
  -h, --help            show this help message and exit
  --bought BOUGHT
  --cost COST           cost per share
  --shares SHARES
  --price PRICE         sale price per share
  --sold SOLD           sale date (default today)
  --bought-again BOUGHT_AGAIN [BOUGHT_AGAIN ...]
                        dates of other purchases of the same security
```

</details>

## market fetch

Download daily prices from Tiingo (read-only, your own key) into the data folder

<details><summary>Usage and options</summary>

```text
usage: fw.py market fetch [-h] [--years YEARS] [--start START] [--end END] [--out OUT] [--replace]
                          symbol

positional arguments:
  symbol

options:
  -h, --help     show this help message and exit
  --years YEARS  how far back when --start is not given (default 5)
  --start START
  --end END      default today
  --out OUT      CSV to write (default <data>/markets/<SYMBOL>.csv)
  --replace      drop cached days older than this pull
```

</details>

## market key

Save your Tiingo API token in the OS keyring (prompted, never echoed)

<details><summary>Usage and options</summary>

```text
usage: fw.py market key [-h] [--delete]

options:
  -h, --help  show this help message and exit
  --delete
```

</details>

## mail scan

Read exported mail and keep what mentions a retirement account

<details><summary>Usage and options</summary>

```text
usage: fw.py mail scan [-h] [--mailbox MAILBOX] [--me ME [ME ...]] [--since SINCE]
                       paths [paths ...]

positional arguments:
  paths              mbox, .eml or .jsonl files, or folders of them

options:
  -h, --help         show this help message and exit
  --mailbox MAILBOX  label for these messages, e.g. the address they came from
  --me ME [ME ...]   the user's own addresses, so their sent mail is marked 'sent'
  --since SINCE      skip mail before this date
```

</details>

## mail sender

Name the institution behind a sender domain (kept in the data folder)

<details><summary>Usage and options</summary>

```text
usage: fw.py mail sender [-h] domain institution

positional arguments:
  domain
  institution

options:
  -h, --help   show this help message and exit
```

</details>

## mail report

Mentions grouped by institution, with plans, account endings and links

<details><summary>Usage and options</summary>

```text
usage: fw.py mail report [-h] [--institution INSTITUTION] [--all] [--limit LIMIT]

options:
  -h, --help            show this help message and exit
  --institution INSTITUTION
  --all                 every message, not only transfers, tax forms, statements and the user's
                        own mail
  --limit LIMIT
```

</details>
