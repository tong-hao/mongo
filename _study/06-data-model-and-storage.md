# MongoDB 数据模型与存储格式深度解析

## 文档导读：各部分之间的关系

本文档讲解 MongoDB 的数据模型与存储格式，各章节之间存在以下逻辑链路：

```
BSON 二进制格式（存储层）
    ↓ 加载到内存
BSONObj/BSONElement（内存表示层）
    ↓ 提供操作接口
迭代器/Builder（操作抽象层）
    ↓ 构成文档基础
Schema-less 数据模型（语义层）
    ↓ 文档唯一标识
ObjectId（标识层）
    ↓ 序列化/反序列化
网络传输与持久化
```

---

## 一、BSON：一切的基础数据格式

### 1.1 BSON 的核心定位

BSON（Binary JSON）是 MongoDB 的**通用数据交换格式**。它同时扮演三个角色：

1. **存储格式**：磁盘上文档的物理存储形式
2. **内存格式**：数据库进程中的数据表示基础
3. **网络协议**：客户端与服务端之间的数据传输格式

这意味着同一个 BSON 字节流可以在不转换的情况下：**从磁盘读取 → 加载到内存 → 通过网络发送**。

### 1.2 BSON 的设计如何支持 Schema-less

这是理解 MongoDB 设计的关键：**BSON 的自描述特性是 Schema-less 的基础**。

```
传统数据库：Schema 定义结构 → 按固定格式存储数据
MongoDB：    每个文档自带结构描述 → 直接存储
```

BSON 如何实现自描述（`bsontypes.h` 第62-109行）：

```cpp
enum BSONType {
    EOO = 0,            // End Of Object - 标记文档结束
    NumberDouble = 1,   // 每个值都带类型标签
    String = 2,
    Object = 3,         // 支持嵌套对象
    Array = 4,
    // ... 共19种类型
};
```

每个 BSON 元素的二进制结构：

```
<type byte><field name\0><value data>
   1 byte   variable      variable
    ↓         ↓              ↓
   类型     字段名          值
  标识    (C字符串)      (类型决定大小)
```

**关键洞察**：因为每个元素都携带自己的类型标签和字段名，BSON 不需要外部 Schema 就能被解析。这是 MongoDB 集合（Collection）可以存储任意结构文档的根本原因。

### 1.3 BSON vs JSON：为什么 JSON 不够用

| 维度 | JSON | BSON | MongoDB 使用场景 |
|------|------|------|-----------------|
| **类型丰富度** | 6种基础类型 | 19+种类型 | Decimal128 支持金融计算，Date 支持时区无关存储 |
| **数值精度** | 只有 Double | Int32/Int64/Decimal128 | 整数计算无精度损失 |
| **二进制数据** | Base64 编码（+33%体积） | 原生支持 | GridFS 存储文件 |
| **遍历效率** | 需逐字符解析 | 长度前缀支持 O(1) 跳过 | 查询时快速定位字段 |
| **ObjectId** | 字符串表示 | 12字节专用结构 | 分布式ID生成 |

---

## 二、从二进制到内存：BSONObj 的封装

### 2.1 设计目标：零拷贝遍历

当 MongoDB 从磁盘读取一个 BSON 文档后，**不需要解析或转换**就能直接使用。这通过 `BSONObj` 类的设计实现（`bsonobj.h` 第101-126行）：

```cpp
class BSONObj {
private:
    const char* _objdata;              // 指向原始 BSON 字节流的指针
    ConstSharedBuffer _ownedBuffer;    // 可选的共享缓冲区
```

**内存布局映射**：

```
磁盘/网络中的 BSON 字节流
┌─────────────────────────────────────────────────────────┐
│ totalSize │ type│ field1│ data │ type│field2 │ data │EOO│
└─────────────────────────────────────────────────────────┘
              │      │       │      │     │       │     │
              └──────┴───────┘      └─────┴───────┘     │
                  BSONElement            BSONElement    │
                                                        │
└────────────────────────────────────────────────────────┘
                         ↑
                   BSONObj._objdata
```

`BSONObj` 不拥有数据，只是**为原始字节流提供操作接口**。

### 2.2 Owned vs Unowned：生命周期管理

