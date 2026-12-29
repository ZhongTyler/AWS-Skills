# Skills

ZhongTyler 的原创内容采用 [MIT + NO CLAUDE（MITNC-1.0）](LICENSE)。第 2 条排除 Anthropic 等指定主体。独立用户为自身目的使用时可自行选择工具。第三方内容保留各自许可，旧版本按随附许可使用。

[2.5.0 · 选装、升级与恢复](upgrades/2.5.0.md) · [本次方法与来源](docs/2.5.0-review.md) · [中文目录](docs/skills.zh-CN.md)

49 项方法可分别选择。先看要交付什么，再取用其中一项。

- 要让人亲手改一个条件，找出结果从哪里开始不同，用[动态讲解](library/dynamic-explainer/SKILL.md)。可先打开[离线水箱图](library/dynamic-explainer/assets/parameter-figure.html)，试试整夜恰好够用要多少水。
- 要设计第一局、改善操控或判断一段玩法为什么没意思，用[游戏体验设计](library/game-experience-design/SKILL.md)。按问题选读一个主题，从能玩的片段开始。
- 判断下一笔投入用[游戏立项判断](library/game-project-assessment/SKILL.md)，解释高差与遮挡用[关卡空间图](library/level-spatial-diagrams/SKILL.md)。

[English](README.en.md)

2.3.0 新增持续文档组织、游戏开发作品介绍、游戏流程与资源图三项可独立选装的方法。先按任务选择入口；方法配合关系是文档路由，自动选择率与长期效果尚未实测。详见[2.3.0审阅](docs/2.3.0-review.md)。

## 独立使用与相关模块

本仓是 Skills 的独立发布内容。按下方业务入口开始，实际环境要求见模块文档与 [module.json](module.json)。AWS 与 meta 可以按需要提供跨模块协作和宿主治理，当前用户授权与已有宿主规则保持权威。

模块相关能力、数据交接和安装审阅见 [协作说明](docs/module-cooperation.md)。只读取本次任务需要的入口，用户项目、账号、资料和工具运行环境按各业务文档放在包外。

```text
python .module/module_manager.py verify
python .module/module_manager.py related
python .module/module_manager.py audit --target <workspace> --modules <related-id>
python .module/module_manager.py fetch --target <workspace> --modules <related-id> --apply
```

先审阅已有同类模块、输入输出和数据归属，再按实际需要执行获取。已有同版本模块通过身份与库存核对后复用，具体业务接线沿协作说明决定。

<!-- module-panorama:start -->
```mermaid
flowchart LR
    game_analysis_decision["GameAnalysisDecision"]
    game_presentation["GamePresentation"]
    game_project["GameProject"]
    knowledge["Knowledge"]
    meta["Meta"]
    research["Research"]
    skills["Skills"]
    tools["Tools"]
    travel["Travel"]
    skills -.-> game_analysis_decision
    skills -.-> game_presentation
    skills -.-> game_project
    skills -.-> knowledge
    skills -.-> meta
    skills -.-> research
    skills -.-> tools
    skills -.-> travel
```

虚线表示可选协作。具体用途与接口见 module.json 和协作说明。 / Dashed edges indicate optional cooperation. See module.json and the cooperation guide.
<!-- module-panorama:end -->

这是一份可选择安装的方法库。安装本包只把库放进 modules/skills，不会自动启用其中全部 Skill。包含开发方法、研究与决策、中文润色、工作流及游戏支持共 49 项。按实际任务选择，普通任务无需为了展示流程调用 Skill。

Python 3.10+，无第三方依赖。先列出目录，再选择安装到用户工作区（默认 Codex 的 .agents/skills）：

```text
python scripts/skills.py list
python scripts/skills.py install --target <workspace> --names systematic-debugging property-based-testing
python scripts/skills.py install --target <workspace> --names systematic-debugging property-based-testing --apply
python scripts/skills.py status --target <workspace>
```

CodeBuddy 使用同样命令附加 --platform codebuddy，安装到 .codebuddy/skills。两个平台的状态和事务分别保存。WorkBuddy 可手工导入所需 library/<name> 完整目录，本包不猜测其本机安装路径或自动上传。文件所有权不明确、同名内容不同、用户修改与上游同时变化时报告冲突；不会强制覆盖。若 meta 已提供完全相同 Skill，首次安装会按相同字节登记；内容不同则保留并报告差异。

