# 03 Growth、Trait 与 Bond

## Growth 及其生命周期

Growth 声明自己需要和提供的能力，拥有自己的业务状态和生命周期。独立拆分由真实边界决定，包括状态所有权、替换与发布、权限、隔离、资源、故障、语言或设备差异。紧密内聚的处理保留在同一个 Growth。可替换能力通过 Trait 接入，使用方依赖能力及约束。

一个可装配的 Growth 需提供稳定标识和不可变制品证据、软硬件环境条件、必需与可选的 Trait Requirement、可用的 Trait Expression、隔离和预算条件、准备与就绪检查、释放与状态恢复约定。可选依赖可以限时发现或延迟装配，缺失会以声明的不可用状态反馈。缺少必需依赖、无法解消的循环或选型歧义时，候选停止发布。多实例、分片和主备需要声明路由和持久状态归属。

Definition Language 定义声明语义，Interpreter 解释结构，Composition 解析候选及依赖，Runtime 持有实例、端点及调度资源，Policy 约束信任和使用。这些职责可以在同一个 Growth 内组合或分别实现。公开操作的包装、观察和替换需要通过声明的契约、选型和授权，发布到新代次后生效。私有实现随所有者维护，在途调用受原契约约束。

## Trait 的协议对象

| 对象 | 所表达的事实 |
| --- | --- |
| `TraitEnvelope` | `traitId`、语义版本、定义语言、Schema 摘要、交互类型、兼容模型、证据引用和带命名空间的扩展 |
| `TraitRequirement` | 使用方、所需操作、允许版本或摘要、数据及故障语义、交互方式、环境、隔离、权限和选型约束 |
| `TraitExpression` | 提供方及实例身份、实际契约和操作集合、承载候选、证据、健康、预算、授权前提、租约上限和代次 |
| `TraitEvidence` | 制品、身份、签名、来源、构建或审查证明及带时间范围的观测 |
| `CompatibilityReceipt` | 双方声明摘要、Trait 摘要、验证者及版本、判定、实用限制、可选适配计划、证据、有效期和认证材料 |
| `SelectionRecord` | 候选摘要、选择策略及版本、实际选择及理由、兼容收据和可接受的替代范围 |

Trait 可描述请求、流、事件、邮箱或受控共享资源。兼容核验依次覆盖身份和版本、Schema 和错误、交互和取消、承载和认证、授权和数据边界、健康及资源条件。结果可以是 `compatible`、`adaptable` 或 `incompatible`。`adaptable` 须给出明确转换方案、语义损失和可达保证，完成验证后才可按相应 Profile 建立 Bond。

Soil 为环境能力提出候选，Composition 及对应策略为 Tree 内能力选型，Peer Bond 由两侧分别进行选择和接受。替代方案可以限定提供方、信任范围和降级能力。切换到候选仍需要复验和提交新绑定，选择依据应可复核。 原始 Trait 与兼容收据见 `growthCapabilityArchitecture.md` 第 3 节。

## Bond 的适用范围

| Bond | 使用方 | 提供方 | 开放权威 |
| --- | --- | --- | --- |
| Environment Bond | 本 Tree 的 Growth 或 Sand | Sand | Soil 准备资源，本地 Seed 提交并授权激活 |
| Intra-Tree Bond | 本 Tree 的 Growth | 本 Tree 的 Growth | Composition 和 Runtime 准备，本地 Seed 提交并授权激活 |
| Peer Bond | 独立 Tree 的 `TraitImport` | 另一棵 Tree 的 `TraitExport` | 双方的本地 Authority Controller 分别提交和授权 |

`BondRecord` 保存联结种类、双方 Tree、实例及 Realm、Trait 引用、Requirement 和 Expression 摘要、选择与兼容收据、Authority 引用、端点描述摘要、租约、启动世代、运行代次、撤销代次、状态及事务 ID。端点描述使用可核验的非秘密数据。Seed 向调用者投影其授权范围内的关系和端点能力。

## 本地联结事务

