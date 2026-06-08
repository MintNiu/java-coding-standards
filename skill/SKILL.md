---
name: java-coding-standards
version: 1.0.0
description: Enforces comprehensive Java 17 coding standards based on Alibaba Java Coding Guidelines. Use when writing, reviewing, or refactoring Java code, creating Spring Boot projects, designing APIs, or when the user asks about Java coding conventions, best practices, code style, or engineering standards.
description_zh: 基于阿里巴巴Java开发手册的 Java 17 全面编码规范。在编写、审查或重构 Java 代码，创建 Spring Boot 项目，设计 API，或用户询问 Java 编码规范、最佳实践、代码风格或工程标准时使用。
---

# Java 编码规范 (Java 17)

基于《阿里巴巴 Java 开发手册》制定，适用于 Java 17 LTS 环境。本规范在编写任何 Java 代码时必须严格遵循。

## 核心原则

1. **可读性优先**：代码是写给人看的，附带能在机器上运行
2. **约定优于配置**：团队统一规范，减少不必要的争论
3. **防御式编程**：对外部输入保持怀疑，做好异常处理
4. **简洁表达**：善用 Java 17 新特性（Record、Sealed Class、Pattern Matching）简化代码

## 命名规范

### 基本规则

| 类型 | 规则 | 示例 |
|------|------|------|
| 包名 | 全小写，单词间用 `.` 分隔 | `com.example.usercenter` |
| 类名 | UpperCamelCase | `UserService`, `OrderDTO` |
| 方法名 | lowerCamelCase | `getUserById`, `calculateTotal` |
| 常量名 | 全大写 + 下划线分隔 | `MAX_RETRY_COUNT`, `DEFAULT_PAGE_SIZE` |
| 变量名 | lowerCamelCase | `userName`, `orderList` |
| 抽象类 | `Abstract` 或 `Base` 开头 | `AbstractHandler`, `BaseController` |
| 异常类 | 以 `Exception` 结尾 | `BusinessException` |
| 测试类 | 被测类名 + `Test` | `UserServiceTest` |
| 枚举类 | UpperCamelCase，以 `Enum` 结尾 | `OrderStatusEnum` |
| 工具类 | 以 `Utils` 或 `Util` 结尾 | `StringUtils`, `DateUtils` |

### 命名强制要求

- 禁止使用拼音与英文混合命名，更不允许直接使用中文命名
- 国际通用拼音除外（如 alibaba, taobao, hangzhou）
- 类名如果是缩写，必须两个字母及以下全大写（如 `HTMLParser`），三个字母及以上使用驼峰（如 `HtmlParser`）
- 布尔类型变量禁止加 `is` 前缀（POJO 类中），避免序列化框架解析问题
- Service/DAO 层接口约定：获取单个对象用 `get` 前缀，获取多个用 `list` 前缀，获取统计用 `count` 前缀，插入用 `save` 或 `insert`，删除用 `remove` 或 `delete`，修改用 `update`
- 领域模型命名：DO（数据对象）、DTO（数据传输对象）、VO（视图对象）、BO（业务对象）、PO（持久化对象）

## 代码格式

### 缩进与空格

- 使用 4 个空格缩进，禁止使用 Tab
- 大括号约定：左大括号前不换行，左大括号后换行，右大括号前换行，右大括号后还有 else/catch 等不换行
- 运算符前后加空格：`a = b + c`
- 逗号后加空格：`method(arg1, arg2, arg3)`
- 方法名与左括号之间不加空格：`method(args)`
- `if`/`for`/`while` 等关键字与括号之间加空格

### 行宽与换行

- 单行字符数不超过 120 个字符，超出需换行
- 换行规则：第二行相对第一行缩进 4 个空格，第三行开始不再继续缩进；运算符与下文一起换行；方法调用的点符号与下文一起换行；多个参数超长时逗号后换行
- 方法参数在定义和传入时，多个参数逗号后面必须加空格

### 空行规则

- 类的第一个成员之前和最后一个成员之后不需要空行
- 方法之间空一行
- 方法内部逻辑段落之间空一行
- import 语句分组之间空一行

## OOP 规约

### 类设计

