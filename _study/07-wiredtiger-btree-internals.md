# WiredTiger 存储引擎详解：接口、功能及实现原理

## 目录
1. [WiredTiger 简介与应用场景](#1-wiredtiger-简介与应用场景)
2. [编程接口使用示例](#2-编程接口使用示例)
3. [核心功能概要](#3-核心功能概要)
4. [功能实现原理深度剖析](#4-功能实现原理深度剖析)
5. [代码实现分析](#5-代码实现分析)

---

## 1. WiredTiger 简介与应用场景

### 1.1 什么是 WiredTiger

WiredTiger 是一个开源的高性能嵌入式数据库引擎，最初作为一个独立项目开发，后来成为 MongoDB 的默认存储引擎。它是现代 NoSQL 数据库中常用的存储引擎之一，以其卓越的性能特征而著称：

- **高并发处理能力**: 能够处理高并发读写操作
- **数据压缩**: 高效的行/列压缩技术
- **ACID 事务**: 支持多版本并发控制（MVCC）
- **LSM 和 B-Tree 混合**: 提供两种不同类型的B-Tree存储结构
- **预写日志 (WAL)**: 确保数据一致性与持久性

### 1.2 部署场景

WiredTiger 广泛应用于以下场景：
- **MongoDB**: 默认存储引擎
- **企业级应用**: 高性能、高压缩比的应用环境
- **数据仓库**: 支持列存储的分析场景
- **移动设备/嵌入式系统**: 低资源消耗的数据库需求

---

## 2. 编程接口使用示例

### 2.1 基本使用流程

以下是使用 WiredTiger 接口的基本代码示例：

```c
#include <wiredtiger.h>

int main() {
    WT_CONNECTION *conn;
    WT_SESSION *session;
    WT_CURSOR *cursor;
    int ret;

    // 1. 打开数据库连接
    ret = wiredtiger_open("/path/to/database", NULL, 
                          "create,cache_size=500M", &conn);
    if (ret != 0) {
        // 错误处理
        return ret;
    }

    // 2. 打开会话
    ret = conn->open_session(conn, NULL, NULL, &session);
    if (ret != 0) {
        conn->close(conn, NULL);
        return ret;
    }

    // 3. 创建表
    ret = session->create(session, "table:mytable", 
                         "key_format=S,value_format=S");
    if (ret != 0) {
        session->close(session, NULL);
        conn->close(conn, NULL);
        return ret;
    }

    // 4. 打开游标进行数据操作
    ret = session->open_cursor(session, "table:mytable", 
                              NULL, NULL, &cursor);
    if (ret != 0) {
        session->close(session, NULL);
        conn->close(conn, NULL);
        return ret;
    }

    // 5. 插入数据
    cursor->set_key(cursor, "key1");
    cursor->set_value(cursor, "value1");
    ret = cursor->insert(cursor);
    if (ret != 0) {
        // 处理错误
    }

    // 6. 查找数据
    cursor->set_key(cursor, "key1");
    ret = cursor->search(cursor);
    if (ret == 0) {
        const char *value;
        cursor->get_value(cursor, &value);
        printf("Found value: %s\n", value);
    }

    // 7. 清理资源
    cursor->close(cursor);
    session->close(session, NULL);
    conn->close(conn, NULL);

    return 0;
}
```

### 2.2 游标基本操作 API

```c
/* 数据读写操作 */
ret = cursor->get_key(cursor, &key);       // 获取当前记录的键
ret = cursor->get_value(cursor, &value);   // 获取当前记录的值
cursor->set_key(cursor, "key");           // 设置键
cursor->set_value(cursor, "value");       // 设置值

ret = cursor->next(cursor);              // 移动到下一条记录
ret = cursor->prev(cursor);              // 移动到上一条记录
ret = cursor->search(cursor);            // 搜索指定键
ret = cursor->insert(cursor);            // 插入记录
ret = cursor->update(cursor);            // 更新记录
ret = cursor->remove(cursor);            // 删除记录

/* 游标的定位操作 */
ret = cursor->compare(cursor, other_cursor, &compare_result);  // 比较两条游标
ret = cursor->search_near(cursor, &exact_position);           // 搜索最近匹配

/* 资源管理 */
ret = cursor->reset(cursor);            // 重置游标位置
ret = cursor->close(cursor);            // 关闭游标
```

### 2.3 事务管理

```c
// 开始事务
ret = session->begin_transaction(session, "isolation=snapshot");

// 插入/更新/删除操作...

if (success) {
    // 提交事务
    ret = session->commit_transaction(session, NULL);
} else {
    // 回滚事务
    ret = session->rollback_transaction(session, NULL);
}

// 时间戳操作
ret = conn->set_timestamp(conn, "stable_timestamp=1234567890");
ret = conn->query_timestamp(conn, hex_timestamp, "get=oldest");
```

### 2.4 事务管理的完整示例

```c
int transaction_example() {
    WT_CONNECTION *conn;
    WT_SESSION *session;
    WT_CURSOR *cursor;
    int ret;

    // 初始化
    ret = wiredtiger_open("./WT_HOME", NULL, "create", &conn);
    if (ret != 0) return ret;
    
    ret = conn->open_session(conn, NULL, NULL, &session);
    if (ret != 0) return ret;

    ret = session->create(session, "table:transaction_test", 
                         "key_format=S,value_format=S");
    if (ret != 0) {
        session->close(session, NULL);
        conn->close(conn, NULL);
        return ret;
    }

    // 示例事务操作
    ret = session->open_cursor(session, "table:transaction_test", NULL, NULL, &cursor);
    if (ret != 0) goto cleanup;

    /* 带隔离级别的事务 */
    ret = session->begin_transaction(session, "isolation=snapshot");
    if (ret != 0) goto cleanup;

    cursor->set_key(cursor, "trans_key");
    cursor->set_value(cursor, "trans_value");
    ret = cursor->insert(cursor);
    if (ret != 0) {
        session->rollback_transaction(session, NULL);
        goto cleanup;
    }

    // 在事务中可以有多个操作
    cursor->set_key(cursor, "another_key");
    cursor->set_value(cursor, "another_value");
    ret = cursor->insert(cursor);
    if (ret != 0) {
        session->rollback_transaction(session, NULL);
        goto cleanup;
    }

    // 提交事务
    ret = session->commit_transaction(session, NULL);
    if (ret != 0) goto cleanup;

cleanup:
    if (cursor) cursor->close(cursor);
    if (session) session->close(session, NULL);
    if (conn) conn->close(conn, NULL);
    return ret;
}
```

<!-- 更复杂的 API 使用场景 -->

### 2.5 数据批量修改与压缩示例

```c
int batch_and_compression_example() {
    WT_CONNECTION *conn;
    WT_SESSION *session;
    int ret;

    // 打开配置了压缩的数据库
    ret = wiredtiger_open("./WT_HOME", NULL, 
                          "create,cache_size=200M,"
                          "block_compressor=snappy,"
                          "checkpoint_sync=true", &conn);
    if (ret != 0) return ret;

    ret = conn->open_session(conn, NULL, NULL, &session);
    if (ret != 0) return ret;

    /* 创建带有压缩和特定页大小的表 */
    ret = session->create(session, "table:compressed", 
                         "key_format=S,value_format=S,"
                         "block_compressor=zlib,"
                         "leaf_page_max=64KB,"
                         "internal_page_max=32KB,"
                         "checksum=on");
    if (ret != 0) goto cleanup;

    WT_CURSOR *cursor;
    ret = session->open_cursor(session, "table:compressed", NULL, NULL, &cursor);
    if (ret != 0) goto cleanup;

    /* 批量插入示例 - 使用 bulk 加速大量数据插入 */
    ret = session->open_cursor(session, "table:compressed", 
                              NULL, "bulk", &cursor);
    
    for (int i = 0; i < 10000; i++) {
        char key[50], value[1000];
        snprintf(key, sizeof(key), "large_key_%05d", i);
        // 生成较大的值以测试压缩效果
        snprintf(value, sizeof(value), 
                 "This is a large value with repeating text "
                 "designed to test compression algorithms. "
                 "The same text repeated multiple times: "
                 "compression is key to performance %05d %05d %05d", 
                 i, i*2, i*3);
        
        cursor->set_key(cursor, key);
        cursor->set_value(cursor, value);
        ret = cursor->insert(cursor);
        if (ret != 0) break;
    }
    
    ret = cursor->close(cursor);

cleanup:
    if (session) session->close(session, NULL);
    if (conn) conn->close(conn, NULL);
    return ret;
}
```

---

## 3. 核心功能概要

### 3.1 B-Tree 存储管理

WiredTiger B-Tree 是 WiredTiger 存储引擎的核心数据结构，提供了高效的数据组织和快速查找能力。

#### 3.1.1 B-Tree 特点
- **三种存储模式**:
  - 行存储 (Row-Store): 使用 `WT_PAGE_ROW_INT` 和 `WT_PAGE_ROW_LEAF`
  - 固定位列存储 (Fixed Length Column-Store): `WT_PAGE_COL_FIX`
  - 可变位列存储 (Variable Length Column-Store): `WT_PAGE_COL_VAR`
- **页面管理**: 智能页面分裂、合并和回收
- **键值编码**: 高效的键前缀/后缀压缩和数值编码

#### 3.1.2 读写一致性
- **多版本并发控制 (MVCC)**: 支持无锁读取
- **事务隔离**: Snapshot Isolation 确保数据一致性
- **锁机制**: 行级锁、页级锁、B-Tree 级锁协调

### 3.2 Checkpoint 和恢复机制

Checkpoint 是 WiredTiger 实现 ACID 抽象的关键功能，确保在故障发生时能够恢复到一致的状态。

#### 3.2.1 Checkpoint 功能
- **一致性**: 创建数据库的一致性快照
- **持久性**: 确保存储在内存中的已提交事务持久化到磁盘
- **恢复**: 提供从故障中快速恢复的能力

#### 3.2.2 自动恢复
- **崩溃恢复**: 在实例重启时自动恢复到最近的持久化状态
- **日志回放**: 回放事务日志以恢复非持久化更改
- **检查点验证**: 确认检查点数据完整性

### 3.3 数据压缩

WiredTiger 提供了多种内置压缩算法来减少存储空间使用。

#### 3.3.1 支持的压缩算法
- **Snappy**: 快速但压缩比较低
- **Zlib**: 较高的压缩比但消耗CPU
- **LZ4**: 速度和压缩率之间的平衡
- **Zstd**: Facebook 开发，高压缩比和速度
- **可插拔**: 允许用户集成自定义压缩算法

#### 3.3.2 压缩级别
- **块级压缩**: 压缩整个存储块
- **页面级压缩**: 在页面层面进行数据压缩
- **字典压缩**: 维护常见值字典以获得更高压缩比

### 3.4 事务管理

WiredTiger 提供完整的 ACID 事务支持，具有高性能和并发性。

#### 3.4.1 并发控制
- **乐观事务**: 支持高性能事务处理（MVCC）
- **悲观锁**: 在高冲突情况下提供更好的处理能力
- **隔离级别**: 支持不同级别的事务隔离

#### 3.4.2 时间戳
- **物理时间戳**: 依赖硬件时钟
- **逻辑计数器**: 事务序号和时间戳
- **一致性**: 保证不同操作的时间戳顺序一致性

---

## 4. 功能实现原理深度剖析

### 4.1 B-Tree 实现与内存管理

#### 4.1.1 B-Tree 页面结构

WiredTiger 的 B-Tree 实现采用多层页面结构设计，每种类型的页面承担不同的角色：

- **`WT_PAGE_ROW_INT`** (行存储内部页): 包含指向子页面的键值对索引
- **`WT_PAGE_ROW_LEAF`** (行存储叶子页): 包含实际的键值对数据
- **`WT_PAGE_COL_INT`** (列存储内部页): 包含列范围和指向子页面的指针
- **`WT_PAGE_COL_VAR`** (固定长列存储页): 紧凑的位集存储
- **`WT_PAGE_COL_FIX`** (可变长列存储页): 支持 RLE 类型的变长数据存储

页面结构在内存中包括一个 `WT_PAGE_MODIFY` 结构，该结构用于追踪页面的修改信息，支持事务的 ACID 特性。

#### 4.1.2 Page Reconciliation 机制

Page Reconciliation 是 WiredTiger 中最重要的机制之一——它负责将内存页面转换为磁盘格式，这是所有磁盘操作的基础。

关键步骤：
1. **扫描脏数据**: 找到自上次写入以来的所有更改
2. **事务可见性检测**: 使用 MVCC 模型决定哪些更改是可见的
3. **构建磁盘图像**: 将变化序列转换为可以在磁盘上持久化的格式
4. **分裂管理**: 如果页面变得太大则分割成多个页面
5. **写入磁盘**: 将图像刷到持久存储

这种"惰性写入"策略最大化了写入效率。

#### 4.1.3 版本控制与 MVCC

WiredTiger 使用 Multi-Version Concurrency Control (MVCC) 确保多线程环境下的数据一致性：

- **事务 ID 系统**: 系统中的每个操作都有唯一的序号
- **快照隔离**: 并发事务能看到一致的数据快照
- **冲突检测**: 在事务提交时检测修改冲突
- **垃圾回收**: 清理过期的多版本数据

### 4.2 Checkpoint 机制深度解析

#### 4.2.1 Checkpoint 的两阶段设计

WiredTiger 的 Checkpoint 采用两阶段设计以最大程度减少停机时间：

第一阶段 - **预写叶子页**: 
- 写入所有当前的叶子页更改
- 不需要阻塞其他数据库活动
- 为主阶段减少需要处理的工作量

第二阶段 - **主 Checkpoint**:
- 建立快照以确保一致性
- 递归遍历所有内部页并写入更改
- 更新元数据并最终提交

这样的设计使数据库在 Checkpoint 期间仍可响应请求。

#### 4.2.2 二进制一致性保障

为了确保二进制一致性：

- **文件写入顺序**: 采用明确的写入顺序以规避部分写入风险
- **校验和**: 计算每页数据校验和以检测损坏  
- **元数据一致性**: 通过原子操作更新关键元数据

### 4.3 数据压缩实现原理

#### 4.3.1 压缩策略设计

WiredTiger 在多个层级实施压缩：

- **数据布局优化**: 在存储布局中编码重复信息以自然实现压缩
- **块级压缩**: 应用通用压缩算法，如 Snappy 或 Zlib
- **自编码**: 专门针对数据库模式设计的特殊编码

#### 4.3.2 编解码管线

编解码过程涉及复杂的层次结构：

解码（读取时）:
- 从磁盘解压原始块
- 解析线格式以重构逻辑表示
- 应用页面重组逻辑形成最终结果

编码（写入时）：
- 对内存中的页面应用逻辑变换
- 格式化为线格式
- 使用压缩器压缩

### 4.4 时间戳与事务管理

#### 4.4.1 时间戳的协调机制

时间戳系统需要跨多组件协调：

- **客户端时间戳**: 应用程序提供或由系统生成
- **提交顺序保证**: 确保事务按正确顺序提交
- **读隔离**: 确保读取操作看到适当版本的数据

#### 4.4.2 冲突检测与解决

事务冲突通过以下方式管理：

- **写-写检测**: 在提交时确认写入值与预期匹配
- **读-写检测**: 检测是否有冲突写入影响正在进行的读取
- **冲突解析**: 根据时间戳和隔离级别应用解析规则

---

## 5. 代码实现分析

接下来，我们将从具体代码层面分析功能实现。

### 5.1 主要数据结构定义

让我们看看核心结构在代码中的定义：

```c
/* Page 结构定义（来自 btmem.h） */
struct __wt_page {
    // 根据 page 类型选择的联合体 - 高效内存利用
    union {
        /* 行存储叶子页结构 */
        WT_ROW *row;  // 指向键值对数组
        
        /* 固定长度列存储叶子页 */
        struct {
            uint8_t *fix_bitf;     // 位图值
            WT_COL_FIX_TW *fix_tw; // 时间窗口索引
        } col_fix;
        
        /* 可变长度列存储叶子页 */
        struct {
            WT_COL *col_var;             // 列值数组
            WT_COL_VAR_REPEAT *repeats;  // RLE 重复值数组
        } col_var;
    } u;
    
    uint32_t entries;    // 页面元素数量
    uint8_t type;        // 页面类型标识
    WT_PAGE_MODIFY *modify; // 修改状态结构
    
    // 状态追踪字段
    uint64_t read_gen;   // 页面读取世代 - 用于LRU
    uint64_t evict_pass_gen; // 驱逐阶段世代
};
```

```c
/* Cursor 结构（来自 wiredtiger.in） */
struct __wt_cursor {
    WT_SESSION *session;  // 宿主会话
    const char *uri;      // 数据源 URI
    const char *key_format;    // 键格式
    const char *value_format;  // 值格式
    
    // 数据访问方法
    int __F(get_key)(WT_CURSOR *cursor, ...);
    int __F(get_value)(WT_CURSOR *cursor, ...);
    void __F(set_key)(WT_CURSOR *cursor, ...);
    void __F(set_value)(WT_CURSOR *cursor, ...);
    
    // 游标定位方法
    int __F(next)(WT_CURSOR *cursor);
    int __F(prev)(WT_CURSOR *cursor);
    int __F(search)(WT_CURSOR *cursor);
    int __F(search_near)(WT_CURSOR *cursor, int *exactp);
    
    // 数据修改方法  
    int __F(insert)(WT_CURSOR *cursor);
    int __F(update)(WT_CURSOR *cursor); 
    int __F(remove)(WT_CURSOR *cursor);
    int __F(modify)(WT_CURSOR *cursor, WT_MODIFY *entries, int nentries);
    
    uint32_t flags;      // 状态标志
};
```

### 5.2 Page Reconciliation 关键流程

页面协调（reconciliation）是 WiredTiger 最重要且复杂的组件之一。让我们看其实现：

```c
// 在 reconcile/rec_write.c 中
/* 
 * __wt_reconcile - 核心态协调入口
 *
 * Reconcile 会将当前内存中的页面转换为可以在磁盘持久化的格式
 */
int
__wt_reconcile(WT_SESSION_IMPL *session, 
               WT_REF *ref,           /* 页面引用 */ 
               WT_SALVAGE_COOKIE *salvage,  /* 修复操作标识 */
               uint32_t flags)              /* 协调标志 */
{
    WT_BTREE *btree;
    WT_DECL_RET;
    WT_PAGE *page;
    bool no_reconcile_set, page_locked;

    /* 检查是否已在协协调 */
    no_reconcile_set = F_ISSET(session, WT_SESSION_NO_RECONCILE);
    F_SET(session, WT_SESSION_NO_RECONCILE);  // 防重入

    /* 锁定页面避免并发修改 */
    __wt_spin_lock(session, &ref->page_lock);
    page_locked = true;

    /* 根据页面类型调用对应协调函数 */
    switch (page->type) {
    case WT_PAGE_ROW_LEAF:
        ret = __wt_rec_row_leaf(session, r, ref, salvage);
        break;
    case WT_PAGE_ROW_INT:
        ret = __wt_rec_row_int(session, r, page);
        break;
    case WT_PAGE_COL_VAR:
        ret = __wt_rec_col_var(session, r, ref, salvage);
        break;
    case WT_PAGE_COL_FIX:
        ret = __wt_rec_col_fix(session, r, ref, salvage);
        break;
    case WT_PAGE_COL_INT:
        ret = __wt_rec_col_int(session, r, ref);
        break;
    default: 
        ret = __wt_illegal_value(session, page->type);
        break;
    }

    /* 后处理 - 更新统计与状态 */
    __rec_write_wrapup(session, r, page);
    __reconcile_post_wrapup(session, r, page, flags, &page_locked);
    
    return ret;
}
```

### 5.3 Checkpoint 实现解析

现在我们来看 Checkpoint 的关键机制：

```c
// 在 txn/txn_ckpt.c 中
/*
 * __wt_txn_checkpoint - 全局检查点入口点
 */
int
__wt_txn_checkpoint(WT_SESSION_IMPL *session, const char *cfg[])
{
    WT_CONNECTION_IMPL *conn;
    WT_TXN_GLOBAL *txn_global;
    bool full, use_timestamp;

    conn = S2C(session);
    txn_global = &conn->txn_global;
    
    /* 
     * 获取配置参数并验证
     */
    __wt_config_gets(session, cfg, "target", &cval);
    full = __wt_config_next(&targetconf, &k, &v) != 0;  // 全量还是指定目标
    
    __wt_config_gets(session, cfg, "use_timestamp", &use_timestamp);
    
    /* 预检查，确定能否跳过检查点 */
    if (__txn_checkpoint_can_skip(session, cfg, ...)) {
        return 0; // 可以跳过，则提前返回
    }

    /* 
     * 检查点准备阶段 - 获取一致性快照
     */
    __checkpoint_prepare(session, cfg, tracking);
    
    /* 
     * 写入脏页面 - 关键阶段
     */
    /* 对于每个 BTREE 实例 */
    for (每个btree) {
        // 预写叶子页 - 减少最终阶段时间
        __wt_sync_file(session, WT_SYNC_WRITE_LEAVES);
       
        // 主检查点阶段  
        __wt_sync_file(session, WT_SYNC_CHECKPOINT);
    }

    /*
     * 更新元数据与同步
     */
    // 更新元数据文件

    return 0;
}
```

### 5.4 事务提交与可见性

WiredTiger 实现了完整的 MVCC 系统：

```c
// 来自 txn/txn.c 中关键可见性检查函数 
/*
 * __wt_txn_visible_all - 检查事务对所有观察者是否可见
 */
bool
__wt_txn_visible_all(WT_SESSION_IMPL *session, 
                     uint64_t id,           /* 事务ID */
                     wt_timestamp_t timestamp) /* 时间戳 */
{
    WT_CONNECTION_IMPL *conn;
    WT_TXN_GLOBAL *txn_global;
    
    conn = S2C(session);
    txn_global = &conn->txn_global;
    
    // 仅检查已提交事务  
    if (WT_TXNID_IS_COMMITTED(id))
        return (true);

    // 获取当前最老可见事务ID
    uint64_t oldest_id = __wt_txn_oldest_id(session);
    
    // 检查事务ID是否小于等于最老ID - 表示已全局可见
    if (WT_TXNID_LE(id, oldest_id))
        return (true);

    // 检查时间戳阈值
    if (timestamp != WT_TS_NONE && timestamp <= txn_global->oldest_timestamp)
        return (true);

    return (false);
}
```

### 5.5 会话与连接生命周期

我们再查看会话和连接的生命周期管理：

```c
// 主连接接口定义（在 wiredtiger.in 中）
struct __wt_connection {
    WT_EXTENSION_API *__F(get_extension_api)(WT_CONNECTION *conn);
    int __F(open_session)(WT_CONNECTION *conn, 
                         WT_EVENT_HANDLER *event_handler, 
                         const char *config, 
                         WT_SESSION **sessionp);
    
    // 配置方法
    int __F(reconfigure)(WT_CONNECTION *conn, const char *config);
    
    // 工具注册
    int __F(add_compressor)(WT_CONNECTION *conn, const char *name, WT_COMPRESSOR *compressor);
    int __F(add_collator)(WT_CONNECTION *conn, const char *name, WT_COLLATOR *collator);
    
    // 关闭连接
    int __F(close)(WT_CONNECTION *conn, const char *config);
};

struct __wt_session {
    WT_CONNECTION *connection;  // 父连接
    
    int __F(close)(WT_SESSION *session, const char *config);
    int __F(reconfigure)(WT_SESSION *session, const char *config);
    
    /* 
     * 事务操作
     */
    int __F(begin_transaction)(WT_SESSION *session, const char *config);
    int __F(commit_transaction)(WT_SESSION *session, const char *config); 
    int __F(rollback_transaction)(WT_SESSION *session, const char *config);
    
    /*
     * Schema/Schema 操作 
     */
    int __F(create)(WT_SESSION *session, const char *name, const char *config);
    int __F(alter)(WT_SESSION *session, const char *name, const char *config);
    
    /*
     * Cursor 创建
     */
    int __F(open_cursor)(WT_SESSION *session, 
                        const char *uri, 
                        WT_CURSOR *to_dup,  // 用于复制游标
                        const char *config, 
                        WT_CURSOR **cursorp);
};
```

这样的组织方式确保了清晰的职责分离以及一致的接口使用模式。

---

## 总结

WiredTiger 是一个极其复杂又高效的存储引擎，其架构设计充分考虑了现代应用的需求:

- **性能优先**: 通过 MVCC 和无锁读取优化并发性能
- **资源效率**: 通过智能压缩和缓存管理优化存储和内存使用
- **一致性保证**: 通过完善事务系统确保 ACID 属性
- **扩展性**: 通过插件机制支持自定义功能

理解其内部实现不仅有助于更好地使用 WiredTiger，也为我们开发其他高性能软件系统提供了宝贵的参考。其中 Page Reconciliation 和 Checkpoint 机制的设计尤为精妙，体现了对性能与一致性的深入考量。

## 参考资料

WiredTiger 源码结构：
- **include/**: 主要 API 定义 (wiredtiger.in)
- **src/btree/**: B-Tree 核心实现
- **src/reconcile/**: 页面协调 (reconciliation) 实现
- **src/txn/**: 事务系统相关代码
- **src/block/**: 块存储管理
- **examples/c/**: 完整的使用示例