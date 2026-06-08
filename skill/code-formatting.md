# 代码格式详细规则

## 缩进与对齐

使用 4 个空格缩进，禁止 Tab：

```java
public class Example {
    private String name;

    public void method() {
        if (condition) {
            doSomething();
        } else {
            doOtherThing();
        }
    }
}
```

## 大括号规则

采用 K&R 风格（左括号不换行）：

```java
// 正确
if (condition) {
    doSomething();
} else if (otherCondition) {
    doOther();
} else {
    doDefault();
}

// 错误 - 左括号前换行
if (condition)
{
    doSomething();
}

// 空方法体
public void emptyMethod() {}
```

## 空格规则

```java
// 关键字与括号间有空格
if (condition) { }
for (int i = 0; i < 10; i++) { }
while (condition) { }
switch (value) { }
catch (Exception e) { }

// 方法名与括号间无空格
method(args);
obj.method(args);

// 运算符前后有空格
int result = a + b * c;
boolean flag = x > 0 && y < 100;

// 逗号后有空格
method(arg1, arg2, arg3);
List<String> list = Arrays.asList("a", "b", "c");

// 类型转换无空格
String str = (String) object;

// 数组声明
int[] array = new int[10];    // 正确
int array[] = new int[10];    // 错误
```

## 换行规则

单行不超过 120 字符，超长换行：

```java
// 方法调用链换行
String result = someService.getUserById(userId)
    .orElseThrow(() -> new BusinessException(ErrorCode.USER_NOT_FOUND))
    .getName();

// 参数过多时换行
public void methodWithLongName(
        String firstParameter,
        String secondParameter,
        String thirdParameter) {
    // ...
}

// 调用时参数换行
someObject.methodWithLongName(
    firstArg,
    secondArg,
    thirdArg
);

// 运算符换行：运算符与下文一起
String sql = "SELECT u.id, u.name, u.email "
    + "FROM users u "
    + "WHERE u.status = 'ACTIVE'";

// 三元表达式换行
String result = condition
    ? "这是条件为真时的返回值"
    : "这是条件为假时的返回值";
```

## 空行规则

```java
import java.util.List;
import java.util.Map;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import com.example.common.util.StringUtils;

public class ExampleService {
    private static final Logger log = LoggerFactory.getLogger(ExampleService.class);

    @Autowired
    private UserRepository userRepository;

    @Autowired
    private OrderRepository orderRepository;

    public void methodA() {
        // 逻辑段落之间空一行
        UserDO user = userRepository.getById(userId);
        checkNotNull(user);

        // 这里是第二段逻辑
        processUser(user);
        saveResult(user);
    }

    public void methodB() {
        // 方法之间空一行
    }
}
```

## 注释格式

```java
/**
 * 类说明
 *
 * @author 作者名
 * @date 创建日期
 */
public class Example {

    /**
     * 方法说明
     *
     * @param userId 用户ID
     * @param name   用户名
     * @return 用户视图对象
     * @throws BusinessException 用户不存在时抛出
     */
    public UserVO getUser(Long userId, String name) {
        // 单行注释：#号后空一格
        checkParam(userId);

        /*
         * 多行块注释（尽量少用，优先用 //）
         */
        return result;
    }
}
```

## import 规范

```java
// 1. 按字母顺序排列，分组间空一行
// 2. 禁止使用 * 导入（除非确实需要）
// 3. 删除无用的 import

import java.util.List;
import java.util.Map;
import java.util.Optional;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import com.example.common.exception.BusinessException;
import com.example.model.entity.UserDO;
```

## 注解规范

```java
// 类注解
@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)
public class UserServiceImpl implements UserService { }

// 方法注解
@Override
@Transactional(rollbackFor = Exception.class)
public UserVO createUser(CreateUserRequest request) { }

// 属性注解
@Autowired
private UserRepository userRepository;

// 注解独立一行，Javadoc 在注解之上
/**
 * 创建用户
 */
@Override
public UserVO createUser(CreateUserRequest request) { }
```
