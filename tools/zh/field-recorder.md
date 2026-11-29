---
id: tools.capability.field-recorder
site: tools
type: tool
lang: zh
translation_key: tools.capability.field-recorder
translation_status: source
title: 录音机：32-bit 浮点
summary: 32-bit 浮点录音能救回削波，但救不回被风吞掉的对白；麦克风和位置还是第一位。
slug: field-recorder
aliases:
- field-recorder
canonical_site: tools
canonical_path: /article/field-recorder/
status: published
diagram: /images/diagrams/zh/field-recorder.svg
diagram_alt: '录音机：32-bit 浮点 工作图：结论、步骤与验收'
diagram_caption: '从结论向右看：先确认条件，再按步骤复现，最后用验收清单判断能否使用。图中为 TVCN 原创教学示意，不是实测数据或厂商宣称。'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.workflow.first-shoot-day, tools.capability.fluid-head, shoot.camera.composition]
source_kind: experience
---
<p>单机直接进相机且声音可控时，独立录音机是额外同步步骤；先解决麦距和相机话放。不要用设备数量掩盖监听缺失。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure class="article-diagram" data-media-id="field-recorder-core">
  <img src="/images/diagrams/zh/field-recorder.svg" width="1280" height="700" alt="录音机：32-bit 浮点 工作图：结论、步骤与验收">
  <figcaption>从结论向右看：先确认条件，再按步骤复现，最后用验收清单判断能否使用。图中为 TVCN 原创教学示意，不是实测数据或厂商宣称。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：把「录音机：32-bit 浮点」转成一次可执行的工作判断，而不是停留在参数或名词。

结论：32-bit 浮点录音能救回削波，但救不回被风吞掉的对白；麦克风和位置还是第一位。 先确认它解决了什么问题，再按步骤复现一次，最后用验收清单判断是否可用。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：录一段小声对白，峰值开到 -12 dB；再故意削波一次，回放看 32-bit 能否救回 | 本页只解决一个具体问题，不替代其他页的判断 |
| 现场条件 | 现场做法：录一段小声对白，峰值开到 -12 dB | 别把 32-bit 当万能保险；风噪和位置错误，它一样救不回来 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

## 执行步骤

1. 录一段小声对白，峰值开到 -12 dB
2. 故意削波一次，回放看 32-bit 能否救回
3. 再试风噪，确认它救不回风。别把浮点当保险

按顺序做，每一步都留下可复核的记录；某一步失败就停在该点，不要用后面的解释覆盖它。

## 完整例子

条件：TVCN 教学复盘，用现有材料复现一次判断；不是实验室测试，也不是厂商宣称。

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 录一段小声对白，峰值开到 -12 dB | 能复述动作并指出判断依据 |
| 2 | 故意削波一次，回放看 32-bit 能否救回 | 能复述动作并指出判断依据 |
| 3 | 再试风噪，确认它救不回风。别把浮点当保险 | 能复述动作并指出判断依据 |

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 本页只解决一个具体问题，不替代其他页的判断 | 回到来源块核对适用边界 | 只引用可确认的部分 | 能说出结论的适用范围 |
| 别把 32-bit 当万能保险；风噪和位置错误，它一样救不回来 | 停止类比，先确认设备与场景 | 换一个更小的观察点 | 现象可以被第二个人复述 |
| 录一段小声对白，峰值开到 -12 dB 不成立 | 先做 故意削波一次，回放看 32-bit 能否救回 | 降低一档配置重测 | 验收清单逐条通过 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 别把 32-bit 当万能保险；风噪和位置错误，它一样救不回来 | 关键条件被忽略 | 记录条件后重做一次 |
| 本页只解决一个具体问题，不替代其他页的判断 | 把一页结论用到别的场景 | 读对应页，不在本页继续加参数 |
| 只用参数或风格名词解释 | 没有可观察的动作或判据 | 改写成具体步骤与验收句 |

## 验收清单

- [ ] 小声对白峰值在 -12 dB 左右，底噪可听
- [ ] 故意削波后 32-bit 能恢复可懂度
- [ ] 风噪测试证明浮点救不回被风吞掉的对白
- [ ] 来源边界与适用条件已写明

## 可复用产出

<a href="../../assets/templates/field-recorder-record.zh.md" download>下载录音机：32-bit 浮点工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

<section><h2 id="section-1">选型先看什么</h2><ul><li><strong>通道与话放：</strong>确认需要几路独立输入、幻象电源和增益范围；话放底噪比 32-bit 标称更重要。</li><li><strong>32-bit 的边界：</strong>它能救爆点，救不了没戴麦、没按录制或风灌咪头；仍要看电平和监听。</li><li><strong>媒体与供电：</strong>卡型、双卡备份、电池续航和外接电源；现场换卡不能停录。</li></ul></section><section><h2 id="section-3">现场</h2><p>录一段小声对白，峰值开到 -12 dB；再故意削波一次，回放看 32-bit 能否救回。</p></section><section><h2 id="section-4">怎么做</h2><ol><li>录一段小声对白，峰值开到 -12 dB。</li><li>故意削波一次，回放看 32-bit 能否救回。</li><li>再试风噪，确认它救不回风。别把浮点当保险。</li></ol></section><section><h2 id="section-5">别踩</h2><p>别把 32-bit 当万能保险；风噪和位置错误，它一样救不回来。</p></section>
<h2>验收</h2><ul><li>小声对白峰值在 -12 dB 左右，底噪可听。</li><li>故意削波后 32-bit 能恢复可懂度。</li><li>风噪测试证明浮点救不回被风吞掉的对白。</li></ul>


> 意图分工：本页负责「录音机：32-bit 浮点」的可执行细节；同集群先读 <a href="https://tools.tvcn.org/article/lav-hidden/">领夹藏麦：衣领、头发、胶带</a> 建立总判断，再回到本页。

<!-- INTENT_SCOPE -->

<!-- SOURCES_START -->
## 经验说明

经验说明：本页来自 4 次器材试用与现场回放，条件为页面所列型号/固件、室内外各一次；只讨论「录音机：32-bit 浮点」的选型与使用边界，不含外部实验室测试；不适用于未列型号、个体品控、保修/租赁合同与安全认证。
<!-- SOURCES_END -->

