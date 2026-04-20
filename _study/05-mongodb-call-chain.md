# MongoDB 6.0 代码调用路径详解

> 从服务启动到请求处理的完整代码调用链

---

## 一、服务启动流程

### 1. 入口函数
```
main()                    [系统入口，未显示在代码库中]
  └── mongod_main()       [src/mongo/db/mongod_main.cpp:1453]
      ├── runGlobalInitializers()     [全局初始化]
      ├── ServiceContext::make()      [创建服务上下文]
      ├── setGlobalServiceContext()   [设置全局服务上下文]
      ├── setUpCollectionShardingState()  [初始化分片状态]
      ├── setUpCatalog()              [初始化Catalog]
      ├── setUpReplication()          [初始化复制]
      ├── setUpObservers()            [设置观察者]
      ├── ServiceEntryPointMongod::setServiceEntryPoint()  [设置请求入口点]
      └── initAndListen()             [启动监听]
          └── _initAndListen()
              ├── initializeServerGlobalState()  [初始化服务器状态]
              ├── transport::TransportLayer::setup()  [设置传输层]
              └── transport::TransportLayer::start()    [启动网络监听]
```

### 2. 服务启动核心代码
**文件**: `src/mongo/db/mongod_main.cpp`

```cpp
int mongod_main(int argc, char* argv[]) {
    // 1. 全局初始化
    Status status = mongo::runGlobalInitializers(std::vector<std::string>(argv, argv + argc));
    
    // 2. 创建ServiceContext
    auto* service = [] {
        auto serviceContextHolder = ServiceContext::make();
        auto* serviceContext = serviceContextHolder.get();
        setGlobalServiceContext(std::move(serviceContextHolder));
        return serviceContext;
    }();
    
    // 3. 设置各子系统
    setUpCollectionShardingState(service);
    setUpCatalog(service);
    setUpReplication(service);
    setUpObservers(service);
    
    // 4. 设置请求入口点
    service->setServiceEntryPoint(std::make_unique<ServiceEntryPointMongod>(service));
    
    // 5. 启动监听
    ExitCode exitCode = initAndListen(service, serverGlobalParams.port);
    exitCleanly(exitCode);
}
```

---

## 二、网络请求接收流程

### 1. 连接建立
```
transport::TransportLayerASIO::start()      [src/mongo/transport/transport_layer_asio.cpp]
  └── _listener->async_accept()             [异步接受连接]
      └── Accept handshake
          └── ServiceEntryPointImpl::startSession()  [src/mongo/transport/service_entry_point_impl.cpp:153]
              ├── 创建Client对象
              ├── 创建ServiceStateMachine
              └── ServiceStateMachine::start()       [启动状态机处理]
```

### 2. 消息接收与分发
```
ServiceStateMachine::Impl::startNewLoop()   [src/mongo/transport/service_state_machine.cpp]
  └── _stateMachine->processMessage()       [处理消息]
      └── ServiceStateMachine::Impl::processMessage()  [解析协议]
          ├── _sep->handleRequest()         [调用入口点处理请求]
          │   └── ServiceEntryPointMongod::handleRequest()
          │       └── ServiceEntryPointCommon::handleRequest()   [src/mongo/db/service_entry_point_common.cpp:2259]
          │
          ├── 等待/接收下一条消息
          └── 循环处理
```

### 3. ServiceStateMachine 消息处理核心
**文件**: `src/mongo/transport/service_state_machine.cpp`

```cpp
Future<void> ServiceStateMachine::Impl::processMessage() {
    // 1. 获取操作上下文
    _opCtx = Client::getCurrent()->makeOperationContext();
    
    // 2. 解析消息
    _inMessage = /* 从socket读取 */;
    
    // 3. 调用入口点处理请求
    return _sep->handleRequest(_opCtx.get(), _inMessage)
        .then([this](DbResponse response) {
            // 4. 发送响应
            _outMessage = std::move(response);
            return _sink->sinkMessage(_outMessage);
        })
        .then([this] {
            // 5. 继续处理下一条消息
            return startNewLoop();
        });
}
```

---

## 三、请求处理与命令分发流程

