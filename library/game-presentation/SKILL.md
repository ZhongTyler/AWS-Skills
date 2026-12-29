---
name: game-presentation
description: 按用途推进游戏美术、UI、动画和音效资源准备、真实引擎接入与可恢复验证；适用于表现升级，不用于纯玩法数值修改。
---

# 游戏表现

GLB 等长却错拍、只想换一件物体的颜色，或怀疑别的部件也跟着变，先看[动作时间与材质](references/asset-handoff-patterns.md#glb动画与材料)。画面被挡、物件排序和局部返修看[同场景对照](references/asset-handoff-patterns.md#同场景对照)。制作过程讲解时，若已选装 `dynamic-explainer`，可取其中的代表镜头与成片复核。单张图能说清时直接交图。

先读宿主的目标、资源规格与当前实际效果。若已安装 game-presentation 包，从其 README/workflow.md 加载本轮阶段；也可使用宿主已有等价流程，不假定固定目录或另一个包存在。

用户选择本地生图时，按需读game-presentation包的local-image-workflow.md和Tools包的integrations/local-image/README.md。FLUX通用、Anima离线动漫、Z-Image中文概念一次选一条；通过Tools有限JSON入口生成或只加工已有PNG，按缺口调用抠图、明确遮罩合成或放大。先少量代表图，在真实尺寸和深浅底审查源图/加工版；adapter只生成未采用审图工作台，制作人确认后才走原交付。缺工具不隐式切云端。

先核对宿主当前配置、实际可用版本、运行资源和工具许可，按资源所有权安排任务。历史试验不等于当前安装或质量资格；被清理的权重不可当作可用。恢复同批任务核对输入／输出身份，漂移或归属不明时保留现场。已有素材足够时不自动启动生成。

缺少工作流包时仍可完成本轮表现任务：固定用途、目标尺寸和可感知信息；先制作或选择少量样张，在真实尺寸与同一场景对照；核对来源与分发权后，复制采用资源及必要许可到用户项目，使用其实际引擎接入与验证方式。只有生成、引擎或交付工具本身不可用时，明确止于相应准备结果，不伪造图片、显示或构建。

位图、角色小尺寸、地图棋子与头像分别验证，不能以立绘缩小替代用途通过。UI 图片负责装饰，动态文字、数值和交互由实际控件拥有。对比真实运行与样张的组成、层级和信息可读性，不只查文件存在或可点击。

源、加工版、采用版与运行副本分开。更新前预览变更，保留恢复点；用户修改或未知所有权文件不得静默覆盖。回退先撤消费者引用再撤资源，恢复顺序相反。真实包需保留许可、排除私人提示和调试桥，断开来源后仍运行。技术可用、分发权、风格选择和用户效果接受分别报告；不拥有玩法规则或产品决定。GameAnalysisDecision 和 PrototypeAssets 均可选。

界面状态、选择焦点、布局切换、拖拽或交互动效命中当前任务时，按需加载可发现的 `interaction-design`，或读取[固定版本交互方法入口](https://github.com/ZhongTyler/AgentWorkSpace/blob/v1.17.0/packages/skills/library/interaction-design/SKILL.md)；已有宿主等价规范也可复用。保持稳定对象身份、选择和焦点，快速重复/反向输入服从最新状态，验证取消恢复、实际输入替代和减少运动。不因资产制作加载整套网页流程，也不要求安装Skills包。

中文字体新增/替换、缺字、数字可读性或字体嵌入交付时，按需读[字体选型](references/font-selection.md)。猫啃用于发现，作者具体版本与原许可用于核查，再沿宿主资产流程验证；已有字体足够时复用，不批量下载或自动安装。网页可只读取该参考，不必加载完整游戏工作流。

新页面或重要改版中，信息主次、布局或主要操作仍需选择时，沿宿主等价方法，或 meta 的 `collaboration/interface-design.md`（兼容模式为 `modules/meta/collaboration/interface-design.md`），或[固定版本界面比较方法](https://github.com/ZhongTyler/AgentWorkSpace/blob/v1.23.0/meta/workspace/collaboration/interface-design.md)。用代表内容与统一视觉方向比较必要的结构取舍，再接回真实状态和权限；已确定方案或小修直接执行。`frontend-design`、`prototype` 与交互方法只按实际缺口选择，不隐式安装、另加审批或要求加载整套网页工作流。

已有设计稿需要评审可用性、层级或一致性时，按需使用可发现的 `design-critique`；准备实施而当前切片缺布局、组件状态或边界规格时，使用 `design-handoff`。两项可从Skills包分别选装，或沿宿主等价方法完成；未安装时也可读取[固定评审入口](https://github.com/ZhongTyler/AgentWorkSpace/blob/v1.24.0/packages/skills/library/design-critique/SKILL.md)和[固定交付入口](https://github.com/ZhongTyler/AgentWorkSpace/blob/v1.24.0/packages/skills/library/design-handoff/SKILL.md)。结果回到宿主已有规格与任务记录；区分实测、提案和未知，按实际引擎映射输入与控件。既定小修直接执行，评审不自动授权改版，不要求meta、Tools、Figma或其他Skill。

## 本版补充

资源交接、角色/物件或像素动画生产有缺口时，按需读[资产交接配方](references/asset-handoff-patterns.md)或[动画生产](references/sprite-animation-production.md)。先检查宿主已配置工具的实际版本、能力和支持范围；Tools/GamePresentation包存在不等于这些新工具已安装。缺少工具时沿已有制作/逐帧/引擎方式继续，或明确剩余缺口，不伪称完成生成。

## 本版方法接线

界面文案有重复说明、操作含义或提示时机缺口时，按可发现的interaction-design及其interface-copy参考核对信息职责、状态、位置与实际输入。已有稳定术语和布局约定沿宿主维护。

角色身份、姿势、服装、相对比例及成套风格按素材交接配方分别组织参考。图集、贴图接缝或GLB动作、材质与来源有具体缺口时，使用实际可用的工具和引擎，并保留来源、许可与恢复身份。新工具的使用按真实版本和支持范围决定。

动作或姿势影响命中、足底和接触位置时，按可用的game-runtime-patterns核对规则坐标、碰撞及表现锚点。新工具制作有实际需要时再选择task-tooling，结果返回同一宿主消费者。

角色逐帧、多动作比例和原生位移检查见 [角色动画](references/sprite-animation-production.md)。字体来源与固定许可见 [字体选型](references/font-selection.md)。按实际可用的包或宿主流程选择资源路线，工具资格和人工验收由各自合同拥有。


已有原画需要保留笔触并做分层／网格动作时，按需读[生图与保形](references/art-production-and-cutout.md)，先核像素归属、隐藏补全和零动作母版，再审阅实际导出帧。
