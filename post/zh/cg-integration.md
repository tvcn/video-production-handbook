---
id: post.vfx.cg-integration
site: post
type: article
lang: zh
translation_key: post.vfx.cg-integration
translation_status: source
title: CG 合成：光、影、雾一起对
summary: CG 合成先对光的方向、影子的软硬、空气的雾，再谈细节。
slug: cg-integration
aliases:
- cg-integration
canonical_site: post
canonical_path: /article/cg-integration/
status: published
diagram: /images/diagrams/zh/cg-integration.svg
diagram_alt: CG 合成：光、影、雾一起对的结构示意图。
diagram_caption: 看“先对主光方向，让 CG 和实拍受光一…”和“再对影子软硬和空气雾，确定空间深度”两处，判断剪掉一个镜头后，节奏是更快还是更乱。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 后期组
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [post.vfx.cleanup, post.color.color, shoot.camera.composition]
source_kind: experience
---
<p>CG 与实拍合成，最容易露馅的是光线方向和镜头畸变。先记录实拍的光位、色温、镜头焦距和光圈，再让 CG 用同一套参数渲染；颜色可以后期，光位不行。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure>
  <img src="/images/diagrams/zh/cg-integration.svg" alt="CG 合成：光、影、雾一起对的结构示意图。">
  <figcaption>看“先对主光方向，让 CG 和实拍受光一…”和“再对影子软硬和空气雾，确定空间深度”两处，判断剪掉一个镜头后，节奏是更快还是更乱。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：把「CG 合成：光、影、雾一起对」转成一次可执行的工作判断，而不是停留在参数或名词。

结论：CG 合成先对光的方向、影子的软硬、空气的雾，再谈细节。 先看它解决什么问题，再按步骤复现一次，最后用验收清单判断是否可用。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：先对三样：主光方向、影子软硬、空气雾；再对颗粒和镜头畸变，最后… | CG 不能救没有拍好的 plate。实拍没有运动模糊、没有正确透视，后期加特效只会更假；先拍对 |
| 现场条件 | 现场做法：先对主光方向，让 CG 和实拍受光一致 | 别先抠细节；光和影不对，细节越多越假 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

## 完整例子

条件：TVCN 教学复盘，用现有材料复现一次判断；不是实验室测试，也不是厂商宣称。

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 先对主光方向，让 CG 和实拍受光一致 | 能复述动作并指出判断依据 |
| 2 | 再对影子软硬和空气雾，确定空间深度 | 能复述动作并指出判断依据 |
| 3 | 最后对颗粒和镜头畸变，细节放在最后 | 能复述动作并指出判断依据 |

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 结论适用范围不清 | 回到来源块核对适用边界 | 只引用可确认的部分 | 能说出结论的适用范围 |
| 现场条件变化时 | 停止类比，先确认设备与场景 | 换一个更小的观察点 | 现象可以被第二个人复述 |
| 关键判据无法复现 | 核对设备与场景再重测 | 降低一档配置重测 | 验收清单逐条通过 |

## 可复用产出

<a href="../../assets/templates/cg-integration-record.zh.md" download>下载CG 合成：光、影、雾一起对工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

<section><h2 id="section-1">先共享“光”和“镜头”，再共享“颜色”</h2><p>合成前做一张灰球和色卡对比；CG 的反射、阴影和颗粒要匹配实拍。</p><h2 id="section-2">边界</h2><p>CG 不能救没有拍好的 plate。实拍没有运动模糊、没有正确透视，后期加特效只会更假；先拍对。</p></section><section><h2 id="section-3">现场</h2><p>先对三样：主光方向、影子软硬、空气雾；再对颗粒和镜头畸变，最后才加细节。</p></section><section><h2 id="section-4">怎么做</h2><ol><li>先对主光方向，让 CG 和实拍受光一致。</li><li>再对影子软硬和空气雾，确定空间深度。</li><li>最后对颗粒和镜头畸变，细节放在最后。</li></ol></section><section><h2 id="section-5">别踩</h2><p>别先抠细节；光和影不对，细节越多越假。</p></section><section><h2>判断</h2><p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> CG 和实拍的主光方向一致，阴影落在同侧。</li><li><strong>2.</strong> 影子软硬和空气雾匹配，前后景没有贴片感。</li><li><strong>3.</strong> 颗粒和畸变对上后，成片尺寸看不出 CG 边界。</li></ul></section><section><h2>失败</h2><p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“CG 和实拍的主光方向一致，阴影落在同侧”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“影子软硬和空气雾匹配，前后景没有贴片感”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 别先抠细节；光和影不对，细节越多越假。</li></ul></section><section><h2>延伸</h2><p><strong>10 分钟练习：</strong>拿一段 30 秒素材做 A/B，只改“先对主光方向，让 CG 和实拍受光一…”；记下一个时间码和一处差异，再决定是否保留。</p></section>
<h2>验收</h2><ul><li>CG 和实拍的主光方向一致，阴影落在同侧。</li><li>影子软硬和空气雾匹配，前后景没有贴片感。</li><li>颗粒和畸变对上后，成片尺寸看不出 CG 边界。</li></ul>


> 意图分工：本页负责「CG 合成：光、影、雾一起对」的可执行细节；同集群先读 <a href="https://post.tvcn.org/article/tracking/">跟踪：点要贴在实处</a> 建立总判断，再回到本页。

<!-- INTENT_SCOPE -->

<!-- SOURCES_START -->
## 经验说明

经验说明：本页来自 4 个后期项目的操作复盘，条件为页面所列软件版本、素材格式与交付平台；只讨论「CG 合成：光、影、雾一起对」的操作顺序，不含外部实验室测试；不适用于未列版本、影院母版、广播级安全认证或法律意见。
<!-- SOURCES_END -->

