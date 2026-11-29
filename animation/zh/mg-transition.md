---
id: animation.motion-graphics.mg-transition
site: animation
type: article
lang: zh
translation_key: animation.motion-graphics.mg-transition
translation_status: source
title: 图形转场：形状接形状
summary: 图形转场让一个形状变成另一个形状，别用白闪或随便推拉。
slug: mg-transition
aliases:
- mg-transition
canonical_site: animation
canonical_path: /article/mg-transition/
status: published
diagram: /images/diagrams/zh/mg-transition.svg
diagram_alt: 图形转场：形状接形状的结构示意图。
diagram_caption: 看“选一个形状：圆变方、线变箭头”和“用 8 到 12 帧完成变形”两处，判断前景、中景、背景的速度差能不能在一次移动里看出来。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 动画组
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [animation.motion-graphics.mg-typography, animation.3d.modeling, formats.documentary.documentary-template]
source_kind: sourced
sources:
- S59
- S62
- S63
---
<p>动态图形转场不是加一个花哨划像。它要把上一段的信息带到下一段：一个圆变成图表、一条线变成时间轴、一个词拆成新词。转场结束，观众应该多知道一件事。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure>
  <img src="/images/diagrams/zh/mg-transition.svg" alt="图形转场：形状接形状的结构示意图。">
  <figcaption>看“选一个形状：圆变方、线变箭头”和“用 8 到 12 帧完成变形”两处，判断前景、中景、背景的速度差能不能在一次移动里看出来。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：把「图形转场：形状接形状」转成一次可执行的工作判断，而不是停留在参数或名词。

结论：图形转场让一个形状变成另一个形状，别用白闪或随便推拉。 先看它解决什么问题，再按步骤复现一次，最后用验收清单判断是否可用。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：选一个形状：圆变方、线变箭头；用 8 到 12 帧完成，别用白闪 | 转场不能掩盖结构问题。两段内容没有关系，再顺的转场也只是拖延；先删一段，再谈过渡 |
| 现场条件 | 现场做法：选一个形状：圆变方、线变箭头 | 别用白闪和推拉当万能转场；形状接不上，观众就断片 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

## 完整例子

条件：TVCN 教学复盘，用现有材料复现一次判断；不是实验室测试，也不是厂商宣称。

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 选一个形状：圆变方、线变箭头 | 能复述动作并指出判断依据 |
| 2 | 用 8 到 12 帧完成变形 | 能复述动作并指出判断依据 |
| 3 | 不要用白闪，前后信息要能接上 | 能复述动作并指出判断依据 |

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 结论适用范围不清 | 回到来源块核对适用边界 | 只引用可确认的部分 | 能说出结论的适用范围 |
| 现场条件变化时 | 停止类比，先确认设备与场景 | 换一个更小的观察点 | 现象可以被第二个人复述 |
| 关键判据无法复现 | 核对设备与场景再重测 | 降低一档配置重测 | 验收清单逐条通过 |

## 可复用产出

<a href="../../assets/templates/mg-transition-record.zh.md" download>下载图形转场：形状接形状工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

<section><h2 id="section-1">转场要“带信息”，不是遮丑</h2><p>先写“从什么变到什么”，再做动画；不要让软件预设决定内容。</p><h2 id="section-2">边界</h2><p>转场不能掩盖结构问题。两段内容没有关系，再顺的转场也只是拖延；先删一段，再谈过渡。</p></section><section><h2 id="section-3">现场</h2><p>选一个形状：圆变方、线变箭头；用 8 到 12 帧完成，别用白闪。</p></section><section><h2 id="section-4">怎么做</h2><ol><li>选一个形状：圆变方、线变箭头。</li><li>用 8 到 12 帧完成变形。</li><li>不要用白闪，前后信息要能接上。</li></ol></section><section><h2 id="section-5">别踩</h2><p>别用白闪和推拉当万能转场；形状接不上，观众就断片。</p></section><section><h2>判断</h2><p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 转场前后是同一个形状在变形，不是硬切。</li><li><strong>2.</strong> 变形在 8 到 12 帧内完成，速度可读。</li><li><strong>3.</strong> 拿掉白闪后信息仍能接上，观众知道到了哪里。</li></ul></section><section><h2>失败</h2><p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“转场前后是同一个形状在变形，不是硬切”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“变形在 8 到 12 帧内完成，速度可读”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 别用白闪和推拉当万能转场；形状接不上，观众就断片。</li></ul></section><section><h2>延伸</h2><p><strong>10 分钟练习：</strong>用 24 fps 画 3 个关键帧，只改“用 8 到 12 帧完成变形”，导出 2 秒；如果重量仍读不出来，先加预备帧，不要加模糊。</p></section>
<h2>验收</h2><ul><li>转场前后是同一个形状在变形，不是硬切。</li><li>变形在 8 到 12 帧内完成，速度可读。</li><li>拿掉白闪后信息仍能接上，观众知道到了哪里。</li></ul>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S59] [Adobe：After Effects 官方指南](https://helpx.adobe.com/after-effects/user-guide.html) — 2026-11-26 访问。用于核对「转场要“带信息”，不是遮丑」一节的术语/方法/规则（After Effects 官方指南，不是合成美学结论）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。
- [S62] [Blender：官方手册](https://docs.blender.org/manual/en/latest/) — 2026-11-26 访问。用于核对「现场」一节的术语/方法/规则（Blender 官方手册，不是行业流程标准）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。
<!-- SOURCES_END -->

