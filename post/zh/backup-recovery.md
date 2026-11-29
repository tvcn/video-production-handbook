---
id: post.assets.backup-recovery
site: post
type: article
lang: zh
translation_key: post.assets.backup-recovery
translation_status: source
title: 备份恢复：演一次恢复
summary: 备份不是复制完就算，随机抽一个文件恢复一次，才算验证。
slug: backup-recovery
aliases:
- backup-recovery
canonical_site: post
canonical_path: /article/backup-recovery/
status: published
diagram: /images/diagrams/zh/backup-recovery.svg
diagram_alt: 备份恢复：演一次恢复的结构示意图。
diagram_caption: 看“按 3-2-1：三份、两种介质、一份…”和“随机抽一个文件恢复到另一台机器”两处，判断剪掉一个镜头后，节奏是更快还是更乱。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 后期组
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [post.vfx.cg-integration, post.vfx.cleanup, shoot.camera.composition]
source_kind: sourced
sources:
- S70
- S35
- S29
- S61
---
<p>别只复制不恢复；坏盘不会提前通知你。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure>
  <img src="/images/diagrams/zh/backup-recovery.svg" alt="备份恢复：演一次恢复的结构示意图。">
  <figcaption>看“按 3-2-1：三份、两种介质、一份…”和“随机抽一个文件恢复到另一台机器”两处，判断剪掉一个镜头后，节奏是更快还是更乱。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：把「备份恢复：演一次恢复」转成一次可执行的工作判断，而不是停留在参数或名词。

结论：备份不是复制完就算，随机抽一个文件恢复一次，才算验证。 先看它解决什么问题，再按步骤复现一次，最后用验收清单判断是否可用。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：3-2-1：三份、两种介质、一份异地；随机抽一个文件恢复到另一… | 本页只解决「备份恢复：演一次恢复」这一个问题；不替代 CG 合成：光、影、雾一起对、清理：去掉穿帮，不擦掉信息、构图：先让观众知道看哪里。如果现场问题属于后者，先读对应页，不要在本页继续加参数。 ## 参考与延伸阅读 - [S70] [FFmpeg：文档](https://ffmpeg.org/documentation.html) — 2026-11-26 访问。用于核对「假备份」一节的术语/方法/规则（FFmpeg 编解码/封装文档，不是交付规范）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 - [S35] [Avid：资源中心](https://www.avid.com/resource-center) — 2026-11-26 访问。用于核对「现场」一节的术语/方法/规则（Avid 资源中心，不是独立评测）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 - [S29] [YouTube：上传编码建议](https://support.google.com/youtube/answer/1722171) — 2026-11-26 访问。用于核对「怎么做」一节的术语/方法/规则（YouTube 上传编码建议，不是创作标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试 |
| 现场条件 | 现场做法：按 3-2-1：三份、两种介质、一份异地 | 现场条件变化时结论可能失效 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

## 完整例子

条件：TVCN 教学复盘，用现有材料复现一次判断；不是实验室测试，也不是厂商宣称。

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 按 3-2-1：三份、两种介质、一份异地 | 能复述动作并指出判断依据 |
| 2 | 随机抽一个文件恢复到另一台机器 | 能复述动作并指出判断依据 |
| 3 | 打开确认能播放或能回套，记录恢复耗时 | 能复述动作并指出判断依据 |

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 结论适用范围不清 | 回到来源块核对适用边界 | 只引用可确认的部分 | 能说出结论的适用范围 |
| 现场条件变化时 | 停止类比，先确认设备与场景 | 换一个更小的观察点 | 现象可以被第二个人复述 |
| 关键判据无法复现 | 核对设备与场景再重测 | 降低一档配置重测 | 验收清单逐条通过 |

## 可复用产出

<a href="../../assets/templates/backup-recovery-record.zh.md" download>下载备份恢复：演一次恢复工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

