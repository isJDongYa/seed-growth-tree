# 02 Seed、可信启动与授权

## Seed 的权威范围

Seed 是每棵 Native Tree 的逻辑元事实权威，维护主体、实例、证据引用、Realm、授权链、关系、事务、租约、启动世代、运行代次和撤销。Tree 内的协作以这些已持久提交的事实为准。Trait 内容由选定的解释器解释，信任与兼容判断由授权验证者出具收据，提供方由适当的选择者提出，Seed 核验收据并提交元事实。

同一 Tree 的一个代次只允许一个权威提交序列。冗余或复制场景只能对外表现为同一个逻辑提交权威，实际写入端受代次栅栏约束。Compatible Tree 在跨 Tree 边界提供等价的本地 Authority Controller 语义。 [异构边界](06-interoperability.md#tree-边界资格)

## Genesis 与 Root

Genesis 描述启动阶段的最小信任。Bootstrap TCB 包含平台入口、读取安装与 TreeLock 的机制、核心解码与摘要签名核验、最小代码加载器和初始信任锚。可信基座大小与实现方式由所声明的启动 Profile 约束。

```mermaid
flowchart TB
    accTitle: Genesis 的信任交接与发布门槛
    accDescr: 平台先核对安装材料与可信基座，再准备环境并启动 Seed。唯一 Root 受限引导其余 Growth，候选通过检查并完成持久提交后才开放端点。

    Lock["TreeInstallation 与 TreeLock<br/>信任锚和组件制品<br/>锁定唯一 Root"]
    subgraph Bootstrap["Genesis：最小可信启动"]
        direction LR
        Verify["平台入口<br/>核验平台条件、签名与锁"]
        Min["最小 Sand 与 Soil<br/>时钟、持久化、加载与隔离"]
        Seed["Seed<br/>恢复元事实<br/>建立 BootEpoch<br/>划定初始 Realm"]
        Root["唯一 Root Growth<br/>平台按锁装载<br/>Seed 签发受限许可"]
        Verify --> Min --> Seed --> Root
    end
    Assemble["Root 继续装配<br/>解释、信任、组合和运行 Growth"]
    Ready["候选就绪<br/>检查必要 Bond 与健康状态"]
    Publish["持久提交 TreeGeneration<br/>发布带 Guard 的端点"]
    Stop["中止启动<br/>回收未提交的候选资源"]

    Lock --> Bootstrap
    Bootstrap --> Assemble --> Ready
    Ready -->|"检查通过"| Publish
    Bootstrap -.->|"信任或装载失败"| Stop
    Ready -.->|"就绪检查失败"| Stop
```

任一启动检查失败时中止启动，按资源所有权释放尚未提交的候选资源。

1. 平台读取 `TreeInstallation`，核对 TreeLock 的签名、版本、平台条件、制品摘要及唯一 Root 选择。
2. 按锁定结果准备最小 Sand 与初始 Soil，取得启动所需的时钟、持久化、代码加载和受限执行资源。
3. 启动所选 Seed，恢复已提交事实，建立本次 `BootEpoch`、初始 Realm 和最小 Authority。旧启动域的活端点须重新验证和物化。
4. 平台只按锁定材料装载唯一 Root。Seed 记录 Root 实例，为其初始职责签发受限激活许可。证据、摘要或 Root 唯一性校验失败时结束启动并回收资源。
5. Root 以已授权的 Trait 和 Bond 继续装配解释、组合、信任、运行及其他 Growth。选择和依赖解析由获授权的能力承担，依赖顺序决定准备和回收次序。
6. 候选组成完成状态准备、必要 Bond 的健康检查和持久提交后发布端点。Root 完成引导后可以释放，也可依据普通 Growth 的权限继续运行。

初始信任锚和 Root 的最小行动范围由启动材料提供，先于普通 Growth 的自举。随后引入的解释器或 Trust Growth 可以验证后续材料，不能倒过来为它自己最初的装载补发信任。 原始 Genesis 设计见 `seedArchitecture.md` 第 7 节。

## Authority、Realm 和 Lease

| 字段组 | 约束 |
| --- | --- |
| 授权关系 | `grantId`、`issuerId`、`subjectId`、实际 `audience`、`parentGrantRefs` |
| 授权范围 | `actions`、目标身份、`realmId`、`generationId`、约束 Profile 与约束摘要 |
| 时间 | 生效边界、到期边界、续租条件和启动时间域 |
| 派生 | 独立的委派与再导出许可、最大委派深度和上游撤销链 |

默认拒绝。组件声明的权限需求是申请上限，生效域由本地 Policy 和真实授予决定。使用、表达、建立 Bond、委派、再导出、管理分别授权。子权限取上游允许范围与本地策略的交集，只能收缩目标、操作、资源、对象和有效期。跨 Realm 需要显式授权与承载，端点权限须落实到操作方向、资源范围、并发、数据量及参与方身份。

Lease 对特定使用权限时生效。活动端点以所属 `BootEpoch` 的单调时间计算本地截止，墙钟用于人类可读的审计和按 Profile 校验的签名时间。重启后生成新 `BootEpoch`，以已提交事实重新核验身份、授权和端点，重新签发许可。跨 Tree 双方各算自己的有效期与截止。续租以仍然成立的授权链、健康、当前代次和租约范围为前提。 原始授权定义见 `seedArchitecture.md` 第 10.1 节。

## 事务、恢复和撤销

Seed 的日志以可查询的事务 ID 追加。在 `prepare` 阶段候选资源可以准备，业务调用仍应被守卫拦截。`commit` 持久化验证后的事实和代次，`abort` 释放候选资源。提交后才签发激活许可。日志序列围栏防止过期提交端继续写入，快照和日志配合重建当前事实。密钥、活动句柄和业务状态由对应资源或业务组件保管。

| 情形 | 恢复规则 |
| --- | --- |
| 提交前崩溃 | 查到只有准备记录时，按资源所有权补偿回收，旧代次继续服务 |
| 已提交但发回许可前连接中断 | 依据原事务 ID 查证，复核已提交记录后补发可用许可或回收，沿用原关联身份 |
| 提交结果暂时无法判定 | 保留 `unknown`，查询原记录，等待租约、撤销或恢复程序给出可证实结果 |
| 权限撤销、超期或重启 | 守卫拒绝旧许可，沿授权依赖链传播撤销，端点由所有者幂等地排空、关闭和释放 |
| Seed 本身换代 | 旧权威停止接收新提交并持久化最终修订，交接收据绑定状态与代次；候选通过迁移和验证后取得唯一写权，旧权威被围栏隔离 |

高保证 Profile 可以要求用重启完成 Seed 切换。若交接失败，恢复流程依据已提交的权威事实收敛，候选先保持隔离。任何恢复都须确保一个状态范围只有一个权威写入者。 [Tree 更新和状态交接](04-tree-lifecycle.md#更新与状态迁移)
