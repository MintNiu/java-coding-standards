# 异常处理与日志详细规范

## 异常分类

### 运行时异常 (RuntimeException)
可预见的 RuntimeException 应该通过预检查规避：

```java
// 正确：预检查规避
if (obj != null) {
    obj.doSomething();
}

if (index >= 0 && index < list.size()) {
    list.get(index);
}

// 错误：用 catch 处理可预见的异常
try {
    obj.doSomething();
} catch (NullPointerException e) {
    // 不应该这样处理
}
```

### 业务异常

自定义业务异常体系：

```java
// 错误码枚举
public enum ErrorCode {
    SUCCESS(0, "成功"),
    SYSTEM_ERROR(500, "系统内部错误"),
    PARAM_ERROR(400, "参数错误"),
    USER_NOT_FOUND(10001, "用户不存在"),
    USER_DISABLED(10002, "用户已被禁用"),
    ORDER_NOT_FOUND(20001, "订单不存在"),
    INSUFFICIENT_BALANCE(30001, "余额不足");

    private final int code;
    private final String message;

    ErrorCode(int code, String message) {
        this.code = code;
        this.message = message;
    }

    public int getCode() { return code; }
    public String getMessage() { return message; }
}

// 业务异常基类
public class BusinessException extends RuntimeException {
    private final int code;

    public BusinessException(ErrorCode errorCode) {
        super(errorCode.getMessage());
        this.code = errorCode.getCode();
    }

    public BusinessException(int code, String message) {
        super(message);
        this.code = code;
    }

    public int getCode() { return code; }
}
```

### 异常处理层次

```
Controller → 统一异常处理器捕获，转换为 Result 返回
  ↓
Service → 抛出 BusinessException，不处理
  ↓
DAO → 抛出 DataAccessException，由 Service 或全局处理器处理
```

```java
// 全局异常处理器
@RestControllerAdvice
@RequiredArgsConstructor
public class GlobalExceptionHandler {
    private static final Logger log = LoggerFactory.getLogger(GlobalExceptionHandler.class);

    @ExceptionHandler(BusinessException.class)
    public Result<Void> handleBusinessException(BusinessException e) {
        log.warn("业务异常: code={}, msg={}", e.getCode(), e.getMessage());
        return Result.fail(e.getCode(), e.getMessage());
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public Result<Void> handleValidationException(MethodArgumentNotValidException e) {
        String errorMsg = e.getBindingResult().getFieldErrors().stream()
            .map(f -> f.getField() + ": " + f.getDefaultMessage())
            .collect(Collectors.joining(", "));
        log.warn("参数校验失败: {}", errorMsg);
        return Result.fail(ErrorCode.PARAM_ERROR.getCode(), errorMsg);
    }

    @ExceptionHandler(Exception.class)
    public Result<Void> handleException(Exception e) {
        log.error("系统异常", e);
        return Result.fail(ErrorCode.SYSTEM_ERROR);
    }
}
```

### 异常处理禁止项

```java
// 禁止：吞掉异常
try {
    doSomething();
} catch (Exception e) {
    // 什么都不做
}

// 禁止：异常做流程控制
try {
    UserDO user = getUser(id);
} catch (UserNotFoundException e) {
    user = createUser(id);
}

// 正确：用 if 判断
UserDO user = getUser(id);
if (user == null) {
    user = createUser(id);
}

// 禁止：finally 中 return
try {
    return compute();
} finally {
    return defaultValue;  // 会覆盖 try 的返回值
}
```

## 日志规范

### SLF4J 使用方式

```java
// 类级别声明
private static final Logger log = LoggerFactory.getLogger(UserService.class);

// 或使用 Lombok
@Slf4j
public class UserService { }
```

### 日志级别使用场景

| 级别 | 场景 |
|------|------|
| ERROR | 系统错误、影响业务的异常、需要人工介入的问题 |
| WARN | 可恢复的异常、参数校验失败、重试操作 |
| INFO | 重要业务流程节点（登录、下单、支付）、应用启停、配置加载 |
| DEBUG | 调试信息，生产环境默认关闭 |
| TRACE | 极细粒度跟踪，通常不使用 |

### 日志最佳实践

```java
// 正确：使用占位符
log.info("用户登录成功, userId={}, ip={}", userId, ip);
log.error("调用支付接口失败, orderId={}, channel={}", orderId, channel, e);

// 正确：条件日志（非占位符方式时必须判断级别）
if (log.isDebugEnabled()) {
    log.debug("详细的调试信息: {}", expensiveComputation());
}

// 正确：异常日志保留完整堆栈
log.error("处理订单异常, orderId={}", orderId, e);  // e 放最后

// 错误示例
log.info("用户登录成功, userId=" + userId);          // 字符串拼接
log.error("异常: " + e.getMessage());                 // 丢失堆栈
log.error("异常", e.getMessage());                    // 丢失堆栈
System.out.println("debug: " + info);                 // 禁止
```

### 敏感信息脱敏

```java
// 手机号脱敏
log.info("用户手机号: {}", maskPhone(user.getPhone()));
// 输出: 138****5678

// 身份证脱敏
log.info("身份证号: {}", maskIdCard(user.getIdCard()));
// 输出: 110***********1234

// 禁止记录敏感信息
// log.info("用户密码: {}", password);   // 绝对禁止
// log.info("银行卡号: {}", bankCard);   // 禁止明文
```
