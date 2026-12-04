# Phinix-Rework-Server

Owns server and server plugins. Read docs/Design-Philosophy.md and docs/Compatibility-Boundaries.md before changing boundaries or recovery. Preserve plugin parity, authoritative acknowledgements, all-or-nothing item delivery and main-thread game dispatch. Preserve dirty changes. Never commit credentials, server data/logs, GameDlls or build output. Do not edit vendored protobuf SDK pins/source for compatibility. Shared consumers pin exact gitlinks, never update --remote during normal acquisition. No additional Phinix NuGet SDK channel.

## Project naming / 项目命名

The mod is **Phinix Rework** (`phinix-rework`), distinct from the original Phinix project. The canonical repositories are `HunYuan2333/Phinix-Rework` (client), `HunYuan2333/Phinix-Rework-Common` (shared contracts/source), and `HunYuan2333/Phinix-Rework-Server` (dedicated server). Use these names in repository URLs, clone instructions and project documentation; do not refer to this project as the original Phinix. Preserve existing assembly names, namespaces, protocol identifiers, mod package IDs, persisted keys and the submodule directory `Dependencies/Phinix.Common` for compatibility. A repository rename does not authorize changing those identifiers.

模组统一称为 **Phinix Rework**（`phinix-rework`），与原 Phinix 项目区分。客户端、共享层、服务端仓库分别为 `Phinix-Rework`、`Phinix-Rework-Common`、`Phinix-Rework-Server`；仓库链接、clone 说明和文档使用统一名称。改仓库名不改程序集、命名空间、协议标识、模组 packageId、持久化键或 `Dependencies/Phinix.Common` 子模块目录，避免破坏兼容性。

## Paseo 工作流入口

在 Paseo 主会话中，所有文件改动都先读取 Phinix 的 `paseo-workflow`，再选档执行，一行文档也走 Simple。要求独立审查的改动至少走 Standard。普通问答和简单只读定位直接处理。优先读取 `../docs/paseo-workflow/skill/paseo-workflow/SKILL.md`（相对本仓库根目录）。托管 worktree 可从原 Phinix checkout 读取，路径不可用时再加载已安装的同名 Skill。读取后在开工前简短报一次档位。若未加载或无法运行，先说明，再判断能否按原约束继续。用户可指定档位，仅问推荐时只给建议，恢复时沿用原记录。照常遵循本仓库约束。
