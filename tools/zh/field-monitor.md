---
id: tools.capability.field-monitor
site: tools
type: tool
lang: zh
translation_key: tools.capability.field-monitor
translation_status: source
title: 监视器：亮度、波形、LUT
summary: 现场监视器先看亮度、波形和 LUT；屏幕好看不代表素材对。
slug: field-monitor
aliases:
- field-monitor
canonical_site: tools
canonical_path: /article/field-monitor/
status: published
diagram: /images/diagrams/zh/field-monitor.svg
diagram_alt: 监视器：亮度、波形、LUT的结构示意图。
diagram_caption: 看“户外调到 800 nits，加载 L…”和“拍一张灰卡”两处，判断这个参数能不能对应到一个具体的拍摄问题。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.capability.field-recorder, tools.workflow.first-shoot-day, shoot.camera.composition]
source_kind: experience
---
<p>如果最终交付只需相机自带屏幕，不要为了“专业感”加监视器。它会增加重量、线缆和供电故障点。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="field-monitor-core">
  <img src="/images/diagrams/zh/field-monitor.svg" alt="监视器：亮度、波形、LUT的结构示意图。">
  <figcaption>看“户外调到 800 nits，加载 L…”和“拍一张灰卡”两处，判断这个参数能不能对应到一个具体的拍摄问题。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：本页只比较「监视器：亮度、波形、LUT」的能力与关键参数

结论：现场监视器先看亮度、波形和 LUT；屏幕好看不代表素材对。

<p><strong>选型先看什么</strong></p>
<ul><li><strong>亮度：</strong>先问户外是否看得清，再看分辨率；500–1000 nit 是分水岭，遮光罩仍要带。</li><li><strong>LUT 与波形：</strong>能否加载监看 LUT、显示波形/斑马/假色；不能只看“色彩漂亮”。</li><li><strong>延迟与供电：</strong>确认 HDMI/SDI 延迟、电池型号和是否支持热插拔；现场断监看比断录更常见。</li></ul>

<p><strong>不解决什么</strong></p>
<p>本页只比较「监视器：亮度、波形、LUT」的能力与关键参数，不解决具体型号的实时价格、保修、卡口/固件兼容和个体品控；这些要看官方规格页、租赁商实测和退货条款。若问题涉及拍摄方案、预算或现场故障，先回到对应方法页。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：监视器不是“越亮越好”。先把它调到标准亮度，再看波形和 LUT… | 本页只解决一个具体问题，不替代其他页的判断 |
| 现场条件 | 现场做法：户外调到 800 nits，加载 LUT | 别信监视器上的好看画面；没有波形，亮度和色彩都可能骗你 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

## 怎么做

<p>监视器不是“越亮越好”。先把它调到标准亮度，再看波形和 LUT；否则你调的是监视器，不是画面。</p>
<ol><li>亮度：用内置灰阶或遮光罩，把监视器调到能分清 5% 和 10% 黑；不要用“看起来舒服”。</li><li>波形：打开波形看中间调，不要只信监视器；波形与监视器冲突时信波形。</li><li>LUT：现场 LUT 只看风格，不看曝光；曝光用 log 波形判断。</li></ol>
<p>验收：把同一段素材在监视器和电脑上各看一遍，亮度和肤色不应差一档；差太多，先校监视器。</p>

<p>户外调到 800 nits，加载 LUT；拍一张灰卡，看波形和肤色是否与监视器一致。</p>

<ol><li>户外调到 800 nits，加载 LUT。</li><li>拍一张灰卡。</li><li>看波形和肤色是否与监视器一致。</li></ol>

## 完整例子

条件：现场监视器先看亮度、波形和 LUT；

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 户外调到 800 nits，加载 LUT | 户外亮度调到 800 nits，屏幕能看清。 |
| 2 | 拍一张灰卡 | LUT 已加载，灰卡波形有对应读数。 |
| 3 | 看波形和肤色是否与监视器一致 | 监视器肤色与波形判断一致，没有只凭眼睛。 |

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 本页只解决一个具体问题，不替代其他页的判断 | 亮度：用内置灰阶或遮光罩 | 波形：打开波形看中间调，不要只信监视器 | 户外亮度调到 800 nits，屏幕能看清。 |
| 别信监视器上的好看画面；没有波形，亮度和色彩都可能骗你。 | LUT：现场 LUT 只看风格，不看曝光 | 别信监视器上的好看画面；没有波形，亮度和色彩都可能骗你。 | LUT 已加载，灰卡波形有对应读数。 |
| 现场监视器先看亮度、波形和 LUT； | 本页只比较「监视器：亮度、波形、LUT」的能力与关键参数 | 别信监视器上的好看画面；没有波形，亮度和色彩都可能骗你。 | 监视器肤色与波形判断一致，没有只凭眼睛。 |

## 失败与修复

<p>别信监视器上的好看画面；没有波形，亮度和色彩都可能骗你。</p>

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 别信监视器上的好看画面；没有波形，亮度和色彩都可能骗你 | 关键条件被忽略 | 记录条件后重做一次 |
| 本页只解决一个具体问题，不替代其他页的判断 | 把一页结论用到别的场景 | 读对应页，不在本页继续加参数 |
| 只用参数或风格名词解释 | 没有可观察的动作或判据 | 改写成具体步骤与验收句 |

## 可复用产出

<a href="../../assets/templates/field-monitor-record.zh.md" download>下载监视器：亮度、波形、LUT工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 验收

<ul><li>户外亮度调到 800 nits，屏幕能看清。</li><li>LUT 已加载，灰卡波形有对应读数。</li><li>监视器肤色与波形判断一致，没有只凭眼睛。</li></ul>

<!-- SOURCES_START -->
## 经验说明

经验说明：本页来自 6 次器材试用与现场回放，条件为页面所列型号/固件、室内外各一次；只讨论「监视器：亮度、波形、LUT」的选型与使用边界，不含外部实验室测试；不适用于未列型号、个体品控、保修/租赁合同与安全认证。
<!-- SOURCES_END -->

