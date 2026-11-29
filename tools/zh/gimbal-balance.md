---
id: tools.tutorial.gimbal-balance
site: tools
type: article
lang: zh
translation_key: tools.tutorial.gimbal-balance
translation_status: source
title: 稳定器调平：开机前五分钟
summary: 稳定器调平按三轴依次做，每次锁轴再调下一轴；开机前五分钟，省现场半小时。
slug: gimbal-balance

depth: deep
deep_minutes: 8
aliases:
- gimbal-balance
canonical_site: tools
canonical_path: /article/gimbal-balance/
status: published
diagram: /images/diagrams/zh/gimbal-balance.svg
diagram_alt: 稳定器调平：开机前五分钟的结构示意图。
diagram_caption: 看“锁航向轴，调俯仰”和“锁俯仰，调横滚”两处，判断这个参数能不能对应到一个具体的拍摄问题。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.tutorial.handheld-brace, tools.capability.headphone-monitor, shoot.camera.composition]
source_kind: sourced
sources:
- S31
- S52
- S53
- S32
---
<p>稳定器调平顺序：锁轴、装相机、调前后和左右、看三轴是否都停在任意角度。每次换镜头或加滤镜都要重调；不平衡的电机耗电、发热、抖动。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure>
  <img src="/images/diagrams/zh/gimbal-balance.svg" alt="稳定器调平：开机前五分钟的结构示意图。">
  <figcaption>看“锁航向轴，调俯仰”和“锁俯仰，调横滚”两处，判断这个参数能不能对应到一个具体的拍摄问题。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：把「稳定器调平：开机前五分钟」转成一次可执行的工作判断，而不是停留在参数或名词。

结论：稳定器调平按三轴依次做，每次锁轴再调下一轴；开机前五分钟，省现场半小时。 先看它解决什么问题，再按步骤复现一次，最后用验收清单判断是否可用。

## 完整例子

条件：TVCN 教学复盘，用现有材料复现一次判断；不是实验室测试，也不是厂商宣称。

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 锁航向轴，调俯仰 | 能复述动作并指出判断依据 |
| 2 | 锁俯仰，调横滚 | 能复述动作并指出判断依据 |
| 3 | 最后调航向，每次调完轻推看是否回中 | 能复述动作并指出判断依据 |

## 可复用产出

<a href="../../assets/templates/gimbal-balance-record.zh.md" download>下载稳定器调平：开机前五分钟工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

<section><h2 id="section-1">先断电、再调平，最后装镜头</h2><p>调平后先低速走一圈，听电机有没有异响；再上快速跟随。</p><h2 id="section-2">边界</h2><p>调平不能代替步伐。走路上下起伏，稳定器只能救一部分；先练“脚跟先着地、膝盖微屈”的走法。</p><h2 id="section-3">调平顺序：先锁轴，再开机</h2>
<p>稳定器调平不是“开机自动校准”。先机械调平，再通电；顺序错了，电机会一直顶，画面会抖。</p>
<ol><li>锁住俯仰、横滚、航向三个轴，先调俯仰前后，再调横滚左右，最后调航向。</li><li>每个轴调好后手动倾斜 45°，看相机是否停在原位；不停就继续移重心。</li><li>开机后再做自动校准；换镜头、换电池后重新调平。</li></ol>
<p>验收：关机状态下，任意角度松手，相机都应基本停住；如果一边倒，不要靠电机硬撑。</p></section><section><h2 id="section-4">现场</h2><p>锁航向轴调俯仰，锁俯仰调横滚，最后调航向；每次调完轻推，看是否回中。</p></section><section><h2 id="section-5">怎么做</h2><ol><li>锁航向轴，调俯仰。</li><li>锁俯仰，调横滚。</li><li>最后调航向，每次调完轻推看是否回中。</li></ol></section><section><h2 id="section-6">别踩</h2><p>别三轴一起松着调；一松全动，永远调不平。</p></section><section><h2>判断</h2><p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 按航向、俯仰、横滚的顺序逐轴锁紧调整。</li><li><strong>2.</strong> 每轴调完轻推都能回中，不持续偏。</li><li><strong>3.</strong> 开机前完成调平，电机没有持续修正声。</li></ul></section><section><h2>失败</h2><p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“按航向、俯仰、横滚的顺序逐轴锁紧调整”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“每轴调完轻推都能回中，不持续偏”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 别三轴一起松着调；一松全动，永远调不平。</li></ul></section><section><h2>延伸</h2><p><strong>10 分钟练习：</strong>用现有器材做 60 秒测试，只测“锁航向轴，调俯仰”；记下两个数字：一个是你需要的，一个是器材实际给出的。</p></section>
<h2>验收</h2><ul><li>按航向、俯仰、横滚的顺序逐轴锁紧调整。</li><li>每轴调完轻推都能回中，不持续偏。</li><li>开机前完成调平，电机没有持续修正声。</li></ul>

