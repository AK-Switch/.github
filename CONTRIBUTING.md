# Contributing to AK Switch

感谢你愿意贡献！以下是参与项目的指南。

## 报告 Bug

1. 先搜索 Issues 确认是否已被报告
2. 使用 Bug 报告模板
3. 描述清楚复现步骤、环境信息、预期行为与实际行为

## 提交 PR

1. 从 `main` 创建功能分支
2. 遵循 GitHub Flow：
   - 分支命名：`feature/xxx`、`bugfix/xxx`
   - 原子提交：一个 commit 只做一件事
3. 提交前确保：
   - `go test ./...` 全量通过
   - 新功能有对应测试
4. 提交 PR 后在 CI 变绿前不要合并

## 开发环境

```bash
git clone https://github.com/AK-Switch/ak-switch.git
cd ak-switch
go build ./cmd/akswitch/
```

## 测试策略

请阅读项目中的测试分层规范（unit/integration/e2e），新增测试时按所属层级添加对应 `//go:build` 标签。

## 代码风格

- 遵循 Go 标准 `gofmt` / `go vet`
- 不写过度设计的代码
- 每次改动应能直接追溯到需求
