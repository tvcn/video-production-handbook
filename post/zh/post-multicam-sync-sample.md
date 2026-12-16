---
id: post.article.post-multicam-sync-sample
site: post
type: article
lang: zh
route_role: core
translation_key: post.article.post-multicam-sync-sample
translation_status: source
title: "多机位同步：用 1 段拍手声对齐 4 台素材的 3 步"
summary: "4 台机器同步别只看波形：先统一帧率，再找拍手帧对齐音轨，最后用 1 个 30 秒段落抽查 4 路口型误差，超过 1 帧就重调。"
slug: post-multicam-sync-sample
aliases: [post-multicam-sync-sample]
canonical_site: post
canonical_path: /article/post-multicam-sync-sample/
status: published
difficulty: intermediate
stage: post
format: guide
diagram: /images/diagrams/zh/cr-post-multicam-sync-sample-zh.svg
diagram_alt: "多机位同步：用 1 段拍手声对齐 4 台素材的 3 步 四步检查示意图"
diagram_caption: "看多机位同步：4 路统一 25fps/48kHz，拍手帧对齐，30 秒抽查误差 ≤1 帧。"
authors: ["TVCN 编辑部"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
related: [post.editing.rough-cut, post.color.color, post.sound.loudness]
---
<p>任务：围绕“多机位同步：用 1 段拍手声对齐 4 台素材的 3 步”，多机位同步 3 步：统一帧率与采样率、拍手帧对齐音轨、30 秒抽查 4 路误差 ≤1 帧。 读完能按 4 步执行并用一个数值算例复算结果。</p>
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="post-multicam-sync-sample-core">
  <img src="/images/diagrams/zh/cr-post-multicam-sync-sample-zh.svg" width="1280" height="720" alt="多机位同步：用 1 段拍手声对齐 4 台素材的 3 步 四步检查示意图">
  <figcaption>看多机位同步：4 路统一 25fps/48kHz，拍手帧对齐，30 秒抽查误差 ≤1 帧。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论
结论：多机位同步 3 步：统一帧率与采样率、拍手帧对齐音轨、30 秒抽查 4 路误差 ≤1 帧。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 多机位同步：用 1 段拍手声对齐 4 台素材的 3 步相关的实际制作任务 | 按本页 4 步执行，并用 1 个数值算例复算 | 超出本页范围的法律意见或设备维修 |
| 已有基础素材或可测场景 | 按示例口径记录输入、计算与复测结果 | 没有原始参数且无法复测的项目 |

## 怎么做
1. 统一规格：确认 4 台机器帧率一致、录音采样率一致，如 25fps、48kHz，不统一先转码或改设置。
2. 找拍手帧：把 4 路音轨放大到波形，找同一次拍手的起音峰值，把 4 路音频对齐到同一帧。
3. 视频对帧：以宽景机位为基准，把其余 3 路视频按拍手画面帧对齐，差 1 帧就用帧偏移修正。
4. 抽查与锁定：跳到开场后 15 分钟处看 30 秒口型，4 路误差不超过 1 帧后锁定同步并导出多机位序列。
<a href="../../assets/templates/post-multicam-sync-sample-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
条件：4 台机器、25fps、48kHz、成片 20 分钟。复算：25fps 1 帧 = 0.04 秒；4 路音频对齐后抽查 30 秒，每秒 25 帧共 750 帧；若 1 路延迟 1 帧为 0.04 秒，口型可辨但不超 1 帧仍可用。复测：逐路看拍手帧与 15 分钟处口型，误差均 ≤1 帧才算锁定。

## 决策表
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 多机位同步：用 1 段拍手声对齐 4 台素材的 3 步第1步：统一规格出现偏差 | 停在第1步核对输入与记录，再决定是否继续 | 按第1步“统一规格”重做并留下 1 条可复算结果 |
| 多机位同步：用 1 段拍手声对齐 4 台素材的 3 步第2步：找拍手帧出现偏差 | 停在第2步核对输入与记录，再决定是否继续 | 按第2步“找拍手帧”重做并留下 1 条可复算结果 |
| 多机位同步：用 1 段拍手声对齐 4 台素材的 3 步第3步：视频对帧出现偏差 | 停在第3步核对输入与记录，再决定是否继续 | 按第3步“视频对帧”重做并留下 1 条可复算结果 |
| 多机位同步：用 1 段拍手声对齐 4 台素材的 3 步第4步：抽查与锁定出现偏差 | 停在第4步核对输入与记录，再决定是否继续 | 按第4步“抽查与锁定”重做并留下 1 条可复算结果 |

## 失败与修复
- 症状：统一规格没有留下可核对记录；原因：跳过了第1步的输入与口径确认；修复：回到第1步重做，补 1 个输入、1 次计算与 1 次复测。
- 症状：找拍手帧没有留下可核对记录；原因：跳过了第2步的输入与口径确认；修复：回到第2步重做，补 1 个输入、1 次计算与 1 次复测。
- 症状：视频对帧没有留下可核对记录；原因：跳过了第3步的输入与口径确认；修复：回到第3步重做，补 1 个输入、1 次计算与 1 次复测。

## 验收
- [ ] 第1步完成：统一规格：确认 4 台机器帧率一致、录音采样率一致，如 25fps、48kHz，不统一先转码或改设置。
- [ ] 第2步完成：找拍手帧：把 4 路音轨放大到波形，找同一次拍手的起音峰值，把 4 路音频对齐到同一帧。
- [ ] 第3步完成：视频对帧：以宽景机位为基准，把其余 3 路视频按拍手画面帧对齐，差 1 帧就用帧偏移修正。
- [ ] 第4步完成：抽查与锁定：跳到开场后 15 分钟处看 30 秒口型，4 路误差不超过 1 帧后锁定同步并导出多机位序列。
- [ ] 按示例复算 1 次并复测 1 次，结果落在设定误差内

## 同站延伸
<a href="../post-audio-repair-denoise/">降噪别过头：保留人声的 3 个参数上限</a> · <a href="../post-deliver-ffmpeg-check/">交付前技术检查：用 4 个参数查成片有没有坏</a>
<p>延伸阅读：<a href="https://post.tvcn.org/article/rough-cut/">粗剪</a> · <a href="https://post.tvcn.org/article/color/">调色</a></p>
<!-- SOURCES_START -->
经验说明：本页是 TVCN 教学演练页，数值、步骤与文件名为教学设定，不声称外部实测；方法边界以页内链接的既有指南为准。
<!-- SOURCES_END -->
