# Guide: Token Cost Control

本指南教你如何有效控制 Token 成本。

## 为什么需要 Token 控制？

AI 调用按 Token 收费：
- 输入 Token + 输出 Token = 成本
- 大项目每月可能花费数百甚至数千美元

## 场景 1: 估算项目成本

在开始大型任务前估算成本：

```bash
# 估算提示词成本
bash token-saver/scripts/budget-enforce.sh --estimate --prompt "分析这个1000行的代码库并找出所有安全问题"
```

## 场景 2: 设置预算限制

为团队设置月度预算：

```bash
# 设置预算为 100K tokens
export TOKEN_BUDGET=100000

# 检查当前使用
bash token-saver/scripts/budget-enforce.sh --check --tokens 50000
```

## 场景 3: 执行前拦截

防止超预算执行：

```bash
# 在 CI/CD 中使用
bash token-saver/scripts/budget-enforce.sh \
  --enforce \
  --command "your-ai-agent-command" \
  --prompt "你的大型任务提示词"
```

## 场景 4: 实时告警

监控生产环境 Token 使用：

```bash
# 启动监控
bash token-saver/scripts/alert.sh --watch

# 设置阈值
bash token-saver/scripts/alert.sh --set thresholds.warning 60
```

## 场景 5: 成本分析

分析月度成本：

```bash
# 查看30天报告
bash token-saver/scripts/cost-report.sh report 30

# 导出 CSV
bash token-saver/scripts/cost-report.sh export csv monthly.csv
```

## 最佳实践

1. **总是先估算** - 大任务前先用 `--estimate`
2. **设置预算** - 使用 `TOKEN_BUDGET` 环境变量
3. **启用告警** - 超过 70% 时告警
4. **定期分析** - 每周查看成本报告

## 成本优化技巧

| 技巧 | 节省比例 |
|------|----------|
| 使用更小的模型 | 80% |
| 压缩上下文 | 40-70% |
| 缓存重复内容 | 60-90% |
| 结构化输出 | 30-50% |
