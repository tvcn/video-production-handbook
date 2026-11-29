---
id: tools.capability.audio-interface
site: tools
type: tool
lang: zh
translation_key: tools.capability.audio-interface
translation_status: source
title: 音频接口：输入与增益
summary: 音频接口先看输入数量、增益范围和底噪；接口再贵，增益不够也录不了小声。
slug: audio-interface
aliases:
- audio-interface
canonical_site: tools
canonical_path: /article/audio-interface/
status: published
diagram: /images/diagrams/zh/audio-interface.svg
diagram_alt: 音频接口：输入与增益的结构示意图。
diagram_caption: 看“接一支动圈麦，增益开到 70%”和“录 30 秒静音，听底噪”两处，判断这个参数能不能对应到一个具体的拍摄问题。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.guide.audio-noise-fix, tools.audio.audio-position, shoot.camera.axis-line]
sources:
- S23
source_kind: sourced
---
<p>只需一支领夹进相机时，接口盒是多余环节；先解决麦距和增益。不要用设备数量替代录音基本功。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="audio-interface-core">
  <img src="/images/diagrams/zh/audio-interface.svg" alt="音频接口：输入与增益的结构示意图。">
  <figcaption>看“接一支动圈麦，增益开到 70%”和“录 30 秒静音，听底噪”两处，判断这个参数能不能对应到一个具体的拍摄问题。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：本页只比较「音频接口：输入与增益」的能力与关键参数

结论：音频接口先看输入数量、增益范围和底噪；接口再贵，增益不够也录不了小声。

<p><strong>选型先看什么</strong></p>
<ul><li><strong>输入与增益：</strong>确认话放增益是否够推你的麦，底噪在最大增益下是否可接受。</li><li><strong>通道与监听：</strong>需要几路独立输入、是否有直接监听和耳机输出；直播还要看回传。</li><li><strong>连接与供电：</strong>USB 总线供电是否稳定，是否需要独立电源；长线会不会引入噪声。</li></ul>

<p><strong>不解决什么</strong></p>
<p>本页只比较「音频接口：输入与增益」的能力与关键参数，不解决具体型号的实时价格、保修、卡口/固件兼容和个体品控；这些要看官方规格页、租赁商实测和退货条款。若问题涉及拍摄方案、预算或现场故障，先回到对应方法页。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：接一支动圈麦，增益开到 70%，录 30 秒静音；听底噪，再看… | 本页只解决一个具体问题，不替代其他页的判断 |
| 现场条件 | 现场做法：接一支动圈麦，增益开到 70% | 别只看接口数量；增益不够，小声对白推上去全是底噪 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

## 怎么做

<p>接一支动圈麦，增益开到 70%，录 30 秒静音；听底噪，再看最大增益是否够。</p>

<ol><li>接一支动圈麦，增益开到 70%。</li><li>录 30 秒静音，听底噪。</li><li>再看最大增益是否够录小声对白。</li></ol>

## 完整例子

条件：音频接口先看输入数量、增益范围和底噪；

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 接一支动圈麦，增益开到 70% | 动圈麦在 70% 增益下录了 30 秒静音。 |
| 2 | 录 30 秒静音，听底噪 | 底噪水平能被描述，不是只说“还行”。 |
| 3 | 再看最大增益是否够录小声对白 | 最大增益能录清小声对白，且底噪可接受。 |

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 本页只解决一个具体问题，不替代其他页的判断 | 接一支动圈麦，增益开到 70%。 | 录 30 秒静音，听底噪。 | 动圈麦在 70% 增益下录了 30 秒静音。 |
| 别只看接口数量；增益不够，小声对白推上去全是底噪。 | 再看最大增益是否够录小声对白。 | 只看“支持 24-bit / 192 kHz” | 底噪水平能被描述，不是只说“还行”。 |
| 音频接口先看输入数量、增益范围和底噪； | 本页只比较「音频接口：输入与增益」的能力与关键参数 | 把耳机直接监听当成录音监听，没看输入电平 | 最大增益能录清小声对白，且底噪可接受。 |

## 失败与修复

<p>别只看接口数量；增益不够，小声对白推上去全是底噪。</p>

<p>三种常见失败，都是接口参数没有对上现场：</p><ul><li><strong>1.</strong> 只看“支持 24-bit / 192 kHz”，没测最大增益下的底噪；小声对白一推，全是嘶声。</li><li><strong>2.</strong> USB 总线供电带高功耗电容麦，录到一半掉线或出现周期性爆音。</li><li><strong>3.</strong> 把耳机直接监听当成录音监听，没看输入电平；回放才发现左声道已经削顶。</li></ul>

## 可复用产出

<a href="../../assets/templates/audio-interface-record.zh.md" download>下载音频接口：输入与增益工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 验收

<ul><li>动圈麦在 70% 增益下录了 30 秒静音。</li><li>底噪水平能被描述，不是只说“还行”。</li><li>最大增益能录清小声对白，且底噪可接受。</li></ul>

## 延伸

<p><strong>10 分钟练习：</strong>接一支动圈麦，增益从 30% 开始，每档录 30 秒静音并记下底噪；再把增益推到能录清 1 米外小声对白的位置。用同一副耳机回放，选出“底噪可接受且不削顶”的最高一档，写进录音备注。</p>


> 意图分工：本页负责「音频接口：输入与增益」的可执行细节；同集群先读 <a href="https://tools.tvcn.org/article/lav-hidden/">领夹藏麦：衣领、头发、胶带</a> 建立总判断，再回到本页。

<!-- INTENT_SCOPE -->

<!-- INTENT_SCOPE -->

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S23] [SMPTE：标准入口](https://www.smpte.org/standards) — 2026-11-26 访问。用于核对「选型先看什么」一节的术语/方法/规则（SMPTE 标准入口，不是具体机型参数）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。
<!-- SOURCES_END -->

