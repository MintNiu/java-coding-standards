# 命名规范详细说明

## 包名规范

全小写，采用反向域名方式。公司域名 + 业务线 + 模块：

```java
// 正确
package com.example.usercenter.service;
package com.example.order.dao;

// 错误
package com.Example.UserCenter;    // 禁止大写
package usercenter.service;        // 缺少公司域名
```

## 类名规范

使用 UpperCamelCase 风格，以下情形除外：DO/BO/DTO/VO/PO/VO/UID。

```java
// 标准类名
public class UserService {}
public class OrderController {}
public class PaymentServiceImpl {}

// 抽象类
public abstract class AbstractHandler {}
public abstract class BaseRepository<T> {}

// 异常类
public class BusinessException extends RuntimeException {}
public class UserNotFoundException extends BusinessException {}

// 枚举类
public enum OrderStatusEnum { CREATED, PAID, SHIPPED, COMPLETED }

// 工具类
public class StringUtils {}
public class DateUtils {}

// 测试类
public class UserServiceTest {}

// 缩写处理
public class HTMLParser {}      // 两个字母及以下全大写
public class XmlParser {}       // 三个字母及以上驼峰

// 领域模型
public class UserDO {}          // 数据库实体
public class UserDTO {}         // 数据传输对象
public class UserVO {}          // 视图返回对象
public class UserBO {}          // 业务对象
public class UserQuery {}       // 查询参数
```

## 方法名规范

使用 lowerCamelCase 风格：

```java
// Service/DAO 层约定
UserDO getById(Long id);                    // 获取单个对象
List<UserDO> listByStatus(String status);   // 获取多个对象
long countByType(String type);              // 统计
void save(UserDO user);                     // 插入
void update(UserDO user);                   // 修改
void removeById(Long id);                   // 删除

// 布尔判断方法
boolean isAvailable();
boolean hasPermission();
boolean canAccess();
boolean shouldRetry();

// 获取方法
String getUserName();
UserVO getUserVO(Long id);
List<OrderVO> listUserOrders(Long userId);
PageResult<OrderVO> pageUserOrders(Long userId, PageQuery query);
```

## 变量名规范

```java
// 常量
public static final int MAX_RETRY_COUNT = 3;
public static final String DEFAULT_CHARSET = "UTF-8";
public static final long CACHE_EXPIRE_MILLIS = 3600_000L;

// 普通变量
String userName;
List<OrderDO> orderList;
Map<Long, UserDO> userMap;

// 布尔变量（POJO 中禁止 is 前缀）
private Boolean deleted;      // 正确
private Boolean isActive;     // 错误

// 集合变量
List<UserDO> userList;        // 类型名 + List
Map<Long, UserDO> userMap;    // 类型名 + Map
Set<Long> userIdSet;          // 类型名 + Set
```

## 特殊命名约定

### 接口与实现

```java
// 接口不加 I 前缀（推荐风格）
public interface UserService {}
public class UserServiceImpl implements UserService {}

// 如果项目已统一用 I 前缀，保持一致即可
public interface IUserService {}
public class UserServiceImpl implements IUserService {}
```

### 回调与 Lambda

```java
// 有意义的参数名
users.stream()
    .filter(user -> user.getStatus() == 1)
    .map(user -> user.getName())
    .collect(Collectors.toList());

// 短变量仅在上下文清晰时使用
list.stream().map(i -> i * 2).collect(Collectors.toList());
```
