# 01 总体模型与开放核心

[环境虚拟化和软件虚拟化](#双虚拟化)分别处理资源与能力的组合。两者共用身份、契约、联结和授权规则。每棵 Tree 负责自己的决定，独立的 Tree 通过双方接受的契约协作。

## 去中心化与自治

一棵 Tree 可以只在自己的环境里工作，也可以与其他 Tree 建立对等关系。各方自行决定开放什么、信任谁、采用哪个版本、何时退出。即使从未加入同一个目录，只要双方能互相访问、理解约定并核验证据，就能协商联结。

**去中心化的判断依据是决策权的归属。** 对于依赖宿主预留扩展点的插件系统，引入一类全新能力往往要先改宿主。在这里，第三方可以同时提供新 Trait、解释它的工具、使用方和提供方。只要能映射到开放核心，并满足目标环境的约束，就有一条无需原开发者新增接口的[接入路径](03-growth-trait-bond.md#接入发布时未知的能力)。

| 决策 | 由谁负责 | 权力的边界 |
| --- | --- | --- |
| 定义与发布 | 个人、组织或其授权的软件 | 可选择语言、实现、发布位置与信任来源，无需登记到唯一官方目录 |
| 请求与提供 | 使用方声明需求，提供方声明能履行的承诺 | 两边可以拒绝、限制范围或提出替代方案。发现和推荐不产生授权 |
| 选型与适应环境 | 使用方委托的 Composition、Soil 及所选策略 | 使用方可更换选型方式或环境组合。资源缺失时明确哪些能力受限，禁止静默扩大权限 |
| 确认生效 | 每棵 Tree 的本地权威 | 对同一状态范围保持唯一有效写权。跨 Tree 协作由双方各自提交，不设置生态级提交者 |
| 生长与分叉 | 目标的所有者及其授权主体 | 可保留现状、独立定制、采纳上游修订、分叉或停止维护。接收方自行决定是否采用成果 |

本地唯一提交权确保一棵 Tree 能对自己的决定负责。多个 Growth 可以独立提出需求，多个组合方案可以并存。Seed 只确认符合本地规则的提交，不能替所有使用方规定业务能力、路由或演化方向。Forest 没有成员 Tree 的所有权，任何一个生态视图都可能只看到部分关系。

### 官方实现与第三方实现

官方可提供默认组件、SDK、目录和分发工具。默认选择必须能在定义、锁定材料或选择记录中找到依据。第三方有权通过相同的协议表达能力和发布材料。各方用相同的证据规则判断候选，仍可根据本地信任策略作出不同选择。

独立实现可以自行选择或替换 Sand、Soil、Seed、Root、解释器和运行时，按各自的启动、状态迁移及互操作约束验证。某个产品可以主动依赖一个专用服务，这项依赖要在该产品的声明中可见。生态协议不要求统一的账号、签名者、编程语言或在线服务。

协议只约束参与者之间可观察的行为和责任。Growth 的内部实现由其所有者决定。用户或开发者可以手工选择组件、验证候选、批准或拒绝更新。工具可以按授权代办其中的步骤，自动化程度由各方自行选择。

## 总体架构图

```mermaid
flowchart TB
    accTitle: Seed、Growth、Tree 总体架构
    accDescr: Underlay 经 Sand 接入。Soil 组合环境，Seed 授权 Root 和 Growth。独立 Tree 通过 Peer Bond 形成 Forest。Fruit 物化目标，Gateway 通过外部协议接入外部系统。

    Underlay["Underlay<br/>系统与资源"]
    subgraph Native["Native Tree A：独立身份、授权和运行边界"]
        direction TB
        subgraph Env["环境虚拟化"]
            direction LR
            Sand["Sand<br/>资源适配"]
            Soil["Soil<br/>环境组合"]
            Sand -->|"环境 Trait"| Soil
        end
        subgraph Software["软件虚拟化"]
            direction LR
            Seed["Seed<br/>本地权威"]
            Root["Root Growth<br/>引导后可释放"]
            Growth["其他 Growth<br/>提供和使用能力"]
            Seed -.->|"初始许可"| Root
            Root -.->|"引导"| Growth
        end
        Env -.->|"准备环境端点"| Software
        Env --> Result["Growth Tree<br/>已提交的组成结果"]
        Software --> Result
    end

    B["Compatible Tree B<br/>独立实现"]
    C["Gateway Tree C<br/>协议映射"]
    Fruit["Fruit Tree<br/>材料与证据"]
    Foreign["Foreign System<br/>外部系统"]
    Forest["Forest<br/>A、B、C 的已建联关系"]
    View["Ecosystem View<br/>带来源和授权范围的观察"]

    Underlay -->|"经 Sand 接入"| Native
    Native <==>|"Peer Bond A–B"| B
    Native <==>|"Peer Bond A–C"| C
    Fruit -->|"Planter 物化目标"| B
    C ==>|"External Link"| Foreign
    Native -.-> Forest
    B -.-> Forest
    C -.-> Forest
    Forest -.-> View
    Foreign -.->|"外部实体观察"| View
```

虚线表示元控制或观察，粗线表示实际数据路径。Tree A 与 B、C 分别提交 Peer Bond 后形成 Forest。Gateway C 用外部协议连接 Foreign System，后者以外部实体进入生态观察。Fruit 如何物化或传播新的独立 Tree，见 [收获与独立生长](05-fruit-forest-ecosystem.md#fruit-与递归生长)。跨边界细节见 [跨 Tree 与异构互操作](06-interoperability.md)。

## 双虚拟化

环境虚拟化回答软件可以在怎样的环境中取得资源和执行动作。软件虚拟化回答一项能力如何被定义、发现、授权、组合及替换。两者使用同一套身份、证据和联结规则，环境资源与业务状态由各自的所有者管理。

| 概念 | 职责 | 边界 |
| --- | --- | --- |
| Underlay | 提供真实硬件、操作系统、进程或浏览器环境、设备、网络和外部资源 | 位于 Tree 之外，Tree 声明其所需条件 |
| Sand | 适配一组紧密内聚的 Underlay 能力，按环境 Trait 暴露受限端点 | 拥有实际资源、句柄、权限落实和释放规则，可以经 Environment Bond 使用其他 Sand |
| Soil | 把 Sand 组成可运行环境，负责发现、选择、拓扑、Realm、隔离、配额及环境端点的准备和回收 | 以环境 Trait 组织能力，允许多套并行或嵌套 Soil，由各自的所有权和资源边界约束 |
| Seed | 启动时建立信任，维护身份、证据引用、授权、租约、联结、事务、代次、撤销和观察等元事实 | 每棵 Native Tree 设一个逻辑权威，业务数据沿端点传递 |
| Growth | 用公开 Trait 表达能力，拥有其业务行为、状态、生命周期和资源 | Root、兼容验证、组合、运行调度、协议桥接和领域工作都可由 Growth 承担 |

Sand、Soil、Seed、Growth 是 Native Tree 内的四种软件构成。Trait 是能力契约，Bond 是运行关系，ABI 是互操作契约。Root、Planter、Harvester 和 Gateway 按各自章节定义职责及担当者。Tree 是完整软件，Growth Tree 是某次组成完成后的结构结果。

### 两个层面怎样分别验证

以采样站的报告工具为例。报告工具依赖读取数据的环境能力和检查缺测的软件能力。

- **换环境。** 保持报告工具、检查实现和输入样本不变。由 Soil 选择适配新设备的 Sand，核对读取范围、返回内容、错误语义和资源释放。环境无法满足原契约时，说明限制。
- **换实现。** 保持设备与数据源不变。为同一检查 Trait 选择另一项实现，验证行为和状态兼容性，再切换 Bond。报告工具只依赖约定的结果和错误语义。

两类替换都受实际依赖约束。新实现若增加设备要求，须重新核对环境。更换设备若改变数据语义，须复测受影响的软件能力。

### 资源和能力怎么划分

一个 Sand 可表达相互依赖且由同一权限边界管理的多个 Trait。边界以资源所有权、生命周期、隔离、故障及独立替换的需要为准。Soil 根据需求、实际环境、Authority 和资源预算组合这些 Sand。挂载位置、文件地址或远程网络位置只描述可达性。

例如，同一个远程对象存储可以作为字节存储由 Sand 表达。若要调用外部档案系统的归档审批流程，应由业务适配器表达该流程的 Trait。分类依据是消费者要使用的语义及资源所有权。 [异构接入](06-interoperability.md#外部系统的四种接入路径)

## 控制面与数据面

```mermaid
flowchart TB
    accTitle: 同一 Native Tree 内的控制面与数据面
    accDescr: Soil 与组合 Growth 提供候选证据，Seed 提交元事实并签发许可。获准之后，业务数据由带 Guard 的端点直接交换。

    subgraph Control["控制面：选型、授权和提交"]
        direction LR
        Soil["Soil<br/>选择与准备环境资源"]
        Compose["组合 Growth 与运行时<br/>核验软件兼容并准备端点"]
        Seed["Seed<br/>持久提交 Bond 和 Lease<br/>记录运行代次"]
        Soil -.->|"环境就绪证据"| Seed
        Compose -.->|"软件就绪证据"| Seed
    end

    subgraph Data["数据面：获准端点直接交换数据"]
        direction LR
        Sand["Sand 的环境端点<br/>环境资源与 Guard"]
        Consumer["使用方 Growth<br/>受限端点与调用 Guard"]
        Provider["提供方 Growth 的端点<br/>业务状态与 Guard"]
        Sand <==>|"Environment Bond"| Consumer
        Consumer <==>|"Intra-Tree Bond"| Provider
    end

    Control -.->|"签发激活许可<br/>传播代次与撤销"| Data
```

控制面验证候选、落实授权、提交关系和代次、签发激活许可并传播撤销。数据面沿已激活端点及双方守卫传递操作、事件、流或共享资源。在本地使用受限函数句柄和跨边界使用 Bridge 都可以形成直接联结。业务负载、活端点及凭据由实际持有者保管。Seed 持久化可核验的关系和收据，Soil 在环境端点就绪后交由实际资源所有者服务。 [Bond 协议](03-growth-trait-bond.md#端点与调用)

## 开放核心

共享协议负责让独立实现可以核验同一份承诺。共同语义包括身份、摘要、签名、证据、Trait 引用、权限衰减、联结事务、租约、代次、撤销和 Tree 边界收据。各方可以自行选择 Trait 定义语言、业务编码、承载、隔离技术、组合策略和发布位置。

独立实现通过 Profile 约定一组可核验的规则。参与方须能取得它的定义，核对身份、版本与摘要，并据此解释结构、规范编码、认证方法和错误语义。公开信封至少绑定对象类型、适用版本或 Profile、内容摘要、认证材料和业务体或引用。业务数据可以选用自己的编码。复核签名时必须能重建相同的规范字节，不能用界面显示的文本代替。

| 标识 | 表达的事实 |
| --- | --- |
| `SubjectId`、`RealmId` | 主体和执行、可见性、资源边界 |
| `LineageId`、`RevisionId`、`ArtifactId` | 稳定谱系、不可变修订、具体字节身份 |
| `InstallationId`、`TreeInstanceId`、`ComponentInstanceId` | 某处已安装副本、一次独立运行、其中的组件实例 |
| `BootEpoch`、`GenerationId`、`RevocationEpoch` | 本次启动、已提交的运行组成、使缓存授权失效的撤销代次 |
| `TraitId`、`BondId`、`LeaseId` | 能力定义、已建立的关系、限时使用权 |

名称、位置、版本、签名主体和制品摘要使用独立字段。仓库或地址变化可以保留谱系，只有经过证据核对后才可确认候选材料属于该谱系。发现提供候选，验证核对内容与声明，Authority 决定谁可做什么。可信来源也要经过本地验证和授权。

## 各种关系由谁提供证据

| 视图 | 说明 | 主要来源 |
| --- | --- | --- |
| Soil/Sand Topology | 环境资源及隔离如何摆放 | Soil 的解析结果和资源状态 |
| Trait Graph | 组件需要什么、表达什么 | 签名或经验证的声明 |
| Bond Graph、Authority Graph | 已发生的联结及权限来源 | 本地提交记录和授权链 |
| Data Flow Graph | 业务数据实际如何经过端点 | 按 Realm 授权的端点观测 |
| Lifecycle State | 候选、活动、排空、关闭及失败事实 | 资源所有者和提交收据 |
| Growth Tree | 某个已提交 TreeGeneration 的完整组成结果 | 锁定解析结果和该代次的实例关系 |
| Forest Graph、Ecosystem View | 跨 Tree 联结事实及更广的生态观察 | 双方收据与带来源范围的观察记录 |

同一份图形界面可以叠加这些视图。每一条边的语义、来源与授权仍分别保留，组成结果不能单独凭拓扑证明一条调用已经授权。 [Forest 和生态观察](05-fruit-forest-ecosystem.md)

视图只包含获准观察的范围。未观察到某项能力、确认该能力不存在、当前无权使用和服务暂时不可用，应分别表示。观察结果可能触发一次检查，但不会赋予观察者修改权限。
