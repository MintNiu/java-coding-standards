# OOP 设计原则与 Java 17 特性

## SOLID 原则

### 单一职责原则 (SRP)
一个类只负责一项职责。Service 层每个 Service 只处理一种业务逻辑：

```java
// 正确：职责分离
public class UserService { /* 用户管理 */ }
public class OrderService { /* 订单管理 */ }
public class PaymentService { /* 支付管理 */ }

// 错误：一个类承担过多职责
public class BusinessService {
    public void createUser() {}
    public void createOrder() {}
    public void processPayment() {}
}
```

### 开闭原则 (OCP)
对扩展开放，对修改关闭。使用策略模式、模板方法等实现：

```java
// 使用策略接口扩展
public interface PayStrategy {
    PayResult pay(PayRequest request);
}

public class AlipayStrategy implements PayStrategy { /* ... */ }
public class WechatPayStrategy implements PayStrategy { /* ... */ }
```

### 依赖倒置原则 (DIP)
面向接口编程，高层模块不依赖低层模块的实现：

```java
// 正确：依赖接口
@Service
@RequiredArgsConstructor
public class OrderService {
    private final UserRepository userRepository;  // 依赖接口
    private final PaymentClient paymentClient;     // 依赖接口
}
```

## Java 17 特性最佳实践

### Record 类

适用于不可变数据传输场景，替代传统 DTO：

```java
// 简洁的 DTO 定义
public record UserDTO(Long id, String name, String email) {
    // 紧凑构造器做校验
    public UserDTO {
        Objects.requireNonNull(name, "name不能为空");
        if (name.length() > 50) {
            throw new IllegalArgumentException("name长度不能超过50");
        }
    }

    // 可以添加方法
    public String displayName() {
        return name + " (" + email + ")";
    }
}

// 查询结果封装
public record PageResult<T>(List<T> records, long total, int pageNum, int pageSize) {
    public int totalPages() {
        return (int) Math.ceil((double) total / pageSize);
    }
}
```

### Sealed Class / Interface

限制类层次结构，适用于有限状态集：

```java
public sealed interface PaymentMethod
    permits AlipayPayment, WechatPayPayment, BankCardPayment {}

public record AlipayPayment(String alipayAccount) implements PaymentMethod {}
public record WechatPayPayment(String openId) implements PaymentMethod {}
public record BankCardPayment(String cardNo, String holderName) implements PaymentMethod {}

// 配合 switch 模式匹配，编译器保证穷举
public String processPayment(PaymentMethod method) {
    return switch (method) {
        case AlipayPayment p -> "支付宝: " + p.alipayAccount();
        case WechatPayPayment p -> "微信: " + p.openId();
        case BankCardPayment p -> "银行卡: " + p.cardNo();
    };
}
```

### Pattern Matching

```java
// instanceof 模式匹配
public String describe(Object obj) {
    if (obj instanceof String s) {
        return "字符串，长度: " + s.length();
    }
    if (obj instanceof Integer i && i > 0) {
        return "正整数: " + i;
    }
    return "未知类型";
}

// Switch 模式匹配 (preview in 17)
String format(Object obj) {
    return switch (obj) {
        case Integer i -> "整数: " + i;
        case String s -> "字符串: " + s;
        case Long l -> "长整数: " + l;
        case null -> "null值";
        default -> obj.toString();
    };
}
```

### Text Block

```java
// SQL 查询
String sql = """
        SELECT u.id, u.name, u.email,
               u.phone, u.created_at
        FROM t_user u
        WHERE u.status = ?
        ORDER BY u.created_at DESC
        LIMIT ?, ?
        """;

// JSON 模板
String json = """
        {
            "code": %d,
            "message": "%s",
            "data": %s
        }
        """.formatted(code, message, dataJson);
```

## 接口设计

### API 返回统一结构

```java
// 统一返回对象
public record Result<T>(int code, String message, T data) {
    public static <T> Result<T> ok(T data) {
        return new Result<>(0, "success", data);
    }

    public static <T> Result<T> ok() {
        return new Result<>(0, "success", null);
    }

    public static <T> Result<T> fail(ErrorCode errorCode) {
        return new Result<>(errorCode.getCode(), errorCode.getMessage(), null);
    }

    public static <T> Result<T> fail(int code, String message) {
        return new Result<>(code, message, null);
    }
}
```

### RESTful API 设计

```java
@RestController
@RequestMapping("/api/v1/users")
@RequiredArgsConstructor
public class UserController {
    private final UserService userService;

    @GetMapping("/{id}")
    public Result<UserVO> getUser(@PathVariable Long id) {
        return Result.ok(userService.getUser(id));
    }

    @PostMapping
    public Result<UserVO> createUser(@Valid @RequestBody CreateUserRequest request) {
        return Result.ok(userService.createUser(request));
    }

    @PutMapping("/{id}")
    public Result<Void> updateUser(@PathVariable Long id,
                                   @Valid @RequestBody UpdateUserRequest request) {
        userService.updateUser(id, request);
        return Result.ok();
    }

    @DeleteMapping("/{id}")
    public Result<Void> deleteUser(@PathVariable Long id) {
        userService.deleteUser(id);
        return Result.ok();
    }

    @GetMapping
    public Result<PageResult<UserVO>> listUsers(UserQuery query) {
        return Result.ok(userService.pageUsers(query));
    }
}
```
