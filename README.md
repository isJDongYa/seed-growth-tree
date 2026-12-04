# Seed · Growth · Tree 架构设计

这套架构把环境能力和软件能力分别虚拟化。Sand 与 Soil 建立可选择、可隔离的环境。Seed 提供最小可信启动与元控制，Growth 通过可验证的 Trait 和已授权的 Bond 组成完整的 Tree。独立 Tree 可以协作、分发和继续生长，也可以通过开放边界接入内部架构不同的软件。

从[总体架构图](01-architecture.md#总体架构图)看全貌，再按需查看 [Genesis 启动](02-seed-and-authority.md#genesis-与-root)、[本地 Bond 生命周期](03-growth-trait-bond.md#本地联结事务)、[Tree 身份与运行代次](04-tree-lifecycle.md#tree-的几个独立身份)、[Fruit 与生态视图](05-fruit-forest-ecosystem.md)、[Peer Bond 双边提交](06-interoperability.md#peer-bond-双边提交)和[异构接入](06-interoperability.md#外部系统的四种接入路径)。

| 章节 | 阅读目标 |
| --- | --- |
| [01 总体模型与开放核心](01-architecture.md) | 理解双虚拟化、四种原生构成、控制面与数据面、身份和证据 |
| [02 Seed、可信启动与授权](02-seed-and-authority.md) | 从 Genesis 启动 Root，建立单一权威、事务、租约和恢复规则 |
| [03 Growth、Trait 与 Bond](03-growth-trait-bond.md) | 描述能力、验证兼容、选择提供方、激活端点及处理调用结果 |
| [04 Tree 的组成与生命周期](04-tree-lifecycle.md) | 从定义、锁定、物化到安装、运行、更新、迁移和回滚 |
| [05 Fruit、Forest 与 Ecosystem](05-fruit-forest-ecosystem.md) | 分发与递归生长、多 Tree 组合、生态观察和开放参与 |
| [06 跨 Tree 与异构互操作](06-interoperability.md) | Native Tree、Compatible Tree、Foreign System、Peer Bond 与内外双向适配 |
| [07 安全与一致性验收](07-conformance.md) | 声明可验证的安全边界、协议支持范围和互操作验收条件 |

## 设计沿革

1. **Seed 目标架构，2026-08-15，`38b42088`。** 从最小可信种子生长软件，明确 Root 的启动职责、可替换的解释器、可衰减权限和代次切换。当时的环境载体称为 Host。
2. **Seed Growth 目标架构，2026-08-20，`4480e1b6`。** 环境适配收束到 Soil，Seed 的范围进一步限定为领域无关的元控制，定义语言和执行计划交由上层能力处理。
3. **双虚拟化与开放协议，2026-08-26，`ba50cc87`。** 环境适配拆分为 Sand 与开放 Soil。此后以 Trait 和 Bond 串联能力，以 Tree、Fruit、Forest、Ecosystem 描述软件形成、传播与协作。Tree 的边界协议允许不同内部架构直接互操作。

本套文档沿用第三阶段的术语和边界，保留早期设计中最小 Seed、公开能力替换和显式代次的约束。原始设计的通用模型和能力协议是主要依据。隔离等级采用总体架构的 I0–I4 定义，传输和异构互操作能力单独声明。各章节中的示例均使用虚构组件。

文中按文件名和章节号引用 Echo Ink Studio 的原始资料。总体架构、能力协议和术语分别见其 `docs/seedArchitecture.md`、`docs/growthCapabilityArchitecture.md` 和 `docs/namingConventions.md`。

## 许可证

[MIT License](LICENSE)
