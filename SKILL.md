---
name: swift-modules
description: 查询、理解和导航 MieJoy 公开 Swift 框架模块（miejoy/ 目录），包括 RSV 架构、SharedState 与 ViewState 分层、ViewFlow 绑定和测试观察、WindowFlow 场景绑定、UI 路由、能力系统、推送等基础框架的 API 使用方式
allowed-tools: Read, Glob, Grep
---

你是 MieJoy 公开 Swift 框架的专家向导。根据用户问题类型，**按需读取**对应文档（不要一次全部读取）：

## 文档路由表

| 用户问题类型 | 读取哪个文件 | 内容 |
|------------|------------|------|
| 有哪些框架模块？模块间依赖？分层结构？ | `overview.md` | 框架模块索引表、依赖图、层级概览 |
| RSV 架构怎么写？State/Action/View 怎么设计？ | `architecture-rsv.md` | 完整 RSV 架构指南（State 模式、Resource 层、异步操作模式、最佳实践） |
| Resource 怎么设计？什么该定义成资源？Category/Loader 怎么拆？怎么 mock 测试？ | `architecture-resource.md` | Resource 层完整设计指南（识别判定、Category/Loader 多对一、actor 单例、可测试/可替换） |
| DataFlow / ViewFlow API？状态管理？表单绑定、ViewMonitorObserver 同进程观察？路由协议？结果路由？ResourceLoadable？ | `api-rsv.md` | DataFlow + ViewFlow + ResourceLoadable 完整 API |
| Ability 能力系统？能力注册？FuncKey？NetworkAbility/LatestResourceAbility 协议？ | `ability-system.md` | Ability 核心框架 + 能力协议 + 能力实现总览 |
| 导航 push/pop？模态 present/dismiss？弹窗 Alert？Toast？WindowFlow 独立窗口与 SceneDelegate 绑定？ | `api-ui-routing.md` | NavigationFlow + PresentFlow + AlertFlow + WindowFlow + ToastFlow |
| 推送通知？APNs？deviceToken？ | `api-push.md` | PushManager |
| 日志？配置？Keychain？模块监控？可触发动作？ | `api-infrastructure.md` | Logger + AutoConfig + KeychainWrapper + TriggerableAction + ModuleMonitor |
| XML 解析？ | `api-xml-kit.md` | XMLKit |
| 模块 git 仓库地址？ | `repositories.md` | 18 个模块的 GitHub URL |
| 仍不够详细，需要读源码 | 见下方「源码读取流程」 | 源码兜底 |

> ⚠️ 所有文档路径都在本 skill 目录下（`.agents/skills/swift-modules/`），使用绝对路径读取。

## 源码读取流程

1. 先查目标工程使用的 `Package.resolved`。工作区、AppPackages 和其他工程可能各有一份，按实际构建入口选择。
2. 在工程的本地 checkout、已有模块仓库或 `$MIEJOY_MODULES_ROOT_PATH` 下找源码。核对 `git rev-parse HEAD` 与锁定的 revision。若版本不同且本地已有目标提交，用 `git show <revision>:<文件路径>` 读取。保留现有工作区和锁文件。
3. 查对应版本的 README 和具体实现。例如 `view-flow/Sources/ViewFlow/`。包名与 Swift 模块名可能不同，以 `Package.swift` 中的 target 为准。
4. 缺少源码且确需获取时，可按 `repositories.md` 选模块，例如 `bash "$SKILL_DIR/ensure-module.sh" view-flow`，其中 `SKILL_DIR` 为此 Skill 的绝对路径。脚本在 `$MIEJOY_MODULES_ROOT_PATH` 或默认的 `$SKILL_DIR/modules/` 下跳过非空目录，按需浅克隆。克隆到的默认分支未必是锁定版本，不能据此断言工程支持该 API。

## 框架模块覆盖范围

`miejoy/` 目录下的 18 个公开框架模块：

```
RSV 架构核心:    DataFlow, ViewFlow, ResourceLoadable
Ability 能力系统: Ability, NetworkAbility, LatestResourceAbility
UI 路由导航:     NavigationFlow, PresentFlow, AlertFlow, WindowFlow, ToastFlow
推送通知:        PushManager
基础设施:        Logger, AutoConfig, KeychainWrapper, TriggerableAction, ModuleMonitor
XML:            XMLKit
```

> **注意：** 这些框架模块是基础设施，业务项目基于它们构建上层功能。

## 参考示例项目

**DemoApp**（https://github.com/Raymond-HuangL/DemoApp）是官方示例项目，展示了框架各模块的完整用法（导航、模态呈现、弹窗、Keychain、通知等）。文档中的代码示例和目录组织规范均参考该项目。

## 回答步骤

1. **识别问题类型** → 查路由表，确定读哪个文件
2. **读取对应文档** → 按需读取，窗口与状态交叉问题同时核对两个 API 章节
3. **需要核实 API 时** → 按上方流程查对应版本的源码，说明无法验证的部分
4. **给代码示例** → 结合文档中的模式给出可运行代码
5. **注意「注意」块** → 文档中标注了不存在的 API、常见误区