这是使用 BSONObj 的核心概念（`bsonobj.h` 第186-214行）：

```cpp
// Unowned 模式：BSONObj 只是一个“视图”
BSONObj view(documents_from_mmap_file);
// documents_from_mmap_file 被释放后，view 指向无效内存！

// Owned 模式：BSONObj 持有数据副本
BSONObj copy = view.getOwned();
// view 失效不影响 copy
```

使用场景对比：

| 模式 | 拷贝成本 | 适用场景 |
|------|---------|---------|
| Unowned | 零拷贝 | 数据来自内存映射文件、网络缓冲区，且生命周期确定 |
| Owned | 复制数据 | 需要跨越作用域保存数据、数据来自临时缓冲区 |

### 2.3 BSONObj 与 BSONElement 的关系

```
BSONObj（文档）
    ├─── 包含多个 BSONElement（元素）
    │       ├─── type() 返回 BSONType
    │       ├─── fieldName() 返回字段名
    │       └─── value() 返回值指针
    │
    └─── 提供遍历接口
            ├─── BSONObjIterator（传统迭代器）
            └─── range-based for（基于 BSONObjStlIterator）
```

代码示例（`bsonelement.h` 第79-169行）：

```cpp
// 遍历 BSONObj 获取所有元素
for (BSONElement elem : bsonObj) {
    // elem 内部只是指向 bsonObj._objdata 内部某位置的指针
    BSONType type = elem.type();             // 读取 type byte
    StringData name = elem.fieldName();      // 读取字段名
    const char* value = elem.value();        // 读取值数据
}
```

**性能关键**：遍历过程中 `BSONElement` 是**就地构造**的，没有内存分配或数据拷贝。

---

## 三、BSONElement：元素的精细操作

### 3.1 延迟计算的设计

`BSONElement` 构造函数非常轻量（`bsonelement.h` 第832-862行）：

```cpp
// 构造函数只保存指针，不计算大小
explicit BSONElement(const char* d) : data(d) {
    uint8_t type = *d;
    fieldNameSize_ = strlen(d);  // 计算字段名长度
    totalSize = computeSize(type, d, fieldNameSize_);  // 计算总大小
}
```

为什么延迟计算是合理的？
- 大多数遍历操作中，你不需要知道元素总大小
- 只有当你要"跳过"这个元素时才需要计算
- 计算大小的开销可能涉及类型查表和长度读取

### 3.2 类型安全的值访问

`BSONElement` 为每种类型提供专门的访问方法（`bsonelement.h` 第378-528行）：

```cpp
class BSONElement {
    // 直接读取原始值（必须确保类型正确）
    double _numberDouble() const {
        return ConstDataView(value()).read<LittleEndian<double>>();
    }
    
    // 安全转换（支持多类型 → 目标类型）
    double numberDouble() const {
        switch (type()) {
            case NumberDouble: return _numberDouble();
            case NumberInt:    return _numberInt();
            case NumberLong:   return _numberLong();
            // Double 能表示的范围大于 Int32/Int64，转换安全
        }
    }
};
```

**Schema-less 的体现**：同一个字段在不同文档中可以是不同类型，访问时自动转换：

```cpp
// doc1: { price: 10 }      // NumberInt
// doc2: { price: 10.99 }   // NumberDouble
// doc3: { price: NumberDecimal("10.99") }

for (auto& doc : collection) {
    double price = doc["price"].numberDouble();  // 都能正确转换
}
```

---

## 四、构建 BSON：BSONObjBuilder

### 4.1 从内存到 BSON 字节流

`BSONObjBuilder` 是 `BSONObj` 的反操作：将 C++ 中的值序列化为 BSON 字节流。

**模板驱动的类型映射**（`bsontypes.h` 第340-374行 + `bsonobjbuilder.h` 第68-245行）：

```cpp
// 类型到 BSON 类型的编译期映射
template <>
struct BSONObjAppendFormat<int> : FormatKind<NumberInt> {};
template <>
struct BSONObjAppendFormat<long long> : FormatKind<NumberLong> {};
template <>
struct BSONObjAppendFormat<double> : FormatKind<NumberDouble> {};

// 使用模板自动选择类型
builder.append("age", 30);      // 推导为 int → NumberInt
builder.append("count", 100LL); // 推导为 long long → NumberLong
builder.append("pi", 3.14);     // 推导为 double → NumberDouble
```

