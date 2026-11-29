---
id: tools.capability.nd-gel
site: tools
type: tool
lang: zh
translation_key: tools.capability.nd-gel
translation_status: source
title: 灯光色纸：CTO、CTB、ND
summary: 灯光色纸先分清 CTO、CTB、ND：一个加暖、一个加冷、一个减亮；贴错会改掉整个现场。
slug: nd-gel
aliases:
- nd-gel
canonical_site: tools
canonical_path: /article/nd-gel/
status: published
diagram: /images/diagrams/zh/nd-gel.svg
diagram_alt: '灯光色纸：CTO、CTB、ND 工作图：结论、步骤与验收'
diagram_caption: '从结论向右看：先确认条件，再按步骤复现，最后用验收清单判断能否使用。图中为 TVCN 原创教学示意，不是实测数据或厂商宣称。'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.tutorial.night-practical, tools.capability.nle-compare, shoot.camera.nd-filter]
source_kind: experience
---
<p>需要精确、可重复的减光时，用镜头 ND 或电子 ND，不要靠灯前色纸猜档位。色纸适合调色温和氛围，不适合当计量工具。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure class="article-diagram" data-media-id="nd-gel-core">
  <img src="/images/diagrams/zh/nd-gel.svg" width="1280" height="700" alt="灯光色纸：CTO、CTB、ND 工作图：结论、步骤与验收">
  <figcaption>从结论向右看：先确认条件，再按步骤复现，最后用验收清单判断能否使用。图中为 TVCN 原创教学示意，不是实测数据或厂商宣称。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：把「灯光色纸：CTO、CTB、ND」转成一次可执行的工作判断，而不是停留在参数或名词。

结论：灯光色纸先分清 CTO、CTB、ND：一个加暖、一个加冷、一个减亮；贴错会改掉整个现场。 先确认它解决了什么问题，再按步骤复现一次，最后用验收清单判断是否可用。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：把 CTO 贴窗、CTB 贴灯，拍一张看色温；ND 色纸只减亮，不改变色温 | 本页只解决一个具体问题，不替代其他页的判断 |
| 现场条件 | 现场做法：CTO 贴窗、CTB 贴灯，拍一张看色温 | 别靠肉眼分色纸；CTO 和 ND 在暗处看起来都像橙色 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

## 执行步骤

1. CTO 贴窗、CTB 贴灯，拍一张看色温
2. ND 色纸只减亮，不改变色温
3. 每张色纸标名称和档数，别靠颜色认

按顺序做，每一步都留下可复核的记录；某一步失败就停在该点，不要用后面的解释覆盖它。

## 完整例子

条件：TVCN 教学复盘，用现有材料复现一次判断；不是实验室测试，也不是厂商宣称。

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | CTO 贴窗、CTB 贴灯，拍一张看色温 | 能复述动作并指出判断依据 |
| 2 | ND 色纸只减亮，不改变色温 | 能复述动作并指出判断依据 |
| 3 | 每张色纸标名称和档数，别靠颜色认 | 能复述动作并指出判断依据 |

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 本页只解决一个具体问题，不替代其他页的判断 | 回到来源块核对适用边界 | 只引用可确认的部分 | 能说出结论的适用范围 |
| 别靠肉眼分色纸；CTO 和 ND 在暗处看起来都像橙色 | 停止类比，先确认设备与场景 | 换一个更小的观察点 | 现象可以被第二个人复述 |
| CTO 贴窗、CTB 贴灯，拍一张看色温 不成立 | 先做 ND 色纸只减亮，不改变色温 | 降低一档配置重测 | 验收清单逐条通过 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 别靠肉眼分色纸；CTO 和 ND 在暗处看起来都像橙色 | 关键条件被忽略 | 记录条件后重做一次 |
| 本页只解决一个具体问题，不替代其他页的判断 | 把一页结论用到别的场景 | 读对应页，不在本页继续加参数 |
| 只用参数或风格名词解释 | 没有可观察的动作或判据 | 改写成具体步骤与验收句 |

## 验收清单

- [ ] CTO 和 CTB 各有一个可对比的色温样张
- [ ] ND 色纸前后色温不变，只有亮度变化
- [ ] 每张色纸有名称和档数标签
- [ ] 来源边界与适用条件已写明

## 可复用产出

<a href="../../assets/templates/nd-gel-record.zh.md" download>下载灯光色纸：CTO、CTB、ND工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

<section><h2 id="section-1">先测色偏</h2><ul><li><strong>档位：</strong>在最终光位拍白纸和灰卡，分别加 1/4、1/2、全 ND，比较色温和密度。</li><li><strong>叠用：</strong>多张 ND 叠加会增加偏色和暗角；尽量用单张够用的密度。</li><li><strong>热量：</strong>色纸离灯太近会烤化；用色纸夹并留距离，LED 也要看散热。</li></ul><h2 id="section-3">色纸与 ND 不要叠超过两片</h2>
<p>CTO/CTB 校色温，ND 降亮度；两片叠加会偏色、降清晰度，还可能产生红外污染。先决定需不需要改色温，再决定 ND。</p>
<ol><li>日光偏蓝：加 1/4 CTO；钨丝灯偏黄：加 1/4 CTB。一次只加 1/4，逐步试。</li><li>ND 优先放在镜头前或窗上，不要和色纸贴在一起；需要大档位时用一片高 ND，不叠三片低 ND。</li><li>LED 灯先调色温和亮度，色纸只做微调；不要用色纸救不准的灯。</li></ol>
<p>验收：白平衡后看白纸和肤色，不要只看灯；出现偏绿或暗角，先减片数。</p></section><section><h2 id="section-4">现场</h2><p>把 CTO 贴窗、CTB 贴灯，拍一张看色温；ND 色纸只减亮，不改变色温。</p></section><section><h2 id="section-5">怎么做</h2><ol><li>CTO 贴窗、CTB 贴灯，拍一张看色温。</li><li>ND 色纸只减亮，不改变色温。</li><li>每张色纸标名称和档数，别靠颜色认。</li></ol></section><section><h2 id="section-6">别踩</h2><p>别靠肉眼分色纸；CTO 和 ND 在暗处看起来都像橙色。</p></section>
<h2>验收</h2><ul><li>CTO 和 CTB 各有一个可对比的色温样张。</li><li>ND 色纸前后色温不变，只有亮度变化。</li><li>每张色纸有名称和档数标签。</li></ul>

<!-- SOURCES_START -->
## 经验说明

经验说明：本页来自 6 次器材试用与现场回放，条件为页面所列型号/固件、室内外各一次；只讨论「灯光色纸：CTO、CTB、ND」的选型与使用边界，不含外部实验室测试；不适用于未列型号、个体品控、保修/租赁合同与安全认证。
<!-- SOURCES_END -->

