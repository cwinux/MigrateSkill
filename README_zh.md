# 跨语言等价重建

一个通用型 skill，用于将一个现有软件系统从源语言完整重建到目标语言，并尽可能保持公共契约、配置语义、运行时行为、测试基线以及交付边界的一致性。

本仓库中的 **主 skill 项目目录** 是 `migrate-skill/`。

**许可证：** Apache-2.0

换句话说，这个仓库维护的是一个独立的 skill 项目。skill 源码被有意保存在顶层 `migrate-skill/` 目录中，而不是隐藏到 `.github/` 下，这样更便于版本管理、代码审查和分发。

这个项目并不是为了“翻译几个代码片段”。它面向的是更严肃、工程化程度更高的工作，例如：

- 将一个现有软件系统从语言 A 重建到语言 B
- 保持 API 契约、DSL、数据库 schema、配置语义、运行时行为、输出契约和测试基线
- 定义实现阶段、差异报告、缺失能力跟踪、验证闸门、断点恢复和交付标准

## 什么时候适合使用这个 skill

当你遇到以下任务时，这个 skill 很合适：

- 将一个 service、SDK、CLI、runtime、workflow engine 或组件库从一种语言完整迁移到另一种语言
- 做 1:1 rewrite、parity rebuild、双栈镜像实现，或长期并行重实现
- 在大规模实现开始之前，先产出 parity plan、gap analysis、migration order 和 validation matrix
- 决定应该先重建哪一层、如何防止协议漂移，以及如何证明目标实现仍然与源实现一致

典型例子：

- Python → TypeScript
- Java → Go
- Ruby → Kotlin
- C# → Rust

## 什么时候不适合使用这个 skill

以下情况 **不适合** 使用这个 skill：

- 你只需要翻译一个函数、脚本或算法
- 你只是在做同语言重构，并没有跨语言等价目标
- 你想要的是“大致等价的替代品”，而不是严格重建
- 你只想快速做一个 MVP，不要求协议、行为和配置保持一致

## 在开始之前必须先澄清的信息

在实现开始之前，尽量确认以下输入。如果其中任何一项缺失，请明确指出缺口，而不是靠猜测补齐：

1. **源范围**：整个仓库、某个子系统、一个 package，还是一组服务
2. **目标语言与运行时**：语言、框架、运行时、包管理器和构建模型
3. **等价目标**：完整等价、接口等价、行为等价，还是仅公共契约等价
4. **替换策略**：双栈并行运行、完全替换，还是长期共存
5. **关键等价面**：API、数据库 schema、DSL、配置、权限、缓存、事件、输出、部署、性能、日志
6. **验证规则**：哪些 diff 必须为零，哪些 missing/blocked 项只要被记录清楚即可接受

## 面向长周期迁移的断点恢复要求

跨语言迁移通常是长周期工程。它可能会因为关机、会话重置、上下文丢失或负责人变更而中断。因此，这个 skill 假定迁移过程必须支持 **断点恢复**。

除了设计和实现本身之外，迁移过程中还应维护以下三个文件：

1. **迁移 roadmap**：固定路线、阶段顺序、依赖关系以及完成标准
2. **迁移 process**：追加式实现日志，记录每一轮工作、证据、阻塞和下一步
3. **迁移 execution context**：当前断点、最新验证结果、工作集和恢复顺序

推荐文件名：

- `migration-roadmap.md`
- `migration-process.md`
- `migration-execution-context.md`

每个文件承担不同职责：

- `roadmap` 说明 **迁移要去哪里**
- `process` 说明 **已经发生了什么**
- `execution context` 说明 **当前停在什么位置，以及如何继续恢复**

如果没有这三个文件，那么中断后的恢复通常只能依赖记忆，这既脆弱又高风险。

## 核心原则

### 1. 在编写目标实现之前，先定义源事实

目标实现不能自行发明公共契约。源实现才是唯一事实来源。

### 2. 在主体实现之前，先构建提取和对比工具

如果没有 inventory、contract extraction 和 diff reports，等价重建工作通常会退化成低效的人工目测对比。

### 3. 先重建协议层，再重建运行时，再重建业务模块

推荐顺序如下：

1. extraction / diff / reporting tools
2. protocol source-of-truth layer
3. runtime support layer
4. business module layer
5. integration and external exposure layer

### 4. 不要用 fallback logic 掩盖不确定性

如果源行为不明确、目标能力缺失，或者第三方依赖无法等价替换，请明确标记为 `blocked` 或 `missing`，而不是猜测后继续实现。

### 5. 临时占位实现必须留下线索

如果某个重建功能暂时无法真实实现，必须临时使用 stub、fake empty implementation、placeholder return 或 disabled path，那么附近必须带有 `TODO`，并附上简短说明：包括阻塞原因、期望的真实行为，以及将来应在什么条件下触发真实实现。

### 6. 记录每一个差异

这包括能力缺失、依赖替代、暂时阻塞的模块，以及明确不支持的特性。

### 7. 长周期工作必须始终可恢复

每完成一个阶段，都要刷新 `migration-process` 和 `migration-execution-context`。否则，一次中断就可能让一个工程项目退化成“考古现场”。

### 8. 验证必须覆盖结构、行为和运行语义

仅仅能编译是不够的。你还需要验证接口、schema、配置行为、golden cases、错误行为、输出稳定性以及运行时边界。

## 推荐执行路径

### 阶段 A：定义范围与成功标准

至少要明确：

- 正在重建什么
- 哪些模块属于范围内
- 哪些等价面必须严格一致
- 哪些项可以在已记录的前提下暂时缺失
- 什么条件才算“完成”

