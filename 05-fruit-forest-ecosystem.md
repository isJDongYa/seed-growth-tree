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
    Plant["Planter<br/>核验材料与递归预算"]
    Install["目标独立安装并启动<br/>建立本地身份与授权"]
    First["生长其他 Tree<br/>独立运行，按需联结"]
    Next["生长后继 Tree<br/>核验新修订，切换或回滚"]
    Stop["登记目标失败<br/>回收尚未提交的资源"]

    Build --> Release --> Install
    Build --> Fruit --> Plant
    Plant -->|"核验通过"| Install
    Plant -.->|"核验失败或超出预算"| Stop
    Install --> First
    Install --> Next
```

这里的递归指同一组收获、分发和安装步骤可以再次使用。具备相应材料、能力和授权的目标 Tree 可以继续承担 Harvester 或 Planter 职责，也可以只运行自身业务。递归的次数不代表版本质量。图中的后继 Tree 路径须经过[更新与状态迁移](04-tree-lifecycle.md#更新与状态迁移)中的切换检查。

### 怎样分享一次定制

| 接收方希望得到什么 | 发布方可提供什么 | 接收方自行决定什么 |
| --- | --- | --- |
| 调用仍在原处运行的服务 | 可协商的 Trait Export 和可达位置 | 是否接受依赖与副作用，如何协商 Peer Bond，何时停止调用 |
| 为已有软件增加能力 | 经许可的 Growth 制品、契约、依赖和验证样本，按需提供[可编辑材料](04-tree-lifecycle.md#演化所需的材料) | 是否引入、替换或自行实现，在哪个 Realm 试用，选择哪个版本 |
| 独立运行整套软件 | 完整 Tree，或可供 Planter 物化目标的 Fruit | 在哪里安装，采用何种本地信任策略，是否继续跟随上游 |
| 构造一组能协作的软件 | 描述多个目标及其预期关系的 Forest Fruit | 每个目标分别决定是否接受组成，启动后由各方逐条确认联结 |

同一成果可以通过多条路径传播。开发者可以只发布契约和样本，让其他人独立实现。用户也可以只在自己的环境中保存定制，稍后再决定是否分享。

### 传播时保留什么

Fruit 可以传递描述、约束、可验证制品和预期关系。目标 Tree 自行建立身份、本地 Authority、状态和生效的 Bond。源 Tree 的活动端点、密钥、许可、租约、Seed 日志和私有状态留在源边界。跨 Tree 数据迁移走经授权的迁移协议。

收获时列明包含的材料、仍需获取的材料、运行时外部依赖和许可条件。默认排除私人样本、用户数据、访问凭据和本地运行记录。发布前在没有原作者账号、缓存和私有目录的目标环境中复核声明。目标若依赖外部服务，应在无法取得服务时报告实际限制。

### 递归、部分失败与恢复

- 开始前声明最大深度、总目标数、总字节、时间、并发和可用 Authority，子任务继承剩余预算。
- 用目标身份和已解析制品摘要检查循环。不同 Locator 指向同一制品时可复用经过验证的字节。制品缓存去重与是否创建独立安装、运行实例分开判断。
- 接入时逐个验证环境、证据和签名。地址不可达、缺少凭据、解析歧义或依赖不满足时，记录目标级结果。
- 目标失败只回收本次取得且未被独立提交的临时资源。多目标场景明确哪些目标可独立完成，哪些必须等待共同验收。已提交并独立运行的 Tree 由其本地权威决定后续动作。
- Forest Fruit 中的联结是意图。每棵目标按自身 Profile 启动后，再由两侧协商、授权和提交相应 Peer Bond。

## Forest 的两种形态

Forest 表达多棵独立 Tree 通过 Peer Bond 形成的组合。每个成员保留自己的身份、Authority、状态、生命周期与故障边界。加入、离开或出现在某个视图里均由对应定义、实际事实和观察范围解释。

| 形态 | 内容 | 可信依据 |
| --- | --- | --- |
| Declared Forest | `ForestDefinition` 描述目标成员约束、角色、导入导出、预期联结与组合策略 | 定义的身份和签名，可以表达计划或期望 |
| Emergent Forest | `ForestInstance` 或 `ForestGraph` 描述已经观察到的关系、状态和边界 | 双方本地提交收据、当前代次、租约和可核验的观察来源 |

一条可确证的边至少包含两侧 Tree 和实例身份、Bond ID、同一协商摘要下的双边收据、当时代次、有效租约以及观察者和时间范围。观察者只能根据自己获准看到的范围确认事实。双边收据存在但实时状态未经确认时，应显示最后观察时间与状态范围。断连后的状态可标为待核对、过期、已撤销或有冲突。一个成员可以参与多个 Forest，同一条边也可按不同的 Definition 和 Realm 进入多个视图。

目录、编排、监测或网关能力由普通 Tree 表达。该能力可以帮助发现和核对证据，成员权威和成员之间的 Peer Bond 仍由各自承担。成员资格本身不给任何数据访问、再导出或控制许可。

## 参与和退出

以 A、B、C 三棵独立 Tree 为例。A 收集读数，B 检查缺测，C 生成报表。A 与 B、B 与 C 分别协商后，一个 Forest 就可以自然形成，无须先有共同的组织者。B 若希望向 C 传递 A 的原始读数或开放 A 的读取能力，还要满足来源对数据使用或再导出的约束。

- **加入。** C 可以只接受 B 提供的检查结果，拒绝接入原始读数。A 与 C 之间不会自动增加一条 Bond。
- **分化。** B 和 C 可以分别更新，也可以在兼容范围内继续使用不同版本。一次更新改变既有承诺时，受影响的双方按[跨 Tree 协商](06-interoperability.md#peer-bond-双边提交)重新决定。上游无权直接改写下游选择。
- **退出。** B 可以关闭与 C 的关系而继续服务 A。双方停止受理相应调用，处理在途操作，回收端点与派生权限。C 可另选提供方。已经交付的数据按双方约定处理，断开连接本身无法删除对方保有的副本。
- **存续。** 若最初介绍三方认识的目录停止运行，已获授权的直接关系按原有条件继续。若 B 本身停止服务，依赖 B 的能力应报告不可用，其他独立能力照常运行。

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

`Ecosystem View` 是某个观察者在授权范围内得到的投影，应附带观察者身份、Authority、来源、采集时间、序列或因果引用、时间覆盖、过期规则、冲突和隐私裁剪。两位观察者可以得到不同但各自有依据的局部视图。外部系统以外部实体标识，网关作为单独 Tree 记录。任何治理行为都要回到被治理 Tree 的本地授权和联结。
