---
id: post.vfx.rotoscoping
site: post
type: article
lang: zh
translation_key: post.vfx.rotoscoping
translation_status: source
title: 遮罩：一笔一笔跟
summary: 遮罩不是一拉就完，边缘穿过头发、手指、透明物时，只能一帧一帧修。
slug: rotoscoping
aliases:
- rotoscoping
canonical_site: post
canonical_path: /article/rotoscoping/
status: published
diagram: /images/diagrams/zh/rotoscoping.svg
diagram_alt: 遮罩：一笔一笔跟的结构示意图。
diagram_caption: 看“先做 5 帧测试：头发、手指、透明物…”和“每帧检查边缘，确认遮罩没有吃进主体”两处，判断剪掉一个镜头后，节奏是更快还是更乱。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 后期组
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [post.editing.rough-cut, post.color.scopes, shoot.camera.composition]
source_kind: experience
---
<p>转描不是描边。先标关节位置和运动方向，再画外轮廓；关节对了，轮廓才有体积。每 5–10 帧检查一次，漂移就修关键帧。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure>
  <img src="/images/diagrams/zh/rotoscoping.svg" alt="遮罩：一笔一笔跟的结构示意图。">
  <figcaption>看“先做 5 帧测试：头发、手指、透明物…”和“每帧检查边缘，确认遮罩没有吃进主体”两处，判断剪掉一个镜头后，节奏是更快还是更乱。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：把「遮罩：一笔一笔跟」转成一次可执行的工作判断，而不是停留在参数或名词。

结论：遮罩不是一拉就完，边缘穿过头发、手指、透明物时，只能一帧一帧修。 先看它解决什么问题，再按步骤复现一次，最后用验收清单判断是否可用。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：先做 5 帧测试：头发、手指、透明物各一；每帧检查边缘，别等… | 转描不能替代表演。演员动作不清楚，描得再准也只是复制模糊；先拍清楚动作 |
| 现场条件 | 现场做法：先做 5 帧测试：头发、手指、透明物各一 | 别用一张遮罩盖完整段；边缘一穿，后面每帧都要重做 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

## 完整例子

条件：TVCN 教学复盘，用现有材料复现一次判断；不是实验室测试，也不是厂商宣称。

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 先做 5 帧测试：头发、手指、透明物各一 | 能复述动作并指出判断依据 |
| 2 | 每帧检查边缘，确认遮罩没有吃进主体 | 能复述动作并指出判断依据 |
| 3 | 通过后再铺满整段，别等 200 帧后才发现漂 | 能复述动作并指出判断依据 |

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 结论适用范围不清 | 回到来源块核对适用边界 | 只引用可确认的部分 | 能说出结论的适用范围 |
| 现场条件变化时 | 停止类比，先确认设备与场景 | 换一个更小的观察点 | 现象可以被第二个人复述 |
| 关键判据无法复现 | 核对设备与场景再重测 | 降低一档配置重测 | 验收清单逐条通过 |

## 可复用产出

<a href="../../assets/templates/rotoscoping-record.zh.md" download>下载遮罩：一笔一笔跟工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

<section><h2 id="section-1">先画“关节”，再画轮廓</h2><p>边缘要根据画面决定软硬：实拍有运动模糊，转描也要保留一点；全硬边会像剪纸。</p><h2 id="section-2">边界</h2><p>转描不能替代表演。演员动作不清楚，描得再准也只是复制模糊；先拍清楚动作。</p></section><section><h2 id="section-3">现场</h2><p>先做 5 帧测试：头发、手指、透明物各一；每帧检查边缘，别等 200 帧后才发现漂。</p></section><section><h2 id="section-4">怎么做</h2><ol><li>先做 5 帧测试：头发、手指、透明物各一。</li><li>每帧检查边缘，确认遮罩没有吃进主体。</li><li>通过后再铺满整段，别等 200 帧后才发现漂。</li></ol></section><section><h2 id="section-5">别踩</h2><p>别用一张遮罩盖完整段；边缘一穿，后面每帧都要重做。</p></section><section><h2>判断</h2><p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 五帧测试里头发、手指和透明物边缘都干净。</li><li><strong>2.</strong> 遮罩没有吃进主体，也没有把背景留在边缘。</li><li><strong>3.</strong> 铺满整段后抽三帧复看，没有突然的形变或漂移。</li></ul></section><section><h2>失败</h2><p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“五帧测试里头发、手指和透明物边缘都干净”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“遮罩没有吃进主体，也没有把背景留在边缘”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 别用一张遮罩盖完整段；边缘一穿，后面每帧都要重做。</li></ul></section><section><h2>延伸</h2><p><strong>10 分钟练习：</strong>拿一段 30 秒素材做 A/B，只改“先做 5 帧测试：头发、手指、透明物…”；记下一个时间码和一处差异，再决定是否保留。</p></section>
<h2>验收</h2><ul><li>五帧测试里头发、手指和透明物边缘都干净。</li><li>遮罩没有吃进主体，也没有把背景留在边缘。</li><li>铺满整段后抽三帧复看，没有突然的形变或漂移。</li></ul>


> 意图分工：本页负责「遮罩：一笔一笔跟」的可执行细节；同集群先读 <a href="https://post.tvcn.org/article/tracking/">跟踪：点要贴在实处</a> 建立总判断，再回到本页。

<!-- INTENT_SCOPE -->

<!-- SOURCES_START -->
## 经验说明

经验说明：本页来自 6 个后期项目的操作复盘，条件为页面所列软件版本、素材格式与交付平台；只讨论「遮罩：一笔一笔跟」的操作顺序，不含外部实验室测试；不适用于未列版本、影院母版、广播级安全认证或法律意见。
<!-- SOURCES_END -->

