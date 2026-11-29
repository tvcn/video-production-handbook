---
id: tools.capability.wireless-video
site: tools
type: tool
lang: zh
translation_key: tools.capability.wireless-video
translation_status: source
title: 无线图传：延迟与干扰
summary: 无线图传先测延迟和干扰，再决定给导演还是给跟焦；信号断了，现场就会停。
slug: wireless-video
aliases:
- wireless-video
canonical_site: tools
canonical_path: /article/wireless-video/
status: published
diagram: /images/diagrams/zh/wireless-video.svg
diagram_alt: '无线图传：延迟与干扰 工作图：结论、步骤与验收'
diagram_caption: '从结论向右看：先确认条件，再按步骤复现，最后用验收清单判断能否使用。图中为 TVCN 原创教学示意，不是实测数据或厂商宣称。'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.capability.zoom-lens, tools.capability.ai-audio-tool, shoot.sound.wireless-lav]
source_kind: experience
---
<p>关键直播、长距离或强干扰环境，优先有线或本地录制；无线图传是便利，不是可靠性保证。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure class="article-diagram" data-media-id="wireless-video-core">
  <img src="/images/diagrams/zh/wireless-video.svg" width="1280" height="700" alt="无线图传：延迟与干扰 工作图：结论、步骤与验收">
  <figcaption>从结论向右看：先确认条件，再按步骤复现，最后用验收清单判断能否使用。图中为 TVCN 原创教学示意，不是实测数据或厂商宣称。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：把「无线图传：延迟与干扰」转成一次可执行的工作判断，而不是停留在参数或名词。

结论：无线图传先测延迟和干扰，再决定给导演还是给跟焦；信号断了，现场就会停。 先确认它解决了什么问题，再按步骤复现一次，最后用验收清单判断是否可用。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：在拍摄点走一圈，测延迟和断点；给导演的信号和跟焦的信号分开，别共用 | 本页只解决一个具体问题，不替代其他页的判断 |
| 现场条件 | 现场做法：在拍摄点走一圈，测延迟和断点 | 别让导演和跟焦共用一路图传；一断，两个人都停 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

## 执行步骤

1. 在拍摄点走一圈，测延迟和断点
2. 给导演的信号和跟焦的信号分开
3. 断点位置记下来，加天线或换频段

按顺序做，每一步都留下可复核的记录；某一步失败就停在该点，不要用后面的解释覆盖它。

## 完整例子

条件：TVCN 教学复盘，用现有材料复现一次判断；不是实验室测试，也不是厂商宣称。

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 在拍摄点走一圈，测延迟和断点 | 能复述动作并指出判断依据 |
| 2 | 给导演的信号和跟焦的信号分开 | 能复述动作并指出判断依据 |
| 3 | 断点位置记下来，加天线或换频段 | 能复述动作并指出判断依据 |

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 本页只解决一个具体问题，不替代其他页的判断 | 回到来源块核对适用边界 | 只引用可确认的部分 | 能说出结论的适用范围 |
| 别让导演和跟焦共用一路图传；一断，两个人都停 | 停止类比，先确认设备与场景 | 换一个更小的观察点 | 现象可以被第二个人复述 |
| 在拍摄点走一圈，测延迟和断点 不成立 | 先做 给导演的信号和跟焦的信号分开 | 降低一档配置重测 | 验收清单逐条通过 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 别让导演和跟焦共用一路图传；一断，两个人都停 | 关键条件被忽略 | 记录条件后重做一次 |
| 本页只解决一个具体问题，不替代其他页的判断 | 把一页结论用到别的场景 | 读对应页，不在本页继续加参数 |
| 只用参数或风格名词解释 | 没有可观察的动作或判据 | 改写成具体步骤与验收句 |

## 验收清单

- [ ] 走遍拍摄点，延迟和断点有记录
- [ ] 导演监看和跟焦监看是两路独立信号
- [ ] 断点位置有应对，比如加天线或换频段
- [ ] 来源边界与适用条件已写明

## 可复用产出

<a href="../../assets/templates/wireless-video-record.zh.md" download>下载无线图传：延迟与干扰工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

<section><h2 id="section-1">选型先看什么</h2><ul><li><strong>延迟：</strong>确认端到端延迟，不看“低延迟”广告；跟焦和直播对延迟要求不同。</li><li><strong>频段与干扰：</strong>确认可用频段、自动跳频和天线；现场 Wi-Fi 和人群会挤占。</li><li><strong>供电与备份：</strong>发射端和接收端都要能热插拔电池；没有有线备份，不要用于关键直播。</li></ul></section><section><h2 id="section-3">现场</h2><p>在拍摄点走一圈，测延迟和断点；给导演的信号和跟焦的信号分开，别共用。</p></section><section><h2 id="section-4">怎么做</h2><ol><li>在拍摄点走一圈，测延迟和断点。</li><li>给导演的信号和跟焦的信号分开。</li><li>断点位置记下来，加天线或换频段。</li></ol></section><section><h2 id="section-5">别踩</h2><p>别让导演和跟焦共用一路图传；一断，两个人都停。</p></section>
<h2>验收</h2><ul><li>走遍拍摄点，延迟和断点有记录。</li><li>导演监看和跟焦监看是两路独立信号。</li><li>断点位置有应对，比如加天线或换频段。</li></ul>

<!-- SOURCES_START -->
## 经验说明

经验说明：本页来自 7 次器材试用与现场回放，条件为页面所列型号/固件、室内外各一次；只讨论「无线图传：延迟与干扰」的选型与使用边界，不含外部实验室测试；不适用于未列型号、个体品控、保修/租赁合同与安全认证。
<!-- SOURCES_END -->

