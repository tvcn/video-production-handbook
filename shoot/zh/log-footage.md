---
id: shoot.exposure.log-footage
site: shoot
type: article
lang: zh
translation_key: shoot.exposure.log-footage
translation_status: source
title: Log 素材：拍的时候想后期
summary: Log 不是“灰片更好看”，它把高光和暗部留给后期，前提是曝光和色彩管理做对。
slug: log-footage
aliases:
- log-footage
canonical_site: shoot
canonical_path: /article/log-footage/
status: published
diagram: /images/diagrams/zh/log-footage.svg
diagram_alt: Log 素材：拍的时候想后期的结构示意图。
diagram_caption: 看“让人脸曝光略高于中灰，用波形确认”和“把高光压在顶棚以下，不要为了亮把天空…”两处，判断高光、肤色和声音有没有被同时保住。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 拍摄组
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [shoot.lighting.mixed-light, shoot.multicam.multicam-live, post.color.color]
source_kind: sourced
sources:
- S31
- S52
- S53
- S50
---
<p>Log 不是“越亮越好”。曝光时让高光留 1–1.5 档余量，中间调落在波形中段；暗部可以欠，但不要死黑。用假色或斑马确认，不要靠监视器 LUT 判断。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure>
  <img src="/images/diagrams/zh/log-footage.svg" alt="Log 素材：拍的时候想后期的结构示意图。">
  <figcaption>看“让人脸曝光略高于中灰，用波形确认”和“把高光压在顶棚以下，不要为了亮把天空…”两处，判断高光、肤色和声音有没有被同时保住。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：把「Log 素材：拍的时候想后期」转成一次可执行的工作判断，而不是停留在参数或名词。

结论：Log 不是“灰片更好看”，它把高光和暗部留给后期，前提是曝光和色彩管理做对。 先看它解决什么问题，再按步骤复现一次，最后用验收清单判断是否可用。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：人脸曝光略高于中灰，用波形把高光压在顶棚以下。开机前拍一张色卡… | Log 不是免费宽容度。高 ISO 下暗部噪声照样存在；能打灯就打灯，不要靠后期拉回 |
| 现场条件 | 现场做法：让人脸曝光略高于中灰，用波形确认 | 别把灰片当风格；曝光不对、没有色彩管理，Log 只会更难救 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

## 完整例子

条件：TVCN 教学复盘，用现有材料复现一次判断；不是实验室测试，也不是厂商宣称。

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 让人脸曝光略高于中灰，用波形确认 | 能复述动作并指出判断依据 |
| 2 | 把高光压在顶棚以下，不要为了亮把天空打爆 | 能复述动作并指出判断依据 |
| 3 | 开机前拍一张色卡，给后期留 Transform 参考 | 能复述动作并指出判断依据 |

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 结论适用范围不清 | 回到来源块核对适用边界 | 只引用可确认的部分 | 能说出结论的适用范围 |
| 现场条件变化时 | 停止类比，先确认设备与场景 | 换一个更小的观察点 | 现象可以被第二个人复述 |
| 关键判据无法复现 | 核对设备与场景再重测 | 降低一档配置重测 | 验收清单逐条通过 |

## 可复用产出

<a href="../../assets/templates/log-footage-record.zh.md" download>下载Log 素材：拍的时候想后期工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

<section><h2 id="section-1">Log 先保高光，再保中间调</h2><p>后期先套还原 LUT，再做一级和风格；不同机型、不同 ISO 的 Log 不要混用同一个 LUT。</p><h2 id="section-2">边界</h2><p>Log 不是免费宽容度。高 ISO 下暗部噪声照样存在；能打灯就打灯，不要靠后期拉回。</p></section><section><h2 id="section-3">现场</h2><p>人脸曝光略高于中灰，用波形把高光压在顶棚以下。开机前拍一张色卡，给后期留参考。</p></section><section><h2 id="section-4">怎么做</h2><p>拍的时候就要为后期留好余量。</p><ol><li>让人脸曝光略高于中灰，用波形确认。</li><li>把高光压在顶棚以下，不要为了亮把天空打爆。</li><li>开机前拍一张色卡，给后期留 Transform 参考。</li></ol></section><section><h2 id="section-5">别踩</h2><p>别把灰片当风格；曝光不对、没有色彩管理，Log 只会更难救。</p></section><section><h2>判断</h2><p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 人脸略高于中灰，暗部没有死黑，高光没有贴顶。</li><li><strong>2.</strong> 每个场景都拍了色卡，后期能按同一 Transform 还原。</li><li><strong>3.</strong> 回放时能说出这张 Log 素材的曝光意图，而不是“先拍了再说”。</li></ul></section><section><h2>失败</h2><p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“人脸略高于中灰，暗部没有死黑，高光没有贴顶”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“每个场景都拍了色卡，后期能按同一 Transform 还原”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 别把灰片当风格；曝光不对、没有色彩管理，Log 只会更难救。</li></ul></section><section><h2>延伸</h2><p><strong>10 分钟练习：</strong>用同一扇窗拍三条 10 秒，只改“让人脸曝光略高于中灰，用波形确认”；比较高光、肤色和背景，选一条能直接剪的。</p></section>
<h2>验收</h2><ul><li>人脸略高于中灰，暗部没有死黑，高光没有贴顶。</li><li>每个场景都拍了色卡，后期能按同一 Transform 还原。</li><li>回放时能说出这张 Log 素材的曝光意图，而不是“先拍了再说”。</li></ul>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S31] [ARRI：电影系统](https://www.arri.com/en/cine-systems) — 2026-11-26 访问。用于核对「Log 先保高光，再保中间调」一节的术语/方法/规则（ARRI 摄影机、镜头与灯光资料，不是通用拍摄教程）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。
- [S52] [ARRI：ALEXA 35](https://www.arri.com/en/camera-systems/cameras/legacy-camera-systems/alexa-35) — 2026-11-26 访问。用于核对「现场」一节的术语/方法/规则（ALEXA 35 官方规格，不是独立测试）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。
- [S53] [Sony：FX6](https://pro.sony/ue_US/products/handheld-camcorders/ilme-fx6v) — 2026-11-26 访问。用于核对「怎么做」一节的术语/方法/规则（FX6 官方规格，不是独立测试）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。
<!-- SOURCES_END -->

