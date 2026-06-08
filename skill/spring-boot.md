# Spring Boot 开发规范与最佳实践

## 项目结构规范

```
project-root/
├── src/main/java/com/example/project/
│   ├── ProjectApplication.java        # 启动类
│   ├── controller/                    # 控制层
│   │   └── UserController.java
│   ├── service/                       # 业务逻辑层
│   │   ├── UserService.java           # 接口
│   │   └── impl/
│   │       └── UserServiceImpl.java   # 实现
│   ├── dao/                           # 数据访问层
│   │   └── UserMapper.java
│   ├── model/                         # 数据模型
│   │   ├── entity/                    # 数据库实体
│   │   ├── dto/                       # 数据传输对象
│   │   ├── vo/                        # 视图返回对象
│   │   └── query/                     # 查询参数
│   ├── config/                        # 配置类
│   │   ├── WebConfig.java
│   │   ├── SwaggerConfig.java
│   │   └── ThreadPoolConfig.java
│   ├── common/                        # 公共组件
│   │   ├── result/
│   │   │   ├── Result.java
│   │   │   └── PageResult.java
│   │   ├── enums/
│   │   │   └── ErrorCode.java
│   │   └── constants/
│   │       └── RedisConstants.java
│   ├── exception/                     # 异常
│   │   ├── BusinessException.java
│   │   └── GlobalExceptionHandler.java
│   ├── aspect/                        # 切面
│   │   └── LogAspect.java
│   ├── interceptor/                   # 拦截器
│   │   └── AuthInterceptor.java
│   └── util/                          # 工具类
│       ├── JwtUtils.java
│       └── BeanCopyUtils.java
├── src/main/resources/
│   ├── application.yml
│   ├── application-dev.yml
│   ├── application-prod.yml
│   └── mapper/                        # MyBatis XML
│       └── UserMapper.xml
└── src/test/java/                     # 测试代码
```

## Controller 层规范

```java
@RestController
@RequestMapping("/api/v1/users")
@RequiredArgsConstructor
@Tag(name = "用户管理")
public class UserController {
    private final UserService userService;

    @GetMapping("/{id}")
    @Operation(summary = "获取用户详情")
    public Result<UserVO> getUser(@PathVariable Long id) {
        return Result.ok(userService.getUser(id));
    }

    @PostMapping
    @Operation(summary = "创建用户")
    public Result<UserVO> createUser(@Valid @RequestBody CreateUserRequest request) {
        return Result.ok(userService.createUser(request));
    }

    @PutMapping("/{id}")
    @Operation(summary = "更新用户")
    public Result<Void> updateUser(@PathVariable Long id,
                                   @Valid @RequestBody UpdateUserRequest request) {
        userService.updateUser(id, request);
        return Result.ok();
    }

    @DeleteMapping("/{id}")
    @Operation(summary = "删除用户")
    public Result<Void> deleteUser(@PathVariable Long id) {
        userService.deleteUser(id);
        return Result.ok();
    }

    @GetMapping
    @Operation(summary = "分页查询用户")
    public Result<PageResult<UserVO>> pageUsers(@Valid UserQuery query) {
        return Result.ok(userService.pageUsers(query));
    }
}
```

### Controller 强制规则

- Controller 层只做参数校验、参数组合、调用 Service、返回结果，不写业务逻辑
- 所有入参使用 `@Valid` 或 `@Validated` 校验
- 禁止在 Controller 中直接操作数据库
- URL 路径采用小写字母加连字符，如 `/api/v1/user-orders`
- HTTP 方法语义化：GET 查询、POST 新增、PUT 修改、DELETE 删除

## Service 层规范

```java
// 接口定义
public interface UserService {
    UserVO getUser(Long id);
    UserVO createUser(CreateUserRequest request);
    void updateUser(Long id, UpdateUserRequest request);
    void deleteUser(Long id);
    PageResult<UserVO> pageUsers(UserQuery query);
}

// 实现类
@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)
public class UserServiceImpl implements UserService {
    private final UserMapper userMapper;
    private final UserConverter userConverter;

    @Override
    public UserVO getUser(Long id) {
        UserDO user = userMapper.selectById(id);
        if (user == null) {
            throw new BusinessException(ErrorCode.USER_NOT_FOUND);
        }
        return userConverter.toVO(user);
    }

    @Override
    @Transactional(rollbackFor = Exception.class)
    public UserVO createUser(CreateUserRequest request) {
        // 1. 业务校验
        validateCreateRequest(request);

        // 2. 构建实体
        UserDO user = userConverter.toEntity(request);

        // 3. 持久化
        userMapper.insert(user);

        // 4. 返回结果
        return userConverter.toVO(user);
    }

    @Override
    @Transactional(rollbackFor = Exception.class)
    public void updateUser(Long id, UpdateUserRequest request) {
        UserDO existing = userMapper.selectById(id);
        if (existing == null) {
            throw new BusinessException(ErrorCode.USER_NOT_FOUND);
        }

        UserDO update = userConverter.toUpdateEntity(existing, request);
        userMapper.updateById(update);
    }

    @Override
    @Transactional(rollbackFor = Exception.class)
    public void deleteUser(Long id) {
        int affected = userMapper.deleteById(id);
        if (affected == 0) {
            throw new BusinessException(ErrorCode.USER_NOT_FOUND);
        }
    }
}
```

