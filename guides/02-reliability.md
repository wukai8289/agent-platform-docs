# Guide: Reliability Testing

本指南教你如何确保 AI Agent 在生产环境中的可靠性。

## 为什么需要可靠性测试？

AI Agent 可能失败的原因：
- 网络超时
- API 限流
- 响应格式错误
- 内存溢出
- 边界条件未处理

## 场景 1: 部署前测试

每次部署前运行测试：

```bash
# 冒烟测试 (快速)
bash reliability/scripts/pretest.sh test smoke 10

# 回归测试 (完整)
bash reliability/scripts/pretest.sh test regression 50

# 压力测试
bash reliability/scripts/pretest.sh test stress 100
```

### 解读结果

| 等级 | 分数 | 建议 |
|------|------|------|
| A | 9.0-10.0 | 推荐部署 |
| B | 8.0-8.9 | 可部署 |
| C | 7.0-7.9 | 建议优化 |
| D | 6.0-6.9 | 需要改进 |
| F | <6.0 | 不推荐 |

## 场景 2: 生产监控

监控运行中的 Agent：

```bash
# 实时监控
bash reliability/scripts/monitor.sh watch 5

# 健康检查
bash reliability/scripts/monitor.sh check

# 查看状态
bash reliability/scripts/monitor.sh status
```

## 场景 3: 错误注入演练

测试系统恢复能力：

```bash
# 模拟超时
bash reliability/scripts/pretest.sh inject timeout medium

# 模拟网络错误
bash reliability/scripts/pretest.sh inject network high

# 模拟内存压力
bash reliability/scripts/pretest.sh inject memory low
```

## 场景 4: 自动恢复

配置自动恢复策略：

```bash
# 配置重试
bash reliability/scripts/recovery.sh retry "你的命令" 3

# 配置 fallback
bash reliability/scripts/recovery.sh fallback "primary-command" "fallback-command"

# 配置熔断器
bash reliability/scripts/recovery.sh circuit status
```

## CI/CD 集成

在 GitHub Actions 中使用：

```yaml
name: Deploy Agent

on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      
      - name: Reliability Test
        run: |
          bash reliability/scripts/pretest.sh test regression 50
          
      - name: Health Check
        run: |
          bash reliability/scripts/monitor.sh check
```

## 最佳实践

1. **每次部署前测试** - 质量门禁
2. **设置失败阈值** - 默认 30%
3. **启用生产监控** - 实时掌握状态
4. **配置恢复策略** - 降级方案准备好

## 关键指标

| 指标 | 目标 |
|------|------|
| 可靠性分数 | > 8.0 |
| 失败率 | < 15% |
| 恢复时间 | < 30s |
| 平均延迟 | < 1000ms |