### 1. 入口点处理
```
ServiceEntryPointCommon::handleRequest()    [src/mongo/db/service_entry_point_common.cpp:2259]
  └── HandleRequest::makeOpRunner()         [创建操作执行器]
      ├── dbQuery + 非命令:
      │   └── QueryOpRunner                 [已废弃，返回错误]
      ├── dbQuery + 是命令:
      │   └── CommandOpRunner               [处理命令]
      └── dbMsg/其他协议:
          └── CommandOpRunner
  
  └── opRunner->run()
      └── CommandOpRunner::run()            [src/mongo/db/service_entry_point_common.cpp:2044]
          └── receivedCommands()            [处理接收到的命令]
              ├── parseCommand()            [解析命令]
              ├── executeCommand()          [执行命令]
              └── makeCommandResponse()     [生成响应]
```

### 2. 命令解析
```
parseCommand()
  └── rpc::opMsgRequestFromAnyProtocol()    [从消息解析OpMsg请求]
      └── execContext->setRequest(opMsgRequest)  [设置请求上下文]
```

**文件**: `src/mongo/db/service_entry_point_common.cpp:1877`

```cpp
Future<void> parseCommand(std::shared_ptr<HandleRequest::ExecutionContext> execContext) {
    const auto& msg = execContext->getMessage();
    auto opMsgReq = rpc::opMsgRequestFromAnyProtocol(msg);
    execContext->setRequest(opMsgReq);
    return Status::OK();
}
```

### 3. 命令执行
```
executeCommand()
  ├── curOpCommandSetup()                   [设置当前操作]
  ├── CommandHelpers::findCommand()         [在注册表中查找命令]
  ├── ExecCommandDatabase::run()            [执行数据库命令]
  │   ├── _initiateCommand()                [初始化命令]
  │   │   └── command->parse()              [解析命令参数]
  │   │       └── 创建 CommandInvocation
  │   └── _commandExec()                    [执行命令]
  │       └── RunCommandImpl::run()
  │           ├── _prologue()               [执行前准备]
  │           ├── _runImpl() / _runCommand()
  │           │   └── InvokeCommand::run() / CheckoutSessionAndInvokeCommand::run()
  │           │       └── runCommandInvocation()
  │           │           └── CommandHelpers::runCommandInvocation()
  │           │               └── invocation->run() / invocation->runAsync()
  │           └── _epilogue()               [执行后处理]
  └── 返回 Future<void>
```

**文件**: `src/mongo/db/service_entry_point_common.cpp:1902`

```cpp
Future<void> executeCommand(std::shared_ptr<HandleRequest::ExecutionContext> execContext) {
    // 1. 设置当前操作
    curOpCommandSetup(opCtx, request);
    
    // 2. 查找命令
    if (execContext->setCommand(CommandHelpers::findCommand(request.getCommandName()));
        !execContext->getCommand()) {
        return Status(ErrorCodes::CommandNotFound, ...);
    }
    
    // 3. 执行命令
    return future_util::makeState<ExecCommandDatabase>(std::move(execContext))
        .thenWithState([](auto* runner) { return runner->run(); });
}
```

---

## 四、具体命令执行示例

### 示例1: Insert 命令执行路径

```
CmdInsert::Invocation::typedRun()         [src/mongo/db/commands/write_commands.cpp:529]
  ├── transactionChecks()                 [检查事务状态]
  ├── processFLEInsert()                  [处理FLE加密（如适用）]
  ├── _performTimeseriesWrites()          [处理时序集合（如适用）]
  └── write_ops_exec::performInserts()    [src/mongo/db/ops/write_ops_exec.cpp]
      ├── acquireCollectionLock()         [获取集合锁]
      ├── insertDocuments()               [插入文档]
      │   ├── collection->insertDocuments()
      │   │   └── CollectionImpl::insertDocuments()
      │   │       └── _insertDocuments()
      │   │           └── _recordStore->insertRecords()   [记录存储层]
      │   └── 触发Oplog写入 [如果开启复制]
      └── 返回 WriteResult
```

**核心代码**:
```cpp
cppCmdInsert::Invocation::typedRun(OperationContext* opCtx) {
    // 1. 事务检查    transactionChecks(opCtx, ns());
    
    // 2. 处理加密（Field Level Encryption）
    if (request().getEncryptionInformation().has_value()) {
        auto batch = processFLEInsert(opCtx, request(), &insertReply);
        ...
    }
    
    // 3. 时序集合处理
    if (isTimeseries(opCtx, request())) {
        return _performTimeseriesWrites(opCtx);
    }
    
    // 4. 执行普通插入
    auto reply = write_ops_exec::performInserts(opCtx, request());
    
    // 5. 构建响应
    populateReply(opCtx, ..., &insertReply);
    return insertReply;
}
```

