# Getting Started - AI Agent Skills Platform

欢迎使用 AI Agent Skills 平台！本指南将帮助你快速上手。

## 什么是 AI Agent Skills？

Skills 是预构建的工具包，帮助 AI Agent 完成特定任务：
- **token-saver**: 控制 Token 成本，执行前预算检查
- **reliability**: 部署前测试、生产监控、自动恢复
- **skills-market**: 技能发布、搜索、评分
- **integration-tools**: API 集成、数据转换、错误处理

## 快速开始

### 1. 安装 Skills

```bash
# 安装所有技能
npx skills add wukai8289/token-saver -g -y
npx skills add wukai8289/reliability -g -y
npx skills add wukai8289/skills-market -g -y
npx skills add wukai8289/integration-tools -g -y
```

### 2. 使用 Skills

```bash
# Token 成本估算
bash token-saver/scripts/budget-enforce.sh --estimate --prompt "你的提示词"

# 可靠性测试
bash reliability/scripts/pretest.sh test smoke 10

# 搜索技能
bash skills-market/scripts/discover.sh search token
```

### 3. 验证安装

```bash
# 查看已安装的技能
bash skills-market/scripts/publish.sh list
```

## 核心概念

### Token 控制

Token 是 AI 调用的基本单位，控制成本至关重要：

```bash
# 设置预算
export TOKEN_BUDGET=50000

# 执行前检查
bash token-saver/scripts/budget-enforce.sh --check --tokens 30000
```

### 可靠性保证

生产环境部署前必须测试：

```bash
# 运行测试
bash reliability/scripts/pretest.sh test regression 50

# 监控生产
bash reliability/scripts/monitor.sh watch 5
```

### 错误恢复

自动恢复策略确保系统稳定：

```bash
# 重试机制
bash reliability/scripts/recovery.sh retry "命令" 3

# 熔断器
bash reliability/scripts/recovery.sh circuit status
```

## 下一步

- [API 参考](api-reference.md) - 完整的 API 文档
- [使用指南](guides/) - 详细的使用教程
- [示例](examples/) - 实际用例代码

## 获取帮助

- GitHub: https://github.com/wukai8289
- 问题反馈: 提交 Issue