```text
python scripts/skills.py upgrade --target <workspace>
python scripts/skills.py upgrade --target <workspace> --apply
python scripts/skills.py rollback --target <workspace> --transaction <transaction-id>
python scripts/skills.py rollback --target <workspace> --transaction <transaction-id> --apply
```

只升级已选 Skill，未安装的不会顺带启用。整个方法包升级与用户已安装 Skill 升级分两步；不会从发布仓绕过用户本地冲突检查。状态位于 .agent-skills/<platform>，与工作区安装状态分开。预览不写入，应用有备份，回退拒绝覆盖后续修改。

游戏支持 Skill 可复用 GameAnalysisDecision、Knowledge、GamePresentation、Research，也可使用宿主已有能力或独立完成基础任务；缺少工具时明确限制。`game-decision-support` 在问题确实需要发行产物证据时可转 `rea-investigate`，覆盖参考机制、开发工具与源码/发行版差异；完整源码优先直接读。REA由可选Research包单独提供安装说明，不是本方法库的必装依赖，包/Skill升级不安装runtime、不连接MCP、不运行目标。引擎、图像生成器和测试库属于实际任务工具，不由安装器自动下载。workflow-closure 优先遵守宿主合同，没有专用合同也不会虚构固定仪式。

许可按每个 Skill 的原来源保留：Humanizer-zh、systematic-debugging、godot-gdscript-patterns 为其声明的 MIT；property-based-testing 为 CC BY-SA 4.0，含来源与变更说明。其他内容按各自原授权保留，不对整个集合施加覆盖原许可的新限制。入口校验与可安装性不代表方法长期效果已经验证。

`feedback-loop`在观察、调节、复现或比较成为当前瓶颈时使用，涵盖数值、AI、输入、生成、性能和表现。随Skill交付可独立读取的反馈参考；宿主已有同等方法时复用其入口，不要求meta或整套框架。普通修改与现有工具足够时不预建平台，长期触发率/净节时尚无保证。

`interaction-design`只拥有界面状态与操作反馈的共用方法，网页视觉方向仍归frontend-design，游戏资产与引擎交付仍归GamePresentation。可独立选装；[现有frontend的可选接线](integrations/frontend-design.md)不自动改写外部Skill。游戏流程也可按需引用同一入口，不复制方法或互相加载整套流程。

中文字体新增/替换、缺字或嵌入交付时，可单独读取game-presentation所附的[字体选型参考](library/game-presentation/references/font-selection.md)：猫啃发现→作者具体版本与原许可→真实显示与包检查。没有字体二进制、下载服务或新增Skill；[frontend的可选薄入口](integrations/frontend-design.md)仍由用户审阅后手工合并，不改第三方原文。

`dual-layer-explainer`按机制理解缺口触发：算法、协议、检索、推断/信息缺失、资源与交接过程均可按需解释；可操作模型应让操作、画面与读数共用计算，区分合成输入、示教特征、规则与真实模型，并给出条件、反例和恢复。可按问题选择Tools包中的Anatomy交互解释。Tools与客户端Skill各自可选；工具不在本包复制，未配置时继续文字/简图。先准备包外Tools home并显式恢复，再按需制作；学习收益与视频制片另行判断。

`citation-management` 提供学术标识符解析、元数据核对、BibTeX 格式化与去重。8 个脚本、引用、模板与 MIT 许可完整交付；安装器本身仍只需 Python 标准库。离线格式化无需第三方库；联网解析/检索脚本按需需要 requests，Google Scholar 另可选 scholarly，安装本包不会安装这些依赖或保证服务可用。只核对元数据不证明论文支持某项论断，实质结论仍需阅读相关原文。来源快照及本地适配见该 Skill 的 references/UPSTREAM.json；不声称上游最新版或引用质量已获评测。

界面布局与信息主次仍有实质取舍时，可沿 meta 的共用界面比较方法使用代表内容、适量方案和真实接入；未装 meta 可由[可选 frontend 接线](integrations/frontend-design.md)读取固定版本方法。[已有 prototype 的宿主接线](integrations/prototype.md)与第三方原 Skill 分开维护，不随包安装或自动改写。明确设计与局部修复直接执行，不要求每次比较三稿。

