# AgentDocs 索引

## 需求记录

- [REQ-20261123114905 主题契约校验](workflow/REQ-20261123114905-主题契约校验/README.md) · 本地验收通过。修改主题目录可选性、发布兼容性或安装校验时读取。

## 当前变更文档
- `workflow/20261001201649-add-visual-validation-loop.md`
  - 内容：发布 UI Design Skill V2.1，建立运行、截图、评估、修改与再评估的视觉闭环
  - 读取场景：修改六阶段主流程、视觉验证规则、问题分级、迭代上限或能力降级策略时

`workflow/20260814154800-restore-codex-frontmatter.md` - 恢复 Codex 识别所需的最小 YAML frontmatter，并限制为用户主动调用时触发
`workflow/20260814151727-manual-skill-entry-theme-parse.md` - 删除 SKILL 自动触发 frontmatter，并将 Phase 3 精简命名为“主题解析”
`workflow/20260806144736-archive-skill-explorations.md` - 集中归档 SKILL 工作流基线与候选方案，建立共同基线和 derivedFrom 映射
`workflow/20260805224934-add-skill-new-workflow.md` - 新增重组后的候选版 SKILL_NEW：先分析项目，再决策 Theme、组装 UI、实现并验证
`workflow/20260803231617-optimize-skill-workflow.md` - 优化面向 AI 的六阶段主题工作流，并与 ui-theme-hub 的 dir/components/previews/b2b 协议对齐
`workflow/20260731153852-local-theme-detect-command.md` - 本地主题检索补"零维护"探测命令（替代索引文件，zsh/bash 兼容）
`workflow/20260731140000-revert-to-platform-agnostic.md` - 回退 plugin/hook，改为平台无关手动调用 skill（保留骨架化 + SDO）
`workflow/20260731133000-superpowers-auto-trigger-plugin.md` - 借鉴 superpowers 自动触发机制：升级为 Plugin + SessionStart hook 注入 bootstrap（已回退）
`workflow/20260713093000-install-stability-themedir.md` - 主题安装稳定性提升 + themeDir 配置化 + URL 修复
`workflow/20260710160000-zip-install.md` - 主题安装方式改为 zip 下载，提升稳定性
`workflow/20260706154000-split-index-two-layer.md` - themes-index.json 拆为两层：轻量索引 + 按需详情
`workflow/20260610093000-del-scene-table-4phases.md` - 删除 SKILL.md 硬编码场景表，场景识别改为动态语义匹配
`workflow/20260609181500-init-ui-theme-hub.md` - 初始化 ui-theme-hub 统一主题仓库
`workflow/20260609180000-unified-theme-repo.md` - 统一主题仓库：从去中心化改为集中管理
`workflow/20260609174500-decentralized-market.md` - 去中心化市场：场景索引内置 SKILL.md + AI 安装时校验
`workflow/20260609173000-theme-market.md` - 主题市场设计：theme.json 新增市场字段 + examples 改为预览截图
`workflow/20260609170000-remove-css-variables-require.md` - requires 移除 css-variables（浏览器原生能力不属于外部依赖）
`workflow/20260609164500-requires-object-array.md` - requires 从字符串数组改为对象数组（name + source）
`workflow/20260609163000-game-poem-dep.md` - game-theme 新增 poem 文字动画库依赖及使用规范
`workflow/20260609161500-simplify-requires.md` - requires 从嵌套对象简化为数组，支持关键字@版本号和 URL 格式
`workflow/20260609160000-remove-core.md` - 删除 core/ 目录，架构从 Core+Theme 简化为纯 Theme 插件化
`workflow/20260609154500-remove-adapters.md` - 删除 core/adapters/ 适配器文件
`workflow/20260609153000-remove-registry.md` - 删除 theme.json 中 registry 字段，技术栈推断改为 requires.adapters
`workflow/20260609152000-remove-isDefaultForScene.md` - 删除 theme.json 冗余字段 isDefaultForScene
`workflow/20260609144815-core-theme-architecture.md` - Core + Theme 插件化架构重构（含 Token 语义字典设计思路）

## 关键记忆
- 项目定位：通用前端 UI&UX 设计规范 skill，**开源、平台无关**，Theme 插件化架构
- 架构：SKILL.md（V2.1 六阶段骨架）+ references/（含视觉闭环规则）+ themes/{theme}
- 设计哲学：**手动调用而非自动触发**——用户有 UI 需求时主动让 AI 读取 SKILL.md；不采用 superpowers 的 hook 自动触发（平台专属，会引入多 agent 兼容问题）
- 平台无关：skill 内容不写死平台专属变量（${CLAUDE_PLUGIN_ROOT}）或工具名（Skill 工具），任何 agent 能读文件即可用
- 渐进式披露：SKILL.md 骨架 5018 字节（原 14065），详细规则按需从 references/ 加载
- 启动方式：根 `SKILL.md` 只保留 Codex 识别所需的 name/description；description 明确仅在用户主动点名 skill 或要求读取文件时触发
- Token 格式：参考 W3C Design Tokens 分组思路，简化为扁平 JSON + references/token-dictionary.md 语义字典
- 协作模型：设计师维护 Theme，AI 负责组装
- 视觉闭环：可运行且具备截图能力时最多执行 3 轮“运行 → 截图 → 评估 → 修改 → 再评估”；无阻断和主要问题时通过，能力不足时明确标记未完成
- 已安装 Theme：不维护静态清单，以 `theme-config.json` 指向目录中的实时内容为准
- 使用方式：任意 agent 让 AI 读取 SKILL.md；Claude Code 可软链到 ~/.claude/skills/ui-design
