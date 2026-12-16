# 自习搭子 · Trae 全国大学生创造力大赛备赛包

这是一套**给 Trae 用的启动上下文**，不是已经写好的应用本体。用法是：把整个文件夹作为 Trae 项目打开，粘贴提示词，让 Trae 读取 Skill、Agent 手册和知识库，在 `app/` 下一次性生成「自习搭子」纯前端应用。

> 项目定位：帮想安静自习的大学生找到同频的自习搭子，约定、打卡、专注、看数据。只做“陪伴学习”，不做座位预约、资料分享、真实用户匹配或聊天。

## 1. 三步启动

1. 把 `自习搭子-Trae备赛包` 文件夹放到你有写权限的位置（已放在桌面），用 **Trae CN → 打开文件夹** 打开它；建议把工作区设为可信目录。
2. 在 Agent 窗口中确认：
   - 项目技能 `zixi-dazi` 已出现（没有也不影响，提示词会让它直接读 `SKILL.md`）；
   - 如需自动加载根目录 `AGENTS.md`，在 **设置 → 规则（或“规则与记忆”）** 的导入设置中开启“将 AGENTS.md 包含在上下文中”；`.trae/rules/project_rules.md` 作为始终生效规则兜底。
3. 把 **[prompts/01-一键启动.md](prompts/01-一键启动.md)** 中的代码块整段发给 Trae。等待它读取知识库、生成 `app/` 并自测。

**不要只发一句“帮我做自习搭子”**。关键上下文在 `.trae/`、`Agent.md` 和 `knowledge/` 中，直接粘贴知识库全文会浪费上下文，正确方式是让 Trae 自己读文件。

生成完成后应得到：

```text
app/
├── index.html
├── styles.css
├── app.js
└── README.md
```

直接双击 `app/index.html` 即可使用。推荐使用最新版 Edge 或 Chrome；无需安装依赖、无需登录、无需联网。

## 2. 文件结构

```text
自习搭子-Trae备赛包/
├── README.md                  ← 本文件
├── THIRD_PARTY_NOTICES.md     ← 外部 skills 的 MIT 许可与来源声明
├── AGENTS.md                  ← Trae 自动项目规则（较短，需开启导入开关）
├── Agent.md                   ← 给 Agent 的详细工作手册
├── skill.md                   ← SKILL.md 的桌面可读副本（便于查看/导入）
├── .trae/
│   ├── rules/project_rules.md ← 始终生效的项目规则
│   └── skills/zixi-dazi/SKILL.md ← Trae 项目技能本体
├── knowledge/
│   ├── 00-索引.md
│   ├── 01-产品需求与边界.md
│   ├── 02-数据与本地存储.md
│   ├── 03-页面与交互规格.md
│   ├── 04-视觉与文案规范.md
│   ├── 05-工程实现约束.md
│   ├── 06-验收清单与测试.md
│   ├── 07-路演稿与答辩.md
│   ├── 08-外部Skills吸收与使用.md ← 14 个外部 skill 的来源、触发方式与已吸收方法
│   ├── 09-术语表.md
│   └── data/buddy-pool.json   ← 10 位虚拟搭子的权威数据（运行时需内联）
├── prompts/
│   ├── 01-一键启动.md          ← 推荐，主提示词
│   ├── 02-分阶段补全.md        ← 输出被截断时使用
│   ├── 03-验收与修复.md        ← 提交前验收
│   └── 04-收尾与交付材料.md    ← 生成 submission/ 路演材料（可选）
├── submission/                ← 由 04 提示词生成（当前不存在）
└── app/                       ← 由 Trae 生成（当前不存在）
```

### Agent.md 与 AGENTS.md 为什么要都有？

- Trae 自动读取的项目上下文文件叫 **`AGENTS.md`**。本包按常见做法提供它，并在设置中打开对应导入开关后生效。
- 你特别要求的 **`Agent.md`** 作为详细工作手册存在；主提示词明确要求 Agent 先读它，因此不依赖自动发现。
- 两者不冲突：`AGENTS.md` 是较短的硬规则，`Agent.md` 是流程与角色手册；`.trae/rules/project_rules.md` 再由 Trae 作为项目规则加载，三层兜底。
- Trae 的项目技能目录是 `.trae/skills/{skill_name}/SKILL.md`，全局目录是 `%userprofile%/.trae-cn/skills/`。本项目按**项目技能**配置；根目录的 `skill.md` 是便于查看/导入的副本，以 `.trae/skills/zixi-dazi/SKILL.md` 为准。由于技能会读取项目里的 `knowledge/` 与 `Agent.md`，请在本备赛包项目中使用；单独导入到别的项目时，这些路径会失效。

