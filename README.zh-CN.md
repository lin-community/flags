# flags

[English](README.md) | 简体中文

纯 Lin 确定性特性开关求值引擎，集成 `expr` 属性定向规则、`blake3` 一致性粘性百分比/AB 分桶、前置依赖环检测、`config` 快照加载（JSON/TOML/YAML）以及完整求值审计原因。

## 依赖

- `lin-community/expr` (`^0.1.2`) — 定向规则表达式编译与有界 VM 执行
- `lin-community/blake3` (`^0.1.1`) — 确定性粘性分桶哈希
- `lin-community/config` (`^0.1.0`) — JSON/TOML/YAML 快照加载
- `lin-community/bytes` (`^0.3.6`) — 小端整数读取与字节拼接

## 安装

```toml
[dependencies]
"lin-community/flags" = "^0.1.4"
```

需要 Lin `>=0.22.0`。

## 基准测试

在 `Lin 0.22.0`（`aarch64-macos`，`--opt speed --time 100ms --samples 3`）上实测：

| 基准项 | `0.1.4` 中位数 | B/op | allocs/op |
| --- | ---: | ---: | ---: |
| `BenchHashBucket1000` | `395.6 us` | `31.4 KB` | `1,005` |
| `BenchEvalRuleAndRollout` | `1.8 us` | `773 B` | `4` |

## 快速开始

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

## 求值顺序与审计原因

1. 开关不存在 → `FLAG_NOT_FOUND`
2. 开关已禁用 → `DISABLED`
3. 前置依赖检查（注册时三色 DFS 环检测）→ `PREREQUISITE_FAILED`
4. 黑名单 → `DENYLIST`
5. 白名单 → `ALLOWLIST`
6. 定向规则（`expr`）→ `RULE_MATCH` 或规则级 `ROLLOUT`
7. 百分比或加权 A/B/n 分桶（`blake3`）→ `ROLLOUT`
8. 默认变体 → `DEFAULT`

## 许可证

Apache-2.0 — 见 [LICENSE](LICENSE)。