### 示例2: Find 命令执行路径

```
FindCmd::Invocation::run()                [src/mongo/db/commands/find_cmd.cpp:401]
  ├── parseCmdObjectToFindCommandRequest()  [解析Find命令请求]
  ├── CollectionCatalog::get()->establishAutoGetCollection()  [获取集合]
  ├── MakeCanonicalQuery()                  [创建规范化查询]
  │   └── CanonicalQuery::make()            [src/mongo/db/query/canonical_query.cpp]
  ├── getExecutorFind()                     [src/mongo/db/query/get_executor.cpp:1418]
  │   └── getExecutor()                     [创建查询执行器]
  │       ├── SubplanStage::make()          [子查询规划]
  │       ├── MultiPlanner::plan()          [多计划选择]
  │       └── PlanStage::make()             [创建执行计划树]
  │           └── 各种Stage: COLLSCAN, IXSCAN, FETCH, etc.
  ├── exec->executePlan()                   [执行查询计划]
  │   ├── PlanStage::work()                 [执行阶段]
  │   └── exec->getNext()                   [获取结果]
  ├── ClientCursorPin::get()                [创建客户端游标]
  └── result->getBodyBuilder()              [构建响应]
```

**核心代码**:
```cpp
// find_cmd.cppFindCmd::Invocation::run(OperationContext* opCtx, rpc::ReplyBuilderInterface* result) {
    // 1. 解析命令
    auto findCommand = parseCmdObjectToFindCommandRequest(opCtx, nss, cmdObj);
    
    // 2. 获取集合
    AutoGetCollectionForReadCommand ctx(opCtx, nss);
    const auto& collection = ctx->getCollection();
    
    // 3. 创建规范化查询
    auto cq = uassertStatusOK(CanonicalQuery::make(
        opCtx, ..., std::move(findCommand), ...));
    
    // 4. 获取执行器
    auto exec = uassertStatusOK(getExecutorFind(
        opCtx, &collection, std::move(cq), ...));
    
    // 5. 执行查询
    auto bodyBuilder = result->getBodyBuilder();
    exec->executePlan();
    
    // 6. 获取结果
    while (!FindCommon::enoughForFirstBatch(...)) {
        PlanExecutor::ExecState state;
        BSONObj obj;
        state = exec->getNext(&obj, nullptr);
        ...
    }
    
    // 7. 创建游标
    if (shouldSaveCursor(...)) {
        pin.emplace(exec->getCursor(opCtx));
    }
}
```

---

## 五、查询引擎执行流程

### 1. 查询规划与执行
```
getExecutor()                             [src/mongo/db/query/get_executor.cpp:1366]
  ├── PlanCache::get()->get()             [查询计划缓存]
  ├── getClassicExecutor()                [获取经典执行器]
  │   ├── prepareForCache()               [准备缓存]
  │   ├── getPlannerByID()                [按ID获取规划器]
  │   └── ClassicPlanner::make()          [创建经典规划器]
  │       ├── planFromCache()             [从缓存构建计划]
  │       ├── planFromQuery()             [重新规划]
  │       └── SlotBasedPlan()             [SBE规划（MongoDB 5.0+）]
  └── 返回 PlanExecutor
```

### 2. 查询执行器工作方式
```
PlanExecutor::executePlan()               [开始执行计划]
  └── PlanStage::work()                   [执行当前阶段]
      ├── COLLSCAN::work()                [集合扫描]
      │   └── RecordStore::getNext()      [读取下一条记录]
      ├── IXSCAN::work()                  [索引扫描]
      │   └── SortedDataInterface::advance()
      └── FETCH::work()                   [获取文档]
          └── RecordStore::getRecord()
```

---

## 六、完整调用链汇总

### mongod 启动到处理请求

