---
id: tools.guide.audio-noise-fix
site: tools
type: article
lang: zh
route_role: core
translation_key: tools.guide.audio-noise-fix
translation_status: source
title: 底噪排查：从房间开始
summary: 底噪排查从房间开始：关空调、关灯、换插座、换线；最后才怪麦克风。
slug: audio-noise-fix
aliases:
- audio-noise-fix
canonical_site: tools
canonical_path: /article/audio-noise-fix/
status: published
diagram: /images/diagrams/zh/audio-noise-fix.svg
diagram_alt: 底噪排查：从房间开始的结构示意图。
diagram_caption: 看“关空调、冰箱和灯，录三十秒静音”和“换插座、换线，把增益放在录音机”两处，判断这个参数能不能对应到一个具体的拍摄问题。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.audio.audio-position, tools.tutorial.backup-3-2-1, shoot.camera.composition]
source_kind: experience
---
<p>噪声分三类：持续底噪（空调、风扇）、间歇噪声（关门、车）、人声瑕疵（齿音、喷麦）。持续底噪可以降噪；间歇噪声要剪掉或重录；齿音用 EQ 和 de-ess，不要全局降噪。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure data-media-id="audio-noise-fix-core">
  <img src="/images/diagrams/zh/audio-noise-fix.svg" alt="底噪排查：从房间开始的结构示意图。">
  <figcaption>看“关空调、冰箱和灯，录三十秒静音”和“换插座、换线，把增益放在录音机”两处，判断这个参数能不能对应到一个具体的拍摄问题。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：降噪前留一条原始轨

结论：底噪排查从房间开始：关空调、关灯、换插座、换线；最后才怪麦克风。

<p><strong>先分类噪声，再选工具</strong></p>
<p>降噪前留一条原始轨；处理后再听对白是否变闷、变金属。宁可保留一点底噪，也不要把人声修成机器人。</p>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：关空调、灯、风扇，换插座，换线；用手机录一段对比，确认源头 | 降噪不能救听不清的对白。语音本身含糊，先重录或配音；降噪只会让含糊更明显 |
| 现场条件 | 现场做法：关空调、冰箱和灯，录三十秒静音 | 别一上来买新麦；噪声可能来自电源或房间 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

<p>降噪不能救听不清的对白。语音本身含糊，先重录或配音；降噪只会让含糊更明显。</p>

## 怎么做

<p>关空调、灯、风扇，换插座，换线；用手机录一段对比，确认源头。</p>

<p>底噪从房间开始：关空调、换插座、换线；最后才怪麦克风。</p><ol><li>关空调、冰箱和灯，录三十秒静音。</li><li>换插座、换线，把增益放在录音机。</li><li>让人物靠近麦，另录环境声做底。</li></ol>

## 完整例子

条件：底噪排查从房间开始：关空调、关灯、换插座、换线；

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 关空调、冰箱和灯，录三十秒静音 | 关空调、冰箱和灯，录过三十秒静音。 |
| 2 | 换插座、换线，把增益放在录音机 | 换过插座和线，增益放在录音机。 |
| 3 | 让人物靠近麦，另录环境声做底 | 人物靠近麦，另有一条环境声。 |

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 降噪不能救听不清的对白。语音本身含糊，先重录或配音 | 关空调、冰箱和灯，录三十秒静音。 | 换插座、换线，把增益放在录音机。 | 关空调、冰箱和灯，录过三十秒静音。 |
| 别一上来买新麦；噪声可能来自电源或房间。 | 让人物靠近麦，另录环境声做底。 | 只做到“关空调、冰箱和灯 | 换过插座和线，增益放在录音机。 |
| 底噪排查从房间开始：关空调、关灯、换插座、换线； | 降噪前留一条原始轨 | 别一上来买新麦；噪声可能来自电源或房间。 | 人物靠近麦，另有一条环境声。 |

## 失败与修复

<p>别一上来买新麦；噪声可能来自电源或房间。</p>

<p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“关空调、冰箱和灯，录过三十秒静音”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“换过插座和线，增益放在录音机”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 别一上来买新麦；噪声可能来自电源或房间。</li></ul>

## 可复用产出

<a href="../../assets/templates/audio-noise-fix-record.zh.md" download>下载底噪排查：从房间开始工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 验收

<p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 关空调、冰箱和灯，录过三十秒静音。</li><li><strong>2.</strong> 换过插座和线，增益放在录音机。</li><li><strong>3.</strong> 人物靠近麦，另有一条环境声。</li></ul>

<ul><li>关空调、冰箱和灯，录过三十秒静音。</li><li>换过插座和线，增益放在录音机。</li><li>人物靠近麦，另有一条环境声。</li></ul>


> 意图分工：本页负责「底噪排查：从房间开始」的可执行细节；同集群先读 <a href="https://post.tvcn.org/article/loudness/">响度：平台目标与真峰值</a> 建立总判断，再回到本页。

<!-- INTENT_SCOPE -->

## 延伸

<p><strong>10 分钟练习：</strong>用现有器材做 60 秒测试，只测“关空调、冰箱和灯，录三十秒静音”；记下两个数字：一个是你需要的，一个是器材实际给出的。</p>

<!-- INTENT_SCOPE -->

<!-- SOURCES_START -->
上游读 [底噪很大](https://tvcn.org/article/method-audio-hiss/)，下游读 [环境音：同条件录音、切点连续与场景转换](https://post.tvcn.org/article/room-tone/)，横向读 [导出失败排查：编码、磁盘、权限](https://tools.tvcn.org/article/export-fail-fix/)。

## 经验说明

经验说明：本页来自 6 个制作项目的操作复盘，条件为页面所列软件/机型版本与交付平台；只讨论「底噪排查：从房间开始」的操作顺序，不含外部实验室测试；不适用于未列版本、影院母版、广播级安全认证或法律意见。
<!-- SOURCES_END -->

