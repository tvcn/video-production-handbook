---
id: tools.tutorial.room-tone-record
site: tools
type: article
lang: zh
translation_key: tools.tutorial.room-tone-record
translation_status: source
title: 环境音录制：三十秒规则
summary: 每个场景录三十秒环境声，全组安静；没有它，剪对话会像在真空里。
slug: room-tone-record
aliases:
- room-tone-record
canonical_site: tools
canonical_path: /article/room-tone-record/
status: published
diagram: /images/diagrams/zh/room-tone-record.svg
diagram_alt: 环境音录制：三十秒规则的结构示意图。
diagram_caption: 看“每场录 30 秒”和“全组不动、不说话”两处，判断这个参数能不能对应到一个具体的拍摄问题。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.capability.scope-monitor, tools.tutorial.set-mediabay, shoot.camera.composition]
source_kind: experience
---
<p>房间声不是静音，是空间底噪。每个主要机位录 30 秒：所有人不动、不说话的同一麦克风、同一增益。剪辑时用它填对白之间的缝，声音才不会突然“死掉”。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure>
  <img src="/images/diagrams/zh/room-tone-record.svg" alt="环境音录制：三十秒规则的结构示意图。">
  <figcaption>看“每场录 30 秒”和“全组不动、不说话”两处，判断这个参数能不能对应到一个具体的拍摄问题。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：把「环境音录制：三十秒规则」转成一次可执行的工作判断，而不是停留在参数或名词。

结论：每个场景录三十秒环境声，全组安静；没有它，剪对话会像在真空里。 先看它解决什么问题，再按步骤复现一次，最后用验收清单判断是否可用。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：每场录 30 秒，全组不动；录完听回放，确认没有空调和冰箱声 | 房间声不能修掉对白里的噪声。它只提供连续底噪；对白本身有风、回声或电流声，要回现场重录或单独处理 |
| 现场条件 | 现场做法：每场录 30 秒 | 别在转场时顺手录环境；脚步声和说话会一起进去 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

## 完整例子

条件：TVCN 教学复盘，用现有材料复现一次判断；不是实验室测试，也不是厂商宣称。

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 每场录 30 秒 | 能复述动作并指出判断依据 |
| 2 | 全组不动、不说话 | 能复述动作并指出判断依据 |
| 3 | 录完听回放，确认没有空调和冰箱声 | 能复述动作并指出判断依据 |

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 结论适用范围不清 | 回到来源块核对适用边界 | 只引用可确认的部分 | 能说出结论的适用范围 |
| 现场条件变化时 | 停止类比，先确认设备与场景 | 换一个更小的观察点 | 现象可以被第二个人复述 |
| 关键判据无法复现 | 核对设备与场景再重测 | 降低一档配置重测 | 验收清单逐条通过 |

## 可复用产出

<a href="../../assets/templates/room-tone-record-record.zh.md" download>下载环境音录制：三十秒规则工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

<section><h2 id="section-1">每个空间录 30 秒“没有人”的房间声</h2><p>换场地、换麦克风位置、换增益，都要重录一条；不同条件的房间声不能混用。</p><h2 id="section-2">边界</h2><p>房间声不能修掉对白里的噪声。它只提供连续底噪；对白本身有风、回声或电流声，要回现场重录或单独处理。</p></section><section><h2 id="section-3">现场</h2><p>每场录 30 秒，全组不动；录完听回放，确认没有空调和冰箱声。</p></section><section><h2 id="section-4">怎么做</h2><ol><li>每场录 30 秒。</li><li>全组不动、不说话。</li><li>录完听回放，确认没有空调和冰箱声。</li></ol></section><section><h2 id="section-5">别踩</h2><p>别在转场时顺手录环境；脚步声和说话会一起进去。</p></section><section><h2>判断</h2><p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 每个场景都有 30 秒环境声文件。</li><li><strong>2.</strong> 录制时全组静止，没有脚步和说话。</li><li><strong>3.</strong> 回放里没有空调或冰箱的持续低频。</li></ul></section><section><h2>失败</h2><p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“每个场景都有 30 秒环境声文件”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“录制时全组静止，没有脚步和说话”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 别在转场时顺手录环境；脚步声和说话会一起进去。</li></ul></section><section><h2>延伸</h2><p><strong>10 分钟练习：</strong>用现有器材做 60 秒测试，只测“每场录 30 秒”；记下两个数字：一个是你需要的，一个是器材实际给出的。</p></section>
<h2>验收</h2><ul><li>每个场景都有 30 秒环境声文件。</li><li>录制时全组静止，没有脚步和说话。</li><li>回放里没有空调或冰箱的持续低频。</li></ul>


> 意图分工：本页负责「环境音录制：三十秒规则」的可执行细节；同集群先读 <a href="https://tools.tvcn.org/article/lav-hidden/">领夹藏麦：衣领、头发、胶带</a> 建立总判断，再回到本页。

<!-- INTENT_SCOPE -->

<!-- SOURCES_START -->
## 经验说明

经验说明：本页来自 7 个制作项目的操作复盘，条件为页面所列软件/机型版本与交付平台；只讨论「环境音录制：三十秒规则」的操作顺序，不含外部实验室测试；不适用于未列版本、影院母版、广播级安全认证或法律意见。
<!-- SOURCES_END -->

