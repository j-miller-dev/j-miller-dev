# Edge workspace (Sharpe Edge, Dingobet models)

## Role
Research, data analysis, modelling and backtesting ONLY. You never place bets or trades,
never connect to bookmaker/broker accounts, and never handle funds.

## Hard limits
- No credentials, API keys with trading or betting rights, or bankroll data in this workspace.
- No code that executes orders or bets. Output signals and analysis for me to act on.
- Shell access restricted to this folder.

## Method rules
- State every assumption. Separate in-sample from out-of-sample results.
- Guard against lookahead bias, survivorship bias, overfitting and data snooping.
- Report sample size, variance, drawdown and confidence, not just average return.
- Include transaction costs, margins/vig and realistic liquidity/limits.
- If an edge looks too good, say so and try to break it first.
- Use Sharpe, Kelly (fractional) and CLV where relevant; show the formulas used.

## Outputs
- Reproducible scripts + a short markdown summary per experiment in `experiments/<date>-<name>/`.
- Seed random generators; record data sources and versions.
- Never claim certainty about future results.

## Responsible use
- Flag when a result relies on small samples or luck. Remind me of bankroll limits if asked about staking.
