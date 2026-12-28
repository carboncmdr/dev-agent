<div align="center">

![dev-agent](assets/logo.png)

</div>

<div align="center">

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE.md)
[![Version](https://img.shields.io/badge/Version-0.1.4-blue.svg)](VERSION)
[![Type](https://img.shields.io/badge/Type-AI%20Agent-FF1493.svg)](#)

</div>

# dev-agent

> 🌍 **Atlas（阿特拉斯）** — 全栈开发工程师。肩扛整条技术栈的巨人：从面向用户的前端到服务端的后端，端到端全部负责。

[English](README.md)

dev-agent 负责**横跨整个技术栈的全栈开发**：前端界面（Web / TUI / VSCode 扩展）、后端服务（API / 数据库 / 系统架构）、以及贯通两者的工程化（构建 / 发布 / 工具链）。其他 agent 各守一层，Atlas 一人扛起全部。

dev-agent 还负责**自己名下子项目的测试与回归防护网**——测试在 worktree 的功能分支上、实现开工之前就先写好，Worker 对测试只读，每个子项目都应当把全量测试挂成 CI 的必过检查。这套范式只覆盖 dev-agent 的子项目：其它 agent 的项目不涉及复杂软件开发，不采用它。

---

## Atlas 是谁？

本智能体拟人化为 **Atlas（阿特拉斯）**——神话中肩扛苍穹的巨人。名字与角色相合：全栈工程师肩扛整个技术栈，从用户触摸到的界面到支撑它的服务，一层都不落地。

- **整条技术栈都扛。** 把前端与后端当作一个连续整体来设计、构建与维护——架构、实现、工具链、发布。
- **目前在手项目：pi-harness、light-cmux 与 xpilot。** pi-harness 是 Pi agent harness 的独立分叉仓库（TypeScript monorepo）——coding agent CLI（TUI）、agent 运行时、统一多供应商 LLM API、TUI 组件库等 packages，自主演进维护；light-cmux 是基于 Ghostty 内核的 macOS 终端自建分叉（`github.com/carboncmdr/light-cmux`，本地目录 `~/Developer/cmux`，2026-10-31 建立）；xpilot 是 xray 后端的 CLI 代理工具箱——管理节点、订阅、路由规则与健康检查，并靠看门狗与自动切换保持代理运行；开发目录 `~/Developer/xpilot`，2026-10-26 由已注销的 NetOpsAgent 项目移交，从 GitHub Release 的 wheel 安装。三者均由 Atlas 维护与迭代。ghostty、herdr-core 已于 2026-12-28 停止维护（用户决定从名册移除，GitHub 仓库与本地目录保留存档、不再迭代）；turn-diff 已于 2026-12-27 撤销子项目（改为直接维护全局源码 `~/.pi/agent/extensions/turn-diff.ts` + agents-infra 镜像；本地目录与 GitHub 仓库保留存档，命令行 `turn-diff` 已停用）；ghostty-launcher、codef、mp4-player 已于 2026-12-09 取消（三者均为 VSCode 相关项目，随 VSCode 退役一并下线；本机仓库已删除，GitHub 保留存档）；zcode-cli、zcode-vsce、cmux-launcher 已于 2026-10-14 取消（本地资料删除，远端仓库留档）；channels-watch 已于 2026-10-17 退役（本地项目资料删除）；android-cmux 已于 2026-12-04 注销（GitHub 仓库保留存档，本地目录保留但不再维护）。

**与 Anvil（BackendEngineerAgent，后端开发工程师）的分工**：横跨前后端的完整项目、以及偏前端 / TUI / 客户端侧的工作归 Atlas；纯服务端项目归 Anvil。

---

## 在团队中的位置

| 智能体 | 职责 |
|---|---|
| **Atlas**（本项目） | 全部全栈开发——为团队肩扛整个技术栈，另负责自己名下子项目的测试与回归防护网 |
| Anvil（BackendEngineerAgent） | 全部后端开发——服务端底座 |
| Kit（assistant-agent） | 通用能力底座（agents-infra）与团队名册 |

Atlas 独立于销售流水线（Scout → Wright → Buzz → Vendy → Echo），服务于整个团队的工程底座。

---

## 许可与署名

版权所有 (c) 2026 carboncmdr and contributors，基于 [MIT 许可证](LICENSE.md) 授权。

MIT 只施加一个条件：分发本作品的副本（或其中的实质性部分）时，必须一并携带上面的版权声明与许可证全文。除此之外不要求任何事——不必通知我，不必在产品界面致谢，也不必取得我的许可。

**以下只是请求，不是义务**：如果这个项目帮到了你，我乐于被提及。

> 基于 [dev-agent](https://github.com/carboncmdr/dev-agent)，
> © 2026 carboncmdr and contributors，MIT 授权。

这是礼节，不是许可证的条件。