## 3. 推荐使用顺序

| 顺序 | 做什么 | 文件 |
| --- | --- | --- |
| 1 | 一键生成全部应用 | [prompts/01-一键启动.md](prompts/01-一键启动.md) |
| 2 | 若输出被截断或只完成部分 | [prompts/02-分阶段补全.md](prompts/02-分阶段补全.md) |
| 3 | 提交前逐项验收、修 bug | [prompts/03-验收与修复.md](prompts/03-验收与修复.md) |
| 4 | 生成项目简介、三分钟稿、答辩稿 | [prompts/04-收尾与交付材料.md](prompts/04-收尾与交付材料.md) |

建议在同一个 Trae 会话里按 1 → 3 → 4 发送，以保留上下文；只有在 1 中断时才退回 2。验收和收尾阶段都要明确要求 Trae **实际验证**，不要只说“看起来可以”。

## 4. 关键设计决策（先知道，避免评审时被问住）

- **搭子不是真人**：10 位全部是本地预置虚构人设，界面带“AI 虚拟搭子/本地预置人设”标识；不接真实定位、不做真实匹配、不聊天。
- **对方状态是本地模拟**：因为你没有后端，这版用“你 + 搭子”的双人状态条呈现陪伴感，并如实标注本地模拟；不伪造对方真实打卡。
- **约定时间外也能打卡**：为支持提前开始/补记，也为了让评审任意时刻都能演示闭环，打卡不被当前时间硬锁；界面会如实标注“提前/补记”。只有“今天完成”才产生完成数据。
- **验证计时器不用等 25 分钟**：正常入口严格为 25:00 专注 + 05:00 休息；打开 `app/index.html?demo=1` 时等比缩短为 25 秒 / 5 秒，并显示“演示模式”徽标。**不要把这个参数说成正式时长**。计时器固定在“我的数据”页（数字卡下方、目标统计上方），不单独建页。
- **只做五个核心功能**：匹配、创建约定、监督打卡、番茄钟、数据与连续天数；登录、聊天、排行榜、信用分、座位、资料、付费等功能全部不做。
- **不提供编辑/删除约定**：需要重复演示时，用无痕窗口，或在 DevTools 删除 `studyBuddy:v1` 后刷新；刷新会重新生成 10 位搭子卡池。
- **统计口径**：完成天数按 `finish` 打卡记录的不同本地自然日去重；同一天完成多场时另显示完成场次。连续天数按 `finish` 记录向前连续计算。

## 5. 常见问题