- 所有覆写方法必须加 `@Override` 注解
- 外部正在调用的或二方库依赖的接口，禁止修改方法签名，避免对接方报错
- `Object` 的 `equals` 方法容易抛 NPE，应使用常量或确定有值的对象来调用：`"test".equals(object)`，推荐使用 `java.util.Objects.equals`
- 所有整型包装类对象之间值的比较，全部使用 `equals` 方法
- 浮点数之间等值判断的特殊处理：使用 `BigDecimal`，禁止使用 `==` 或 `equals`
- 所有 POJO 类属性必须使用包装数据类型，RPC 方法的返回值和参数必须使用包装数据类型
- POJO 类中的任何布尔类型变量不要加 `is` 前缀
- 构造方法禁止添加任何业务逻辑，初始化逻辑使用 `init` 方法

### Java 17 特性使用

```java
// Record - 适用于不可变数据传输
public record UserDTO(Long id, String name, String email) {}

// Sealed Class - 限制继承层次
public sealed interface Shape permits Circle, Rectangle, Triangle {}
public record Circle(double radius) implements Shape {}
public record Rectangle(double width, double height) implements Shape {}

// Pattern Matching for instanceof
if (obj instanceof String s) {
    System.out.println(s.length());
}

// Switch 表达式
String result = switch (status) {
    case SUCCESS -> "成功";
    case FAILURE -> "失败";
    case PENDING -> "处理中";
};

// Text Block
String sql = """
        SELECT u.id, u.name
        FROM users u
        WHERE u.status = 'ACTIVE'
        ORDER BY u.created_at DESC
        """;
```

## 集合处理

- `ArrayList` 的 `subList` 结果不可强转成 `ArrayList`
- 使用 `Map` 的方法 `keySet()/values()/entrySet()` 返回集合对象时，禁止对其进行添加元素操作
- `ArrayList` 的 `removeAll` 和 `retainAll` 方法复杂度为 O(n*m)，注意大数据量时的性能
- 在 `subList` 场景中，密切注意对原集合元素的增加/删除会导致子列表的遍历/增加/删除产生 `ConcurrentModificationException`
- 使用集合转数组的方法时，使用集合的 `toArray(T[] array)`，传入完全一样的类型、长度为 0 的空数组
- 不要在 `foreach` 循环里进行元素的 `remove/add` 操作，使用 `Iterator` 或 `removeIf`
- 使用 `java.util.stream.Collectors.toMap()` 时，要使用含有三个参数的重载方法，避免 key 重复抛异常

## 并发处理

- 获取单例对象的资源保证线程安全，其中的资源也要保证线程安全
- 创建线程或线程池时请指定有意义的线程名称，方便出错时回溯
- 线程资源必须通过线程池提供，不允许自行创建线程
- 线程池不允许使用 `Executors` 创建，要通过 `ThreadPoolExecutor` 的方式，规避资源耗尽的风险
- `SimpleDateFormat` 是线程不安全的，禁止定义为 `static` 变量。推荐使用 `java.time` 包下的 `LocalDateTime`/`LocalDate`/`DateTimeFormatter`
- 必须回收自定义的 `ThreadLocal` 变量记录，尤其在线程池场景下，使用 `try-finally` 回收
- 高并发时同步调用应考虑锁的性能损耗，能用无锁数据结构就不用锁，能锁区块就不锁整个方法体，能用对象锁就不用类锁
- 对多个资源、数据库表、对象同时加锁时，需要保持一致的加锁顺序，否则可能造成死锁

## 异常处理

- Java 类库中定义的可以通过预检查方式规避的 `RuntimeException` 异常不应该通过 `catch` 来处理（如 `NullPointerException`、`IndexOutOfBoundsException`）
- 异常捕获后不要忽略，至少要 `log.error` 记录
- 在调用 RPC、二方包、或动态生成类的相关方法时，捕捉异常必须使用 `Throwable`
- 方法返回值可以为 `null`，但必须在 Javadoc 中说明什么情况下会返回 `null`；调用方需要进行 `null` 判断处理
- 禁止用异常来做流程控制
- 对外提供的开放接口（RPC/API/HTTP）不允许返回 `null`，使用 `Optional` 或空集合代替

### 异常分层处理

```java
// Controller 层：统一异常处理
@RestControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(BusinessException.class)
    public Result<Void> handleBusinessException(BusinessException e) {
        log.warn("业务异常: code={}, msg={}", e.getCode(), e.getMessage());
        return Result.fail(e.getCode(), e.getMessage());
    }

    @ExceptionHandler(Exception.class)
    public Result<Void> handleException(Exception e) {
        log.error("系统异常", e);
        return Result.fail(ErrorCode.SYSTEM_ERROR);
    }
}

// Service 层：抛出业务异常
public UserVO getUser(Long id) {
    UserDO user = userMapper.selectById(id);
    if (user == null) {
        throw new BusinessException(ErrorCode.USER_NOT_FOUND);
    }
    return UserConverter.toVO(user);
}
```

