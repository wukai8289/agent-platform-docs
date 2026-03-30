# API Reference

完整的命令行 API 参考文档。

## token-saver

### budget-enforce.sh

预算执行检查脚本。

#### Options

| Option | Description |
|--------|-------------|
| `--check --tokens N --budget M` | 检查当前预算状态 |
| `--estimate --prompt "text"` | 估算 Token 和成本 |
| `--enforce --command "cmd"` | 执行前检查，超预算拦截 |
| `--watch` | 实时监控模式 |
| `--set key value` | 设置配置 |

#### Examples

```bash
# 估算成本
bash token-saver/scripts/budget-enforce.sh --estimate --prompt "Hello world"

# 预算检查
export TOKEN_BUDGET=100000
bash token-saver/scripts/budget-enforce.sh --check --tokens 50000
```

### alert.sh

实时告警脚本。

#### Options

| Option | Description |
|--------|-------------|
| `--watch [秒]` | 启动实时监控 |
| `--set thresholds.warning 60` | 设置警告阈值 |
| `--history` | 查看告警历史 |
| `--test` | 测试告警 |

### cost-report.sh

成本分析报告。

#### Options

| Option | Description |
|--------|-------------|
| `report [天数]` | 生成报告 |
| `save [会话] [输入] [输出] [模型]` | 记录使用 |
| `export [json|csv]` | 导出数据 |

---

## reliability

### pretest.sh

部署前测试脚本。

#### Options

| Option | Description |
|--------|-------------|
| `test [mode] [scenarios]` | 运行测试 |
| `benchmark [target]` | 性能基准 |
| `inject [type] [severity]` | 错误注入 |

#### Test Modes

| Mode | Scenarios | Description |
|------|-----------|-------------|
| smoke | 10 | 快速冒烟 |
| regression | 50 | 回归测试 |
| stress | 100 | 压力测试 |
| edge_cases | 30 | 边界用例 |

### monitor.sh

生产监控脚本。

#### Options

| Option | Description |
|--------|-------------|
| `status` | 查看状态 |
| `check [component]` | 健康检查 |
| `watch [interval]` | 实时监控 |
| `simulate [count]` | 模拟请求 |

### recovery.sh

恢复策略脚本。

#### Options

| Option | Description |
|--------|-------------|
| `retry <cmd> [attempts]` | 重试 |
| `fallback <primary> <fallback>` | 降级 |
| `circuit <action> [service]` | 熔断 |
| `degrade <complexity>` | 降低复杂度 |

---

## skills-market

### publish.sh

技能发布脚本。

#### Options

| Option | Description |
|--------|-------------|
| `publish <path> [category]` | 发布技能 |
| `list` | 列出技能 |
| `info <name>` | 技能详情 |
| `unpublish <name>` | 取消发布 |
| `validate <path>` | 验证结构 |

### discover.sh

技能发现脚本。

#### Options

| Option | Description |
|--------|-------------|
| `search <query> [category]` | 搜索技能 |
| `categories` | 列出类别 |
| `trending [limit]` | 热门技能 |
| `related <skill> [limit]` | 相关技能 |

### rate.sh

评分系统脚本。

#### Options

| Option | Description |
|--------|-------------|
| `rate <skill> <1-5> [comment]` | 评分 |
| `list [skill]` | 查看评分 |
| `top [limit]` | 排行榜 |

---

## integration-tools

### adapter.sh

API 适配器。

#### Options

| Option | Description |
|--------|-------------|
| `rest <METHOD> <url> [data]` | REST 调用 |
| `graphql <endpoint> <query>` | GraphQL 调用 |
| `batch <METHOD> <base-url> <items>` | 批量调用 |
| `webhook <url> <event> <payload>` | Webhook |

### convert.sh

数据转换器。

#### Options

| Option | Description |
|--------|-------------|
| `json2csv <file>` | JSON→CSV |
| `csv2json <file>` | CSV→JSON |
| `beautify <file>` | 格式化 |
| `minify <file>` | 压缩 |
| `validate <file>` | 验证 |

### error-handler.sh

错误处理器。

#### Options

| Option | Description |
|--------|-------------|
| `catch <error> [type]` | 捕获错误 |
| `retry <cmd> [attempts]` | 重试 |
| `circuit <action> [name]` | 熔断 |
| `fallback <cmd> <cmd>` | 降级 |
| `errors` | 错误日志 |
