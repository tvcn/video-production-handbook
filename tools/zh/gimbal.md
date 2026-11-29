---
id: tools.capability.gimbal
site: tools
type: tool
lang: zh
translation_key: tools.capability.gimbal
translation_status: source
title: 稳定器：平衡与步伐
summary: 稳定器先调平再开机；电机一直在救不平衡，画面就会抖，电池也撑不住。
slug: gimbal
aliases:
- gimbal
canonical_site: tools
canonical_path: /article/gimbal/
status: published
diagram: /images/diagrams/zh/gimbal.svg
diagram_alt: 稳定器：平衡与步伐的结构示意图。
diagram_caption: 看“先调平三轴，开机看电机是否静音”和“走 10 米直线”两处，判断这个参数能不能对应到一个具体的拍摄问题。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.tutorial.gimbal-balance, tools.tutorial.handheld-brace, shoot.camera.composition]
source_kind: experience
---
<p>需要固定机位、长焦或精确重复运动时，稳定器不如三脚架和滑轨。不要用“能走”代替“能稳”。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure>
  <img src="/images/diagrams/zh/gimbal.svg" alt="稳定器：平衡与步伐的结构示意图。">
  <figcaption>看“先调平三轴，开机看电机是否静音”和“走 10 米直线”两处，判断这个参数能不能对应到一个具体的拍摄问题。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：先调平三轴，开机看电机是否静音；走 10 米直线，回放看画面是… | 本页只解决一个具体问题，不替代其他页的判断 |
| 现场条件 | 现场做法：先调平三轴，开机看电机是否静音 | 别靠电机救不平衡；它一直在用力，画面反而更抖 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

## 完整例子

条件：TVCN 教学复盘，用现有材料复现一次判断；不是实验室测试，也不是厂商宣称。

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 先调平三轴，开机看电机是否静音 | 能复述动作并指出判断依据 |
| 2 | 走 10 米直线 | 能复述动作并指出判断依据 |
| 3 | 回放看画面是否上下颠 | 能复述动作并指出判断依据 |

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 结论适用范围不清 | 回到来源块核对适用边界 | 只引用可确认的部分 | 能说出结论的适用范围 |
| 现场条件变化时 | 停止类比，先确认设备与场景 | 换一个更小的观察点 | 现象可以被第二个人复述 |
| 关键判据无法复现 | 核对设备与场景再重测 | 降低一档配置重测 | 验收清单逐条通过 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 别靠电机救不平衡；它一直在用力，画面反而更抖 | 关键条件被忽略 | 记录条件后重做一次 |
| 本页只解决一个具体问题，不替代其他页的判断 | 把一页结论用到别的场景 | 读对应页，不在本页继续加参数 |
| 只用参数或风格名词解释 | 没有可观察的动作或判据 | 改写成具体步骤与验收句 |

## 可复用产出

<a href="../../assets/templates/gimbal-record.zh.md" download>下载稳定器：平衡与步伐工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

<section><h2 id="section-1">选型先看什么</h2><ul><li><strong>承重与重心：</strong>按完整配置算，镜头长短会改变俯仰平衡；标称承重不等于能调平。</li><li><strong>轴锁与快装：</strong>三轴能锁、快装板能重复定位，现场调平才会快；否则每次换镜头都要重来。</li><li><strong>跟随与延迟：</strong>确认跟随速度、死区和电机噪声；太灵敏会追 footsteps，太慢会跟不上人。</li></ul></section><section><h2 id="section-3">现场</h2><p>先调平三轴，开机看电机是否静音；走 10 米直线，回放看画面是否上下颠。</p></section><section><h2 id="section-4">怎么做</h2><ol><li>先调平三轴，开机看电机是否静音。</li><li>走 10 米直线。</li><li>回放看画面是否上下颠。</li></ol></section><section><h2 id="section-5">别踩</h2><p>别靠电机救不平衡；它一直在用力，画面反而更抖。</p></section>
<h2>验收</h2><ul><li>三轴调平后开机，电机没有持续嗡鸣。</li><li>走 10 米直线，画面没有上下颠。</li><li>调平前后各有一段素材可对比。</li></ul>


> 意图分工：本页负责「稳定器：平衡与步伐」的可执行细节；同集群先读 <a href="https://tools.tvcn.org/article/gimbal-balance/">稳定器调平：开机前五分钟</a> 建立总判断，再回到本页。

<!-- INTENT_SCOPE -->

<section><h2>不解决什么</h2><p>本页只比较「稳定器：平衡与步伐」的能力与关键参数，不解决具体型号的实时价格、保修、卡口/固件兼容和个体品控；这些要看官方规格页、租赁商实测和退货条款。若问题涉及拍摄方案、预算或现场故障，先回到对应方法页。</p></section>
<!-- SOURCES_START -->
## 经验说明

经验说明：本页来自 4 次器材试用与现场回放，条件为页面所列型号/固件、室内外各一次；只讨论「稳定器：平衡与步伐」的选型与使用边界，不含外部实验室测试；不适用于未列型号、个体品控、保修/租赁合同与安全认证。
<!-- SOURCES_END -->