```
[启动阶段]
main()
  → mongod_main()
    → runGlobalInitializers()
    → ServiceContext::make()
    → setUpCatalog() / setUpReplication()
    → ServiceEntryPointMongod::setServiceEntryPoint()
    → initAndListen()
      → transport::TransportLayer::start()
        [开始监听端口]

[连接建立阶段]
TransportLayerASIO::accept()
  → ServiceEntryPointImpl::startSession()
    → ServiceStateMachine::start()
      [状态机开始处理连接]

[请求处理阶段]
ServiceStateMachine::processMessage()
  → ServiceEntryPointCommon::handleRequest()
    → HandleRequest::makeOpRunner()
      → CommandOpRunner::run()
        → receivedCommands()
          → parseCommand()
            → rpc::opMsgRequestFromAnyProtocol()
          → executeCommand()
            → ExecCommandDatabase::run()
              → RunCommandImpl::run()
                → InvokeCommand::run()
                  → runCommandInvocation()
                    → CommandHelpers::runCommandInvocation()
                      → CommandInvocation::run()
                        [具体命令执行]
                        
[Insert命令示例]
CmdInsert::Invocation::typedRun()
  → write_ops_exec::performInserts()
    → CollectionImpl::insertDocuments()
      → RecordStore::insertRecords()
        [WiredTiger层]
        
[Find命令示例]
FindCmd::Invocation::run()
  → CanonicalQuery::make()
  → getExecutorFind()
    → getExecutor()
      → PlanExecutor::make()
  → PlanExecutor::executePlan()
    → PlanStage::work()
      [查询执行树遍历]
```

---

## 七、关键数据结构流转

### 1. 请求对象流转
```
Message [网络层原始消息]
  ↓ rpc::opMsgRequestFromAnyProtocol()
OpMsgRequest [解析后的请求]
  ↓ command->parse()
CommandInvocation [命令调用对象]
  ↓ invocation->run()
具体请求对象 (如 InsertCommand, FindCommandRequest)
```

### 2. 上下文对象流转
```
ServiceContext [全局服务上下文，单例]
  ↓ makeClient()
Client [客户端连接]
  ↓ makeOperationContext()
OperationContext [操作上下文]
  ↓ 传递
CurOp [当前操作统计]
```

---

## 八、调试与跟踪建议

### 1. 设置断点的关键位置
```cpp
// 服务启动
mongod_main() @ src/mongo/db/mongod_main.cpp:1453

// 请求处理入口
ServiceEntryPointCommon::handleRequest() @ src/mongo/db/service_entry_point_common.cpp:2259

// 命令执行
ExecCommandDatabase::run() @ src/mongo/db/service_entry_point_common.cpp:532
CommandInvocation::run() @ src/mongo/db/commands.h:644

// Insert命令
CmdInsert::Invocation::typedRun() @ src/mongo/db/commands/write_commands.cpp:529
write_ops_exec::performInserts() @ src/mongo/db/ops/write_ops_exec.cpp

// Find命令
FindCmd::Invocation::run() @ src/mongo/db/commands/find_cmd.cpp:401
getExecutorFind() @ src/mongo/db/query/get_executor.cpp:1418
PlanExecutor::getNext() @ src/mongo/db/query/plan_executor.h

// 存储层
CollectionImpl::insertDocuments() @ src/mongo/db/catalog/collection_impl.cpp
RecordStore::insertRecords() @ src/mongo/db/storage/record_store.cpp
```

### 2. 打印日志关键组件
```cpp
// 启用命令日志
LOGV2(21965, "About to run the command", "db"_attr=..., "commandArgs"_attr=...);

// 启用查询日志
LOGV2(20911, "Plan executor finished", "stats"_attr=...);

// 启用存储日志
LOGV2(22417, "WT record store insert", ...);
```

---

## 九、总结

MongoDB 6.0 的代码调用路径遵循分层架构：

1. **网络层** (`transport/`): 处理连接和协议
2. **请求分发层** (`service_entry_point_*.cpp`): 分发请求到处理逻辑
3. **命令层** (`commands/`): 具体命令的实现
4. **查询层** (`query/`, `pipeline/`): 查询分析和执行
5. **存储层** (`catalog/`, `storage/`): 数据和元数据操作
6. **底层引擎** (`third_party/wiredtiger/`): 实际IO操作

理解这个调用链有助于：
- 定位问题和性能瓶颈
- 理解请求生命周期
- 开发新功能和扩展
