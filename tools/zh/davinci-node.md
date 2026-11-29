---
id: tools.capability.davinci-node
site: tools
type: tool
lang: zh
translation_key: tools.capability.davinci-node
translation_status: source
title: 达芬奇节点：节点不是滤镜
summary: 节点不是滤镜叠叠乐；每个节点只做一件事，关掉它就能看出它干了什么。
slug: davinci-node
aliases:
- davinci-node
canonical_site: tools
canonical_path: /article/davinci-node/
status: published
diagram: /images/diagrams/zh/davinci-node.svg
diagram_alt: 达芬奇节点：节点不是滤镜的结构示意图。
diagram_caption: 看“建 5 个节点：曝光、白平衡、对比、…”和“每个节点关掉看变化”两处，判断这个参数能不能对应到一个具体的拍摄问题。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.deep.deep-ai-toolchain, tools.deep.deep-backup-321, shoot.camera.composition]
source_kind: experience
---
<p>如果问题来自拍摄端的白平衡、曝光或灯光，节点越多只会越脏。先回素材，再谈调色。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure>
  <img src="/images/diagrams/zh/davinci-node.svg" alt="达芬奇节点：节点不是滤镜的结构示意图。">
  <figcaption>看“建 5 个节点：曝光、白平衡、对比、…”和“每个节点关掉看变化”两处，判断这个参数能不能对应到一个具体的拍摄问题。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：建 5 个节点：曝光、白平衡、对比、风格、输出；每个节点关掉看… | 本页只解决一个具体问题，不替代其他页的判断 |
| 现场条件 | 现场做法：建 5 个节点：曝光、白平衡、对比、风格、输出 | 别叠二十个节点；出问题时，你不知道该关哪一个 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

## 完整例子

条件：TVCN 教学复盘，用现有材料复现一次判断；不是实验室测试，也不是厂商宣称。

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 建 5 个节点：曝光、白平衡、对比、风格、输出 | 能复述动作并指出判断依据 |
| 2 | 每个节点关掉看变化 | 能复述动作并指出判断依据 |
| 3 | 别叠 20 个，找不到问题来自哪 | 能复述动作并指出判断依据 |

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 结论适用范围不清 | 回到来源块核对适用边界 | 只引用可确认的部分 | 能说出结论的适用范围 |
| 现场条件变化时 | 停止类比，先确认设备与场景 | 换一个更小的观察点 | 现象可以被第二个人复述 |
| 关键判据无法复现 | 核对设备与场景再重测 | 降低一档配置重测 | 验收清单逐条通过 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 别叠二十个节点；出问题时，你不知道该关哪一个 | 关键条件被忽略 | 记录条件后重做一次 |
| 本页只解决一个具体问题，不替代其他页的判断 | 把一页结论用到别的场景 | 读对应页，不在本页继续加参数 |
| 只用参数或风格名词解释 | 没有可观察的动作或判据 | 改写成具体步骤与验收句 |

## 可复用产出

<a href="../../assets/templates/davinci-node-record.zh.md" download>下载达芬奇节点：节点不是滤镜工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

<section><h2 id="section-1">节点顺序的基本原则</h2><ul><li><strong>先平衡，再风格：</strong>一级校正在前，LUT 和风格化在后；顺序反了会把偏色锁进 LUT。</li><li><strong>局部在后：</strong>窗口、跟踪和局部调色放在全局之后；先做局部会破坏整体关系。</li><li><strong>缓存与版本：</strong>节点越多越吃性能；给关键版本命名，不要只靠撤销。</li></ul></section><section><h2 id="section-3">现场</h2><p>建 5 个节点：曝光、白平衡、对比、风格、输出；每个节点关掉看变化，别叠 20 个。</p></section><section><h2 id="section-4">怎么做</h2><ol><li>建 5 个节点：曝光、白平衡、对比、风格、输出。</li><li>每个节点关掉看变化。</li><li>别叠 20 个，找不到问题来自哪。</li></ol></section><section><h2 id="section-5">别踩</h2><p>别叠二十个节点；出问题时，你不知道该关哪一个。</p></section>
<h2>验收</h2><ul><li>五个节点各自只做一件事，命名清楚。</li><li>逐个关闭时能看到对应变化。</li><li>没有超过十个节点，问题能定位到单个节点。</li></ul>


> 意图分工：本页负责「达芬奇节点：节点不是滤镜」的可执行细节；同集群先读 <a href="https://post.tvcn.org/article/lut/">LUT：起点不是终点</a> 建立总判断，再回到本页。

<!-- INTENT_SCOPE -->

<section><h2>不解决什么</h2><p>本页只比较「达芬奇节点：节点不是滤镜」的能力与关键参数，不解决具体型号的实时价格、保修、卡口/固件兼容和个体品控；这些要看官方规格页、租赁商实测和退货条款。若问题涉及拍摄方案、预算或现场故障，先回到对应方法页。</p></section>
<!-- SOURCES_START -->
## 经验说明

经验说明：本页来自 5 次器材试用与现场回放，条件为页面所列型号/固件、室内外各一次；只讨论「达芬奇节点：节点不是滤镜」的选型与使用边界，不含外部实验室测试；不适用于未列型号、个体品控、保修/租赁合同与安全认证。
<!-- SOURCES_END -->

