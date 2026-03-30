# AI Agent Skills Platform

<p align="center">
  <img src="https://img.shields.io/badge/Version-1.0.0-blue" alt="Version">
  <img src="https://img.shields.io/badge/License-MIT-green" alt="License">
  <img src="https://img.shields.io/badge/Platform-CLAUDE%20Code-orange" alt="Platform">
</p>

> 智能体开发者工具平台 - 为 AI Agent 提供企业级生产环境能力

## 概述

AI Agent Skills Platform 是一套专为 AI Agent 开发者设计的企业级工具集，解决智能体从开发到生产环境的关键痛点：

| 痛点 | 解决方案 |
|------|----------|
| Token 成本失控 (49% 开发者关注) | 预算执行拦截，调用前检查 |
| 生产环境可靠性 (95% POC 无法落地) | 部署前测试 + 生产监控 + 自动恢复 |
| Skills 管理和分发 | 本地市场 + 评分系统 |
| API 集成复杂 | 适配器 + 转换器 + 错误处理 |

## 核心功能

### 1. Token 控制套件 (token-saver)

**功能特性：**
- 预算执行拦截 - 调用前检查预算，超预算自动拦截
- 实时告警 - Webhook 通知，成本异常立即知晓
- 成本分析报告 - 多维度成本分析，支持历史趋势
- 多模型支持 - 18+ 主流模型定价

**安装：**
```bash
npx skills add wukai8289/token-saver -g -y
```

**使用：**
```bash
# 预算拦截 (调用前检查)
budget-enforce.sh --estimate --model gpt-4 --tokens 50000

# 实时告警
alert.sh --watch --threshold 10

# 成本报告
cost-report.sh --period week
```

---

### 2. 可靠性验证框架 (reliability)

**功能特性：**
- 部署前测试 - 场景模拟 + 评分卡
- 生产监控 - 健康检查 + 实时监控
- 自动恢复 - 重试 + 降级 + 熔断

**安装：**
```bash
npx skills add wukai8289/reliability -g -y
```

**使用：**
```bash
# 部署前测试
pretest.sh test smoke

# 生产监控
monitor.sh start

# 故障恢复
recovery.sh retry
```

---

### 3. Skills 市场工具 (skills-market)

**功能特性：**
- 本地发布 - GitHub 仓库直接发布
- 智能发现 - 关键词搜索 + 分类浏览
- 评分系统 - 星标 + 评论 + 收藏

**安装：**
```bash
npx skills add wukai8289/skills-market -g -y
```

**使用：**
```bash
# 发布 Skill
publish.sh push

# 发现 Skills
discover.sh search "token"

# 评分
rate.sh rate wukai8289/token-saver 5
```

---

### 4. 集成工具包 (integration-tools)

**功能特性：**
- API 适配器 - REST/GraphQL 自动适配
- 数据转换器 - JSON/XML/CSV 互转
- 错误处理框架 - 重试策略 + 熔断器

**安装：**
```bash
npx skills add wukai8289/integration-tools -g -y
```

**使用：**
```bash
# API 适配
adapter.sh convert --from rest --to graphql

# 数据转换
convert.sh beautify --format json

# 错误处理
error-handler.sh catch --strategy retry
```

---

## 快速开始

### 方式一：全部安装

```bash
# 一键安装全部 4 个 Skills
npx skills add wukai8289/token-saver -g -y
npx skills add wukai8289/reliability -g -y
npx skills add wukai8289/skills-market -g -y
npx skills add wukai8289/integration-tools -g -y
```

### 方式二：按需安装

```bash
# 只安装 Token 控制
npx skills add wukai8289/token-saver -g -y

# 只安装可靠性框架
npx skills add wukai8289/reliability -g -y
```

## 文档目录

| 目录 | 内容 |
|------|------|
| [getting-started/](getting-started/) | 快速入门指南 |
| [api-reference/](api-reference/) | 完整的命令行 API |
| [guides/](guides/) | 深度使用指南 |
| [examples/](examples/) | 实际用例 |

## 技术规格

| 项目 | 规格 |
|------|------|
| 平台支持 | Claude Code, OpenClaw |
| 依赖 | Bash, Node.js |
| 模型支持 | 18+ 主流 LLM |
| 许可证 | MIT |

## GitHub 仓库

| Skill | 仓库 |
|-------|------|
| token-saver | [wukai8289/token-saver](https://github.com/wukai8289/token-saver) |
| reliability | [wukai8289/reliability](https://github.com/wukai8289/reliability) |
| skills-market | [wukai8289/skills-market](https://github.com/wukai8289/skills-market) |
| integration-tools | [wukai8289/integration-tools](https://github.com/wukai8289/integration-tools) |

## 路线图

- **Phase 1** (0-6月): 开发者工具 ✅ 已完成
- **Phase 2** (7-18月): 企业服务 - 多租户、RBAC、SSO
- **Phase 3** (19-36月): 生态平台 - Agent OS、数据市场
- **Phase 4** (37-60月): 行业标准 - 协议标准、垂直行业

## 支持

如有问题，请提交 [GitHub Issue](https://github.com/wukai8289/agent-platform-docs/issues)。

---

<p align="center">Made with ❤️ by AI Agent Skills Platform</p>
