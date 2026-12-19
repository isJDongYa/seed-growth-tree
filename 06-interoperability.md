# 06 跨 Tree 与异构互操作

## Tree 边界资格

| 身份或角色 | 可以采用的内部结构 | 边界承诺 |
| --- | --- | --- |
| Native Tree | Sand、Soil、Seed、Growth | 以自己的 Tree 身份声明 Profile，用本地 Seed 履行 Authority Controller 职责 |
| Compatible Tree | 传统应用、其他组件模型或独立服务组合 | 本身履行同一边界协议并产生可验证的本地授权、撤销、租约、生命周期和提交事实 |
| Gateway Tree | 满足边界协议的独立 Tree | 以自己的身份参与 Peer Bond，并映射 Foreign System 的能力和限制 |
| Foreign System | 保留自身结构、身份和业务协议 | 通过外部协议使用或提供能力，在 Ecosystem View 中作为外部实体表达 |

`TreeProfileRef` 使用开放的身份、版本及摘要声明适用边界规则。参与对等联结的最低要求包括可验证的 Tree 与实例身份、Trait Import/Export 与兼容收据、本地授权衰减、Audience、可执行撤销、租约、代次、关闭、故障、双边收据、幂等查询和 `unknown`。各方按自己接受的 [Profile](07-conformance.md#兼容声明与验证依据) 和证据核验对端。设备位置、语言、进程结构和包格式都可独立选择。

一个现有系统亲自履行上述边界义务后，整体可以成为 Compatible Tree。给现有系统部署独立代理时，该代理以 Gateway Tree 承担其对外承诺，原系统身份、证据及操作语义继续作为来源记录。

在本 Tree 的父子 Growth 间开放能力，适用[组合边界上的能力](03-growth-trait-bond.md#组合边界上的能力)。若某个 Growth 托管另一棵独立 Tree，即使它们同机或同包，双方仍须各自核验导入、导出、租约和撤销。对端只承诺公开的操作及相应来源证明，无需把内部组成交给本方管理。

## 多来源发现与独立选择

Tree 可以通过用户给定的地址、本地材料、局域网、可替换的目录、Fruit 或其他参与者的推荐取得候选。知道彼此位置与核验方式的两方可以直接协商。协议不要求共同注册、委托同一中介或公开完整能力清单。

| 发现时的情况 | 双方如何决策 |
| --- | --- |
| 两个目录给出不同候选 | 各自检查来源、契约、证据时效和本地策略。目录排名只供参考，允许各方选择不同实现或拒绝全部候选 |
| 地址变更或出现同名服务 | 重新核验身份和谱系。同名、共享地址或相同显示信息不足以继承旧关系 |
| 对端只愿披露部分信息 | 在双方允许的范围内交换完成协商所需的声明。证据不足时停止协商，未披露的能力保持未知 |
| 目录或编排服务离线 | 区分发现渠道与实际运行依赖。前者离线时可尝试其他来源，后者失效时按契约降级或停止。需要在线续租或核验的关系仍遵守期限 |

例如，A 经目录发现 B，B 通过本地配置核验 A。双方可以使用不同的信任来源。各方记录自己选择的身份、证据及条件，只需对这次协商的共同事实达成一致。任何中介都不能替另一棵 Tree 授予操作权。

## Peer Bond 双边提交

`TraitImport` 是需求声明，`TraitExport` 是可协商供给。可信建联使用经认证的身份和证据。

| 阶段 | 两边分别执行的动作 |
| --- | --- |
| 发现与验证 | 交换身份、实例、Profile、证据、公开 Trait 引用及摘要，本地验证信任条件 |
| 协商 | `BondProposal`、`BondOffer` 绑定双方身份、契约、需求与表达摘要、版本、承载、随机数、租约上限和拟授权操作 |
| 准备 | 两侧分别判断兼容与授权，建立安全通道，完成端点准备和就绪检查 |
| 本地提交 | 两侧 Authority Controller 分别持久提交本地 Bond View，签发绑定同一协商摘要的 `PeerBondCommitReceipt` |
| 开放数据面 | 各自验证收到对端的收据和本地提交后发出本地激活许可，端点继续执行自身权限与租约规则 |

收据绑定 `bondId`、协商记录摘要、签发 Tree 和 Authority Controller、运行世代、已提交代次、撤销代次、授权摘要、租约、Audience、端点描述摘要、结果和签名。收据证明签发侧的提交，双边激活以核对到相符收据为前提。任一侧暂时缺少确认时，跨侧结果保留 `unknown`。

```mermaid
sequenceDiagram
    accTitle: Peer Bond 的两次独立提交与数据面
    accDescr: A、B 协商并准备候选端点，当地控制器分别提交。两边互验收据后各自签发许可，已获授权的端点直接交换业务数据。缺确认时查询原 Bond。

    box transparent Native Tree A
        participant A as A 的边界端点
        participant SA as A 的 Seed
    end
    box transparent Compatible Tree B
        participant SB as B 的本地控制器
        participant B as B 的边界端点
    end
    A->>B: 身份、证据、Import 与 Proposal
    B-->>A: 证据、Export 与 Offer
    Note over A,B: 双方核对同一协商摘要，分别准备本地端点
    par A 的本地事务
        A->>SA: 本地验权并持久提交
        SA-->>A: A 签发的收据
    and B 的本地事务
        B->>SB: 本地验权并持久提交
        SB-->>B: B 签发的收据
    end
    A-->>B: A 的 PeerBondCommitReceipt
    B-->>A: B 的 PeerBondCommitReceipt
    alt 各侧完成本地提交并核对对端收据
        SA-->>A: 本地激活许可
        SB-->>B: 本地激活许可
        A->>B: 已获授权的操作，由端点直接处理
        B-->>A: 返回约定的结果、事件或数据流
    else 一侧或双方缺少确认
        Note over A,B: 各侧依据本地记录行动，跨侧结果保留 unknown，按原 Bond ID 查询或幂等补发
    end
```

### 分区、重连与再导出

- 分区时，两侧分别维护本地状态，既有端点只在各自授权和离线边界内运行。期满或达到撤销传播上限后停止受理。
- 重连用原 `bondId` 和协商摘要查询、幂等补发已存在的收据。新身份、契约、绑定代次或实质权限变更需要协商并提交新的有效关系。历史收据可审计，已关闭、已撤销或已过期的关系不能靠旧收据重新激活。
- 跨 Tree 默认授予实际约定的 `use`。委派与再导出需要原提供方显式授权。每一跳保留上游身份、Evidence、Authority chain、有效期和撤销依赖，权限及租约沿链收缩。
- 对端故障或操作确认丢失时，查询原操作记录。只有具体 Trait 提供去重键、结果账本或其他相应业务机制时，才声明可验证的重复执行保证。

## 外部系统的四种接入路径

| 使用场景 | Tree 一侧 | 外部一侧 |
| --- | --- | --- |
| 访问文件、设备、算力等环境资源 | Sand 表达环境 Trait，Soil 组织 Environment Bond | 底层资源协议及其访问条件 |
| 使用仅本 Tree 需要的外部业务能力 | Adapter Growth 表达业务 Trait，本地通过 Intra-Tree Bond 使用 | Adapter 按外部系统的原生协议建立 External Link |
| 多 Tree 共享外部能力或接入点需独立安全域 | Gateway Tree 以自身身份供给 Trait，其他 Tree 与 Gateway 建立 Peer Bond | Gateway 持有与来源系统的 External Link |
| Foreign System 主动消费 Tree 能力 | Export Adapter Growth 把外部主体映射到本地授权范围，内部经 Bond 调用 | 使用其支持的 HTTP、MCP、CLI、SDK 或其他协议 |

```mermaid
flowchart TB
    accTitle: 异构系统与 Tree 的四种接入路径
    accDescr: 环境资源经 Sand，单 Tree 内的业务经 Adapter Growth，共享外部业务经 Gateway Tree，外部调用者经 Export Adapter Growth。Bond 和 External Link 在各自的所有权边界结束。

    subgraph Domain["Native Tree：同一身份与权限边界"]
        Consumer["使用方 Growth"]
        Provider["提供方 Growth"]
        Sand["Sand<br/>资源与环境端点"]
        Adapter["Adapter Growth<br/>外部连接与协议映射"]
        Export["Export Adapter Growth<br/>认证主体并映射本地许可"]
        Peer["Trait Import 端点"]
        Consumer <==>|"Environment Bond"| Sand
        Consumer <==>|"Intra-Tree Bond"| Adapter
        Export ==>|"Intra-Tree Bond"| Provider
    end

    Gateway["Gateway Tree<br/>独立权限与 Trait Export"]
    Underlay["Underlay<br/>设备、文件或算力"]
    Source["外部业务系统<br/>保留来源身份与原生协议"]
    Caller["外部调用者<br/>保留外部身份"]

    Sand <==>|"资源原生协议"| Underlay
    Adapter <==>|"External Link"| Source
    Peer <==>|"Peer Bond"| Gateway
    Gateway <==>|"External Link"| Source
    Caller ==>|"外部原生协议"| Export
```

图中框线标出 Native Tree 的本地边界。Adapter 和 Gateway 连向同一来源是两种可选的部署方式。Gateway 对 Peer Bond 出具自己的双边提交材料，来源证据仍来自外部协议或带限定范围的观察记录。

`ExternalLinkRecord` 由 Adapter 或 Gateway 保管，记录关系和所有者身份、`OriginRef`、协议 Profile、Locator、凭据引用、不透明会话、健康、局部状态、本地有效期、连接代次和映射收据。它属于外部原生协议的连接事实。内部 Bond 终止于实际表达 Trait 并承担承诺的 Adapter 或 Gateway。

`ProtocolMappingReceipt` 绑定外部 Schema、Adapter 身份及版本、来源身份、Requirement 和 Expression、认证与授权映射、错误、取消、幂等、流及背压，明确已知损失和保证范围。每项结论应注明依据。

| 证据 | 能支持的结论 |
| --- | --- |
| Gateway 的 `PeerBondCommitReceipt` | Gateway 以其身份持久提交了约定的 Peer Bond |
| 来源提供的原生身份、回执或状态 | 按外部协议凭据说明实际来源及其所承诺的行为 |
| Gateway 的 `OriginRef` 和本地观察 | Gateway 在给定范围内观察到某来源。缺少稳定原生身份时可签发标为观察或合成的局部标识 |

外部来源缺少有效撤销、租约或幂等语义时，映射收据应明确只提供本地断流、限时访问、局部查询等能够落实的保证。来自不同 Gateway 的两个局部身份应分别记录，合并需额外证据或经授权的人工判断。凭据或来源变化后推进连接代次，重验来源和映射，回收旧会话及下游权限。

### 向外部调用者开放能力

Export Adapter 在边界认证外部主体并映射到本地 Subject 和 Realm，为明确的用途请求衰减授权。端点在有效许可下才开放外部操作。来自外部协议的错误和流控制应映射到实际语义，会话关闭、凭据撤销或租约到期时停止受理并回收相应的本地能力。一份外部访问许可只覆盖该会话和所授权的能力。

### 示例

一套设备排程服务在自己的边界履行上述承诺后，可以直接以 Compatible Tree 身份提供排程 Trait。若它只提供原生业务接口，也可以用独立 Gateway 向多棵 Tree 提供排程能力。下单后连接中断且原服务没有结果查询时，Gateway 只能报告 `unknown`，并保留本次外部调用的来源和审计信息。收到本地 Gateway 收据的调用方仍需等待外部实际结果得到核验。
