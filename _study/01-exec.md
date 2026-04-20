# 查询执行引擎

## 核心概念
### 执行阶段（PlanStage）
PlanStage 是查询执行计划的基本构建块，定义在 `plan_stage.h` 中。每个执行阶段要么：
- 访问数据（从集合或索引）创建结果流
- 转换结果流（如排序、过滤、限制等）
一个查询是由多个执行阶段连接而成的树状结构，形成完整的查询执行计划。每个阶段只有一个输出流，但可以有多个输入流。
查询执行计划中的所有阶段共享一个WorkingSet，用于在阶段间传递数据。

PlanStage的核心方法：
- work(WorkingSetID out)：执行一个工作单元
- isEOF() ：检查阶段是否已处理完所有数据
- saveState()
- restoreState() ：恢复之前保存的状态
- detachFromOperationContext() ：与操作上下文分离
- reattachToOperationContext() ：重新附加到操作上下文
- invalidate() ：通知阶段记录ID将被删除或原地更新

StageState 枚举
PlanStage的work()方法返回以下状态之一：
- ADVANCED ：成功产生一个新结果
- IS_EOF ：处理完所有数据
- NEED_TIME ：需要更多时间来产生结果
- NEED_YIELD ：存储引擎要求让出执行权
- DEAD ：发生可恢复错误（如集合被删除）
- FAILURE ：发生不可恢复错误

如何使用？
```cpp
// 1.创建WorkingSet ：所有阶段共享的工作集
WorkingSet workingSet;

// 2.构建查询执行树 ：创建并连接各种PlanStage
PlanStage* rootStage = makeQueryPlan(&workingSet, ...);
while (!rootStage->isEOF()) {
    WorkingSetID result;

    // 3.执行查询 ：调用根阶段的work()方法循环获取结果
    switch(rootStage->work(&result)) {
    // 4.处理结果 ：根据work()的返回状态处理结果
    case PlanStage::ADVANCED:
        // 处理结果
        WorkingSetMember* member = workingSet.get(result);
        cout << "Result: " << member->obj << std::endl;
        break;
    case PlanStage::IS_EOF:
        // 已完成处理
        break;
    case PlanStage::NEED_TIME:
        // 需要更多时间
        break;
    case PlanStage::FAILURE:
        // 处理错误
        break;
    }

    if (shouldYield) {
        // 让出执行权
        rootStage->saveState();
        // 执行其他需要让出执行权的工作
        rootStage->restoreState();
    }
}
```

### 工作集（WorkingSet）
WorkingSet 是一个共享的数据结构，定义在 `working_set.h` 中，用于在不同执行阶段之间传递数据。数据访问阶段会在工作集中分配槽位，填充数据并返回槽位 ID，后续阶段通过 ID 获取并操作数据。

问题：
- WorkingSet存储在哪里？
- WorkingSet的结构是怎么样的？
- 举个例子 WorkingSet 在执行过程中是如何使用的

## PlanStage的子类有哪些？
### 1. 数据访问阶段
- CollectionScan ：全表扫描实现，遍历集合中的所有文档
- IndexScan ：索引扫描实现，通过索引高效查找文档
- IDHack ：针对 _id 字段的优化查询路径
- Text ：文本搜索实现
- GeoNear ：地理位置搜索实现

### 2. 数据转换阶段
- Sort ：排序操作实现
- Limit ：限制返回结果数量
- Skip ：跳过指定数量的结果
- Projection ：投影操作，选择文档的特定字段
- Fetch ：根据 RecordId 获取完整文档

### 3. 逻辑操作阶段
- AndHash ：哈希连接实现的 AND 逻辑
- AndSorted ：排序合并实现的 AND 逻辑
- Or ：OR 逻辑操作实现
- Filter ：过滤操作

### 4. 聚合操作阶段
- Count ：计数操作实现
- CountScan ：针对计数操作的索引优化
- Group ：分组聚合操作
- DistinctScan ：去重操作

### 5. 更新和删除阶段
- Update ：更新操作实现
- Delete ：删除操作实现
- KeepMutations ：跟踪文档修改的阶段

### 6. 查询优化和缓存阶段
- MultiPlan ：多计划选择和比较
- CachedPlan ：缓存执行计划的阶段
- Subplan ：子查询计划处理

### 7. 辅助组件
- PlanStats ：执行统计信息收集
- WorkingSetCommon ：工作集的通用功能
- ScopedTimer ：性能计时工具
- StageDebugCmd ：调试命令实现

## 执行流程

查询执行遵循以下基本流程：
1. 查询优化器生成执行计划（由其他模块完成）
2. 执行引擎创建执行阶段树
3. 从根阶段开始，调用 work() 方法执行工作
4. 每个阶段通过 work() 方法处理一个输入单元，可能产生一个输出
5. 数据通过 WorkingSet 在各阶段间传递
6. 执行过程中支持中断和恢复（yield/resume）机制

## 性能特点
- 基于迭代器模式的流式处理
- 支持惰性计算，只在需要时处理数据
- 实现了查询计划缓存机制
- 支持查询执行期间的资源让步（yield），提高并发性能
- 提供详细的执行统计信息，用于性能分析和优化
这个目录中的组件共同构成了 MongoDB 强大而灵活的查询执行引擎，支持各种复杂的查询操作和优化策略。
