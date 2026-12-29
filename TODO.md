# TODO（dev-agent · Atlas · 全栈开发工程师）

> 活跃待办清单。条目按紧急度分节，节内按记录时间排序。处理完毕移入 `TODO-archive.md`。
> 个人隐私类待办写 `TODO.local.md`（不入 git），编号与公开版共用同一套空间。
>
> 本文件于 2026-11-13 建立：Hopper（TestEngineerAgent）当天从团队除名，其未完成待办按用户指令全部交接给本项目（其余 8 条在交接时已核实闭环，见 `~/.pi/agent/docs/agents-registry.md` 的除名记录）。

## 🟡 重要

**T1**（记录：2026-12-29 14:40）`agent-wait-banner` 的 footer 汇总数字与明细不一致：只显示 `Background task(s) running: N` 却没有对应明细行。原因：汇总把「等回信窗口」（`agentCall` / `intercom` 发出去未回、且消息没写「无需回复」）也计进去了，而 `Task:` 明细只来自 `backgroundRun` 的事件标签。**做法**：① 给等回信窗口也输出一行明细（如 `* Waiting for <peer>`）；或 ② 把汇总拆成 `tasks: N · waiting: M`。二选一即可，优先 ②（信息更准确）。

