# Heima Dianping - Redis Practice Project

[中文版](#中文版) | [English](#english-version)

---

## English Version

## 📝 Project Overview

This is a review application backend project based on Spring Boot 3.3.5 and Redis, primarily designed for learning and practicing various Redis application scenarios. The project covers Redis fundamentals, caching strategies, distributed locks, message queues, and other core technical points, combined with real business scenarios (such as flash sales, likes, follows, feed streams, etc.) for in-depth practice.

## 🛠️ Tech Stack

- **Java 21**
- **Spring Boot 3.3.5**
- **Redis** - Core caching and data storage
- **Redisson 3.23.5** - Distributed lock framework
- **MyBatis-Plus 3.5.7** - Database persistence framework
- **MySQL** - Relational database
- **Hutool 5.8.26** - Java utility library
- **Lombok 1.18.32** - Simplify Java code

## 📚 Core Features & Redis Application Scenarios

### 1. User Login & Session Management
**Tech Points: Redis Hash, TTL Expiration Strategy**

- Store verification codes in Redis with 2-minute expiration
- Token-based login mechanism with user info stored in Redis Hash
- Dual interceptor mechanism:
  - `RefreshTokenInterceptor`: Intercepts all requests, refreshes Token validity
  - `LoginInterceptor`: Intercepts login-required requests, validates user identity
- Use ThreadLocal to store user info, avoiding thread safety issues

**Related Files:**
- `UserServiceImpl.java` - User login logic
- `RefreshTokenInterceptor.java` - Token refresh interceptor
- `LoginInterceptor.java` - Login validation interceptor

### 2. Cache Application & Cache Problem Solutions
**Tech Points: Cache Penetration, Cache Breakdown, Cache Avalanche**

#### 2.1 Cache Penetration Solution
- **Problem**: Massive requests query non-existent data, causing requests to hit the database directly
- **Solution**: Cache null values with shorter expiration time (2 minutes)
- **Implementation**: `CacheClient.queryWithPassThrough()` method

#### 2.2 Cache Breakdown Solution
- **Problem**: Hot data expires instantly, massive requests access database simultaneously
- **Solution**: Logical expiration + Mutex lock
  - Hot data never expires, uses logical expiration time field
  - After expiration, mutex lock controls only one thread to rebuild cache
  - Other threads return old data, ensuring service availability
- **Implementation**: `CacheClient.queryWithLogicalExpire()` method

#### 2.3 Cache Avalanche Prevention
- **Solution**: Set random TTL to avoid massive cache expiration simultaneously

**Related Files:**
- `CacheClient.java` - Generic cache utility class
- `ShopServiceImpl.java` - Shop cache implementation
- `RedisData.java` - Logical expiration time wrapper class

### 3. Distributed Lock Implementation
**Tech Points: Redis SETNX, Lua Script, Redisson**

#### 3.1 Custom Distributed Lock
- Based on Redis SETNX command
- Use UUID + Thread ID as lock identifier to prevent accidental deletion
- Use Lua script to ensure atomicity of lock release
- Implement watchdog mechanism for automatic lock renewal

**Implementation Details:**
```java
// Acquire lock
setIfAbsent(key, ownerId, timeout, TimeUnit.SECONDS)

// Release lock (Lua script ensures atomicity)
if redis.call('GET', KEYS[1]) == ARGV[1] then
    return redis.call('DEL', KEYS[1])
else
    return 0
end
```

#### 3.2 Redisson Distributed Lock
- Use Redisson's distributed lock implementation
- Advanced features: auto-renewal, reentrant, fair lock
- Configuration file: `RedissonConfig.java`

**Related Files:**
- `SimpleRedisLock.java` - Custom distributed lock
- `ILock.java` - Lock interface definition
- `unlock.lua` - Lua script for lock release
- `RedissonConfig.java` - Redisson configuration

### 4. Global Unique ID Generator
**Tech Points: Redis INCR, Snowflake Algorithm Concept**

- Use Redis INCR command to generate auto-increment sequence numbers
- ID Structure: `[Timestamp(31 bits)] + [Sequence Number(32 bits)]`
- Store counters partitioned by day to avoid single key being too large
- Auto-set expiration time to avoid excessive Redis memory usage

**Related Files:**
- `RedisIdWorker.java` - Global ID generator

### 5. Flash Sale System Implementation
**Tech Points: Lua Script, Redis Stream, Asynchronous Processing**

#### 5.1 Flash Sale Process Optimization Evolution

**Version 1: Basic Implementation**
- Use database optimistic lock to prevent overselling
- Use distributed lock to implement one order per user

**Version 2: Lua Script + Blocking Queue**
- Use Lua script to complete stock check and deduction in Redis
- Write order info to JVM blocking queue
- Asynchronous thread processes order persistence

**Version 3: Lua Script + Redis Stream (Current Version)**
- Use Redis Stream as message queue
- Support message acknowledgment (ACK) mechanism
- Support Pending List for handling abnormal messages
- Higher reliability and persistence capability

#### 5.2 Core Implementation
```lua
-- seckill_stream.lua
-- 1. Check stock
-- 2. Check if user already purchased
-- 3. Deduct stock
-- 4. Record user purchase info
-- 5. Send message to Stream
```

**Related Files:**
- `VoucherOrderServiceImpl.java` - Flash sale order service
- `seckill.lua` - Flash sale Lua script (blocking queue version)
- `seckill_stream.lua` - Flash sale Lua script (Stream version)

### 6. Like Feature
**Tech Points: Redis ZSet, Leaderboard**

- Use ZSet to store liked users, score is like timestamp
- Support like/unlike operations
- Support querying liked user list (sorted by time)
- Maintain blog popularity leaderboard

**Implementation Details:**
- Key: `blog:liked:{blogId}`
- Value: userId
- Score: Like timestamp

**Related Files:**
- `BlogServiceImpl.java` - Blog like logic

### 7. Follow Feature
**Tech Points: Redis Set, Set Operations**

- Use Set to store user follow list
- Support follow/unfollow operations
- Support querying common follows (Set intersection operation)

**Implementation Details:**
- Key: `follow:{userId}`
- Value: Set of followed user IDs

**Related Files:**
- `FollowServiceImpl.java` - Follow feature implementation

### 8. Feed Stream Implementation (Push Mode)
**Tech Points: Redis ZSet, Scroll Pagination**

- Use ZSet to implement user inbox
- Push to all followers when publishing blog
- Implement timestamp-based scroll pagination query
- Solve data duplication and omission during pagination

**Implementation Details:**
- Key: `feed:{userId}`
- Value: blogId
- Score: Publish timestamp
- Scroll pagination parameters: max (last minimum timestamp), offset (offset value)

**Related Files:**
- `BlogServiceImpl.saveBlog()` - Push blog to followers' inbox
- `BlogServiceImpl.queryBlogOfFollow()` - Scroll pagination query

### 9. Nearby Shop Query
**Tech Points: Redis GEO**

- Use GEO data structure to store shop coordinate information
- Support querying nearby shops sorted by distance
- Store by shop type grouping

**Implementation Details:**
- Key: `shop:geo:{typeId}`
- Use GEOSEARCH command to query nearby shops
- Support pagination query

**Related Files:**
- `ShopServiceImpl.initShopGeo()` - Initialize GEO data
- `ShopServiceImpl.queryShopByType()` - Query nearby shops

### 10. User Check-in Feature
**Tech Points: Redis Bitmap**

- Use Bitmap to store user check-in records
- One Bitmap per user per month
- Support counting consecutive check-in days

**Implementation Details:**
- Key: `sign:{userId}:{yyyyMM}`
- Offset: Day of the month (starting from 0)

## 📁 Project Structure

```
src/main/java/com/hmdp/
├── config/                    # Configuration classes
│   ├── MvcConfig.java        # MVC configuration (interceptors)
│   ├── MybatisConfig.java    # MyBatis configuration
│   └── RedissonConfig.java   # Redisson configuration
├── controller/               # Controller layer
├── dto/                      # Data Transfer Objects
├── entity/                   # Entity classes
├── interceptor/              # Interceptors
│   ├── LoginInterceptor.java           # Login interceptor
│   └── RefreshTokenInterceptor.java    # Token refresh interceptor
├── mapper/                   # Data access layer
├── service/                  # Business logic layer
│   └── impl/
│       ├── UserServiceImpl.java         # User service
│       ├── ShopServiceImpl.java         # Shop service
│       ├── VoucherOrderServiceImpl.java # Flash sale order service
│       ├── BlogServiceImpl.java         # Blog service
│       └── FollowServiceImpl.java       # Follow service
└── utils/                    # Utility classes
    ├── CacheClient.java      # Cache utility class
    ├── RedisIdWorker.java    # Global ID generator
    ├── SimpleRedisLock.java  # Custom distributed lock
    ├── ILock.java            # Lock interface
    ├── RedisConstants.java   # Redis constants
    └── UserHolder.java       # User info holder

src/main/resources/
├── application.yaml          # Application configuration
├── db/
│   └── hmdp.sql             # Database script
└── luaScript/               # Lua scripts
    ├── seckill.lua          # Flash sale script (blocking queue version)
    ├── seckill_stream.lua   # Flash sale script (Stream version)
    └── unlock.lua           # Lock release script
```

## 🚀 Quick Start

### 1. Requirements

- JDK 21+
- Maven 3.6+
- MySQL 8.0+
- Redis 6.0+

### 2. Database Initialization

```bash
# Execute database script
mysql -u root -p < src/main/resources/db/hmdp.sql
```

### 3. Configuration File

Create `application-dev.yaml` file and configure database and Redis connection info:

```yaml
hm-dianping:
  datasource:
    driver-class-name: com.mysql.cj.jdbc.Driver
    host: localhost
    port: 3306
    database: hmdp
    username: root
    password: your_password
  data:
    redis:
      host: localhost
      port: 6379
      password: your_redis_password
      database: 0
      lettuce:
        pool:
          max-active: 10
          max-wait: -1ms
          max-idle: 5
          min-idle: 0
```

### 4. Start Project

```bash
mvn clean package
java -jar target/hm-dianping-0.0.1-SNAPSHOT.jar
```

Or run `HmDianPingApplication.java` directly in IDE

### 5. Access Application

After project starts, visit `http://localhost:8080`

## 📖 Redis Knowledge Summary

### 1. Data Structure Applications

| Data Structure | Use Cases | Project Usage |
|----------------|-----------|---------------|
| String | Simple cache, counter | Verification code storage, stock quantity, global ID generation |
| Hash | Object storage | User info storage |
| Set | Deduplication, set operations | Follow list, common follows |
| ZSet | Leaderboard, sorted set | Like list, feed stream, blog popularity ranking |
| GEO | Geolocation | Nearby shop query |
| Bitmap | Check-in, statistics | User check-in records |
| Stream | Message queue | Flash sale order async processing |

### 2. Cache Strategies

- **Cache Penetration**: Cache null values
- **Cache Breakdown**: Logical expiration + Mutex lock
- **Cache Avalanche**: Random TTL
- **Cache Update**: Update database first, then delete cache

### 3. Distributed Lock

- **Basic Implementation**: SETNX + expiration time
- **Prevent Accidental Deletion**: UUID + Thread ID
- **Atomicity**: Lua script
- **Auto-renewal**: Watchdog mechanism
- **Advanced Features**: Redisson (reentrant, fair lock, red lock)

### 4. Message Queue

- **List**: Simple queue (LPUSH + BRPOP)
- **PubSub**: Publish-subscribe (no persistence)
- **Stream**: Professional message queue (supports ACK, Pending List, consumer groups)

## 🔍 Core Code Examples

### Cache Penetration Solution

```java
public <R, ID> R queryWithPassThrough(
    String keyPrefix, ID id, Class<R> type, 
    Function<ID, R> dbFallback, Long time, TimeUnit timeUnit) {
    
    // 1. Query cache
    String key = keyPrefix + id;
    String valueStr = stringRedisTemplate.opsForValue().get(key);
    
    // 2. Cache hit, return directly
    if (StrUtil.isNotBlank(valueStr)) {
        return JSONUtil.toBean(valueStr, type);
    }
    
    // 3. Hit null cache, return error
    if (valueStr != null) {
        throw new RuntimeException("Result Not Found!");
    }
    
    // 4. Query database
    R result = dbFallback.apply(id);
    
    // 5. Database miss, cache null value
    if (result == null) {
        this.set(key, "", CACHE_NULL_TTL, TimeUnit.MINUTES);
        throw new RuntimeException("Result Not Found!");
    }
    
    // 6. Database hit, write to cache
    this.set(key, result, time, timeUnit);
    return result;
}
```

### Flash Sale Lua Script

```lua
-- 1. Check stock
local stock = tonumber(redis.call('GET', KEYS[1]))
if stock < 1 then
    return 1 -- Insufficient stock
end

-- 2. Check if user already purchased
local isMember = redis.call('SISMEMBER', KEYS[2], ARGV[1])
if isMember == 1 then
    return 2 -- Already purchased
end

-- 3. Deduct stock
redis.call('INCRBY', KEYS[1], -1)

-- 4. Record user purchase
redis.call('SADD', KEYS[2], ARGV[1])

-- 5. Send message to Stream
redis.call('XADD', KEYS[3], '*',
    'orderId', ARGV[3],
    'userId', ARGV[1],
    'voucherId', ARGV[2])

return 0
```

### Feed Stream Scroll Pagination

```java
public ScrollResult queryBlogOfFollow(Long max, Integer offset) {
    Long userId = UserHolder.getUser().getId();
    
    // 1. Scroll query inbox
    Set<TypedTuple<String>> typedTuples = stringRedisTemplate.opsForZSet()
        .reverseRangeByScoreWithScores(
            FEED_KEY + userId, 0, max, offset, 2);
    
    // 2. Parse data, calculate next pagination parameters
    List<Long> blogIds = new ArrayList<>();
    long minTime = 0;
    int nextOffset = 1;
    
    for (TypedTuple<String> tuple : typedTuples) {
        blogIds.add(Long.valueOf(tuple.getValue()));
        long time = tuple.getScore().longValue();
        
        if (time == minTime) {
            nextOffset++;
        } else {
            minTime = time;
            nextOffset = 1;
        }
    }
    
    // 3. Query blogs and return
    List<Blog> blogs = listByIds(blogIds);
    return ScrollResult.builder()
        .list(blogs)
        .minTime(minTime)
        .offset(nextOffset)
        .build();
}
```

## 💡 Learning Points

### 1. Redis Fundamentals
- ✅ 5 basic data types and their use cases
- ✅ 3 special data types (GEO, Bitmap, HyperLogLog)
- ✅ Redis persistence mechanisms (RDB, AOF)
- ✅ Redis expiration strategies and memory eviction policies

### 2. Cache Problems
- ✅ Principles and solutions for cache penetration, breakdown, and avalanche
- ✅ Cache update strategies (Cache Aside, Read/Write Through, Write Behind)
- ✅ Cache consistency issues

### 3. Distributed Lock
- ✅ Redis-based distributed lock implementation
- ✅ Lock reentrancy, fairness, timeout renewal
- ✅ Redisson framework usage

### 4. Message Queue
- ✅ Redis Stream usage
- ✅ Message acknowledgment mechanism (ACK)
- ✅ Pending List handling

### 5. Practical Scenarios
- ✅ Flash sale system design
- ✅ Feed stream design (push mode, pull mode, push-pull hybrid)
- ✅ Social features like likes and follows
- ✅ Nearby people/shops (GEO)
- ✅ Check-in statistics (Bitmap)

## 📝 Notes

1. **Production Environment Optimization**
   - Configure Redis connection pool parameters
   - Set reasonable timeout values
   - Monitor Redis memory usage
   - Use Redis cluster for high availability

2. **Code Standards**
   - Use constant class to manage Redis keys
   - Unified exception handling
   - Log critical operations
   - Unit test coverage for core logic

3. **Performance Optimization**
   - Use Pipeline for batch operations
   - Avoid big key issues
   - Set reasonable expiration times
   - Use Lua scripts to ensure atomicity

## 🤝 Contributing

Issues and Pull Requests are welcome!

## 📄 License

This project is for learning and communication purposes only. Do not use for commercial purposes.

## 📮 Contact

Feel free to discuss through Issues if you have any questions.

---

## 中文版

## 📝 项目简介

这是一个基于 Spring Boot 3.3.5 和 Redis 的点评类应用后端项目，主要用于学习和实践 Redis 的各种应用场景。项目涵盖了 Redis 的基础使用、缓存策略、分布式锁、消息队列等核心技术点，并结合实际业务场景（如秒杀、点赞、关注、Feed流等）进行了深入实践。

## 🛠️ 技术栈

- **Java 21**
- **Spring Boot 3.3.5**
- **Redis** - 核心缓存与数据存储
- **Redisson 3.23.5** - 分布式锁框架
- **MyBatis-Plus 3.5.7** - 数据库持久层框架
- **MySQL** - 关系型数据库
- **Hutool 5.8.26** - Java工具类库
- **Lombok 1.18.32** - 简化Java代码

## 📚 核心功能与 Redis 应用场景

### 1. 用户登录与会话管理
**技术点：Redis Hash、TTL过期策略**

- 使用 Redis 存储验证码，设置2分钟过期时间
- 基于 Token 的登录机制，用户信息存储在 Redis Hash 中
- 实现双拦截器机制：
  - `RefreshTokenInterceptor`：拦截所有请求，刷新 Token 有效期
  - `LoginInterceptor`：拦截需要登录的请求，验证用户身份
- 使用 ThreadLocal 存储用户信息，避免线程安全问题

**相关文件：**
- `UserServiceImpl.java` - 用户登录逻辑
- `RefreshTokenInterceptor.java` - Token 刷新拦截器
- `LoginInterceptor.java` - 登录验证拦截器

### 2. 缓存应用与缓存问题解决
**技术点：缓存穿透、缓存击穿、缓存雪崩**

#### 2.1 缓存穿透解决方案
- **问题**：大量请求查询不存在的数据，导致请求直接打到数据库
- **解决方案**：缓存空值，设置较短的过期时间（2分钟）
- **实现**：`CacheClient.queryWithPassThrough()` 方法

#### 2.2 缓存击穿解决方案
- **问题**：热点数据过期瞬间，大量请求同时访问数据库
- **解决方案**：逻辑过期 + 互斥锁
  - 热点数据永不过期，使用逻辑过期时间字段
  - 过期后通过互斥锁控制只有一个线程重建缓存
  - 其他线程返回旧数据，保证服务可用性
- **实现**：`CacheClient.queryWithLogicalExpire()` 方法

#### 2.3 缓存雪崩预防
- **解决方案**：设置随机的 TTL，避免大量缓存同时过期

**相关文件：**
- `CacheClient.java` - 通用缓存工具类
- `ShopServiceImpl.java` - 商铺缓存实现
- `RedisData.java` - 逻辑过期时间封装类

### 3. 分布式锁实现
**技术点：Redis SETNX、Lua脚本、Redisson**

#### 3.1 自定义分布式锁
- 基于 Redis SETNX 命令实现
- 使用 UUID + 线程ID 作为锁标识，防止误删
- 使用 Lua 脚本保证释放锁的原子性
- 实现看门狗机制，自动续期锁

**实现细节：**
```java
// 获取锁
setIfAbsent(key, ownerId, timeout, TimeUnit.SECONDS)

// 释放锁（Lua脚本保证原子性）
if redis.call('GET', KEYS[1]) == ARGV[1] then
    return redis.call('DEL', KEYS[1])
else
    return 0
end
```

#### 3.2 Redisson 分布式锁
- 使用 Redisson 提供的分布式锁实现
- 自动续期、可重入、公平锁等高级特性
- 配置文件：`RedissonConfig.java`

**相关文件：**
- `SimpleRedisLock.java` - 自定义分布式锁
- `ILock.java` - 锁接口定义
- `unlock.lua` - 释放锁的 Lua 脚本
- `RedissonConfig.java` - Redisson 配置

### 4. 全局唯一ID生成器
**技术点：Redis INCR、雪花算法思想**

- 使用 Redis 的 INCR 命令生成自增序列号
- ID 结构：`[时间戳(31位)] + [序列号(32位)]`
- 按天分区存储计数器，避免单个 key 过大
- 自动设置过期时间，避免 Redis 内存占用过多

**相关文件：**
- `RedisIdWorker.java` - 全局ID生成器

### 5. 秒杀系统实现
**技术点：Lua脚本、Redis Stream、异步处理**

#### 5.1 秒杀流程优化演进

**版本1：基础实现**
- 使用数据库乐观锁防止超卖
- 使用分布式锁实现一人一单

**版本2：Lua脚本 + 阻塞队列**
- 使用 Lua 脚本在 Redis 中完成库存判断和扣减
- 订单信息写入 JVM 阻塞队列
- 异步线程处理订单入库

**版本3：Lua脚本 + Redis Stream（当前版本）**
- 使用 Redis Stream 作为消息队列
- 支持消息确认（ACK）机制
- 支持 Pending List，处理异常消息
- 更高的可靠性和持久化能力

#### 5.2 核心实现
```lua
-- seckill_stream.lua
-- 1. 判断库存
-- 2. 判断用户是否已购买
-- 3. 扣减库存
-- 4. 记录用户购买信息
-- 5. 发送消息到 Stream
```

**相关文件：**
- `VoucherOrderServiceImpl.java` - 秒杀订单服务
- `seckill.lua` - 秒杀Lua脚本（阻塞队列版本）
- `seckill_stream.lua` - 秒杀Lua脚本（Stream版本）

### 6. 点赞功能
**技术点：Redis ZSet、排行榜**

- 使用 ZSet 存储点赞用户，score 为点赞时间戳
- 支持点赞/取消点赞
- 支持查询点赞用户列表（按时间排序）
- 维护博客热度排行榜

**实现细节：**
- Key: `blog:liked:{blogId}`
- Value: userId
- Score: 点赞时间戳

**相关文件：**
- `BlogServiceImpl.java` - 博客点赞逻辑

### 7. 关注功能
**技术点：Redis Set、集合运算**

- 使用 Set 存储用户关注列表
- 支持关注/取关操作
- 支持查询共同关注（Set 交集运算）

**实现细节：**
- Key: `follow:{userId}`
- Value: 关注的用户ID集合

**相关文件：**
- `FollowServiceImpl.java` - 关注功能实现

### 8. Feed流实现（推模式）
**技术点：Redis ZSet、滚动分页**

- 使用 ZSet 实现用户收件箱
- 发布博客时推送给所有粉丝
- 实现基于时间戳的滚动分页查询
- 解决分页时数据重复和遗漏问题

**实现细节：**
- Key: `feed:{userId}`
- Value: blogId
- Score: 发布时间戳
- 滚动分页参数：max（上次最小时间戳）、offset（偏移量）

**相关文件：**
- `BlogServiceImpl.saveBlog()` - 推送博客到粉丝收件箱
- `BlogServiceImpl.queryBlogOfFollow()` - 滚动分页查询

### 9. 附近商铺查询
**技术点：Redis GEO**

- 使用 GEO 数据结构存储商铺坐标信息
- 支持按距离排序查询附近商铺
- 按商铺类型分组存储

**实现细节：**
- Key: `shop:geo:{typeId}`
- 使用 GEOSEARCH 命令查询附近商铺
- 支持分页查询

**相关文件：**
- `ShopServiceImpl.initShopGeo()` - 初始化GEO数据
- `ShopServiceImpl.queryShopByType()` - 查询附近商铺

### 10. 用户签到功能
**技术点：Redis Bitmap**

- 使用 Bitmap 存储用户签到记录
- 每个用户每月一个 Bitmap
- 支持统计连续签到天数

**实现细节：**
- Key: `sign:{userId}:{yyyyMM}`
- Offset: 当月第几天（从0开始）

## 📁 项目结构

```
src/main/java/com/hmdp/
├── config/                    # 配置类
│   ├── MvcConfig.java        # MVC配置（拦截器）
│   ├── MybatisConfig.java    # MyBatis配置
│   └── RedissonConfig.java   # Redisson配置
├── controller/               # 控制器层
├── dto/                      # 数据传输对象
├── entity/                   # 实体类
├── interceptor/              # 拦截器
│   ├── LoginInterceptor.java           # 登录拦截器
│   └── RefreshTokenInterceptor.java    # Token刷新拦截器
├── mapper/                   # 数据访问层
├── service/                  # 业务逻辑层
│   └── impl/
│       ├── UserServiceImpl.java         # 用户服务
│       ├── ShopServiceImpl.java         # 商铺服务
│       ├── VoucherOrderServiceImpl.java # 秒杀订单服务
│       ├── BlogServiceImpl.java         # 博客服务
│       └── FollowServiceImpl.java       # 关注服务
└── utils/                    # 工具类
    ├── CacheClient.java      # 缓存工具类
    ├── RedisIdWorker.java    # 全局ID生成器
    ├── SimpleRedisLock.java  # 自定义分布式锁
    ├── ILock.java            # 锁接口
    ├── RedisConstants.java   # Redis常量
    └── UserHolder.java       # 用户信息持有者

src/main/resources/
├── application.yaml          # 应用配置
├── db/
│   └── hmdp.sql             # 数据库脚本
└── luaScript/               # Lua脚本
    ├── seckill.lua          # 秒杀脚本（阻塞队列版）
    ├── seckill_stream.lua   # 秒杀脚本（Stream版）
    └── unlock.lua           # 释放锁脚本
```

## 🚀 快速开始

### 1. 环境要求

- JDK 21+
- Maven 3.6+
- MySQL 8.0+
- Redis 6.0+

### 2. 数据库初始化

```bash
# 执行数据库脚本
mysql -u root -p < src/main/resources/db/hmdp.sql
```

### 3. 配置文件

创建 `application-dev.yaml` 文件，配置数据库和Redis连接信息：

```yaml
hm-dianping:
  datasource:
    driver-class-name: com.mysql.cj.jdbc.Driver
    host: localhost
    port: 3306
    database: hmdp
    username: root
    password: your_password
  data:
    redis:
      host: localhost
      port: 6379
      password: your_redis_password
      database: 0
      lettuce:
        pool:
          max-active: 10
          max-wait: -1ms
          max-idle: 5
          min-idle: 0
```

### 4. 启动项目

```bash
mvn clean package
java -jar target/hm-dianping-0.0.1-SNAPSHOT.jar
```

或使用 IDE 直接运行 `HmDianPingApplication.java`

### 5. 访问应用

项目启动后，访问 `http://localhost:8080`

## 📖 Redis 知识点总结

### 1. 数据结构应用

| 数据结构 | 应用场景 | 项目中的使用 |
|---------|---------|-------------|
| String | 简单缓存、计数器 | 验证码存储、库存数量、全局ID生成 |
| Hash | 对象存储 | 用户信息存储 |
| Set | 去重、集合运算 | 关注列表、共同关注 |
| ZSet | 排行榜、有序集合 | 点赞列表、Feed流、博客热度排行 |
| GEO | 地理位置 | 附近商铺查询 |
| Bitmap | 签到、统计 | 用户签到记录 |
| Stream | 消息队列 | 秒杀订单异步处理 |

### 2. 缓存策略

- **缓存穿透**：缓存空值
- **缓存击穿**：逻辑过期 + 互斥锁
- **缓存雪崩**：随机TTL
- **缓存更新**：先更新数据库，再删除缓存

### 3. 分布式锁

- **基础实现**：SETNX + 过期时间
- **防误删**：UUID + 线程ID
- **原子性**：Lua 脚本
- **自动续期**：看门狗机制
- **高级特性**：Redisson（可重入、公平锁、红锁）

### 4. 消息队列

- **List**：简单队列（LPUSH + BRPOP）
- **PubSub**：发布订阅（无持久化）
- **Stream**：专业消息队列（支持ACK、Pending List、消费者组）

## 🔍 核心代码示例

### 缓存穿透解决方案

```java
public <R, ID> R queryWithPassThrough(
    String keyPrefix, ID id, Class<R> type, 
    Function<ID, R> dbFallback, Long time, TimeUnit timeUnit) {
    
    // 1. 查询缓存
    String key = keyPrefix + id;
    String valueStr = stringRedisTemplate.opsForValue().get(key);
    
    // 2. 缓存命中，直接返回
    if (StrUtil.isNotBlank(valueStr)) {
        return JSONUtil.toBean(valueStr, type);
    }
    
    // 3. 命中空值缓存，返回错误
    if (valueStr != null) {
        throw new RuntimeException("Result Not Found!");
    }
    
    // 4. 查询数据库
    R result = dbFallback.apply(id);
    
    // 5. 数据库未命中，缓存空值
    if (result == null) {
        this.set(key, "", CACHE_NULL_TTL, TimeUnit.MINUTES);
        throw new RuntimeException("Result Not Found!");
    }
    
    // 6. 数据库命中，写入缓存
    this.set(key, result, time, timeUnit);
    return result;
}
```

### 秒杀Lua脚本

```lua
-- 1. 判断库存
local stock = tonumber(redis.call('GET', KEYS[1]))
if stock < 1 then
    return 1 -- 库存不足
end

-- 2. 判断用户是否已购买
local isMember = redis.call('SISMEMBER', KEYS[2], ARGV[1])
if isMember == 1 then
    return 2 -- 已购买
end

-- 3. 扣减库存
redis.call('INCRBY', KEYS[1], -1)

-- 4. 记录用户购买
redis.call('SADD', KEYS[2], ARGV[1])

-- 5. 发送消息到Stream
redis.call('XADD', KEYS[3], '*',
    'orderId', ARGV[3],
    'userId', ARGV[1],
    'voucherId', ARGV[2])

return 0
```

### Feed流滚动分页

```java
public ScrollResult queryBlogOfFollow(Long max, Integer offset) {
    Long userId = UserHolder.getUser().getId();
    
    // 1. 滚动查询收件箱
    Set<TypedTuple<String>> typedTuples = stringRedisTemplate.opsForZSet()
        .reverseRangeByScoreWithScores(
            FEED_KEY + userId, 0, max, offset, 2);
    
    // 2. 解析数据，计算下次分页参数
    List<Long> blogIds = new ArrayList<>();
    long minTime = 0;
    int nextOffset = 1;
    
    for (TypedTuple<String> tuple : typedTuples) {
        blogIds.add(Long.valueOf(tuple.getValue()));
        long time = tuple.getScore().longValue();
        
        if (time == minTime) {
            nextOffset++;
        } else {
            minTime = time;
            nextOffset = 1;
        }
    }
    
    // 3. 查询博客并返回
    List<Blog> blogs = listByIds(blogIds);
    return ScrollResult.builder()
        .list(blogs)
        .minTime(minTime)
        .offset(nextOffset)
        .build();
}
```

## 💡 学习要点

### 1. Redis 基础
- ✅ 5种基本数据类型的使用场景
- ✅ 3种特殊数据类型（GEO、Bitmap、HyperLogLog）
- ✅ Redis 持久化机制（RDB、AOF）
- ✅ Redis 过期策略和内存淘汰策略

### 2. 缓存问题
- ✅ 缓存穿透、击穿、雪崩的原理和解决方案
- ✅ 缓存更新策略（Cache Aside、Read/Write Through、Write Behind）
- ✅ 缓存一致性问题

### 3. 分布式锁
- ✅ 基于 Redis 的分布式锁实现
- ✅ 锁的可重入性、公平性、超时续期
- ✅ Redisson 框架的使用

### 4. 消息队列
- ✅ Redis Stream 的使用
- ✅ 消息确认机制（ACK）
- ✅ Pending List 处理

### 5. 实战场景
- ✅ 秒杀系统设计
- ✅ Feed流设计（推模式、拉模式、推拉结合）
- ✅ 点赞、关注等社交功能
- ✅ 附近的人/商铺（GEO）
- ✅ 签到统计（Bitmap）

## 📝 注意事项

1. **生产环境优化**
   - 配置 Redis 连接池参数
   - 设置合理的超时时间
   - 监控 Redis 内存使用情况
   - 使用 Redis 集群提高可用性

2. **代码规范**
   - 使用常量类管理 Redis Key
   - 统一异常处理
   - 日志记录关键操作
   - 单元测试覆盖核心逻辑

3. **性能优化**
   - 使用 Pipeline 批量操作
   - 避免大 Key 问题
   - 合理设置过期时间
   - 使用 Lua 脚本保证原子性

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📄 许可证

本项目仅用于学习和交流，请勿用于商业用途。

## 📮 联系方式

如有问题，欢迎通过 Issue 交流讨论。

---

**Happy Coding! 🎉**