## 日志规约

- 应用中不可直接使用日志系统（Log4j、Logback）中的 API，而应依赖日志门面 `SLF4J`
- 使用 `SLF4J` 的 API 编写日志，使用占位符 `{}` 方式拼接，而非字符串拼接
- 对于 `trace/debug/info` 级别的日志输出，必须进行日志级别的开关判断或使用占位符方式
- 避免重复打印日志，浪费磁盘空间，设置 `additivity=false`
- 生产环境禁止使用 `System.out` 或 `System.err` 输出日志
- 异常信息应该包括两类信息：案发现场信息和异常堆栈信息，使用 `log.error("inputParam: {} and target: {}", params, target, e)`
- 生产环境禁止出日志时直接输出 JSON 大对象，避免影响性能

```java
// 正确用法
log.info("用户登录成功, userId={}, ip={}", userId, ip);
log.error("调用外部接口失败, url={}, params={}", url, params, e);

// 错误用法
log.info("用户登录成功, userId=" + userId);  // 字符串拼接
System.out.println("debug info");  // 禁止
```

## SQL 规约

- 不要使用 `count(列名)` 代替 `count(*)`，`count(*)` 是 SQL92 定义的标准统计行数的语法
- `count(distinct col)` 计算该列除 NULL 之外的不重复行数，注意 `count(distinct col1, col2)` 如果 col1 全为 NULL 则返回 0
- 当某一列的值全是 NULL 时，`count(col)` 返回结果为 0，但 `sum(col)` 返回 NULL，使用 `IFNULL(SUM(col), 0)` 规避 NPE 问题
- 使用 `ISNULL()` 判断是否为 NULL
- 代码中写分页查询逻辑时，若 `count` 为 0 应直接返回，避免执行后面的分页语句
- 不得使用外键与级联，一切外键概念必须在应用层解决
- 禁止使用存储过程
- 数据订正时，要先 `select` 确认后，避免出现误删除
- `in` 操作能避免则避免，实在避免不了需要评估 `in` 后面集合元素数量，控制在 1000 个之内
- 表名、字段名禁止使用数据库关键字

## 工程规约

### 分层架构

```
项目名/
├── src/main/java/com/example/project/
│   ├── controller/       # 控制层：接收请求、参数校验、调用 service
│   ├── service/          # 业务逻辑层
│   │   ├── impl/         # 业务实现
│   │   └── converter/    # 对象转换器
│   ├── dao/              # 数据访问层 (mapper)
│   ├── model/            # 数据模型
│   │   ├── entity/       # 数据库实体 (DO)
│   │   ├── dto/          # 数据传输对象
│   │   ├── vo/           # 视图返回对象
│   │   └── query/        # 查询参数对象
│   ├── config/           # 配置类
│   ├── common/           # 公共组件（常量、枚举、工具类）
│   ├── enums/            # 枚举定义
│   ├── exception/        # 自定义异常
│   └── util/             # 工具类
├── src/main/resources/
│   ├── mapper/           # MyBatis XML
│   ├── application.yml   # 主配置
│   └── application-*.yml # 环境配置
└── src/test/java/        # 测试代码，与 main 目录结构对应
```

### 二方库规约

- 定义 GAV 遵从以下规则：`groupID` = `com.{公司/BU}.业务线.[子业务线]`，`artifactID` = 产品线名-模块名，`version` = 主版本号.次版本号.修订号
- 线上应用不要依赖 `SNAPSHOT` 版本
- 二方库里可以定义枚举类型，参数可以使用枚举类型，但是接口返回值不允许使用枚举类型或者包含枚举类型的 POJO 对象
- 二方库的新增或升级接口时，不要改变原方法的入参类型和返回值类型

## 详细参考

需要详细了解某个领域的规范时，请阅读以下参考文件：

- [naming-conventions.md](naming-conventions.md) - 命名规范详细说明与示例
- [code-formatting.md](code-formatting.md) - 代码格式详细规则
- [oop-principles.md](oop-principles.md) - OOP 设计原则与 Java 17 特性
- [exception-logging.md](exception-logging.md) - 异常处理与日志详细规范
- [collections-concurrency.md](collections-concurrency.md) - 集合与并发编程
- [sql-engineering.md](sql-engineering.md) - SQL 规范与工程实践
- [spring-boot.md](spring-boot.md) - Spring Boot 开发规范与最佳实践
