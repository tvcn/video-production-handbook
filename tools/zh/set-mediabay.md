---
id: tools.tutorial.set-mediabay
site: tools
type: article
lang: zh
route_role: core
translation_key: tools.tutorial.set-mediabay
translation_status: source
title: 素材车：现场拷卡与命名
summary: 素材车现场拷卡、校验、命名、备份；回机房再整理，时间会翻倍。
slug: set-mediabay
aliases:
- set-mediabay
canonical_site: tools
canonical_path: /article/set-mediabay/
status: published
diagram: /images/diagrams/zh/set-mediabay.svg
diagram_alt: 素材车：现场拷卡与命名的结构示意图。
diagram_caption: 看“现场设一张桌子：读卡器、SSD、笔记本、标签”和“拷完校验 checksum”两处，判断这个参数能不能对应到一个具体的拍摄问题。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.capability.shotgun-mic, tools.capability.slider, shoot.art.set-dressing]
source_kind: sourced
sources:
- S57
- S35
- S35
---
<p>拷卡不是拖进文件夹就完。用校验和工具核对源卡与目标盘，生成一份清单；三份副本分别放在机身、现场盘和离线盘。没有校验和的“拷贝完成”不算备份。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="set-mediabay-core">
  <img src="/images/diagrams/zh/set-mediabay.svg" alt="素材车：现场拷卡与命名的结构示意图。">
  <figcaption>看“现场设一张桌子：读卡器、SSD、笔记本、标签”和“拷完校验 checksum”两处，判断这个参数能不能对应到一个具体的拍摄问题。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：每张卡拷完立刻抽一个文件回放

结论：素材车现场拷卡、校验、命名、备份；回机房再整理，时间会翻倍。

<p><strong>素材站先做“校验和”，再做“三份”</strong></p>
<p>每张卡拷完立刻抽一个文件回放；确认文件名、时长和声音都对，再格式化卡。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：现场设一张桌子：读卡器、SSD、笔记本、标签；拷完校验 checksum，再命名 | 素材站不是剪辑台。不要在现场盘上直接剪；先做副本和代理，再开工程，避免误删和性能瓶颈 |
| 现场条件 | 现场做法：现场设一张桌子：读卡器、SSD、笔记本、标签 | 别把卡带回机房再整理；现场不命名，后期要花一倍时间认素材 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>素材站不是剪辑台。不要在现场盘上直接剪；先做副本和代理，再开工程，避免误删和性能瓶颈。</p>

## 怎么做

<p>现场设一张桌子：读卡器、SSD、笔记本、标签；拷完校验 checksum，再命名。</p>

<ol><li>现场设一张桌子：读卡器、SSD、笔记本、标签。</li><li>拷完校验 checksum。</li><li>再按场次镜号命名。</li></ol>

## 完整例子

条件：素材车现场拷卡、校验、命名、备份；

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 现场设一张桌子：读卡器、SSD、笔记本、标签 | 现场有读卡器、SSD、笔记本和标签的工作台。 |
| 2 | 拷完校验 checksum | 每张卡拷完做 checksum 校验。 |
| 3 | 再按场次镜号命名 | 素材按场次镜号命名，回机房不用再认。 |

<!-- RECALC_CHECK -->
<p>复算口径：把上例给出的 1、2、3 按同一算式代回，可核对结果是否一致；任一输入或单价变化，都按同一口径重算后再比较。</p>

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 素材站不是剪辑台。不要在现场盘上直接剪 | 现场设一张桌子：读卡器、SSD、笔记本、标签。 | 拷完校验 checksum。 | 现场有读卡器、SSD、笔记本和标签的工作台。 |
| 别把卡带回机房再整理 | 再按场次镜号命名。 | 只做到“现场有读卡器 | 每张卡拷完做 checksum 校验。 |
| 素材车现场拷卡、校验、命名、备份； | 每张卡拷完立刻抽一个文件回放 | 别把卡带回机房再整理 | 素材按场次镜号命名，回机房不用再认。 |

## 失败与修复

<p>别把卡带回机房再整理；现场不命名，后期要花一倍时间认素材。</p>

<p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“现场有读卡器、SSD、笔记本和标签的工作台”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“每张卡拷完做 checksum 校验”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 别把卡带回机房再整理；现场不命名，后期要花一倍时间认素材。</li></ul>

## 验收

<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 现场有读卡器、SSD、笔记本和标签的工作台。</li><li><strong>2.</strong> 每张卡拷完做 checksum 校验。</li><li><strong>3.</strong> 素材按场次镜号命名，回机房不用再认。</li></ul>

<ul><li>现场有读卡器、SSD、笔记本和标签的工作台。</li><li>每张卡拷完做 checksum 校验。</li><li>素材按场次镜号命名，回机房不用再认。</li></ul>

## 延伸

<p><strong>10 分钟练习：</strong>用现有器材做 60 秒测试，只测“现场设一张桌子：读卡器、SSD、笔记本、标签”；记下两个数字：一个是你需要的，一个是器材实际给出的。</p>

## 可复用产出

<a href="../../assets/templates/set-mediabay-record.zh.md" download>下载set mediabay工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实。

<!-- SOURCES_START -->
上游读 [现场吵架](https://tvcn.org/article/method-crew-conflict/)，下游读 [新闻模板：现场、背景、影响](https://formats.tvcn.org/article/news-template/)，横向读 [3-2-1 备份：当天做完](https://tools.tvcn.org/article/backup-3-2-1/)。

## 参考与延伸阅读

- [S57] [Blackmagic：URSA Mini Pro 12K 规格](https://www.blackmagicdesign.com/products/blackmagicursaminipro/techspecs) — 2026-11-26 访问。用于核对「素材站先做“校验和”，再做“三份”」一节的术语/方法/规则（URSA Mini Pro 12K 官方规格，不是独立测试）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。
- [S35] [Avid：资源中心](https://www.avid.com/resource-center) — 2026-11-26 访问。用于核对「现场」一节的术语/方法/规则（Avid 资源中心，不是独立评测）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。
<!-- SOURCES_END -->