### 4.2 构造过程的内存操作

```cpp
class BSONObjBuilderBase {
    B& _b;  // 底层缓冲区 BufBuilder
    
    BSONObjBuilderBase(int initsize) : _b(_buf), _buf(initsize) {
        _b.skip(sizeof(int));        // 预留 totalSize 位置（由 done() 填充）
        _b.reserveBytes(1);          // 预留 EOO 字节
    }
    
    // append 操作直接写入原始字节
    Derived& append(StringData fieldName, const T& n) {
        constexpr BSONType type = BSONObjAppendFormat<T>::value;
        _b.appendNum(static_cast<char>(type));  // 写 type byte
        _b.appendStr(fieldName);                 // 写字段名
        _b.appendNum(n);                         // 写值
        return *this;
    }
};
```

### 4.3 序列化完整流程

```
C++ 值（int age = 30）
    ↓ BSONObjAppendFormat<int>::value = NumberInt
BSON 类型标识（0x10）
    ↓ appendNum
缓冲区: [0x10]
    ↓ appendStr
缓冲区: [0x10 'a' 'g' 'e' '\0']
    ↓ appendNum (小端序)
缓冲区: [0x10 'a' 'g' 'e' '\0' 0x1e 0x00 0x00 0x00]
    （0x1e = 30 的小端序表示）
```

---

## 五、Schema-less：无模式的设计哲学

### 5.1 Schema-less 的 BSON 基础

回顾第一章节的 BSON 自描述特性：

```
<类型><字段名><值>
<类型><字段名><值>
...
EOO
```

每个文档自带完整的结构描述，所以：
- **不需要 CREATE TABLE**：集合不需要预定义结构
- **字段可以动态变化**：不同文档可以有不同的字段集合
- **类型可以混用**：同一字段在不同文档可以是不同类型

### 5.2 内核如何支持 Schema-less

**字段访问：线性搜索**（`bsonobj.h` 第363-388行）：

```cpp
BSONElement BSONObj::getField(StringData name) const {
    BSONObjIterator i(*this);
    while (i.more()) {              // 线性遍历所有元素
        BSONElement e = i.next();
        if (e.fieldNameStringData() == name)
            return e;
    }
    return BSONElement();           // 未找到，返回 EOO
}
```

为什么可以接受线性搜索？
- 单个 BSON 文档有 16MB 限制，元素数量有限
- 大多数文档只有几十个字段
- `_id` 字段约定放在第一个位置，优先检查即可快速返回

**类型检查：运行时进行**（`bsonelement.h` 第996-1006行）：

```cpp
inline bool BSONElement::isNumber() const {
    switch (type()) {
        case NumberLong:
        case NumberDouble:
        case NumberDecimal:
        case NumberInt:
            return true;
        default:
            return false;
    }
}
```

### 5.3 Schema-less 的性能代价

| 操作 | 有 Schema 数据库 | MongoDB Schema-less |
|------|-----------------|---------------------|
| 字段查找 | O(1) 偏移计算 | O(n) 线性搜索 |
| 类型检查 | 编译期确定 | 运行时 switch |
| 存储空间 | 只存值 | 存值 + 字段名 + 类型 |
| 灵活性 | 需 ALTER TABLE | 即时变更 |

MongoDB 通过以下方式缓解代价：
- **约定 `_id` 优先**：最常用的索引字段总是第一个
- **文档缓存**：常用文档整体缓存，减少字段查找
- **投影优化**：查询时指定需要的字段，减少遍历

---

## 六、ObjectId：分布式环境下的唯一标识

### 6.1 ObjectId 在数据模型中的角色

每个 MongoDB 文档都需要一个 `_id` 字段作为主键。如果没有显式指定，驱动程序会自动生成 ObjectId。

```cpp
// 用户未提供 _id 时，驱动自动插入
void insertDocument(BSONObj& doc) {
    if (!doc.hasField("_id")) {
        BSONObjBuilder builder;
        builder.append("_id", OID::gen());  // 生成 ObjectId
        builder.appendElements(doc);
        doc = builder.obj();
    }
    // ... 插入逻辑
}
```

