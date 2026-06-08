# SQL 规范与工程实践

## SQL 编写规范

### 查询规范

```sql
-- 禁止 SELECT *，明确指定字段
SELECT id, user_name, email, phone, status, created_at
FROM t_user
WHERE status = 1;

-- count 使用 count(*)
SELECT count(*) FROM t_user WHERE status = 1;

-- NULL 值处理：sum 需要 IFNULL
SELECT IFNULL(SUM(amount), 0) AS total_amount
FROM t_order
WHERE user_id = #{userId};

-- ISNULL 判断 NULL
SELECT * FROM t_user WHERE ISNULL(deleted_at);

-- in 操作控制在 1000 以内
-- 超过时考虑分批查询或使用 JOIN
```

### 索引规范

```sql
-- 命名规范
-- 主键: pk_字段名
-- 唯一索引: uk_字段名
-- 普通索引: idx_字段名

-- 联合索引遵循最左前缀原则
CREATE INDEX idx_user_status_created ON t_user(status, created_at);

-- 区分度高的字段放左边
-- 正确：gender 区分度低，不放在联合索引首位
CREATE INDEX idx_created_status ON t_user(created_at, status);
```

### 分页查询

```java
// Service 层分页实现
public PageResult<UserVO> pageUsers(UserQuery query) {
    // 1. 先 count，为 0 直接返回
    long total = userMapper.countByCondition(query);
    if (total == 0) {
        return new PageResult<>(Collections.emptyList(), 0, query.getPageNum(), query.getPageSize());
    }

    // 2. 计算偏移量
    int offset = (query.getPageNum() - 1) * query.getPageSize();

    // 3. 查询数据
    List<UserDO> users = userMapper.selectByCondition(
        query.getStatus(),
        query.getKeyword(),
        offset,
        query.getPageSize()
    );

    // 4. 转换返回
    List<UserVO> voList = users.stream()
        .map(UserConverter::toVO)
        .toList();

    return new PageResult<>(voList, total, query.getPageNum(), query.getPageSize());
}
```

```sql
<!-- MyBatis XML -->
<select id="selectByCondition" resultType="UserDO">
    SELECT id, user_name, email, phone, status, created_at
    FROM t_user
    <where>
        <if test="status != null">
            AND status = #{status}
        </if>
        <if test="keyword != null and keyword != ''">
            AND (user_name LIKE CONCAT('%', #{keyword}, '%')
                 OR email LIKE CONCAT('%', #{keyword}, '%'))
        </if>
    </where>
    ORDER BY created_at DESC
    LIMIT #{offset}, #{pageSize}
</select>
```

## MyBatis 规范

### Mapper 接口

```java
@Mapper
public interface UserMapper {
    UserDO selectById(@Param("id") Long id);

    List<UserDO> selectByCondition(
        @Param("status") Integer status,
        @Param("keyword") String keyword,
        @Param("offset") int offset,
        @Param("pageSize") int pageSize
    );

    long countByCondition(@Param("status") Integer status,
                          @Param("keyword") String keyword);

    int insert(UserDO user);

    int updateById(UserDO user);

    int deleteById(@Param("id") Long id);
}
```

### 实体类与数据库映射

```java
@Data
@TableName("t_user")
public class UserDO {
    @TableId(type = IdType.AUTO)
    private Long id;

    private String userName;
    private String email;
    private String phone;
    private Integer status;

    @TableField(fill = FieldFill.INSERT)
    private LocalDateTime createdAt;

    @TableField(fill = FieldFill.INSERT_UPDATE)
    private LocalDateTime updatedAt;

    @TableLogic
    private Integer deleted;
}
```

## 数据库设计规范

### 表设计强制要求

- 表和字段名使用小写字母加下划线，禁止大写开头
- 禁止使用数据库关键字作为表名或字段名
- 小数类型为 `decimal`，禁止使用 `float` 和 `double`
- 如果存储的字符串长度几乎相等，使用 `char` 定长字符串类型
- `varchar` 是可变长字符串，不预先分配存储空间，超过 5000 长度使用 `text` 类型并独立出一张表
- 表必备三字段：`id`（主键）、`created_at`（创建时间）、`updated_at`（更新时间）
- 禁止使用外键与级联，一切外键概念必须在应用层解决
- 禁止使用存储过程
- 单表行数超过 500 万行或单表容量超过 2GB 时，考虑分表
- 合适的字符存储长度，节约数据表空间、提高索引存储效率

### 数据订正

```sql
-- 数据订正必须先 SELECT 确认
-- Step 1: 确认影响范围
SELECT count(*) FROM t_user WHERE status = 0 AND created_at < '2024-01-01';

-- Step 2: 确认无误后再 UPDATE/DELETE
UPDATE t_user SET status = 2
WHERE status = 0 AND created_at < '2024-01-01';

-- 批量更新使用分批处理，每批 500-1000 条
```

## 工程实践

### 依赖管理

```xml
<!-- pom.xml 核心结构 -->
<properties>
    <java.version>17</java.version>
    <spring-boot.version>3.2.0</spring-boot.version>
    <mybatis-plus.version>3.5.5</mybatis-plus.version>
</properties>

<!-- 禁止 SNAPSHOT 版本上线 -->
<!-- 正确 -->
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-boot-starter</artifactId>
    <version>3.5.5</version>
</dependency>

<!-- 错误：线上禁止 SNAPSHOT -->
<dependency>
    <groupId>com.example</groupId>
    <artifactId>common-lib</artifactId>
    <version>1.0.0-SNAPSHOT</version>
</dependency>
```

### 配置管理

```yaml
# application.yml 结构
spring:
  application:
    name: user-service
  profiles:
    active: ${SPRING_PROFILES_ACTIVE:dev}

server:
  port: 8080
  servlet:
    context-path: /api

# 敏感配置使用环境变量或配置中心
  datasource:
    url: ${DB_URL}
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
```

### 单元测试

```java
@SpringBootTest
@RequiredArgsConstructor
class UserServiceTest {
    private final UserService userService;

    @Test
    @DisplayName("根据ID获取用户 - 用户存在")
    void getUser_existingUser_returnsUserVO() {
        // given
        Long userId = 1L;

        // when
        UserVO result = userService.getUser(userId);

        // then
        assertThat(result).isNotNull();
        assertThat(result.getId()).isEqualTo(userId);
        assertThat(result.getName()).isNotBlank();
    }

    @Test
    @DisplayName("根据ID获取用户 - 用户不存在抛出异常")
    void getUser_nonExistingUser_throwsException() {
        // given
        Long userId = -1L;

        // when & then
        assertThatThrownBy(() -> userService.getUser(userId))
            .isInstanceOf(BusinessException.class)
            .hasMessageContaining("用户不存在");
    }
}
```
