# 贡献指南

感谢你考虑为 Java 编码规范 Skill 做出贡献！

## 如何贡献

### 报告问题

如果你发现规范中有错误、遗漏或不清楚的地方，请提交 Issue：

1. 描述问题所在（具体哪条规范、什么场景）
2. 提供你的建议或改进方案
3. 如果有参考依据（如阿里手册原文），请附上

### 提交改进

1. Fork 本仓库
2. 创建你的特性分支：`git checkout -b feature/amazing-rule`
3. 提交你的改动：`git commit -m 'Add some amazing rule'`
4. 推送到分支：`git push origin feature/amazing-rule`
5. 开启 Pull Request

### 改动要求

- 修改的是 `skill/` 目录下的文件
- 保持 SKILL.md 主文件在 500 行以内
- 详细内容放到参考文件中
- 提供具体的代码示例
- 说明规范的来源或依据

## 规范更新原则

### 新增规范

新增的规范应该：

- 有明确的场景和适用范围
- 有具体的正反示例
- 有权威来源（阿里手册、Google Style、Effective Java 等）
- 不与现有规范冲突

### 修改规范

修改现有规范时请说明：

- 为什么要修改（原规范的问题）
- 修改后的优势
- 是否会影响已有代码

## 发布流程

1. 更新 `skill/SKILL.md` 中的版本号（frontmatter 中的 `version` 字段）
2. 在仓库打 Tag：`git tag v1.0.0`
3. 创建新的 Release，附上 `.skill` 文件

## 联系方式

如有问题，请通过 GitHub Issue 反馈。
