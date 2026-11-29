---
id: tools.capability.lto-archive
site: tools
type: tool
lang: zh
translation_key: tools.capability.lto-archive
translation_status: source
title: LTO 归档：长期冷备
summary: LTO 适合长期冷备，不适合当天剪辑；先算恢复时间，再算每 TB 成本。
slug: lto-archive
aliases:
- lto-archive
canonical_site: tools
canonical_path: /article/lto-archive/
status: published
diagram: /images/diagrams/zh/lto-archive.svg
diagram_alt: LTO 归档：长期冷备的结构示意图。
diagram_caption: 看“先算恢复：从 LTO 拷 1 TB …”和“如果超过项目周期，别用它做工作盘”两处，判断这个参数能不能对应到一个具体的拍摄问题。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.capability.matte-box, tools.capability.mirrorless-video, shoot.camera.composition]
source_kind: experience
---
<p>需要随机访问、频繁修改或小于 10TB 的项目，LTO 不划算。先用硬盘加云冷备，等归档规模真的上来再上磁带。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="lto-archive-core">
  <img src="/images/diagrams/zh/lto-archive.svg" alt="LTO 归档：长期冷备的结构示意图。">
  <figcaption>看“先算恢复：从 LTO 拷 1 TB …”和“如果超过项目周期，别用它做工作盘”两处，判断这个参数能不能对应到一个具体的拍摄问题。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：本页只比较「LTO 归档：长期冷备」的能力与关键参数

结论：LTO 适合长期冷备，不适合当天剪辑；先算恢复时间，再算每 TB 成本。

<p><strong>选型先看什么</strong></p>
<ul><li><strong>代际兼容：</strong>确认 LTO 代际、驱动器与磁带是否互相读写；新驱动器通常能读上一代，不能读未来。</li><li><strong>软件与索引：</strong>没有目录和校验和的 LTO 只是一盘磁带；恢复时要知道文件在哪一卷、第几个分区。</li><li><strong>环境与轮换：</strong>磁带怕潮、怕尘、怕温度突变；至少两卷异地，并按计划迁移到新介质。</li></ul>

<p><strong>不解决什么</strong></p>
<p>本页只比较「LTO 归档：长期冷备」的能力与关键参数，不解决具体型号的实时价格、保修、卡口/固件兼容和个体品控；这些要看官方规格页、租赁商实测和退货条款。若问题涉及拍摄方案、预算或现场故障，先回到对应方法页。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：先算恢复：从 LTO 拷 1 TB 到磁盘要多久；如果超过项目… | 本页只解决一个具体问题，不替代其他页的判断 |
| 现场条件 | 现场做法：先算恢复：从 LTO 拷 1 TB 到磁盘要多久 | 别把 LTO 当剪辑盘；恢复 1 TB 要几小时，今天剪不完 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

## 怎么做

<p>先算恢复：从 LTO 拷 1 TB 到磁盘要多久；如果超过项目周期，别用它做工作盘。</p>

<ol><li>先算恢复：从 LTO 拷 1 TB 到磁盘要多久。</li><li>如果超过项目周期，别用它做工作盘。</li><li>再算每 TB 成本和保管条件。</li></ol>

## 完整例子

条件：LTO 适合长期冷备

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 先算恢复：从 LTO 拷 1 TB 到磁盘要多久 | 1 TB 恢复时间有实测数字。 |
| 2 | 如果超过项目周期，别用它做工作盘 | 恢复时间与项目周期比较过，结论明确。 |
| 3 | 再算每 TB 成本和保管条件 | 每 TB 成本和保管条件都有记录。 |

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 本页只解决一个具体问题，不替代其他页的判断 | 先算恢复：从 LTO 拷 1 TB 到磁盘要多久。 | 如果超过项目周期，别用它做工作盘。 | 1 TB 恢复时间有实测数字。 |
| 别把 LTO 当剪辑盘 | 再算每 TB 成本和保管条件。 | 别把 LTO 当剪辑盘 | 恢复时间与项目周期比较过，结论明确。 |
| LTO 适合长期冷备 | 本页只比较「LTO 归档：长期冷备」的能力与关键参数 | 别把 LTO 当剪辑盘 | 每 TB 成本和保管条件都有记录。 |

## 失败与修复

<p>别把 LTO 当剪辑盘；恢复 1 TB 要几小时，今天剪不完。</p>

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 别把 LTO 当剪辑盘；恢复 1 TB 要几小时，今天剪不完 | 关键条件被忽略 | 记录条件后重做一次 |
| 本页只解决一个具体问题，不替代其他页的判断 | 把一页结论用到别的场景 | 读对应页，不在本页继续加参数 |
| 只用参数或风格名词解释 | 没有可观察的动作或判据 | 改写成具体步骤与验收句 |

## 可复用产出

<a href="../../assets/templates/lto-archive-record.zh.md" download>下载LTO 归档：长期冷备工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 验收

<ul><li>1 TB 恢复时间有实测数字。</li><li>恢复时间与项目周期比较过，结论明确。</li><li>每 TB 成本和保管条件都有记录。</li></ul>


> 意图分工：本页负责「LTO 归档：长期冷备」的可执行细节；同集群先读 <a href="https://tools.tvcn.org/article/buy-storage/">购买项目存储：速度、容量与备份</a> 建立总判断，再回到本页。

<!-- INTENT_SCOPE -->

<!-- INTENT_SCOPE -->

<!-- SOURCES_START -->
## 经验说明

经验说明：本页来自 7 次器材试用与现场回放，条件为页面所列型号/固件、室内外各一次；只讨论「LTO 归档：长期冷备」的选型与使用边界，不含外部实验室测试；不适用于未列型号、个体品控、保修/租赁合同与安全认证。
<!-- SOURCES_END -->