### 阶段 B：构建源事实清单

至少要检查这些维度：

- 仓库与 package 结构
- 公共 API / OpenAPI / RPC / CLI 面
- DTO / schema / DSL / 序列化格式
- 配置、环境变量与默认优先级
- 权限、审计边界与可见性规则
- 生命周期、异常、错误形态与事件模型
- 数据库 schema、索引、约束与缓存语义
- 测试基线、fixtures 与 golden cases

### 阶段 C：先构建工具和追踪工件

在大规模实现开始之前，先建立：

- migration roadmap
- migration process
- migration execution context
- file inventory
- file map
- contract extraction
- OpenAPI / schema / DSL diffs
- missing-capability list
- progress log / decision log

前三项不是可有可无的项目管理装饰，它们是让中断恢复成为可能的基础设施。

如果存在临时占位实现，也应该能通过 `TODO` 标记和被记录的 replacement trigger 被重新发现。

### 阶段 D：按层推进实现

推荐的主要分层是：

1. **协议事实层**：schemas、DTOs、DSLs、序列化、共享常量
2. **运行时支撑层**：输入系统、加载、执行器、事件、异常、输出处理
3. **业务 / 适配层**：services、routers、components、providers、repositories

每一层都应遵循相同节奏：

1. 读取源事实
2. 定义目标落点和公开入口
3. 以小步方式实现
4. 以小步方式验证
5. 更新 diffs、missing items 和 progress

### 阶段 E：完成集成与交付面

这可能包括：

- backend / API
- CLI
- SDK
- integration endpoints
- deployment runtime

## 验证与验收要求

### 基础质量闸门

每个目标语言 package 或子项目至少应支持：

- build / compile
- lint
- format（如果项目使用格式化）
- typecheck（如果目标语言支持）

### 结构等价闸门

验证结构是否仍然一致：

- file map
- contract extraction
- OpenAPI diff
- schema drift
- DSL diff
- component / plugin / workflow contract diff

### 行为等价闸门

验证结果是否仍然一致：

- unit tests
- golden cases
- fixture replay
- endpoint behavior replay
- error-path replay
- serialization / deserialization roundtrips

### 运行与操作语义闸门

验证运行行为是否仍然一致：

- environment / configuration parsing parity
- logging / telemetry shape parity
- timeout / retry / concurrency behavior
- streaming / async output behavior
- startup / shutdown lifecycle parity

### 什么时候仍然必须视为未完成

如果以下任意情况仍然成立，就不能宣称工作已经完成：

- 关键等价面尚未定义
- 对非零 diff 轻描淡写、一笔带过
- missing capabilities 没有被显式记录
- 只验证了结构，没有验证行为
- 只验证了目标实现本身，没有与源实现做对比
- 中断之后无法依靠书面工件恢复下一步工作
- 存在临时 stub / fake empty implementation，但没有 `TODO` 和明确说明

## 预期产出

使用这个 skill 时，最终交付物至少应包括：

1. **Migration roadmap**：阶段顺序、关键依赖、主路径和完成标准
2. **Migration process**：追加式实现历史和证据链
3. **Migration execution context**：当前断点、工作集、已验证项和下一轮恢复顺序
4. **Parity surface list**：哪些对象需要 1:1 对齐
5. **Validation matrix**：每一层适用哪些测试、diff 和闸门
6. **Missing / blocked list**：不可省略

如果存在临时占位实现，交付物还应让这些占位内容易于重新发现，例如指向相关 `TODO` 标记或等价追踪项。

## 常见陷阱

- 先写目标实现，后补工具
- 将“行为相似”误认为“协议一致”
- 为了迎合目标语言习惯，悄悄改写默认值或 optional / nullable 语义
- 在能力缺失时使用空实现或伪成功路径
- 临时占位内容没有留下 `TODO`、说明或 replacement trigger
- 没有保留足够的断点材料，导致无法安全恢复工作

## 仓库内容

- `migrate-skill/SKILL.md`：完整的 skill 定义、边界、原则与执行规则
- `migrate-skill/references/implementation-checklist.md`：实现清单与追踪工件指导
- `migrate-skill/references/verification-matrix.md`：验证矩阵、检查项与验收闸门
- `migrate-skill/references/migration-roadmap-template.md`：迁移 roadmap 模板
- `migrate-skill/references/migration-process-template.md`：迁移 process 日志模板
- `migrate-skill/references/migration-execution-context-template.md`：迁移断点上下文模板

## 目录结构

为了兼顾“这是一个独立 skill 项目”与“需要稳定的 skill 目录名”这两个目标，仓库采用如下结构：

- `migrate-skill/SKILL.md`
- `migrate-skill/references/*`

这带来的好处是：

- skill 目录可见，而不是隐藏在 `.github/` 下
- 目录名稳定，并与 skill `name` 一致
- skill 名称使用小写加连字符形式
- 所有参考文档都使用相对路径

如果你后续想把这个 skill 嵌入到某个产品仓库中，只需将 `migrate-skill/` 复制到目标仓库里的 `.github/skills/migrate-skill/`。

## 使用建议

如果你想在真实迁移项目中使用这个 skill，一个比较稳妥的默认节奏是：

1. 先产出 inventory / diff / roadmap
2. 重建协议层
3. 重建运行时层
4. 重建业务模块与 providers
5. 补上 integration / backend / CLI / deployment 面
6. 最后执行 regression、drift checks 和 delivery validation

一句话总结：这不是一个“代码翻译器” skill，而是一套面向 **完整跨语言等价重建** 的工程化工作流，并显式防止协议漂移和行为漂移。