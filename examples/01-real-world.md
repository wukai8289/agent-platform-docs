# Examples - Real World Use Cases

实际用例示例。

## Example 1: Code Review Agent

完整的代码审查 Agent 工作流：

```bash
#!/bin/bash
# Code Review Agent

# 1. 估算 Token
PROMPT="审查这个PR的代码质量：$(git diff --stat)"
bash token-saver/scripts/budget-enforce.sh --estimate --prompt "$PROMPT"

# 2. 可靠性测试
bash reliability/scripts/pretest.sh test smoke 10

# 3. 执行审查
echo "Running code review..."

# 4. 检查成本
bash token-saver/scripts/cost-report.sh save "code-review-$(date +%s)" 5000 2000 claude-3-5-sonnet
```

## Example 2: Data Processing Pipeline

数据处理管道：

```bash
#!/bin/bash
# Data Processing

# 1. 转换数据格式
bash integration-tools/scripts/convert.sh json2csv input.json

# 2. 验证数据
bash integration-tools/scripts/convert.sh validate processed.csv

# 3. 错误处理
bash integration-tools/scripts/error-handler.sh retry "process-data.sh" 3
```

## Example 3: Production Monitoring

生产环境监控：

```bash
#!/bin/bash
# Production Monitor

# 1. 启动监控
bash reliability/scripts/monitor.sh watch 5 &

# 2. 设置告警
bash token-saver/scripts/alert.sh --set thresholds.warning 70

# 3. 错误恢复
bash reliability/scripts/recovery.sh circuit status
```

## Example 4: API Integration

外部 API 集成：

```bash
#!/bin/bash
# API Integration

# 1. 调用 REST API
bash integration-tools/scripts/adapter.sh rest GET "https://api.example.com/data"

# 2. 调用 GraphQL
bash integration-tools/scripts/adapter.sh graphql "https://api.example.com/graphql" "{ users { id name } }"

# 3. 批量处理
bash integration-tools/scripts/adapter.sh batch POST "https://api.example.com/users" '[{"name":"test1"},{"name":"test2"}]'
```

## Example 5: Complete CI/CD Pipeline

完整的 CI/CD 管道：

```yaml
# .github/workflows/agent.yml
name: AI Agent CI/CD

on: [push, pull_request]

jobs:
  quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      
      - name: Token Budget Check
        run: |
          export TOKEN_BUDGET=50000
          bash token-saver/scripts/budget-enforce.sh --check --tokens 25000
      
      - name: Reliability Test
        run: |
          bash reliability/scripts/pretest.sh test regression 30
      
      - name: Integration Test
        run: |
          bash integration-tools/scripts/convert.sh validate data.json
      
      - name: Cost Report
        run: |
          bash token-saver/scripts/cost-report.sh report

  deploy:
    needs: quality
    runs-on: ubuntu-latest
    steps:
      - name: Deploy
        run: echo "Deploying..."
```

## Example 6: Skill Publishing

发布自己的 Skill：

```bash
#!/bin/bash
# Publish Skill

# 1. 验证结构
bash skills-market/scripts/publish.sh validate ./my-skill

# 2. 发布到本地
bash skills-market/scripts/publish.sh publish ./my-skill development

# 3. 评分
bash skills-market/scripts/rate.sh rate my-skill 5 "非常好用！"
```
