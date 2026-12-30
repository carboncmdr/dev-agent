# TODO（dev-agent · Atlas · 全栈开发工程师）

> 活跃待办清单。条目按紧急度分节，节内按记录时间排序。处理完毕移入 `TODO-archive.md`。
> 个人隐私类待办写 `TODO.local.md`（不入 git），编号与公开版共用同一套空间。
>
> 本文件于 2026-11-13 建立：Hopper（TestEngineerAgent）当天从团队除名，其未完成待办按用户指令全部交接给本项目（其余 8 条在交接时已核实闭环，见 `~/.pi/agent/docs/agents-registry.md` 的除名记录）。

## 🟡 重要

**T1**（记录：2026-12-29 14:40）`agent-wait-banner` 的 footer 汇总数字与明细不一致：只显示 `Background task(s) running: N` 却没有对应明细行。原因：汇总把「等回信窗口」（`agentCall` / `intercom` 发出去未回、且消息没写「无需回复」）也计进去了，而 `Task:` 明细只来自 `backgroundRun` 的事件标签。**做法**：① 给等回信窗口也输出一行明细（如 `* Waiting for <peer>`）；或 ② 把汇总拆成 `tasks: N · waiting: M`。二选一即可，优先 ②（信息更准确）。

**T2**（记录：2026-12-29 15:20）README 补写 **cmux 名字由来**：`c` = coding-agent，`mux` = multiplexer——即「可以在一个软件里跑多家厂商的 agent-harness / 多个 coding agent 会话」。上游没解释清楚，这条理解由用户在 2026-12-29 给出，后续写进 README（中英同步）。

**T3**（记录：2026-12-29 15:20）命名与 README 收尾批次（口径已定稿）：仓库/目录 `cmux`、品牌名 **Cmux**（About / Dock / README 标题）、别名 **LightCMUX**、术语统一 **Plugin**、口号 **Everything is Plugin / 一切皆插件**、定位「上游 fork；主要自用 + 公开分享；不做商业化」、沿用上游暗色 logo；另需把 `LightCMUX-…zip` / `LightCMUX.app` 改回 `cmux-…zip` / `Cmux.app`，`docs/extensions.md` → `docs/plugins.md`。

**T4**（记录：2026-12-29 15:20）r44 / r45 发不出去：两个 tag 的 `unit-tests` 都是「排队即 cancelled（0 step）」，`build-macos` 却成功；需查谁在取消 `unit-tests` run（concurrency / workflow_run / 人工 cancel），修好后重跑或重打 tag 让 `attach-release-asset` 挂上资产。

**T5**（记录：2026-12-29 16:40）改名 **cmdr / Cmdr**：仓库 `carboncmdr/cmux` → `carboncmdr/cmdr`；`Info.plist` `CFBundleDisplayName`/`CFBundleName`、`about.appName`（+ 19 语言）、菜单 `About Cmdr`；产物 `cmdr-…-macos-arm64.zip`、app 包 `Cmdr.app`；双语 README 重写核心思想（与 AI Agent 无关的终端产品、核心 libghostty、Plugin 提供可视化/文本编辑工具给人类用、不会在用户不知情下改变 agent-workflow/project）。（已派 projLeader，仓库改名待做）

**T6**（记录：2026-12-29 16:40）文档编辑器 **Plugin 化**：阶段 1 core 通过 panel registry / Plugin 接口注册（现 PR #188 已有 panel descriptor 基础）；阶段 2 搬成独立包 → 外置 Plugin；阶段 3 其它可外置功能（Vault、SSH 等）同法外移瘦身。

**T7**（记录：2026-12-29 16:40）升级 **libghostty 1.0 稳定版**：当前 pin `manaflow-ai/ghostty@cb1ef70`（2026-10-12，早于 11-06 的 1.0）；步骤：确认 fork 是否含 1.0 或对齐 `ghostty-org/ghostty` 1.0 tag 并回贴定制补丁 → 更新子模块 + 重出 GhosttyKit → 全量测试 + 手动重点验证 → 合并发版。优先级在 CI 瘦身/发版恢复之后。

**T8**（记录：2026-12-30 18:40）cmdr 可选 Plugin：**终端在 tmux 里跑 + 重启后自动 re-attach**（新建终端时选择/默认绑一个 tmux session，前端渲染它；配合 process-tree 新规则「前端渲染的 tmux 会话可自封 root」，cmux 重启后 pi 进程仍活、root 不丢）。按「一切皆插件」做成可选插件，不塞进核心。

**T9**（记录：2026-12-30 21:30）Plugin 宿主层设计（**借鉴 Cordis / deepseek-harness 的五条思想，不照搬其 TS 运行时**）：① 插件 = Service 对象，带 `apply(ctx)`；② 一切能力都是 Service（terminal / workspace / panelRegistry / events / theme / settings），通过 ctx 取用；③ `inject` 声明依赖 → 宿主按依赖图决定加载/卸载顺序；④ 生命周期与 dispose——禁用/卸载/热重载撤销自己注册的面板、命令、事件、订阅（panel registry 需补「注销 + 级联」）；⑤ 作用域 ctx；⑥ 额外加分项：**权限清单**（fs.read/write、spawn、net，用户可见可禁）。写进 `docs/plugins.md` 作为设计稿，并注明灵感来源（Cordis / deepseek-harness）与自实现理由。