### Service 强制规则

- Service 接口放在 `service` 包下，实现放在 `service.impl` 包下
- 事务注解加在实现类方法上，而非接口上
- 读操作使用 `@Transactional(readOnly = true)`（类级别），写操作方法级别覆盖
- 写操作必须加 `@Transactional(rollbackFor = Exception.class)`
- Service 之间避免循环依赖

## 参数校验

```java
// 请求对象使用 Jakarta Validation
@Data
public class CreateUserRequest {
    @NotBlank(message = "用户名不能为空")
    @Size(min = 2, max = 50, message = "用户名长度2-50个字符")
    @Pattern(regexp = "^[a-zA-Z0-9_]+$", message = "用户名只能包含字母、数字和下划线")
    private String userName;

    @NotBlank(message = "邮箱不能为空")
    @Email(message = "邮箱格式不正确")
    private String email;

    @NotBlank(message = "手机号不能为空")
    @Pattern(regexp = "^1[3-9]\\d{9}$", message = "手机号格式不正确")
    private String phone;

    @NotNull(message = "年龄不能为空")
    @Min(value = 0, message = "年龄不能小于0")
    @Max(value = 150, message = "年龄不能大于150")
    private Integer age;
}

// 查询参数对象
@Data
public class UserQuery {
    @Min(value = 1, message = "页码最小为1")
    private Integer pageNum = 1;

    @Min(value = 1, message = "每页条数最小为1")
    @Max(value = 100, message = "每页条数最大为100")
    private Integer pageSize = 10;

    private Integer status;
    private String keyword;
}
```

## 对象转换

```java
// 使用独立的 Converter 类（或 MapStruct）
@Component
public class UserConverter {

    public UserVO toVO(UserDO entity) {
        if (entity == null) return null;
        UserVO vo = new UserVO();
        vo.setId(entity.getId());
        vo.setUserName(entity.getUserName());
        vo.setEmail(entity.getEmail());
        vo.setPhone(entity.getPhone());
        vo.setStatus(entity.getStatus());
        vo.setCreatedAt(entity.getCreatedAt());
        return vo;
    }

    public UserDO toEntity(CreateUserRequest request) {
        UserDO entity = new UserDO();
        entity.setUserName(request.getUserName());
        entity.setEmail(request.getEmail());
        entity.setPhone(request.getPhone());
        entity.setStatus(1);  // 默认启用
        return entity;
    }

    public UserDO toUpdateEntity(UserDO existing, UpdateUserRequest request) {
        // 只更新非空字段
        if (request.getUserName() != null) {
            existing.setUserName(request.getUserName());
        }
        if (request.getEmail() != null) {
            existing.setEmail(request.getEmail());
        }
        if (request.getPhone() != null) {
            existing.setPhone(request.getPhone());
        }
        return existing;
    }
}
```

## 配置类规范

```java
// 使用 @ConfigurationProperties 绑定配置
@Data
@Component
@ConfigurationProperties(prefix = "app.upload")
public class UploadProperties {
    private String basePath = "/data/uploads";
    private long maxFileSize = 10 * 1024 * 1024;  // 10MB
    private List<String> allowedTypes = List.of("jpg", "png", "pdf");
}

// 对应 YAML
// app:
//   upload:
//     base-path: /data/uploads
//     max-file-size: 10485760
//     allowed-types: jpg,png,pdf
```

## 安全规范

- 用户敏感信息（密码、密钥、Token）禁止明文存储在配置文件或代码中
- 用户请求参数必须做校验与过滤，防止 SQL 注入和 XSS
- 表单类请求进行 CSRF 防护
- 用户输入的 SQL 参数严格使用参数绑定或 METADATA 字段值限定，防止 SQL 注入
- 禁止向 HTML 页面输出未经安全过滤或未正确转义的用户数据
- 在使用平台资源（如短信、邮件、电话、下单、支付）时必须实现正确的防重放限制（如数量限制、疲劳度控制、验证码校验）
