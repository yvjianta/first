# 08 外部 Skills 吸收与使用

本文件记录从图片中两个仓库下载的 14 个 skill：它们分别做什么、怎么用、是否需要手动触发、哪些部分被吸收进本项目的施工方法，以及哪些没有照搬。原始文件在桌面同级目录 `AI-Skills-参考/`，源码和许可证保持不变。

## 1. 来源

| 图片中的卡片 | 实际 GitHub 仓库 | 下载版本 | 许可 |
| --- | --- | --- | --- |
| `cursor/plugins` / `pstack` | [cursor/plugins](https://github.com/cursor/plugins) 的 `pstack/` 插件 | `ddb8f8d2a0ba1b73f23431b5f03c80a3dfc6a108`（2026-12-15） | MIT（Lauren Tan，2026） |
| `mattpocock/skills` | [mattpocock/skills](https://github.com/mattpocock/skills) | `0cf239c83ccd814b53e8d526dd7bef0e9a49aca3`（2026-12-16） | MIT（Matt Pocock，2026） |

`pstack` 是 `cursor/plugins` 里的插件名，不是独立仓库；两个仓库的完整克隆包括依赖 skill、文档和 git 历史。图片中的指令和本次下载的 14 个 skill 位于 `AI-Skills-参考/selected/`。完整 MIT 许可文本见项目根目录 `THIRD_PARTY_NOTICES.md` 与 `AI-Skills-参考/` 下的 LICENSE 文件。

## 2. 14 个 skill 的作用与触发

**重要**：14 个技能全部可以用 `/skill-name` 手动调用。按原版 frontmatter 的 `disable-model-invocation` 判断，只有 `grilling` 和 `tdd` 允许模型自动调用；其余 12 个为手动调用专用。

| # | Skill | 来源 | 作用 | 触发 | 主要依赖 / 注意 |
| --- | --- | --- | --- | --- | --- |
| 1 | `/in-your-own-words` | pstack | 用自己的话复述用户目标与要解决的问题 | 仅手动 | 只复述，不写代码 |
| 2 | `/reframe` | pstack | 用专业术语、邻近领域类比和盲点清单重新命名/改写问题 | 仅手动 | 需要核对它给出的真实链接 |
| 3 | `/create-verification-skill` | pstack | 生成项目级验证 skill（启动、健康检查、驱动、证据、清理、feature map） | 仅手动 | 原版写入 `.cursor/skills/`；在 Trae 中要改成 `.trae/skills/`；可选依赖 `/maintain-verification-skill` |
| 4 | `/bro` | pstack | 把上一条消息改写成不含行话的人话 | 仅手动 | 只重述，不修改任务 |
| 5 | `/sharpen` | pstack | 把任务做深而不是做大，给出专业做法、原始材料、方法工具、外部验证，并重写提示词 | 仅手动 | 只还你提示词，不执行任务 |
| 6 | `/correct` | pstack | 从重复出现的 Agent 错误中提炼规则，并用架构/类型/lint/测试堵住，文档放最后 | 仅手动 | 需要历史中的真实错误证据；不是“再写一条提醒” |
| 7 | `/no-prose` | pstack | 审计 Agent 文档，把可执行规则转成代码/检查，删除冗余文字 | 仅手动 | 依赖 `poteto-mode` 的 eval playbook 与 `principle-encode-lessons-in-structure` |
| 8 | `/grilling` | mattpocock | 按设计树分轮发问，直到所有关键决定确定；每轮给推荐答案 | 自动 + 手动 | 会等待用户回答；不能用它来满足“一次生成、不要停” |
| 9 | `/to-spec` | mattpocock | 把当前对话综合为问题、方案、用户故事、实现、测试、范围外规格 | 仅手动 | 原版需要先配置 `/setup-matt-pocock-skills` 和 issue tracker |
| 10 | `/to-tickets` | mattpocock | 把规格拆成带阻塞关系的垂直切片工单 | 仅手动 | 原版写入 tracker 或本地 `.scratch/`；同样依赖 setup |
| 11 | `/improve-codebase-architecture` | mattpocock | 扫描代码库中浅模块/难测试处，输出 HTML 报告，再用 grilling 讨论 | 仅手动 | 依赖 `codebase-design`、`domain-modeling`、`grilling`；原版报告使用 CDN Tailwind/Mermaid |
| 12 | `/tdd` | mattpocock | 红-绿-重构，先在公共接缝写失败测试，再实现 | 自动 + 手动 | 可选依赖 `codebase-design`、`code-review`；需要测试接缝和测试工具 |
| 13 | `/handoff` | mattpocock | 把当前会话压缩成给下一个 Agent 的交接文档 | 仅手动 | 原版存到系统临时目录，不写工作区 |
| 14 | `/retro` | mattpocock | 复盘会话，提出对 Agent 环境（导航、检查、规则、工具）的改进 | 仅手动 | 依赖 `writing-for-agents` |

> `grilling` 是 Matt Pocock 仓库中可复用的访谈原语；他还提供用户手动包装 `/grill-me`。图片明确写的是 `/grilling`，本次下载以它为对象。如果你的 Trae 不容易自动触发它，手动输入 `/grilling` 即可（或在完整源码中取 `grill-me`）。

## 3. 本项目真正吸收了哪些做法

| 外部方法 | 在本项目中的落地位置 | 具体做法（不是口号） |
| --- | --- | --- |
| `in-your-own-words` | `SKILL.md` 的“工作质量协议”第 1 条；`Agent.md` 开工前自检 | 开工前在内部用 3 句话复述“用户是谁、问题是什么、交付什么”；不复述给用户当交付，也不因此停下来提问。 |
| `grilling` | `SKILL.md` 第 2 条；`prompts/01-一键启动.md` | 把会等待用户的访谈改成“静默开审”：核心任务、数据归属、空/错/重复状态、刷新恢复、可观察证据、范围外，各问自己一次；答不出来先去查文件，不凭空假设。 |
| `sharpen` | `SKILL.md` 第 3 条 | 追求更深的证据、状态一致性、边界处理与移动端质量，而不是更多功能；不确定交互用最小可行实现和验收检查决定。 |
| `to-spec` / `to-tickets` | `SKILL.md` 第 4 条；`prompts/02-分阶段补全.md` | 先在内部冻结“最小规格 + 验收接缝”，再按“数据层与壳 → 匹配 → 约定 → 打卡 → 计时与统计 → 验收”垂直切片；每一片要能独立操作和持久化验证。 |
| `tdd` | `SKILL.md` 第 5 条；`knowledge/06-验收清单与测试.md` | 对统计、日期、匹配、计时等可判定逻辑，先定关键输入与预期值，再实现并实际驱动；不引入测试依赖，不写自证测试；按真实用户路径验证。 |
| `create-verification-skill` | `knowledge/06-验收清单与测试.md`；`prompts/03-验收与修复.md` | 验收分四层：启动/可打开、驱动、证据、清理；证据必须包含“操作 + 可观察结果 + 存储副作用”；不用内部 setter 或测试专用入口；不用改验收标准来让检查通过；feature map 采用本项目的 4 个视图/5 个功能。 |
| `correct` | `SKILL.md` 第 6 条 | 同类问题反复出现时，优先改数据层/状态机/渲染结构，让错误状态写不出来；其次改成 QA 检查；最后才往文档里加一句。 |
| `no-prose` | `SKILL.md` 第 6 条；`AGENTS.md` / 规则的体量控制 | 能检查的写成验收项或代码约束；根目录规则保持短小，把细节放在按需加载的知识库；不保留与现有 spec 重复的长篇解释。未照搬带 3 组重复实验的完整 ablation 流程。 |
| `handoff` | `SKILL.md` 第 7 条；`prompts/02` 的中断续做提示；末尾交付说明 | 如果中断，留下“已完成/未完成/文件/风险/下一步”的短交接；下一位只读现状，不重做已完成页面。 |
| `retro` | `SKILL.md` 第 7 条；可选在 QA 后写 3 行复盘 | 一次 QA 结束后记录“出现过什么重复问题、加了什么约束、还剩什么未验证”，用来改 Agent 环境，而不是继续扩功能。 |
| `reframe` / `bro` | `SKILL.md` 第 8 条；`knowledge/09-术语表.md` | 用共享术语写 UI、代码和答辩；界面和维护文档说人话。没有照搬它的 8–12 个跨领域术语清单。 |
| `improve-codebase-architecture` | QA 后可选检查；未进入一键生成主流程 | 对已存在的 app 可以检查数据单一所有者、重复计数源、渲染分叉、难测试的边界；没有把它要求的 HTML/CDN 报告和额外 skill 依赖放进本项目。 |

### 3.1 被写进项目技能的工作质量协议

`.trae/skills/zixi-dazi/SKILL.md` 中新增了“工作质量协议（先对齐 → 规格切片 → 证据 → 约束 → 交接）”章节；核心是：

1. **先复述，再开工**：统一对目标/问题的理解，但不以复述代替交付。
2. **静默开审**：把 grilling 的问题清单内化为开工前自检，而不是向用户追问。
3. **做深不做大**：深度来自验证、状态稳定和边界体验，不来自第六个功能。
4. **先规格与垂直切片**：先用最小规格锁定数据、状态机、验收；再逐片实现、逐片验证。
5. **先定证据**：每条验收都写明操作、可观察结果、存储副作用；不做自证式检查。
6. **把规则变成约束**：能由代码、状态机、DOM 语义或验收检查挡住的错误，不多写一句提醒；修复根因优先于补文档。
7. **交接与复盘**：中断留下交接；结束后留下 3 行复盘。
8. **说人话与术语一致**：先按 `09-术语表.md` 固定词，再写 UI、代码和答辩。

## 4. 没有照搬的部分（避免为新方法引入新复杂度）

- 不引入 pstack 的主模式、模型路由、子代理编排和多模型评审；本项目是单页、小体量、零依赖前端。
- 不引入 issue tracker、GitHub labels、PR 检查和 `.scratch/` 工单文件；用本项目的三阶段提示词和信息架构完成垂直切片。
- 不引入正式测试框架或浏览器自动化依赖；通过真实用户路径、DevTools、`?demo=1` 和验收清单取证。若未来想跑严格 TDD，可以基于完整源码安装其工具链，但不要放进 `app/`。
- 不使用 CDN、Mermaid/Tailwind 报告或外部字体来“做架构报告”；`app/` 必须保持零外部资源。
- 不做 `no-prose` 要求的 3 组隔离重复实验（成本过高）；保留它“尽量把规则变成可执行约束”的原则。
- 不把 `/grilling`、`/to-spec` 等停等型命令塞进“一键生成”的自动流程；本项目的静默自检吸收了它们的问题清单。
- 这些 skill **没有**被安装到 `.trae/skills/`（避免自动触发、同名冲突和额外依赖）；当前默认启用的项目技能仍是 `zixi-dazi`。

## 5. 在 Trae 中单独启用原始 skill

1. 打开下载目录，从 `selected/cursor-pstack/<skill>/` 或 `selected/mattpocock-skills/<skill>/` 选中整个文件夹。
2. 复制到 `自习搭子-Trae备赛包/.trae/skills/<skill>/`（项目级）或 `%USERPROFILE%/.trae-cn/skills/<skill>/`（全局级）。
3. 回到 Trae 的“技能与命令”，确认项目/全局技能被识别；工作区必须是可信目录。
4. 手动型输入 `/skill-name` 加任务；自动型直接描述任务或在提示词中点名该技能。
5. 依赖缺失时，从 `AI-Skills-参考/sources/` 的完整仓库中补对应 skill（如 `retro` 需要 `writing-for-agents`，`improve-codebase-architecture` 需要 `codebase-design` 与 `domain-modeling`）。

**适用建议**：本项目的 `zixi-dazi` 已内化对本项目有用的部分，通常不需要再安装原技能；若想对某个环节做更严格的专项流程（如正式 TDD 或架构扫描），再按需单独安装一个，避免 14 个同时上线。

## 6. 针对本项目的推荐使用时机

| 时机 | 建议手动调用 | 目的 |
| --- | --- | --- |
| 需求还很模糊，或想更严格地敲定范围 | `/grilling` 或 `/in-your-own-words`、`/sharpen` | 先把问题和计划问清楚；随后再喂给主提示词。注意这些会停下来等你，不要和“一键生成”放在同一轮。 |
| 想做一次正式的规格/工单化 | `/to-spec` → `/to-tickets` | 适合后续扩展而非本次最小原型；需要先配置 tracker。 |
| 要修一个逻辑 bug，想认真 TDD | `/tdd` | 先写失败测试；本项目若有测试依赖会违反零依赖约束，建议在独立分支/临时工程里用。 |
| 首次生成完成，准备验证 | `/create-verification-skill` 或本包的 `03-验收与修复.md` | 用真实路径和证据验证；优先级最高的是本包 QA。 |
| 多人/多会话协作，或上下文快满 | `/handoff` | 让下一位 Agent 干净接手；本项目已有阶段续做提示，可替代。 |
| 同一类错误反复出现 | `/correct` | 把问题升格为数据约束或检查，而不是再写一条规范。 |
| Agent 文档/规则膨胀 | `/no-prose` | 把能检查的规则挪进检查，删冗余；仅在项目变大后需要。 |
| 一轮工作完成，尤其出现重复失误 | `/retro` | 改进下一次的 Agent 环境，不改产品范围。 |
| 应用变大、结构开始难改 | `/improve-codebase-architecture` | 扫描深化机会；小体量单页不需要常规使用。 |
| 解释/答辩太技术化 | `/bro`，定位阶段 `/reframe` | 把话讲清楚，把问题命名准确。 |

## 7. 文件位置与完整性

- 原始下载：`C:\Users\Lenovo\Desktop\AI-Skills-参考\`
- 14 个精选副本：`C:\Users\Lenovo\Desktop\AI-Skills-参考\selected\`
- 两个完整仓库：`C:\Users\Lenovo\Desktop\AI-Skills-参考\sources\`
- 每个 skill 的 `SKILL.md`、附件、`agents/openai.yaml` 都在副本目录中；MIT 许可证也在对应来源目录中。
- 下载说明和逐个 skill 的使用/触发表：`C:\Users\Lenovo\Desktop\AI-Skills-参考\README.md`
