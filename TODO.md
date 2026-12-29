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