<section><h2 id="section-1">现场</h2><p>3-2-1：三份、两种介质、一份异地；随机抽一个文件恢复到另一台机器，打开确认。</p></section><section><h2 id="section-2">怎么做</h2><p>把这件事拆成现场能检查的动作。</p><ol><li>按 3-2-1：三份、两种介质、一份异地。</li><li>随机抽一个文件恢复到另一台机器。</li><li>打开确认能播放或能回套，记录恢复耗时。</li></ol></section><section></section><section><h2 id="section-4">3-2-1 落到桌面</h2><p>三份：卡/机内、现场 SSD、备份盘；两种介质：SSD/HDD 或 LTO；一份异地：云或另一栋楼。不要把 RAID 当备份，它只防盘坏，不防误删、勒索和火灾。</p><ol><li>拷卡后先做校验和，再格式化卡；没有两份可读副本，不要清卡。</li><li>现场 SSD 与备份盘分开供电、分开带走；不要放在同一个包里。</li><li>每天收工前看一次备份日志；失败要当场重跑，不要等回工作室。</li></ol></section><section><h2 id="section-5">恢复演练</h2><ol><li>随机抽一个文件，不要挑刚拷完的那个；从备份盘恢复到另一台机器。</li><li>打开或回套，确认能播放、能进 NLE；不要只看文件大小。</li><li>记录恢复耗时、路径、校验和；下次演练换一个人做。</li></ol><p>恢复演练每季度一次；项目交付前至少做一次。</p></section><section><h2 id="section-6">假备份</h2><ol><li>RAID 当备份：阵列重建时再坏一块，数据全没；RAID 不是版本历史。</li><li>同步盘当备份：删了本地，云也删；同步不是备份。</li><li>只备份到同一栋楼：火灾/水灾一起没；异地必须真的异地。</li><li>只复制不校验：坏文件静默通过，直到打开才发现。</li></ol></section><section><h2 id="section-7">备份验收记录</h2><ul><li>三份副本、两种介质、一份异地都能指认；每份都有校验和。</li><li>随机文件在另一台机器恢复成功，能播放或回套。</li><li>恢复耗时、步骤、校验和有人记录；下次换人也能照做。</li><li>卡格式化前确认两份可读副本；备份日志无失败项。</li></ul></section><section><h2 id="section-8">恢复记录</h2><p>每次演练记：日期、随机文件、来源盘、校验和、恢复到哪台机器、打开结果、耗时、操作人。没有打开结果的演练，不算通过。</p></section><section><h2>判断</h2><p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 三份备份、两种介质、一份异地都能指认。</li><li><strong>2.</strong> 随机文件在另一台机器恢复成功，能打开。</li><li><strong>3.</strong> 恢复耗时和步骤有记录，下一次能照做。</li></ul></section><section><h2>失败</h2><p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“三份备份、两种介质、一份异地都能指认”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“随机文件在另一台机器恢复成功，能打开”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 第 3 条验收“恢复耗时和步骤有记录，下一次能照做”没人复核，交片时才发现。</li></ul></section><section><h2>延伸</h2><p><strong>10 分钟练习：</strong>拿一段 30 秒素材做 A/B，只改“按 3-2-1：三份、两种介质、一份…”；记下一个时间码和一处差异，再决定是否保留。</p></section>
<h2>验收</h2><ul><li>三份备份、两种介质、一份异地都能指认。</li><li>随机文件在另一台机器恢复成功，能打开。</li><li>恢复耗时和步骤有记录，下一次能照做。</li></ul>

<section><h2>边界</h2><p>本页只解决「备份恢复：演一次恢复」这一个问题；不替代 CG 合成：光、影、雾一起对、清理：去掉穿帮，不擦掉信息、构图：先让观众知道看哪里。如果现场问题属于后者，先读对应页，不要在本页继续加参数。</p></section>
<!-- SOURCES_START -->
## 参考与延伸阅读

- [S70] [FFmpeg：文档](https://ffmpeg.org/documentation.html) — 2026-11-26 访问。用于核对「假备份」一节的术语/方法/规则（FFmpeg 编解码/封装文档，不是交付规范）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。
- [S35] [Avid：资源中心](https://www.avid.com/resource-center) — 2026-11-26 访问。用于核对「现场」一节的术语/方法/规则（Avid 资源中心，不是独立评测）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。
- [S29] [YouTube：上传编码建议](https://support.google.com/youtube/answer/1722171) — 2026-11-26 访问。用于核对「怎么做」一节的术语/方法/规则（YouTube 上传编码建议，不是创作标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。
<!-- SOURCES_END -->