### 6.2 ObjectId 的结构与排序特性

ObjectId 的 12 字节结构（`oid.h` 第55-66行）：

```
4 byte timestamp    5 byte process unique   3 byte counter
|<---------------->|<--------------------->|<------------->
[----|----|----|----|----|----|----|----|----|----|----|----]
```

**排序优势**：
1. **时间戳前置**：使 ObjectId 按创建时间大致有序
2. **大端序存储**：允许直接用 `memcmp` 按时间排序
3. **索引友好**：新插入的文档 ID 总是落在 B-tree 的右侧，减少页分裂

### 6.3 分布式 ID 生成算法

**初始化**（`oid.cpp` 第61-66行）：

```cpp
// 进程启动时执行一次
MONGO_INITIALIZER_GENERAL(OIDGeneration, (), ("default")) {
    SecureRandom entropy;
    // 使用安全随机数初始化计数器（防冲突）
    counter = std::make_unique<AtomicWord<int64_t>>(entropy.nextInt64());
    // 生成 5 字节机器/进程唯一标识
    _instanceUnique = OID::InstanceUnique::generate(entropy);
}
```

**生成过程**（`oid.cpp` 第68-77行、第140-145行）：

```cpp
void OID::init() {
    setTimestamp(time(nullptr));           // ① 当前时间戳（秒级）
    setInstanceUnique(_instanceUnique);    // ② 机器/进程标识（固定值）
    setIncrement(Increment::next());       // ③ 原子递增计数器
}

OID::Increment OID::Increment::next() {
    // 原子操作确保同一进程内并发生成 ID 不会重复
    uint64_t nextCtr = counter->fetchAndAdd(1);
    OID::Increment incr;
    incr.bytes[0] = uint8_t(nextCtr >> 16);  // 取高 24 位
    incr.bytes[1] = uint8_t(nextCtr >> 8);
    incr.bytes[2] = uint8_t(nextCtr);
    return incr;
}
```

**冲突概率**：
- 时间戳精度：秒级（同一秒内 ID 由计数器区分）
- 计数器空间：3字节 = 16,777,216 个/秒
- 机器标识：5字节 = 1 万亿亿种组合

在常规使用场景下，ObjectId 的冲突概率可以忽略不计。

---

## 七、BSON 验证：数据完整性保障

### 7.1 为什么需要验证

由于 BSON 是**自描述格式**，任何传入的字节流都可能被声称是 BSON。恶意或损坏的数据可能导致：
- 越界读取（伪造的长度字段）
- 无限递归（循环嵌套引用）
- 内存耗尽（超大嵌套结构）

### 7.2 验证流程与数据结构的联系

验证代码（`bson_validate.cpp` 第84-314行）针对 BSON 结构设计：

```cpp
class ValidateBuffer {
    Status validate() {
        // 1. 检查文档总长度（基于 BSON 头部的 4 字节长度）
        int32_t len = cursor.read<int32_t>();
        uassert(len >= 5 && len <= maxLength, "Invalid BSON size");
        
        // 2. 验证 EOO 标记（BSON 最后一个字节必须是 0）
        uassert(end[-1] == 0, "BSON not terminated with EOO");
        
        // 3. 遍历元素（与 BSONObjIterator 相同的逻辑）
        while (size_t len = cursor.strlen()) {  // 读取字段名长度
            uint8_t type = *cursor.ptr;          // 读取类型字节
            _validateElem(type);                 // 根据类型验证值
        }
    }
};
```

**验证类型表**（第57-78行）：

```cpp
static constexpr ValidationStyle kTypeInfoTable[32] = {
    kSpecial,       // EOO
    kSkip8,         // NumberDouble: 跳过 8 字节
    kString,        // String: 需读取长度
    kObjectOrArray, // Object: 递归验证
    kObjectOrArray, // Array: 递归验证
    kSpecial,       // BinData: 需读取长度和子类型
    // ...
};
```

这个查表法直接对应 BSON 的类型系统，每种类型有固定的验证策略。

---

