# 存储引擎
## 目录概述
src/mongo/db/storage 目录是 MongoDB 存储引擎层的核心实现，提供了存储引擎接口定义和多种存储引擎实现。该目录采用插件式架构设计，支持多种存储引擎（如 WiredTiger、MMAPv1 等）无缝切换，同时保证了数据一致性、事务支持和高性能。

## 核心接口组件
### 1. 存储引擎顶级接口
storage_engine.h `storage_engine.h` 定义了 MongoDB 存储引擎的顶级接口：

- 包含 StorageEngine 类，作为所有存储引擎实现必须继承的基础接口
- 提供存储引擎名称获取、集合和索引创建选项验证等核心方法
- 包含 Factory 内部接口，负责创建存储引擎实例

### 2. 记录存储接口
record_store.h `record_store.h` 定义了文档数据存储的核心接口：

- 定义 RecordStore 用于存储数据项
- 包含 DocWriter 类，支持无需提前复制即可"就地"插入记录
- 提供 UpdateNotifier 类实现记录更新通知机制
- 定义 Record 和 BsonRecord 结构体，描述存储的基本数据项（包含 RecordId 和 RecordData）

### 3. 索引/排序数据接口
sorted_data_interface.h `sorted_data_interface.h` 定义了索引功能的核心接口：

- 定义 SortedDataInterface 类，提供对排序数据（主要是索引）的访问
- 支持批量构建索引（ getBulkBuilder 方法）
- 提供索引项插入功能，支持处理重复键的策略
- 作为对不同 B-tree 实现的抽象，允许不同存储引擎使用自己的索引实现

### 4. 事务和恢复单元
recovery_unit.h `recovery_unit.h` 定义了事务支持的核心接口：

- 定义 RecoveryUnit 类，负责确保数据持久性
- 提供事务单元管理（ beginUnitOfWork 、 commitUnitOfWork 、 abortUnitOfWork ）
- 支持等待数据持久化（ waitUntilDurable ）
- 提供快照管理功能，支持读隔离级别

### 5. 键值存储引擎接口
kv/kv_engine.h `kv_engine.h` 定义了现代键值存储引擎的接口：

- 定义 KVEngine 类，提供创建和管理键值存储的方法
- 支持创建记录存储（ createRecordStore ）和索引（ createSortedDataInterface ）
- 提供标识符（ident）管理功能，包括大小获取、修复和删除
- 支持备份功能（ beginBackup ）

## 存储引擎实现
目录包含多种存储引擎实现，主要包括：

1. wiredtiger/ - MongoDB 现代默认存储引擎，提供高性能、并发和压缩功能
2. mmap_v1/ - 早期存储引擎，提供内存映射文件实现
   - 包含详细的磁盘存储、事务日志、数据文件管理等实现
3. ephemeral_for_test/ - 用于测试的临时存储引擎，数据不持久化
4. devnull/ - 空存储引擎实现，主要用于测试

## 架构特点
1. 插件式设计 - 通过统一接口支持多种存储引擎无缝切换
2. 事务支持 - 通过 RecoveryUnit 提供事务管理和数据一致性保证
3. 抽象层次 - 清晰的接口分层设计，将存储逻辑与上层业务逻辑分离
4. 可扩展性 - 允许开发者实现自定义存储引擎以满足特定需求
MongoDB 的存储引擎架构设计体现了良好的软件工程实践，通过抽象接口和模块化设计，实现了高性能、可扩展和可靠的数据存储系统。
