# 05 Fruit、Forest 与 Ecosystem

## Fruit 与递归生长

Fruit 是以物化目标 Tree 为主要用途的一棵 Tree。它可以携带完整制品、提供可获取的引用，或混合两种形式。目标可以是一棵 Tree，也可以是有预期 Peer Bond 的多棵 Tree。

| FruitDefinition 内容 | 用途 |
| --- | --- |
| 目标和版本选择 | 描述目标 Tree、确定修订或允许的版本范围、Trait 与平台条件 |
| 材料和证据 | 记录可变 Locator、预期摘要、证据策略和验证要求 |
| 获取条件 | 描述认证前提、资源上限和递归策略，凭据来自目标环境的授权入口 |
| 组合意图 | 描述预期 Peer Bond、目标角色和待协商的导入导出能力 |

**Harvester** 负责从已通过验证的 Tree 获得可分发的 Tree 或 Fruit，生成可核验的分发材料。**Planter** 负责解析目标、获取、验证、构造和安装。二者可以由 Tree 内的 Growth、独立 Tree 或离线工具承担，权限来自所在执行边界。用户可以选用自己的发布位置、工具和信任策略。

```mermaid
flowchart TB
    accTitle: Tree 的收获、传播和目标物化
    accDescr: Genesis 后生长完整 Tree。Harvester 分发完整 Tree 或 Fruit。Planter 核验目标及证据，目标独立启动。后继修订核验后再切换。

    subgraph Build["从 Seed 到可分发 Tree"]
        direction LR
        Genesis["Genesis<br/>启动 Seed 与 Root"]
        Verified["已验证的 Tree<br/>组成结果及验证证据"]
        Harvest["Harvester<br/>收获可分发材料"]
        Genesis --> Verified --> Harvest
    end

    Release["完整 Tree<br/>直接分发后核验安装"]
    Fruit["Fruit Tree<br/>携带或引用目标材料"]
    Plant["Planter<br/>解析目标、核验材料与递归预算"]
    Install["目标独立安装并启动<br/>建立本地身份、Authority 和端点"]
    First["生长其他 Tree<br/>建立独立谱系，按需新建 Peer Bond"]
    Next["生长后继 Tree<br/>核验新修订，切换或回滚"]
    Stop["登记目标失败<br/>回收尚未提交的资源"]

    Build --> Release --> Install
    Build --> Fruit --> Plant
    Plant -->|"核验通过"| Install
    Plant -.->|"核验失败或超出预算"| Stop
    Install --> First
    Install --> Next
```

已独立启动的目标可以再次承担 Harvester 或 Planter 职责。图中的后继 Tree 路径须经过 [更新与状态迁移](04-tree-lifecycle.md#更新与状态迁移) 中的切换检查。

### 传播时保留什么

Fruit 可以传递描述、约束、可验证制品和预期关系。目标 Tree 自行建立身份、本地 Authority、状态和生效的 Bond。源 Tree 的活动端点、密钥、许可、租约、Seed 日志和私有状态留在源边界。跨 Tree 数据迁移走经授权的迁移协议。

### 递归、部分失败与恢复

- 开始前声明最大深度、总目标数、总字节、时间、并发和可用 Authority，子任务继承剩余预算。
- 用目标身份和已解析制品摘要检查循环。不同 Locator 指向同一制品时可复用经过验证的字节。制品缓存去重与是否创建独立安装、运行实例分开判断。
- 接入时逐个验证环境、证据和签名。地址不可达、缺少凭据、解析歧义或依赖不满足时，记录目标级结果。
- 目标失败只回收本次取得且未被独立提交的临时资源。多目标场景明确哪些目标可独立完成，哪些必须等待共同验收。已提交并独立运行的 Tree 由其本地权威决定后续动作。
- Forest Fruit 中的联结是意图。每棵目标按自身 Profile 启动后，再由两侧协商、授权和提交相应 Peer Bond。 原始 Fruit 定义见 `seedArchitecture.md` 第 15 节。

## Forest 的两种形态

Forest 表达多棵独立 Tree 通过 Peer Bond 形成的组合。每个成员保留自己的身份、Authority、状态、生命周期与故障边界。加入、离开或出现在某个视图里均由对应定义、实际事实和观察范围解释。

| 形态 | 内容 | 可信依据 |
| --- | --- | --- |
| Declared Forest | `ForestDefinition` 描述目标成员约束、角色、导入导出、预期联结与组合策略 | 定义的身份和签名，可以表达计划或期望 |
| Emergent Forest | `ForestInstance` 或 `ForestGraph` 描述已经观察到的关系、状态和边界 | 双方本地提交收据、当前代次、租约和可核验的观察来源 |

一条可确证的边至少包含两侧 Tree 和实例身份、Bond ID、同一协商摘要下的双边收据、当时代次、有效租约以及观察者和时间范围。观察者只能根据自己获准看到的范围确认事实。双边收据存在但实时状态未经确认时，应显示最后观察时间与状态范围。断连后的状态可标为待核对、过期、已撤销或有冲突。一个成员可以参与多个 Forest，同一条边也可按不同的 Definition 和 Realm 进入多个视图。

目录、编排、监测或网关能力由普通 Tree 表达。该能力可以帮助发现和核对证据，成员权威和成员之间的 Peer Bond 仍由各自承担。成员资格本身不给任何数据访问、再导出或控制许可。 原始 Forest 设计见 `seedArchitecture.md` 第 18 节。

## Ecosystem 与观察范围

Ecosystem 描述 Forest、独立 Tree、Fruit、组件供应者、外部系统、用户、组织、设备、环境和网络的总体。公开协议允许不同主体提供组件、设置信任策略、发布 Tree 或 Fruit、建立可替换的目录与网关，并按自己的边界参与协作。

```mermaid
flowchart TB
    accTitle: 同一生态中的协作与重叠观察范围
    accDescr: A 与 B、B 与 C 分别建立 Peer Bond。C 作为 Gateway 连接 X。两个观察者各自核对双边收据，B 可以同时出现在两份视图。

    subgraph World["Ecosystem：独立参与者与开放关系"]
        direction LR
        A["Tree A"]
        B["Tree B"]
        C["Gateway Tree C"]
        X["Foreign System X"]
        A <==>|"Peer Bond A–B"| B
        B <==>|"Peer Bond B–C"| C
        C <==>|"External Link"| X
    end

    Definition["ForestDefinition<br/>预期成员、联结和 Realm"]
    F1["观察者甲的 Forest 视图<br/>成员 A、B<br/>核对 A–B 双边收据"]
    F2["观察者乙的 Forest 视图<br/>成员 B、C<br/>核对 B–C 双边收据"]
    E2["观察者乙的 Ecosystem View<br/>B–C 组合及 X 的来源观察"]

    Definition -.->|"声明观察范围"| F1
    World -.->|"范围甲"| F1
    World -.->|"范围乙"| F2
    F2 --> E2
    World -.->|"经 C 取得 X 的来源证据"| E2
```

`Ecosystem View` 是某个观察者在授权范围内得到的投影，应附带观察者身份、Authority、来源、采集时间、序列或因果引用、时间覆盖、过期规则、冲突和隐私裁剪。两位观察者可以得到不同但各自有依据的局部视图。外部系统以外部实体标识，网关作为单独 Tree 记录。任何治理行为都要回到被治理 Tree 的本地授权和联结。 原始 Ecosystem 定义见 `seedArchitecture.md` 第 19 节。
