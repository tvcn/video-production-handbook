---
id: tools.capability.timecode
site: tools
type: tool
lang: zh
translation_key: tools.capability.timecode
translation_status: source
title: 时间码：多机同步
summary: 时间码让多机位和录音机在后期的第一分钟就对上；没有它，合板要靠运气。
slug: timecode
aliases:
- timecode
canonical_site: tools
canonical_path: /article/timecode/
status: published
diagram: /images/diagrams/zh/timecode.svg
diagram_alt: 时间码：多机同步的结构示意图。
diagram_caption: 看“让录音机和摄影机对同一个时间码”和“拍 10 秒测试”两处，判断这个参数能不能对应到一个具体的拍摄问题。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.proposal.treatment, tools.capability.tripod, shoot.camera.composition]
source_kind: experience
---
<p>单机、短片段或后期能轻松手动对齐时，不必上时间码。设备越多，同步链越容易出故障。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure>
  <img src="/images/diagrams/zh/timecode.svg" alt="时间码：多机同步的结构示意图。">
  <figcaption>看“让录音机和摄影机对同一个时间码”和“拍 10 秒测试”两处，判断这个参数能不能对应到一个具体的拍摄问题。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：让录音机和摄影机对同一个时间码，拍 10 秒；后期合板看偏差是… | 本页只解决一个具体问题，不替代其他页的判断 |
| 现场条件 | 现场做法：让录音机和摄影机对同一个时间码 | 别只对一次时间码就拍一整天；漂移会在下午出现 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

## 完整例子

条件：TVCN 教学复盘，用现有材料复现一次判断；不是实验室测试，也不是厂商宣称。

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 让录音机和摄影机对同一个时间码 | 能复述动作并指出判断依据 |
| 2 | 拍 10 秒测试 | 能复述动作并指出判断依据 |
| 3 | 后期合板，看偏差是否小于 1 帧 | 能复述动作并指出判断依据 |

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 结论适用范围不清 | 回到来源块核对适用边界 | 只引用可确认的部分 | 能说出结论的适用范围 |
| 现场条件变化时 | 停止类比，先确认设备与场景 | 换一个更小的观察点 | 现象可以被第二个人复述 |
| 关键判据无法复现 | 核对设备与场景再重测 | 降低一档配置重测 | 验收清单逐条通过 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 别只对一次时间码就拍一整天；漂移会在下午出现 | 关键条件被忽略 | 记录条件后重做一次 |
| 本页只解决一个具体问题，不替代其他页的判断 | 把一页结论用到别的场景 | 读对应页，不在本页继续加参数 |
| 只用参数或风格名词解释 | 没有可观察的动作或判据 | 改写成具体步骤与验收句 |

## 可复用产出

<a href="../../assets/templates/timecode-record.zh.md" download>下载时间码：多机同步工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

<section><h2 id="section-1">选型先看什么</h2><ul><li><strong>同步方式：</strong>确认是 jam sync、无线同步还是音频时间码；不同机器支持不同。</li><li><strong>漂移：</strong>录 30 分钟再对一次，测实际漂移；只看开机对时不够。</li><li><strong>备份：</strong>时间码不能替代拍手；没有时间码的机器仍要能手动同步。</li></ul><h2 id="section-3">多机同步：开机前 jam 一次，收工前再对一次</h2>
<p>时间码不是“设一次就完”。多机拍摄要在开机前 jam sync，收工前再对一次；中间换电池、休眠都可能漂移。</p>
<ol><li>指定一台主机为 master，其他机 jam；记录 jam 时间。</li><li>每台机拍一个带时间码的 clap 或手拍，作为备份对齐点。</li><li>收工前对比首尾时间码；漂移超过 1 帧，后期按 clap 对齐，不按时间码硬套。</li></ol>
<p>验收：把三机素材放同一时间线，随机抽一个动作，三机帧位差不超过 1 帧；超过就查漂移。</p></section><section><h2 id="section-4">现场</h2><p>让录音机和摄影机对同一个时间码，拍 10 秒；后期合板看偏差是否小于 1 帧。</p></section><section><h2 id="section-5">怎么做</h2><ol><li>让录音机和摄影机对同一个时间码。</li><li>拍 10 秒测试。</li><li>后期合板，看偏差是否小于 1 帧。</li></ol></section><section><h2 id="section-6">别踩</h2><p>别只对一次时间码就拍一整天；漂移会在下午出现。</p></section>
<h2>验收</h2><ul><li>录音机和摄影机显示同一时间码。</li><li>10 秒测试素材在后期合板偏差小于 1 帧。</li><li>拍摄中途有第二次对码记录，不是只对一次。</li></ul>

<section><h2>不解决什么</h2><p>本页只比较「时间码：多机同步」的能力与关键参数，不解决具体型号的实时价格、保修、卡口/固件兼容和个体品控；这些要看官方规格页、租赁商实测和退货条款。若问题涉及拍摄方案、预算或现场故障，先回到对应方法页。</p></section>
<!-- SOURCES_START -->
## 经验说明

经验说明：本页来自 6 次器材试用与现场回放，条件为页面所列型号/固件、室内外各一次；只讨论「时间码：多机同步」的选型与使用边界，不含外部实验室测试；不适用于未列型号、个体品控、保修/租赁合同与安全认证。
<!-- SOURCES_END -->

