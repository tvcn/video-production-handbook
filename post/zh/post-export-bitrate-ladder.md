---
id: post.article.post-export-bitrate-ladder
site: post
type: article
lang: zh
route_role: core
translation_key: post.article.post-export-bitrate-ladder
translation_status: source
title: "导出码率阶梯：同 1 条片 3 个版本怎么不糊"
summary: "导出 3 个版本按平台反推码率：先定母版 ProRes 或高码 H.264，再按 1080p、720p、竖屏裁切 3 版分别设码率，字幕与安全区每版单独查。"
slug: post-export-bitrate-ladder
aliases: [post-export-bitrate-ladder]
canonical_site: post
canonical_path: /article/post-export-bitrate-ladder/
status: published
difficulty: advanced
stage: post
format: guide
diagram: /images/diagrams/zh/cr-post-export-bitrate-ladder-zh.svg
diagram_alt: "导出码率阶梯：同 1 条片 3 个版本怎么不糊 四步检查示意图"
diagram_caption: "看导出阶梯：母版 50Mbps，1080p 12Mbps 约 90MB，720p 6.4Mbps 约 48MB，竖屏重新构图。"
authors: ["TVCN 编辑部"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
related: [post.editing.rough-cut, post.color.color, post.sound.loudness]
---
<p>任务：围绕“导出码率阶梯：同 1 条片 3 个版本怎么不糊”，导出阶梯：1 条母版 + 3 个平台版，码率按平台上限 80% 设定，竖屏版重新构图不直接裁中间。 读完能按 4 步执行并用一个数值算例复算结果。</p>
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="post-export-bitrate-ladder-core">
  <img src="/images/diagrams/zh/cr-post-export-bitrate-ladder-zh.svg" width="1280" height="720" alt="导出码率阶梯：同 1 条片 3 个版本怎么不糊 四步检查示意图">
  <figcaption>看导出阶梯：母版 50Mbps，1080p 12Mbps 约 90MB，720p 6.4Mbps 约 48MB，竖屏重新构图。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论
结论：导出阶梯：1 条母版 + 3 个平台版，码率按平台上限 80% 设定，竖屏版重新构图不直接裁中间。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 导出码率阶梯：同 1 条片 3 个版本怎么不糊相关的实际制作任务 | 按本页 4 步执行，并用 1 个数值算例复算 | 超出本页范围的法律意见或设备维修 |
| 已有基础素材或可测场景 | 按示例口径记录输入、计算与复测结果 | 没有原始参数且无法复测的项目 |

## 怎么做
1. 先出母版：用 ProRes 422 或 50Mbps 以上 H.264 导出 1 条带 1 帧静音的母版，作为所有平台版源。
2. 按平台定码率：1080p 设 10–12Mbps、720p 设 5–6Mbps，取平台推荐上限的约 80%，帧率与原片一致。
3. 竖屏重构：把横屏主体移入 9:16 安全区，标题条与字幕重新排，避免裁掉人物和关键产品。
4. 逐版检查：3 个版本各看 30 秒高动态与字幕段，检查糊块、音画同步与首帧，文件名写清平台、分辨率与版本。
<a href="../../assets/templates/post-export-bitrate-ladder-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
条件：1080p 上限 15Mbps、720p 上限 8Mbps、母版 60 秒 50Mbps。复算：1080p 取 15 × 0.8 = 12Mbps，文件 12 × 60 ÷ 8 = 90MB；720p 取 8 × 0.8 = 6.4Mbps，文件 6.4 × 60 ÷ 8 = 48MB；母版 50 × 60 ÷ 8 = 375MB。复测：3 个版本高动态段放大 200% 看，无明显方块且音频同步误差 ≤1 帧。

## 决策表
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 导出码率阶梯：同 1 条片 3 个版本怎么不糊第1步：先出母版出现偏差 | 停在第1步核对输入与记录，再决定是否继续 | 按第1步“先出母版”重做并留下 1 条可复算结果 |
| 导出码率阶梯：同 1 条片 3 个版本怎么不糊第2步：按平台定码率出现偏差 | 停在第2步核对输入与记录，再决定是否继续 | 按第2步“按平台定码率”重做并留下 1 条可复算结果 |
| 导出码率阶梯：同 1 条片 3 个版本怎么不糊第3步：竖屏重构出现偏差 | 停在第3步核对输入与记录，再决定是否继续 | 按第3步“竖屏重构”重做并留下 1 条可复算结果 |
| 导出码率阶梯：同 1 条片 3 个版本怎么不糊第4步：逐版检查出现偏差 | 停在第4步核对输入与记录，再决定是否继续 | 按第4步“逐版检查”重做并留下 1 条可复算结果 |

## 失败与修复
- 症状：先出母版没有留下可核对记录；原因：跳过了第1步的输入与口径确认；修复：回到第1步重做，补 1 个输入、1 次计算与 1 次复测。
- 症状：按平台定码率没有留下可核对记录；原因：跳过了第2步的输入与口径确认；修复：回到第2步重做，补 1 个输入、1 次计算与 1 次复测。
- 症状：竖屏重构没有留下可核对记录；原因：跳过了第3步的输入与口径确认；修复：回到第3步重做，补 1 个输入、1 次计算与 1 次复测。

## 验收
- [ ] 第1步完成：先出母版：用 ProRes 422 或 50Mbps 以上 H.264 导出 1 条带 1 帧静音的母版，作为所有平台版源。
- [ ] 第2步完成：按平台定码率：1080p 设 10–12Mbps、720p 设 5–6Mbps，取平台推荐上限的约 80%，帧率与原片一致。
- [ ] 第3步完成：竖屏重构：把横屏主体移入 9:16 安全区，标题条与字幕重新排，避免裁掉人物和关键产品。
- [ ] 第4步完成：逐版检查：3 个版本各看 30 秒高动态与字幕段，检查糊块、音画同步与首帧，文件名写清平台、分辨率与版本。
- [ ] 按示例复算 1 次并复测 1 次，结果落在设定误差内

## 同站延伸
<a href="../post-multicam-sync-sample/">多机位同步：用 1 段拍手声对齐 4 台素材的 3 步</a> · <a href="../post-audio-repair-denoise/">降噪别过头：保留人声的 3 个参数上限</a>
<p>延伸阅读：<a href="https://post.tvcn.org/article/rough-cut/">粗剪</a> · <a href="https://post.tvcn.org/article/color/">调色</a></p>
<!-- SOURCES_START -->
经验说明：本页是 TVCN 教学演练页，数值、步骤与文件名为教学设定，不声称外部实测；方法边界以页内链接的既有指南为准。
<!-- SOURCES_END -->