```mermaid
flowchart TB
    accTitle: 本地 Bond 从候选到激活与回收
    accDescr: 候选端点就绪后才提交，提交后才签发许可。确认丢失时查询原事务。活动关系可降级，关闭时排空或取消工作并回收端点。

    subgraph Candidate["事务候选：Guard 拒绝业务调用"]
        direction LR
        Proposed["proposed<br/>确定需求、候选与兼容收据"]
        Preparing["preparing<br/>验权与准备候选端点"]
        Ready["ready<br/>所有者确认端点就绪"]
        Proposed --> Preparing --> Ready
    end
    Commit["committed<br/>Seed 持久提交 Bond 与代次"]
    Active["active<br/>许可已交付，Guard 开放"]
    Failed["拒绝或准备失败<br/>补偿回收候选资源"]
    Unknown["确认丢失<br/>按原事务 ID 查询"]
    Degraded["degraded<br/>按契约受理降级操作"]
    Draining["draining<br/>停止接收，排空或取消"]
    Closed["closed<br/>释放端点并记录原因"]

    Candidate --> Commit -->|"签发并交付激活许可"| Active
    Candidate -.->|"校验或准备失败"| Failed
    Commit -.->|"调用侧未收到确认"| Unknown
    Unknown -.->|"复核已提交，恢复结果"| Commit
    Unknown -.->|"确认未提交且事务结束"| Failed
    Active -->|"健康或资源受限"| Degraded
    Degraded -.->|"重新核验后恢复"| Active
    Active -->|"替换、关闭、撤销或到期"| Draining
    Degraded --> Draining --> Closed
```

`proposed` 表示意图，`ready` 表示候选端点就绪，`committed` 表示元事实已持久提交，`active` 表示已交付有效许可且守卫可受理调用。拒绝、准备失败、撤销和到期以不同状态记录。`degraded` 表示关系可识别但实际服务受限，使用方只能按已声明的降级语义调用。

1. 解析需要的 Trait、候选及证据，产生 `SelectionRecord` 和兼容收据。
2. 验证双方身份、声明摘要和限制，由本地权威准备衰减后的授权。
3. 由资源所有者建立隔离的候选端点，完成最小健康检查。使用方收到的只是候选状态。
4. Seed 用原事务 ID 完成准备与持久提交，再签发 `ActivationPermit`。许可绑定 `bondId`、事务、双方 Audience、端点摘要、租约、`BootEpoch`、代次和撤销代次。
5. 向授权使用方发布已激活端点。若为替换，旧端点按停接、排空或取消、撤销、关闭的顺序处理。

准备失败要补偿回收已取得的资源。接收方在提交确认失落时按原事务查询。确认为已提交时从原记录恢复结果，确认未提交且事务已结束时回收资源。降级关系只有在重新核验并恢复服务条件后才能回到活动状态。关闭、过期和撤销可以重复执行，回收结果保持一致。Peer Bond 的双边步骤另见 [跨 Tree 建联](06-interoperability.md#peer-bond-双边提交)。

## 端点与调用

端点的两侧守卫验证角色和实际使用条件，包括许可归属、端点及操作、代次、撤销、租约、并发、配额、调用方向和资源范围。进程内受限函数、消息邮箱、IPC、网络或共享内存都可承载 Bond。Bridge 把身份、权限、交互语义和故障如实带到对侧，转换后的能力仍受原许可约束。Seed 暂不可用时，守卫只能在已核验的缓存许可和尚未达到的撤销传播上限内服务，超界即停止受理。

调用结果应区分 `success`、`failure`、`cancelled`、`timedOut`、`unknown` 和端点已 `closed`。等待者取消或超时后，远端效果仍可能未知。带副作用的操作定义稳定操作 ID 或幂等键、结果查询、重试窗口和去重期限。流定义序号或偏移、确认、背压、半关闭和断点恢复。恢复应继续使用原操作身份并核对状态，缺少幂等或结果证据时需要保留不确定记录。 原始 Bond 状态及调用语义见 `growthCapabilityArchitecture.md` 第 7 节。

### 示例

`org.example.trait.readings.store` 的消费者要求按区间读取传感器记录，并要求流式背压和取消。提供方只支持分页拉取时，兼容验证可以给出受限适配计划，逐页拉取并以固定缓冲区输出流。收据须声明取消只终止后续拉页，已提交的远端读取仍按远端规则结束。若消费者还要求远端事务式取消，该候选在这一约束下应判为不兼容。
