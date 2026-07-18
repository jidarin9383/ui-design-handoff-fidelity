# UI Design Handoff Fidelity

[English](README.md)

一个将视觉参考转化为可落地 UI 交付物的 Codex Skill。它避免团队把一张截图误当成完整设计交付，从源头减少工程阶段缺失资源、样式猜测和返工的问题。

这个工作流要求：冻结视觉基准、提供独立素材和设计 Token、先完成固定数据的静态高保真实现，再截图验收，最后才接入真实数据或重构组件。

## 安装

将仓库克隆后复制到 Codex Skills 目录：

```sh
git clone https://github.com/jidarin9383/ui-design-handoff-fidelity.git
cp -R ui-design-handoff-fidelity ~/.codex/skills/
```

之后，在涉及设计参考、Figma、Open Design、Stitch、像素级还原、素材、Token 或设计交接的任务中，Codex 可调用 `ui-design-handoff-fidelity`。

## 它约束什么

1. 先确认 PRD、技术约束、信息架构和目标数据状态。
2. 冻结一个视觉源作为唯一视觉事实来源。
3. 要求完整交付包：预览图、独立素材、Token、素材清单和可编辑的静态源码。
4. 在连接 Store、API、认证或其他业务逻辑前，先用固定数据完成静态高保真实现。
5. 按固定顺序进行截图 QA。
6. 静态版本验收通过后才接入真实数据；组件化与重构放在最后。

## 关键原则

`preview.png` 仅用于视觉验收，不能作为工程素材来源。工程团队应拿到独立命名的素材、明确的设计 Token、可编辑源码以及各状态的验收标准。

## 适用场景

- 根据 Figma、Open Design、Stitch 或截图实现界面
- 1:1 还原、像素级一致性、真机截图 QA
- 需要设计素材、Token、交付包或设计系统约束的 UI 工作
- 将视觉设计交接给 Web、React Native、Flutter、SwiftUI、ArkUI 等工程实现

## 仓库结构

```text
SKILL.md                    Skill 主流程与硬性门槛
references/checklists.md    设计交接、工程接入与截图 QA 详细清单
agents/openai.yaml          Codex 展示元数据
```

## 使用示例

```text
Use ui-design-handoff-fidelity to implement this Figma screen. Treat the Figma file as the visual source of truth, request the original assets and tokens, build the static screen first, and run screenshot QA before wiring real data.
```

## 许可证

[MIT](LICENSE)