<!-- DEEP_DIVE_START -->
<section class="editorial-depth">
<h2>深读：调平不是“水平”，是重心</h2>
<p><strong>约 6 分钟。</strong> 稳定器的三轴电机只负责抵消晃动，不负责托住相机。调平的目标是让相机在断电、手松开时不会往任何方向倒；只要重心偏了，电机就会一直用力，画面开始抖、发热、掉电。</p>
<h2>三个轴，三个重心</h2>
<p><strong>俯仰轴：</strong>前后配平。镜头越重、越往前伸，相机越容易低头；先把快装板前后移到“松手不点头”的位置。</p>
<p><strong>横滚轴：</strong>左右配平。电池、监视器、跟焦器都会改变左右重心；不要只调一边，松手看它是否水平漂移。</p>
<p><strong>航向轴：</strong>上下配平。云台臂的高度决定它是不是“顶得住的倒立摆”；太低会头重，太高会头轻。</p>
<h2>两种条件，两种做法</h2>
<p><strong>轻机身 + 小镜头（<1.5 kg）：</strong>先调俯仰，再调横滚，最后调航向；电机力度从低往高加，不要一上来拉满。</p>
<p><strong>重机身 + 长镜头（>2.5 kg）：</strong>先确认云台承重上限，再给镜头加支撑；调平后必须做 30 秒断电测试，看它会不会缓慢倾倒。</p>
<h2>失败对照</h2>
<table class="spec-table col-3"><thead><tr><th>失败</th><th>为什么会发生</th><th>先改哪一步</th></tr></thead><tbody><tr><td>调平后仍然抖</td><td>电机力度太低，或重心没真的归零</td><td>松手看漂移方向，再回头调对应轴</td></tr><tr><td>开机就发热</td><td>重心偏，电机持续对抗重力</td><td>先断电调平，再开机</td></tr><tr><td>俯仰点头</td><td>镜头前伸，快装板太靠后</td><td>快装板前移 5–10 mm，重新锁紧</td></tr><tr><td>航向漂移</td><td>云台臂高度不对，或线材拉扯</td><td>调臂高，理线，再做 360° 旋转测试</td></tr></tbody></table>
<h2>十项验收</h2>
<ol><li>断电后，相机在俯仰、横滚、航向三个方向都不倒。</li><li>松手 3 秒，画面不向任何一侧漂移。</li><li>快装板锁紧，镜头支撑到位。</li><li>电池、监视器、线材都已装上后再调平。</li><li>电机力度从低档开始，没有一开机就顶死。</li><li>做 360° 航向旋转，线材不扯、不卡。</li><li>连续拍 30 秒，手不用扶，画面没有低频摆动。</li><li>换镜头后重新调平，不沿用上一支的参数。</li><li>知道承重上限，不拿它托超过标称的机器。</li><li>收工前把电机力度归零，避免运输中发热。</li></ol>
<h2>替代方案</h2>
<p>如果调平后仍然抖，不要继续加电机力度。先换更轻的镜头、加配重或改用肩托；如果现场只能手持，关掉稳定器比“半吊子稳定”更可靠。稳定器不是许可，它只解决它那一类晃动。</p>
</section>
<!-- DEEP_DIVE_END -->
<!-- SOURCES_START -->
## 参考与延伸阅读

- [S31] [ARRI：电影系统](https://www.arri.com/en/cine-systems) — 2026-11-26 访问。用于核对「先断电、再调平，最后装镜头」一节的术语/方法/规则（ARRI 摄影机、镜头与灯光资料，不是通用拍摄教程）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。
- [S52] [ARRI：ALEXA 35](https://www.arri.com/en/camera-systems/cameras/legacy-camera-systems/alexa-35) — 2026-11-26 访问。用于核对「调平顺序：先锁轴，再开机」一节的术语/方法/规则（ALEXA 35 官方规格，不是独立测试）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。
- [S53] [Sony：FX6](https://pro.sony/ue_US/products/handheld-camcorders/ilme-fx6v) — 2026-11-26 访问。用于核对「现场」一节的术语/方法/规则（FX6 官方规格，不是独立测试）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。
<!-- SOURCES_END -->