**技能没有出现在列表里？**
确认你打开的是项目根目录，目录已设为可信；确认 `.trae/skills/zixi-dazi/SKILL.md` 存在。仍不出现就直接在提示词里指定读取该文件。参见 [Trae 技能文档](https://docs.trae.cn/ide_skills)。

**规则没生效？**
在 **设置 → 规则（或“规则与记忆”）** 中打开 AGENTS.md 的上下文导入开关；`.trae/rules/` 目录下的规则会被项目加载。参见 [Trae 规则文档](https://docs.trae.cn/ide_rules)。本包主提示词明确要求先读 `Agent.md` 和 `knowledge/`，因此即使自动开关未开，也不影响执行。

**Trae 只给了计划没有写文件？**
直接发送：`不要只给方案。请现在直接创建文件，先完成 app/index.html、app/styles.css、app/app.js，再按知识库继续。` 或改用 `02-分阶段补全.md`。

**生成后无法操作或刷新丢数据？**
发送 `03-验收与修复.md`，并特别点名“实际验证 file:// 打开、刷新持久化、正常 25:00 与 ?demo=1、控制台无错误、无外部请求、360px 宽度”。

**能否离线/直接双击运行？**
最终要求就是能。生成后请断网再打开一次；若发现外部字体、CDN、module 脚本或 fetch 请求，直接让 Trae 移除，因为这是硬约束。

**清空本地数据**

```js
// 浏览器 DevTools Console
localStorage.removeItem("studyBuddy:v1");
location.reload();
```

**本地存储键**：`studyBuddy:v1`。根对象核心字段：`revelation`、`selfCourses`、`punchRecords`、`stats`；另有 `focusByDate`、`ui` 支撑图表和选中状态。

## 6. 提交前最后 60 秒

- [ ] 断网后双击 `app/index.html`，能完成“匹配 → 创建 → 开始 → 休息 → 完成 → 数据”。
- [ ] 刷新页面，匹配结果、约定、打卡记录、统计都还在。
- [ ] 正常入口计时器显示 `25:00`；`?demo=1` 显示演示徽标且专注轮结束 +1。
- [ ] 360px 宽无横向滚动；桌面端导航不是手机底栏拉宽。
- [ ] 控制台无报错、网络面板无外部请求、无 `alert`。
- [ ] 界面没有出现真实学校名、真实用户暗示、付费/广告/排行榜/信用分/聊天/登录。
- [ ] `app/README.md` 写清打开方式、数据键、清空方式、?demo=1 的限制和真实验收结果。

更完整的比赛讲法见 [knowledge/07-路演稿与答辩.md](knowledge/07-路演稿与答辩.md)。

## 7. 外部 Skills 下载与吸收（v1.1）

图片中提到的 14 个 skill 已原样下载到桌面同级目录 **[AI-Skills-参考](C:/Users/Lenovo/Desktop/AI-Skills-参考)**（它不在本备赛包 zip 内）；逐个 skill 的原始说明见 **[AI-Skills-参考/README.md](C:/Users/Lenovo/Desktop/AI-Skills-参考/README.md)**：

- `selected/cursor-pstack/`：来自 `cursor/plugins` 的 `pstack` 插件，7 个：`in-your-own-words`、`reframe`、`create-verification-skill`、`bro`、`sharpen`、`correct`、`no-prose`。
- `selected/mattpocock-skills/`：来自 `mattpocock/skills`，7 个：`grilling`、`to-spec`、`to-tickets`、`improve-codebase-architecture`、`tdd`、`handoff`、`retro`。
- `sources/` 保留了两个仓库的完整克隆（含依赖、README、LICENSE 与 git 历史）。

已将适合本项目的部分吸收进以下位置：

- `.trae/skills/zixi-dazi/SKILL.md`（以及根目录 `skill.md`）：新增“工作质量协议”——先复述、静默自审、冻结最小规格、垂直切片、先定证据、把规则变成约束、交接与复盘、术语统一。
- `Agent.md`：执行流程加入规格冻结、切片验证、证据与复盘要求。
- `prompts/01-一键启动.md`、`02-分阶段补全.md`、`03-验收与修复.md`：加入证据标准、真实路径验证、重复问题的根因修复、交接/复盘。
- `knowledge/06-验收清单与测试.md`：新增“验证证据标准”。
- [knowledge/08-外部Skills吸收与使用.md](knowledge/08-外部Skills吸收与使用.md)：逐个 skill 的用途、触发方式、依赖、吸收内容和推荐使用时机。
- [knowledge/09-术语表.md](knowledge/09-术语表.md)：统一 UI/代码/数据/答辩术语。

**触发方式摘要**：14 个都可以用 `/skill-name` 手动触发；按原版 frontmatter，只有 `grilling` 和 `tdd` 允许模型自动调用，其余 12 个为手动调用专用（`disable-model-invocation: true`）。本项目**没有安装**这些外部 skill，默认启用的仍是 `zixi-dazi`；它们已被蒸馏进本包的工作方法。要单独启用某个 skill，按 `knowledge/08` 第 5 节复制到 `.trae/skills/<skill>/`，不要 14 个一起装。需要额外依赖时，到 `AI-Skills-参考/sources/` 的完整仓库里取。

---

参考文档：[Trae 技能（Skill）](https://docs.trae.cn/ide_skills)、[Trae 规则（Rule）](https://docs.trae.cn/ide_rules)。本备赛包按项目技能 `.trae/skills/`、项目规则 `.trae/rules/` 与 `AGENTS.md` 的项目级方式配置。