## 八、完整数据流：从插入到查询

### 8.1 插入文档的数据流

```
应用层构建文档
    │
    ▼
┌────────────────────────────────────────┐
│ BSONObjBuilder                         │
│ • 类型推导（int → NumberInt）           │
│ • 序列化为 BSON 字节流                  │
│ • [len][type:age\0][4bytes][EOO]       │
└────────────────────────────────────────┘
    │
    ▼
BSON 验证（ validateBSON() ）
• 检查长度、EOO、类型有效性
    │
    ▼
存储引擎（如 WiredTiger）
• 可选：添加 _id（OID::gen()）
• 写入磁盘
```

### 8.2 查询文档的数据流

```
从磁盘读取 BSON 字节流
    │
    ▼
┌────────────────────────────────────────┐
│ BSONObj                                │
│ • _objdata 指向内存映射的文件数据        │
│ • Unowned 模式（零拷贝）                │
└────────────────────────────────────────┘
    │
    ▼
查询执行器访问字段
    │
    ▼
┌────────────────────────────────────────┐
│ BSONObj::getField("name")              │
│ • BSONObjIterator 线性遍历              │
│ • 构造 BSONElement 返回                │
│ • 读取 type byte / field name / value  │
└────────────────────────────────────────┘
    │
    ▼
BSONElement::numberInt() / String() / ...
• 根据类型读取/转换值
    │
    ▼
返回给应用
```

### 8.3 网络传输的数据流

```
客户端发送：
BSONObj doc = BSON("name" << "John" << "age" << 30);
socket.write(doc.objdata(), doc.objsize());  // 直接发送原始字节

服务端接收：
char buffer[recv_size];
socket.read(buffer, len);
BSONObj doc(buffer);  // 零拷贝包装（Unowned）
// 可直接访问字段，无需解析
```

整个过程中 BSON 字节流**不需要转换**，这是 MongoDB 高性能的关键。

---

## 九、总结：各组件的协作关系

### 9.1 层次关系图

```
┌─────────────────────────────────────────────────────────────┐
│                    应用层（查询/插入）                        │
├─────────────────────────────────────────────────────────────┤
│  BSONObjBuilder      BSONObj        BSONElement             │
│  （序列化）          （文档容器）    （元素访问）              │
│       ↑                ↑                ↑                   │
│       └────────────────┴────────────────┘                   │
│                  内存表示层                                  │
├─────────────────────────────────────────────────────────────┤
│  validateBSON()     OID::gen()       bsontypes.h            │
│  （数据验证）        （ID生成）       （类型系统）            │
├─────────────────────────────────────────────────────────────┤
│                  BSON 二进制格式                             │
│  [<len><type><name>\0><value>]...[<EOO>]                    │
└─────────────────────────────────────────────────────────────┘
```

### 9.2 关键设计原则

| 原则 | 实现 | 优势 |
|------|------|------|
| **自描述** | 每个元素带类型标签 | 支持 Schema-less |
| **零拷贝** | BSONObj 只是指针包装 | 高效遍历和传输 |
| **长度前缀** | 对象/字符串前有长度字段 | O(1) 跳过，快速验证 |
| **统一格式** | 存储/内存/网络同一份格式 | 无转换开销 |

### 9.3 延伸阅读路径

1. **存储引擎层**：BSON 如何被 WiredTiger 存储（见 `_study/02-storage.md`）
2. **查询执行层**：如何利用 BSON 结构加速查询（见 `_study/05-mongodb-call-chain.md`）
3. **索引机制**：BSON 值如何被提取用于索引（待补充）

---

## 参考资料

- `src/mongo/bson/bsonobj.h` - BSONObj 类定义（第101-721行）
- `src/mongo/bson/bsonelement.h` - BSONElement 类定义（第79-969行）
- `src/mongo/bson/bsontypes.h` - BSON 类型枚举（第62-109行）
- `src/mongo/bson/oid.h` + `oid.cpp` - ObjectId 实现（第43-197行）
- `src/mongo/bson/bson_validate.cpp` - BSON 验证逻辑（第43-314行）
- `src/mongo/bson/bsonobjbuilder.h` - BSON 构建器（第68-500+行）
