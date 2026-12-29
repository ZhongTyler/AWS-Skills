# Skills

Original work by ZhongTyler is licensed under [MIT + NO CLAUDE (MITNC-1.0)](LICENSE). Section 2 excludes Anthropic and other defined parties. Independent users may choose their tools for their own non-Anthropic purposes. Third-party material and earlier versions retain their respective terms.

[2.5.0 · Select, upgrade and recover](upgrades/2.5.0.md) · [Changes and sources](docs/2.5.0-review.md)

Choose from 49 independent methods. The method texts and worked examples are in Chinese.

- Use [dynamic-explainer](library/dynamic-explainer/SKILL.md) when changing a condition will help a reader see why the outcome changes. Try the [offline water tank](library/dynamic-explainer/assets/parameter-figure.html) without installing anything.
- Use [game-experience-design](library/game-experience-design/SKILL.md) to prototype a first session, test a design choice or investigate player frustration. Pick one of 15 topics and try a playable slice.
- Use [game-project-assessment](library/game-project-assessment/SKILL.md) for investment decisions and [level-spatial-diagrams](library/level-spatial-diagrams/SKILL.md) for geometry and occlusion.

2.3.0 adds document-organization, game-development-portfolio and game-flow-diagrams. Each works independently with user-provided documents or game evidence. Optional editing and diagram methods do not require a private workspace, Tools or online service. See the [review](docs/2.3.0-review.md).

[简体中文](README.md)

Select individual agent methods without enabling the whole library.

This repository is the independent publication authority for Skills. Start with the [domain guide](README.md) and the [module contract](module.json). Follow the listed runtime prerequisites. User projects, facts, accounts and runtime stay in user-owned locations. AWS and meta are optional collaboration and governance integrations.

```text
python .module/module_manager.py verify
python .module/module_manager.py related
python .module/module_manager.py audit --target <workspace> --modules <related-id>
python .module/module_manager.py fetch --target <workspace> --modules <related-id> --apply
```

Review existing workflows, ownership and interfaces before retrieval. The manager reuses a matching verified module and preserves existing directories and edits. Fetching a peer does not run its services or complete a business integration. See [cooperation](docs/module-cooperation.md) for handoff and recovery.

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

The [AWS overview](https://github.com/ZhongTyler/AgentWorkSpace) presents the full module network. This module retains original third-party notices and the reviewed 1.30.0 source record. Independent module versioning starts at 2.0.0.

## 2.1.0 library update

Existing editing, interaction, evidence, research, runtime and workflow methods are updated. Select `game-change-audit` for scoped game reviews or `plain-language-zh` for reader-oriented editing. Install named skills using the existing selector. Package upgrades and installed client-skill upgrades are separate transactions.

## 2.2.0 candidate changes

2.2.0 added game-description-writing; updates UI feedback, production-state checks, layered artwork, optional explanatory media, candidate-service boundaries and standalone closure. There were 42 methods at that release. Portfolio and flow diagrams joined in 2.3.0. See the [review](docs/2.2.0-review.md).

~~~mermaid
flowchart LR
  goal[Task and host authority] --> gap[Current capability gap]
  gap --> method[Selected Skill and references]
  method --> tool[Configured tool or direct work]
  tool --> review[Host validation and adoption]
  review --> feedback[Evidence to actual owner]
~~~

This is documented routing, not measured automatic selection. Tools remain optional. Installation checks establish packaging and recovery, not method effectiveness or long-term savings.

## Chinese reader catalog

See the [Chinese catalog](docs/skills.zh-CN.md) and per-skill README.zh-CN.md entries, generated from [one locale source](locales/zh-CN.json). Existing invocation IDs and upstream originals are preserved. External origins follow preserved provenance records. Run python scripts/render_zh_catalog.py to check generated reader fields.