`workflow-redesign`补充产品复用的保留/改造/新增范围及多阶段材料状态，`reference-deconstruction`把案例事实、候选方法与未来任务入口连接起来。GamePresentation 可按 UI 缺口引用同一方法。工程可达与升级验证不等于长期效果已测得。

`design-critique`在有稿待评审时使用，`design-handoff`在设计准备进入实现且规格仍有缺口时使用；小修不必额外生成整套文档。两项均保留固定上游原件、Apache-2.0许可、完整连接器参考和薄适配，可脱离meta、Tools和其他Skill使用。截图无法证明隐藏状态或精确尺寸；连接器与外发权限按宿主决定，安装不会连接服务或自动修改设计。私人试验、预览和运行收据不随库分发，当前材料不证明跨项目质量或长期省工。

`interaction-design`增加按任务选择的八类交互配方，以及实际校验、焦点返回、错误字段定位和取消恢复的检查。按当前问题只读命中主题，不强制整套流程；不依赖作者的私人专项参考或额外工具。

`source-fidelity`可独立用于原材料转写或来源保真复核，保留原作者归属、数字条件、必要反例和案例链；它不证明外部事实真实，也不附带作者知识库的审核流水线。盲评新增按需重复与稳定性细则，工作流方法补齐跨入口覆盖、反例与剩余范围说明；不自动运行评测、调用模型或启动其他Agent。

当前方法中包含`human-research-expression`与`anti-defensive-writing`。前者整理已有研究的人读表达，附完整渲染与核验脚本；HTML只用Python标准库，PDF按需配置ReportLab、Pillow与合法字体，不自动安装。推荐配合humanizer-zh、source-fidelity、evidence-audit；不可用时执行正文检查并如实注明。后者保留固定版本MIT原文、许可与宿主适配，普通润色无需额外调用。研究审查和Agent分工方法补齐查漏、返修复核与有界分工判据。所有方法可单独选择，安装不启动服务、模型或其他Agent。

1.28.0补齐四项开发方法、已有评测分析与Finesse UI三专项入口，共39项。按问题选择，不强制串跑或自动派生Agent；Finesse只含已锁定的三专项，完整上游其他部分不算已安装。六项均无需其他业务包；原件、许可和来源随方法保留。

历史更新曾新增五项方法；新增游戏工具是否可调用，以接收方实际安装能力为准，不以Tools或GamePresentation包存在推断。

历史更新增加了任务小工具、研究搜集、游戏取证和独立机会探索方法；成本检查与研究表达资源同步更新。宿主的可用工具和通信授权由接收方提供。

## 2.1.0 library update

Existing editing, interaction, evidence, research, runtime and workflow methods are updated. Select `game-change-audit` for scoped game reviews or `plain-language-zh` for reader-oriented editing. Install named skills using the existing selector. Package upgrades and installed client-skill upgrades are separate transactions.

## 2.2.0 候选更新

2.2.0 新增game-description-writing；更新交互资源反馈、生产状态验证、原画分层、解释媒体可选路由、候选服务边界和独立收尾。当时共 42 项。作品集与流程图已于 2.3.0 加入。见[本版审阅](docs/2.2.0-review.md)。

~~~mermaid
flowchart LR
  goal[Task and host authority] --> gap[Current capability gap]
  gap --> method[Selected Skill and references]
  method --> tool[Configured tool or direct work]
  tool --> review[Host validation and adoption]
  review --> feedback[Evidence to actual owner]
~~~

图表示文档路由与职责，不代表已测得自动选路准确率。缺工具时沿宿主方法；安装验证不证明方法效果、艺术采用或长期节时。

## 中文名称、简介与来源

49 项方法的[中文目录](docs/skills.zh-CN.md)与各目录中的README.zh-CN.md来自同一份[中文映射](locales/zh-CN.json)。英文ID用于调用，外部方法附原仓库与来源记录。skills.json的人读字段由scripts/render_zh_catalog.py生成；上游正文、代码和既有许可保持原样。
