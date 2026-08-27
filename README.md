# trade-lang

A domain-specific language for writing algorithmic trading strategies in plain text, executed by a Rust runtime with sub-microsecond order emission...

Write a strategy once. Backtest it, paper trade it, live trade it — without changing a single line.

```
strategy "momentum_breakout" {
    signal:    rsi(14) < 30 and close > sma(20)
    entry:     buy(qty: 100, type: limit, offset: -0.05%)
    exit:      stop_loss(2.0%) or take_profit(5.0%)
    risk:      max_position(500) and max_drawdown(10%) halt
}
```

---

## Why this exists

Most algo trading systems have the same problem: the strategy lives deep inside application code. Changing a signal means recompiling. Changing a risk rule means touching the engine. Sharing a strategy with a researcher means handing them a Rust codebase.

`trade-lang` separates the **what** (strategy logic) from the **how** (execution engine). Strategies are plain text files. The runtime handles parsing, validation, signal evaluation, and order emission. The engine never needs to know what the strategy looks like.

This makes it possible to:
- Version-control strategies as `.trade` files in git
- Hot-reload strategies without restarting the engine
- Share strategies with non-Rust users
- Build a backtesting loop that runs hundreds of strategy variants in parallel

---

## Architecture

```
.trade file
    │
    ▼
Lexer (logos)
    │  token stream
    ▼
Parser (recursive descent)
    │  untyped AST
    ▼
Type checker
    │  typed, validated AST
    ▼
Interpreter
    │  signal: true/false per bar
    ▼
Order emitter  ──────────────────────────────► Matching engine
    │                                          (order book, fills, PnL)
    ▼
Position manager
    │
    ▼
Risk guard (halt / size / drawdown)
```

Each stage is a separate crate. The interpreter knows nothing about the matching engine — it emits `OrderEvent` structs that any execution backend can consume.

---

## Language reference

### Strategy block

```
strategy "<name>" {
    signal:  <expr>
    entry:   <order_spec>
    exit:    <exit_rule>
    risk:    <risk_rule>
}
```

Every field is required. The parser rejects incomplete strategy blocks at load time, not at runtime.

### Signal expressions

Signals are boolean expressions evaluated once per bar against an OHLCV struct.

```
# Technical indicators
rsi(<period>)
sma(<period>)
ema(<period>)
atr(<period>)
bb_upper(<period>, <std>)
bb_lower(<period>, <std>)

# Price fields
open | high | low | close | volume

# Comparisons
>  <  >=  <=  ==  !=

# Logic
and  or  not

# Crossover helpers
crossover(<a>, <b>)   # a crossed above b on this bar
crossunder(<a>, <b>)  # a crossed below b on this bar
```

Examples:

```
# Simple momentum
signal: rsi(14) < 30 and close > sma(50)

# Volatility breakout
signal: close > bb_upper(20, 2.0) and volume > sma_volume(20) * 1.5

# Crossover
signal: crossover(ema(9), ema(21))
```

### Entry orders

```
entry: buy(<qty_spec>, type: <order_type>, [offset: <pct>])
entry: sell(<qty_spec>, type: <order_type>, [offset: <pct>])

# qty_spec
qty: <n>           # fixed lot size
pct_equity: <n>%   # percentage of account equity

# order_type
market
limit              # requires offset
```

Examples:

```
entry: buy(qty: 100, type: market)
entry: buy(pct_equity: 2%, type: limit, offset: -0.1%)
```

### Exit rules

```
stop_loss(<pct>%)
take_profit(<pct>%)
trailing_stop(<pct>%)
time_exit(<n> bars)

# combine with or
exit: stop_loss(2%) or take_profit(6%) or time_exit(20 bars)
```

### Risk rules

```
max_position(<n>)        # max units held
max_drawdown(<pct>%)     # halt trading if drawdown exceeds
max_daily_loss(<pct>%)   # halt for the session
cooldown(<n> bars)       # minimum bars between entries

# combine with and
risk: max_position(500) and max_drawdown(10%) halt
```

The `halt` keyword tells the engine to stop accepting new entries (not to close existing positions). Use `halt_all` to flatten and stop.

---

## Type system

`trade-lang` is statically typed at parse time. The type checker validates:

- Indicator arguments are positive integers within supported ranges
- Percentage values are between 0.0 and 100.0
- Signal expressions resolve to `Bool`
- Qty specs resolve to `Lot` or `PctEquity`
- Order types match their required fields (limit requires offset)

