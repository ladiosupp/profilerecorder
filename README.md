# Profile Recorder

Decaid 插件：记录 **HyperEx Pulse Filter 不记录的每一杯萃取**的全点曲线（机器遥测 + RAW 秤 + 状态事件），供 [ProfileReplayer](https://github.com/ladiosupp/profilereplayer) 回放。

HyperEx 介入的杯（含校准）仍走 HyperEx 自己的记录；本插件在杯结束后按起止时间匹配 HyperEx 的诊断摘要，匹配上就丢弃自己那份——**源头不重叠**。

## 安装

在 Decaid 的 Plugins 页：Install plugin → GitHub Release → 填 `ladiosupp/profilerecorder`。
或下载 Release 里的 ZIP 用 Install plugin → ZIP file 装。

## 数据

- samples：100 ms 节奏（上限 3000 点/杯），字段镜像 HyperEx 诊断采样；温度五列（mix/group/targetMix/targetGroup/steam）机器快照里有就记。
- rawScaleSamples：秤快照驱动（约 10 Hz，上限 12000 点/杯）。
- events：sequence_start / sequence_end / substate / workflow_changed（上限 300 条/杯）。
- 滚动保留最新 **4 杯**全点，新的覆盖旧的。

## 归属判定（不重叠的关键）

杯结束后 2 / 5 / 8 秒各查一次 HyperEx 的 `/status`：`diagnosticSummary` 的 startedAt 与本杯开始相差 ≤5 s 且 endedAt 与本杯结束相差 ≤10 s → 判定 HyperEx 已记录，丢弃本插件这份。12 秒内无匹配证据（HyperEx 未装 / 关闭 / 非 HyperEx 曲线 / 观察模式）→ 保留。插件卸载时未决的杯一律保留。

## 导出

- `GET /api/v1/plugins/profilerecorder.reaplugin/history-export`：与 HyperEx 导出同形（kind `HyperExHistoryExport`, schema 1），runId 前缀 `pr-`。ProfileReplayer 的合并内核按 runId 去重、分量取最长。
- `GET /api/v1/plugins/profilerecorder.reaplugin/status`：录制状态与历史杯数。

## 边界

只读：不写机器状态、不写曲线、不改任何设置。HyperEx 的杯内调流轨迹（liveFlowTrim.trace）不在本插件记录范围。

## 验证

`node tests/verify_v0100.cjs`（26 项：生命周期、采样/封顶、归属双窗、4 杯裁剪、存储回读合并、导出经合并内核幂等、卸载保全、秤流重连）。

## License

PolyForm Noncommercial 1.0.0（见 LICENSE）。

