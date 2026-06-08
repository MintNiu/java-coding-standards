# Java 编码规范 Skill

基于《阿里巴巴 Java 开发手册》的 QoderWork 智能编码规范技能，专为 Java 17 LTS 环境设计。

安装后，QoderWork 在帮你编写、审查或重构 Java 代码时会自动遵循这套规范。

## 规范覆盖范围

| 领域 | 内容要点 |
|------|----------|
| 命名规范 | 包名、类名、方法名、变量名、常量、枚举等命名约定 |
| 代码格式 | 缩进、大括号、空格、换行、空行、import 规范 |
| OOP 规约 | SOLID 原则、类设计、接口设计、Java 17 新特性 |
| 集合处理 | ArrayList、Map、Stream API 使用规范 |
| 并发编程 | 线程池配置、ThreadLocal、锁机制、CompletableFuture |
| 异常处理 | 异常分层、业务异常体系、全局异常处理器 |
| 日志规约 | SLF4J 使用、日志级别、敏感信息脱敏 |
| SQL 规范 | 查询规范、索引规范、分页查询、MyBatis 使用 |
| Spring Boot | 项目结构、Controller/Service 规范、参数校验、安全规范 |
| 工程实践 | 分层架构、依赖管理、配置管理、单元测试 |

## Java 17 特性支持

本规范包含 Java 17 LTS 新特性的最佳实践：

- **Record** - 不可变数据传输类
- **Sealed Class/Interface** - 限制继承层次
- **Pattern Matching** - instanceof 模式匹配
- **Switch 表达式** - 增强 switch 语法
- **Text Block** - 多行字符串

## 安装方式

### 方式一：通过 QoderWork 安装（推荐）

1. 下载本仓库的 [java-coding-standards.skill](releases) 文件
2. 在 QoderWork 中打开该文件即可一键安装

### 方式二：手动安装

将 `skill/` 目录下的所有文件复制到 QoderWork 技能目录：

**Windows:**
```
%USERPROFILE%\.qoderworkcn\skills\java-coding-standards\
```

**macOS/Linux:**
```
~/.qoderworkcn/skills/java-coding-standards/
```

### 方式三：QoderWork 对话安装

在 QoderWork 中发送本仓库的 GitHub 链接，QoderWork 会自动识别并安装。

## 使用方式

安装后，QoderWork 会在以下场景自动应用规范：

- 编写 Java 代码时
- 审查代码时
- 重构代码时
- 创建 Spring Boot 项目时
- 设计 API 时
- 询问 Java 编码规范时

你也可以主动询问：

```
帮我写一个用户管理的 Service，遵循阿里巴巴规范
```

```
审查这段代码是否符合规范
```

```
帮我设计一个订单模块的分层结构
```

## 文件结构

```
skill/
├── SKILL.md                    # 主文件 - 核心规范
├── naming-conventions.md       # 命名规范详解
├── code-formatting.md          # 代码格式详细规则
├── oop-principles.md           # OOP 设计原则与 Java 17 特性
├── exception-logging.md        # 异常处理与日志规范
├── collections-concurrency.md  # 集合与并发编程
├── sql-engineering.md          # SQL 规范与工程实践
└── spring-boot.md              # Spring Boot 开发规范
```

## 适用版本

- Java 17 LTS
- Spring Boot 3.x
- MyBatis-Plus 3.5+

## 规范来源

本 Skill 主要参考以下规范：

- [阿里巴巴 Java 开发手册](https://github.com/alibaba/p3c)
- Google Java Style Guide
- Effective Java (3rd Edition)

## 贡献

欢迎提交 Issue 或 Pull Request 来完善这套规范。详见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## License

MIT License - 详见 [LICENSE](LICENSE)
