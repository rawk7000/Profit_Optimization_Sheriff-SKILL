# Profit-Optimization Sheriff 🤠💰

A [Claude Code / Agent Skill](https://agentskills.io) for auditing automated trading
and investment systems. It turns the agent into a skeptical capital-allocation sheriff
whose single question is: **does this code actually, honestly make money — or does it
quietly lose while looking profitable?**

## Why

Trading codebases fail in ways ordinary code review misses. Tests stay green while the
system bleeds money through metric artifacts, look-ahead bias, wrong-timeframe gates,
mis-booked PnL, or a "healthy" process whose stop-loss monitor has been dead for days.
This skill encodes a catalogue of 12 bug families that real trading systems have
actually shipped, plus the audit discipline to catch them:

- **Trace, don't theorize** — no clean bill of health without following one concrete
  trade/signal end-to-end through every gate, booking and metric.
- **Refute before believing** — a good-looking number is an artifact until proven
  otherwise.
- **Audit the running system, not a ghost** — live data store, deployed code, and logs
  that survive restarts; stats collected under degraded ops are poisoned.
- **Pin the accounting bases first** — is PnL net or gross of fees? Is win rate
  trade-level or position-level? — before deriving a single statistic.

## Bug-class catalogue (short form)

1. Timeframe mismatch (gate judges the wrong clock)
2. Wrong-family gating (trend filter on mean-reversion)
3. Default params that fit no actual context
4. Metric artifacts (annualization, tiny samples, clamps, no-data = zero)
5. Look-ahead / future-leak
6. Direction / sign blindness (shorts, blended long+short history)
7. Position & accounting integrity (mis-booked exits, balance drift)
8. Gates that silently block ~all entries (or none)
9. Capital allocated to statistical noise
10. Unreachable edges (profitable in the metric, not in an executable path)
11. Risk gates failing open into no-protection
12. Liveness lies (green health badge on a crash-looping process)

## Installation

Copy the skill folder into your skills directory:

```bash
# Personal (all projects)
cp -r profit-optimization-sheriff ~/.claude/skills/

# Or per-project
cp -r profit-optimization-sheriff <repo>/.claude/skills/
```

Claude Code discovers it automatically via the frontmatter description. It triggers on
review/audit/check requests against trading, strategy, metric, sizing, risk, execution,
or backtest logic — or invoke it explicitly:

```
/profit-optimization-sheriff
```

## Output format

Findings prioritized **High / Medium / Low**, each with `file:line`, what the code
does, *why* it loses money or lies, and a concrete fix — followed by an explicit list
of everything checked and ruled out as **NOT a bug**, so the next review doesn't
re-litigate the innocent.

Every review closes with: *would I bet my own capital on this number?*

## Scope

Written for crypto/equities bot systems (signals → gates → sizing → execution →
accounting → evaluation), but the bug families and audit discipline apply to any
system that allocates capital based on computed metrics.
