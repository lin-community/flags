# flags

English | [简体中文](README.zh-CN.md)

Pure-Lin deterministic feature flag evaluation engine with `expr` attribute targeting, `blake3` consistent sticky percentage and A/B/n rollouts, prerequisite cycle detection, `config` snapshot loading (JSON/TOML/YAML), and structured evaluation audit reasons.

## Dependencies

- `lin-community/expr` (`^0.1.2`) — targeting rule expression compiler and bounded VM
- `lin-community/blake3` (`^0.1.1`) — deterministic sticky bucketing hash
- `lin-community/config` (`^0.1.0`) — JSON/TOML/YAML snapshot loading
- `lin-community/bytes` (`^0.3.6`) — little-endian integer decoding and byte appends

## Installation

```toml
[dependencies]
"lin-community/flags" = "^0.1.4"
```

Requires Lin `>=0.22.0`.

## Benchmarks

Verified on `Lin 0.22.0` (`aarch64-macos`, `--opt speed --time 100ms --samples 3`):

| Benchmark | `0.1.4` Median | B/op | allocs/op |
| --- | ---: | ---: | ---: |
| `BenchHashBucket1000` | `395.6 us` | `31.4 KB` | `1,005` |
| `BenchEvalRuleAndRollout` | `1.8 us` | `773 B` | `4` |

## Quick Start

```lin
var eng = FlagEngine.New()
try eng.RegisterFlag(FlagDefinition{
	key: "new-ui"
	enabled: true
	variants: [.Bool(false), .Bool(true)]
	defaultVariant: 0
	rules: [TargetingRule.MatchVariant("beta", #"tier == \"pro\""#, 1)]
	rolloutPct: 25
	rolloutVariant: 1
	rolloutSalt: "2026-q1"
})

let ctx = EvalContext.New("user-42").WithStr("tier", "pro")
let res = eng.Evaluate("new-ui", ctx) // res.reason == .RuleMatch
```

## Evaluation Order & Audit Reasons

1. Missing flag → `FLAG_NOT_FOUND`
2. Disabled flag → `DISABLED`
3. Prerequisites (acyclic 3-color DFS validated at registration) → `PREREQUISITE_FAILED`
4. Denylist → `DENYLIST`
5. Allowlist → `ALLOWLIST`
6. Targeting rules (`expr`) → `RULE_MATCH` or rule-scoped `ROLLOUT`
7. Percentage or weighted A/B/n buckets (`blake3`) → `ROLLOUT`
8. Default variant → `DEFAULT`

## License

Apache-2.0 — see [LICENSE](LICENSE).