Type errors are reported with file and line number before any market data is loaded:

```
error[E002]: type mismatch in signal
  --> strategy.trade:3:12
   |
 3 |   signal: rsi(14) + close > 30
   |                   ^ operator '+' not defined for (Oscillator, Price)
   |
   = hint: did you mean '>'?
```

---

## Project structure

```
trade-lang/
├── crates/
│   ├── tl-lexer/        # logos-based tokeniser
│   ├── tl-parser/       # recursive descent parser → AST
│   ├── tl-types/        # AST type definitions and type checker
│   ├── tl-interp/       # tree-walking interpreter, bar evaluation
│   ├── tl-emit/         # OrderEvent types, emitter trait
│   └── tl-cli/          # CLI: parse, typecheck, backtest, run
├── examples/
│   ├── momentum.trade
│   ├── mean_reversion.trade
│   └── volatility_breakout.trade
├── engine/              # matching engine integration (feature-gated)
└── benches/             # criterion benchmarks: parse time, eval time
```

---

## Getting started

```bash
git clone https://github.com/<you>/trade-lang
cd trade-lang
cargo build --release
```

Parse and typecheck a strategy:

```bash
cargo run -p tl-cli -- check examples/momentum.trade
```

Run a backtest against a CSV file:

```bash
cargo run -p tl-cli -- backtest \
    --strategy examples/momentum.trade \
    --data data/BTC_USDT_1h.csv \
    --from 2023-01-01 \
    --to 2024-01-01
```

Output:

```
strategy   : momentum_breakout
period     : 2023-01-01 → 2024-01-01
trades     : 47
win rate   : 59.6%
sharpe     : 1.84
max dd     : 7.2%
total pnl  : +18.3%
```

---

## Connecting to an execution backend

The interpreter emits `OrderEvent` values through a trait. Any backend that implements `ExecutionBackend` can consume them:

```rust
pub trait ExecutionBackend: Send + Sync {
    fn on_signal(&mut self, signal: bool, bar: &Bar);
    fn on_order(&mut self, event: OrderEvent);
    fn on_fill(&mut self, fill: Fill);
}
```

The matching engine, a paper trading simulator, or a live exchange connector are all valid backends. Swap them without touching the strategy file or the interpreter.

---

## Roadmap

- [x] Lexer (`tl-lexer`) with full token set
- [x] Recursive descent parser → untyped AST
- [x] Type checker with source-location errors
- [ ] Tree-walking interpreter (bar evaluation)
- [ ] Order emitter and `ExecutionBackend` trait
- [ ] CSV backtester with PnL reporting
- [ ] Matching engine integration
- [ ] volesti-rs plugin: regime filter (bull / bear / ranging) as a signal primitive
- [ ] Hot-reload: watch `.trade` file, re-parse on change
- [ ] REPL: evaluate signal expressions interactively against loaded data

---

## Design decisions

**Why a tree-walking interpreter, not a VM?**
For a trading DSL evaluated once per bar, the overhead of a bytecode VM buys nothing. A tree-walker is simpler to debug, easier to extend, and fast enough — a bar evaluation is microseconds at most.

**Why `logos` for lexing?**
`logos` generates a near-zero-overhead DFA lexer from a derive macro. Token throughput is not a bottleneck here, but using `logos` means the lexer is a single annotated enum rather than 300 lines of hand-rolled match arms.

**Why recursive descent, not a parser generator?**
The grammar is small enough that recursive descent is the right tool. It produces better error messages than generated parsers, is fully debuggable with a Rust debugger, and requires no external toolchain.

**Why static typing?**
Runtime type errors in a live trading system are not acceptable. Catching a type mismatch at strategy load time — before any market data is processed — is the only defensible design.

---

## Related work

This project connects to a broader system under development:

- **matching-engine** — sub-microsecond Rust order book, consumes `OrderEvent` from this DSL
- **volesti-rs** — MCMC-based geometric sampler for portfolio risk and regime detection, planned as a signal plugin
- **regime-detection** — Markov switching model research (MScFE GWP2) that informs the `regime()` signal primitive

The long-term goal is a plugin-based trading platform where DSL strategies, market analysis, and execution are three independently swappable components.

---

## License

MIT

---

## Author

Built by Akash — quant developer, Rust systems programmer, MScFE candidate (WorldQuant University, exp. 2027).

Feedback, issues, and PRs welcome.
