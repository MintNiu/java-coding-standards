# 集合与并发编程

## 集合使用规范

### ArrayList

```java
// subList 注意事项
List<String> list = new ArrayList<>(Arrays.asList("a", "b", "c", "d"));
List<String> subList = list.subList(1, 3);
// subList 是原 list 的视图，修改原 list 会导致 subList 操作抛出 ConcurrentModificationException
// 禁止强转为 ArrayList
// ArrayList<String> arrayList = (ArrayList<String>) subList;  // ClassCastException

// toArray 正确用法
String[] array = list.toArray(new String[0]);

// 禁止在 foreach 中 remove/add
// 错误
for (String item : list) {
    if ("b".equals(item)) {
        list.remove(item);  // ConcurrentModificationException
    }
}

// 正确方式一：Iterator
Iterator<String> iterator = list.iterator();
while (iterator.hasNext()) {
    if ("b".equals(iterator.next())) {
        iterator.remove();
    }
}

// 正确方式二：removeIf
list.removeIf(item -> "b".equals(item));
```

### Map

```java
// toMap 必须使用三参数重载，防止 key 重复抛异常
Map<Long, UserDO> userMap = userList.stream()
    .collect(Collectors.toMap(
        UserDO::getId,
        Function.identity(),
        (existing, replacement) -> existing  // 合并策略
    ));

// keySet/values/entrySet 返回的集合不可修改
Map<String, String> map = new HashMap<>();
Set<String> keys = map.keySet();
// keys.add("newKey");  // UnsupportedOperationException

// 使用 computeIfAbsent 代替 containsKey + put
map.computeIfAbsent(key, k -> new ArrayList<>()).add(value);

// getOrDefault 处理可能为 null 的值
String value = map.getOrDefault(key, "default");
```

### 集合判空

```java
// 统一使用 CollectionUtils / MapUtils（Spring 或 Apache Commons）
import org.springframework.util.CollectionUtils;

if (CollectionUtils.isEmpty(list)) { ... }
if (CollectionUtils.isEmpty(map)) { ... }

// 或使用 Optional
Optional.ofNullable(list)
    .filter(l -> !l.isEmpty())
    .orElse(Collections.emptyList());

// 返回空集合而非 null
public List<UserVO> listUsers() {
    List<UserDO> users = userMapper.selectAll();
    if (CollectionUtils.isEmpty(users)) {
        return Collections.emptyList();  // 不要返回 null
    }
    return users.stream().map(UserConverter::toVO).toList();
}
```

## 并发编程规范

### 线程池配置

```java
// 禁止使用 Executors，必须通过 ThreadPoolExecutor 创建
@Configuration
public class ThreadPoolConfig {

    @Bean("taskExecutor")
    public ThreadPoolTaskExecutor taskExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(8);
        executor.setMaxPoolSize(16);
        executor.setQueueCapacity(256);
        executor.setKeepAliveSeconds(60);
        executor.setThreadNamePrefix("task-");
        executor.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());
        executor.setWaitForTasksToCompleteOnShutdown(true);
        executor.setAwaitTerminationSeconds(30);
        executor.initialize();
        return executor;
    }

    @Bean("asyncExecutor")
    public ThreadPoolTaskExecutor asyncExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(4);
        executor.setMaxPoolSize(8);
        executor.setQueueCapacity(128);
        executor.setThreadNamePrefix("async-");
        executor.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());
        executor.initialize();
        return executor;
    }
}
```

### 线程池参数选择

| 场景 | corePoolSize | maxPoolSize | queueCapacity | 说明 |
|------|-------------|-------------|---------------|------|
| CPU 密集型 | N+1 | N+1 | 有限队列 | N = CPU 核心数 |
| IO 密集型 | 2N | 2N | 有限队列 | N = CPU 核心数 |
| 混合型 | 根据实际调整 | 根据实际调整 | 有限队列 | 需压测验证 |

### CompletableFuture 使用

```java
@Service
@RequiredArgsConstructor
public class DashboardService {
    private final UserService userService;
    private final OrderService orderService;
    private final StatisticsService statisticsService;
    @Qualifier("taskExecutor")
    private final Executor taskExecutor;

    public DashboardVO getDashboard(Long userId) {
        CompletableFuture<UserVO> userFuture = CompletableFuture.supplyAsync(
            () -> userService.getUser(userId), taskExecutor);

        CompletableFuture<List<OrderVO>> orderFuture = CompletableFuture.supplyAsync(
            () -> orderService.listUserOrders(userId), taskExecutor);

        CompletableFuture<StatisticsVO> statFuture = CompletableFuture.supplyAsync(
            () -> statisticsService.getUserStatistics(userId), taskExecutor);

        CompletableFuture.allOf(userFuture, orderFuture, statFuture).join();

        return new DashboardVO(
            userFuture.join(),
            orderFuture.join(),
            statFuture.join()
        );
    }
}
```

### 线程安全

```java
// SimpleDateFormat 线程不安全，使用 java.time
// 错误
private static final SimpleDateFormat SDF = new SimpleDateFormat("yyyy-MM-dd");

// 正确
private static final DateTimeFormatter FORMATTER =
    DateTimeFormatter.ofPattern("yyyy-MM-dd");

LocalDate.now().format(FORMATTER);
LocalDateTime.parse("2024-01-01 10:00:00",
    DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss"));

// ThreadLocal 必须回收
private static final ThreadLocal<DateFormat> DATE_FORMAT_HOLDER =
    ThreadLocal.withInitial(() -> new SimpleDateFormat("yyyy-MM-dd"));

try {
    DateFormat df = DATE_FORMAT_HOLDER.get();
    // 使用 df
} finally {
    DATE_FORMAT_HOLDER.remove();  // 必须回收
}

// 推荐使用 TransmittableThreadLocal（阿里开源 TTL）在线程池中传递上下文
```

### 锁的使用

```java
// 优先使用锁区块而非锁方法
public class InventoryService {
    private final ReentrantLock lock = new ReentrantLock();

    public void deductStock(Long productId, int quantity) {
        lock.lock();
        try {
            // 只锁关键代码块
            int currentStock = getStock(productId);
            if (currentStock < quantity) {
                throw new BusinessException(ErrorCode.INSUFFICIENT_STOCK);
            }
            updateStock(productId, currentStock - quantity);
        } finally {
            lock.unlock();
        }
    }
}

// 多资源加锁顺序一致，防止死锁
// 始终按固定顺序获取锁
public void transfer(Account from, Account to, BigDecimal amount) {
    Account first = from.getId() < to.getId() ? from : to;
    Account second = from.getId() < to.getId() ? to : from;

    synchronized (first) {
        synchronized (second) {
            // 转账逻辑
        }
    }
}
```
