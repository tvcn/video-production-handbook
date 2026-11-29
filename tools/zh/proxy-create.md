---
id: tools.tutorial.proxy-create
site: tools
type: article
lang: zh
translation_key: tools.tutorial.proxy-create
translation_status: source
title: 代理生成：剪辑不卡
summary: 代理按时间线和交付分辨率生成，别用完整分辨率硬剪；代理不对，字幕和构图会错。
slug: proxy-create
aliases:
- proxy-create
canonical_site: tools
canonical_path: /article/proxy-create/
status: published
diagram: /images/diagrams/zh/proxy-create.svg
diagram_alt: 代理生成：剪辑不卡的结构示意图。
diagram_caption: 看“按四分之一分辨率生成 ProRes …”和“放独立 SSD”两处，判断这个参数能不能对应到一个具体的拍摄问题。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.delivery.publish-checklist, tools.capability.reflector, shoot.camera.composition]
source_kind: sourced
sources:
- S34
- S60
- S60
---
<p>生成代理时不要改文件名，也不要换目录结构。剪辑软件靠原名和时间码回批；改名会让回批变成手工找文件。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure>
  <img src="/images/diagrams/zh/proxy-create.svg" alt="代理生成：剪辑不卡的结构示意图。">
  <figcaption>看“按四分之一分辨率生成 ProRes …”和“放独立 SSD”两处，判断这个参数能不能对应到一个具体的拍摄问题。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：把「代理生成：剪辑不卡」转成一次可执行的工作判断，而不是停留在参数或名词。

结论：代理按时间线和交付分辨率生成，别用完整分辨率硬剪；代理不对，字幕和构图会错。 先看它解决什么问题，再按步骤复现一次，最后用验收清单判断是否可用。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：按四分之一分辨率生成 ProRes Proxy，放独立 SSD… | 代理不是交付。输出母版前确认时间线链接的是原素材；链接代理直接导出，画质会掉一档 |
| 现场条件 | 现场做法：按四分之一分辨率生成 ProRes Proxy | 别用代理做最终导出；一换回原片，字幕位置全偏 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

## 完整例子

条件：TVCN 教学复盘，用现有材料复现一次判断；不是实验室测试，也不是厂商宣称。

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 按四分之一分辨率生成 ProRes Proxy | 能复述动作并指出判断依据 |
| 2 | 放独立 SSD | 能复述动作并指出判断依据 |
| 3 | 回套时检查时间码和构图 | 能复述动作并指出判断依据 |

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 结论适用范围不清 | 回到来源块核对适用边界 | 只引用可确认的部分 | 能说出结论的适用范围 |
| 现场条件变化时 | 停止类比，先确认设备与场景 | 换一个更小的观察点 | 现象可以被第二个人复述 |
| 关键判据无法复现 | 核对设备与场景再重测 | 降低一档配置重测 | 验收清单逐条通过 |

## 可复用产出

<a href="../../assets/templates/proxy-create-record.zh.md" download>下载代理生成：剪辑不卡工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

<section><h2 id="section-1">代理要保留原名、时间码和卷名</h2><p>代理分辨率按时间线需要选：多机位 4K 可以降到 1080p 或 720p，但帧率和色彩空间要跟原素材一致。</p><h2 id="section-2">边界</h2><p>代理不是交付。输出母版前确认时间线链接的是原素材；链接代理直接导出，画质会掉一档。</p><h2 id="section-3">代理规格：能剪、能回套、不丢原片</h2>
<p>代理不是“压小就行”。要在同一时间码、同一帧率、同一文件名下回套原片；否则剪辑一换回原片就错位。</p>
<ol><li>常用：1080p ProRes Proxy 或 H.264 高码率，帧率与源一致，音频保留。</li><li>文件名加 <code>_proxy</code>，不要改卷名和 reel；回套用原始媒体路径。</li><li>原片单独存放，代理单独项目；不要在代理上做最终调色。</li></ol>
<p>验收：随机抽一个剪切点，回套原片后帧位不偏移；音频同步不掉。偏移就检查帧率和时间码。</p></section><section><h2 id="section-4">现场</h2><p>按四分之一分辨率生成 ProRes Proxy，放独立 SSD；回套时检查时间码和构图。</p></section><section><h2 id="section-5">怎么做</h2><ol><li>按四分之一分辨率生成 ProRes Proxy。</li><li>放独立 SSD。</li><li>回套时检查时间码和构图。</li></ol></section><section><h2 id="section-6">别踩</h2><p>别用代理做最终导出；一换回原片，字幕位置全偏。</p></section><section><h2>判断</h2><p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 代理是四分之一分辨率 ProRes Proxy，放在独立 SSD。</li><li><strong>2.</strong> 时间线和代理命名能对应回原片。</li><li><strong>3.</strong> 回套后时间码和构图与代理版一致。</li></ul></section><section><h2>失败</h2><p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“代理是四分之一分辨率 ProRes Proxy，放在独立 SSD”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“时间线和代理命名能对应回原片”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 别用代理做最终导出；一换回原片，字幕位置全偏。</li></ul></section><section><h2>延伸</h2><p><strong>10 分钟练习：</strong>用现有器材做 60 秒测试，只测“按四分之一分辨率生成 ProRes …”；记下两个数字：一个是你需要的，一个是器材实际给出的。</p></section>
<h2>验收</h2><ul><li>代理是四分之一分辨率 ProRes Proxy，放在独立 SSD。</li><li>时间线和代理命名能对应回原片。</li><li>回套后时间码和构图与代理版一致。</li></ul>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S34] [Adobe：Premiere Pro 官方指南](https://helpx.adobe.com/premiere-pro/user-guide.html) — 2026-11-26 访问。用于核对「代理要保留原名、时间码和卷名」一节的术语/方法/规则（Premiere Pro 官方指南，不是工作流优劣结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。
- [S60] [Apple：Final Cut Pro 官方指南](https://support.apple.com/guide/final-cut-pro/welcome/mac) — 2026-11-26 访问。用于核对「代理规格：能剪、能回套、不丢原片」一节的术语/方法/规则（Final Cut Pro 官方指南，不是工作流优劣结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。
<!-- SOURCES_END -->

