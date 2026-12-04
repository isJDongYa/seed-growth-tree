# 04 Tree 的组成与生命周期

## Tree 的几个独立身份

Tree 是能够独立启动、运行、安装或分发的完整软件。它拥有自身身份、授权、生命周期、状态和故障边界。描述目标的定义、已经发布的软件、安装副本、活实例和运行代次各有独立标识。

| 对象 | 作用 |
| --- | --- |
| `TreeLineage`、`TreeRevision` | 同一软件的演化谱系与一次不可变修订。新的独立软件或明确分叉使用独立谱系 |
| `TreeDefinition` | 表达目标组成、可选实现及约束、平台和 Underlay 前提、对外 Trait Import/Export |
| `TreeLock` | 固定一次选择的组件闭包、制品摘要、目标 Profile、选型理由或收据引用、Genesis、初始信任和签名 |
| `Tree`、`TreeInstallation` | 完整物化的软件及其在目标环境的一份安装。安装记录描述实际位置、验证结果和切换状态 |
| `TreeInstance`、`BootEpoch` | 独立运行实例及其本次启动时间域 |
| `TreeGeneration` | 一次已提交的运行组成、实例和 Bond 集合。端点自身的代次作为联结栅栏独立记录 |

相同谱系可以为多个平台提供不同制品。文件、地址、制品摘要、谱系和运行身份要分别核对。Tree 可以携带另一棵 Tree 的材料。被携带的材料一旦独立物化并启动，就拥有自己的身份、生命周期和本地权威，跨边界协作依据 Peer Bond。 原始 Tree 对象模型见 `seedArchitecture.md` 第 13 节。

```mermaid
flowchart TB
    accTitle: Tree 从版本定义到运行代次
    accDescr: 一个谱系不断发布独立修订。定义和锁定结果形成可分发 Tree。安装并启动后，内部更新通过新的 TreeGeneration 提交。

    Lineage["TreeLineage<br/>跨修订的稳定谱系"]
    Revision["TreeRevision<br/>一次不可变修订"]
    subgraph Release["发布材料与验证结果"]
        direction LR
        Definition["TreeDefinition<br/>目标组成、约束和对外接口"]
        Lock["TreeLock<br/>锁定组件闭包与制品摘要"]
        Tree["Tree<br/>已验证的完整软件"]
        Definition -->|"解析"| Lock -->|"物化"| Tree
    end
    subgraph Runtime["目标环境中的运行边界"]
        direction LR
        Installation["TreeInstallation<br/>环境中的安装副本"]
        Instance["TreeInstance 与 BootEpoch<br/>运行实例和本次启动时间域"]
        Gen["TreeGeneration N<br/>已提交组成与 Bond"]
        Next["TreeGeneration N+1<br/>核验后发布新端点"]
        Installation -->|"独立启动"| Instance -->|"提交初始组成"| Gen -->|"内部换代"| Next
    end

    Lineage --> Revision --> Release
    Release -->|"分发并核验安装"| Runtime
```

内部换代提交新的 TreeGeneration，完整修订则从发布材料开始走独立安装和启动流程。Growth Tree 是某一已提交代次的组成视图。

## 从组成到发布

1. **定义与解析。** 确定目标环境、对外能力和约束，从可用材料中解析匹配的 Sand、Soil、Seed、Growth 及传递依赖。选型歧义进入显式决策，解析结果写入锁定材料。
2. **获取与验证。** 校验候选制品的内容摘要、签名与证据，核对平台、隔离和资源条件。验证的对象是实际取得的字节和声明，验证结果进入可复查记录。
3. **物化与核对。** 在独立位置构建或组合候选 Tree，检查入口、锁定闭包、依赖、启动、退出、故障和需要的兼容 Profile。生成可发布制品时一并带上 Definition、Lock 和必要的证据引用。
4. **分发与安装。** 选择合适的发布载体并在目标环境再次核验。包可携带选定组件和必要运行依赖，Underlay 的外部条件由 Definition 和 Lock 明确标注。安装失败回收本次取得的临时资源。
5. **启动与运行。** Native Tree 按 Genesis 启动，Compatible Tree 按其声明的边界语义运行。对外导入导出声明用于协商候选关系。独立 Tree 的活动联结在双方验证后另行建立。

部署形态可以是桌面、命令行、服务、浏览器、容器或设备上的入口。形态选择发生在平台启动或显式连接阶段。宿主只开放能力边界，运行生命周期由所在 Tree 负责。前端连接远端时，界面中的对象选取只使用已经激活的运行边界。

## 更新与状态迁移

| 更新场景 | 切换对象 | 新的权威如何产生 |
| --- | --- | --- |
| 端点或提供方替换 | 相应 Bond 或 TreeGeneration | 新端点重新验权、就绪、提交并取得新代次，旧端点按策略排空和释放 |
| Tree 内部组成变化 | 同一 TreeInstance 的下一 TreeGeneration | 候选完成依赖、授权、状态准备和健康验证后持久提交，发布之际切换入口 |
| Seed 换代 | 本 Tree 的元事实权威 | 旧权威停止提交并出具交接收据，候选核对最终修订和围栏后接管，必要时重启 |
| 完整 Tree 换代 | 新的 TreeRevision 或另一个 TreeLineage | 候选在独立位置完成构建、安装、迁移、启动验证和明确切换 |

一次内部更新按解析、获取、验证、准备、授权、建联、迁移、就绪、提交、发布、排空、撤销与清理推进。活动代次接收新请求，在途工作按其原契约完成或明确取消。新代次须用围栏取得独占写权，迁移与切换间的状态差量由状态所有者处理。可用影子验证、灰度或双读校验，但同一状态范围的权威写入始终只有一个。

Trait 兼容和状态兼容分别验证。状态所有者声明 Schema 身份、迁移版本、输入输出摘要、可逆范围、备份和恢复方法，依需要求不可逆变更的明确确认。提交前失败保留上一个已发布代次。已发布代次需要回滚时重新验证目标组成，签发新代次的端点和许可。若状态已有不可逆变化，先按迁移契约恢复可用状态再切换，禁止只回退入口造成状态分叉。

## 生长其他 Tree 和生长后继 Tree

两者共用同一条路径，依次验证材料、规划组成、锁定、物化、测试、收获和安装。生长其他 Tree 通常创建独立谱系与独立权威。生长后继 Tree 通常在原谱系生成新修订，通过独立安装位置验证后切换运行入口，并保留恢复旧版本所需的证据和状态。切换期间原有程序文件保持可回退。构建、安装、启动、发布、切换和回收分别受本地 Authority 管理。 原始换代与状态迁移见 `seedArchitecture.md` 第 14 节。
