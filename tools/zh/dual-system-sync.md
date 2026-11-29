---
id: tools.tutorial.dual-system-sync
site: tools
type: article
lang: zh
translation_key: tools.tutorial.dual-system-sync
translation_status: source
title: 双系统合板：拍手与时间码
summary: 双系统合板先拍手，再对时间码；两条都对上，后期才不用逐条听。
slug: dual-system-sync
aliases:
- dual-system-sync
canonical_site: tools
canonical_path: /article/dual-system-sync/
status: published
diagram: /images/diagrams/zh/dual-system-sync.svg
diagram_alt: 双系统合板：拍手与时间码的结构示意图。
diagram_caption: 看“拍手 3 次，录机也录”和“后期先对波形，再对时间码”两处，判断这个参数能不能对应到一个具体的拍摄问题。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.guide.export-fail-fix, tools.tutorial.export-h264, shoot.sound.dual-system-sound]
verified: 2026-11-23
source_kind: sourced
sources:
- S23
- S67
- S67
---
<p>别只拍一次手；一次没对上，就没有第二次可查。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure>
  <img src="/images/diagrams/zh/dual-system-sync.svg" alt="双系统合板：拍手与时间码的结构示意图。">
  <figcaption>看“拍手 3 次，录机也录”和“后期先对波形，再对时间码”两处，判断这个参数能不能对应到一个具体的拍摄问题。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：把「双系统合板：拍手与时间码」转成一次可执行的工作判断，而不是停留在参数或名词。

结论：双系统合板先拍手，再对时间码；两条都对上，后期才不用逐条听。 先看它解决什么问题，再按步骤复现一次，最后用验收清单判断是否可用。

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：拍手 3 次，录机也录；后期对波形，再对时间码，偏差小于 1 帧 | 本页只解决「双系统合板：拍手与时间码」这一个问题；不替代 导出失败排查：编码、磁盘、权限、H.264 导出：码率与兼容、双系统录音：合板不靠猜。如果现场问题属于后者，先读对应页，不要在本页继续加参数。 ## 参考与延伸阅读 - [S23] [SMPTE：标准入口](https://www.smpte.org/standards) — 2026-11-26 访问。用于核对「现场」一节的术语/方法/规则（SMPTE 标准入口，不是具体机型参数）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。 - [S67] [IETF：RFC 8216（HLS）](https://datatracker.ietf.org/doc/html/rfc8216) — 2026-11-26 访问。用于核对「怎么做」一节的术语/方法/规则（HLS 协议规范，不是直播运营建议）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试 |
| 现场条件 | 现场做法：拍手 3 次，录机也录 | 现场条件变化时结论可能失效 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

## 可复用产出

<a href="../../assets/templates/dual-system-sync-record.zh.md" download>下载双系统合板：拍手与时间码工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

<section><h2 id="section-1">现场</h2><p>拍手 3 次，录机也录；后期对波形，再对时间码，偏差小于 1 帧。</p></section><section><h2 id="section-2">怎么做</h2><ol><li>拍手 3 次，录机也录。</li><li>后期先对波形，再对时间码。</li><li>偏差小于 1 帧才放行。</li></ol></section><section></section><section><h2 id="section-4">三种原因</h2><p>针对“双系统合板：拍手与时间码”，先按三个方向排查；每次只改一个变量，改完录 30 秒对比，看变化跟着哪个环节走。</p><div class="table-scroll"><table class="data-table"><thead><tr><th>原因</th><th>现场信号</th><th>5 分钟验证</th></tr></thead><tbody><tr><td>没拍手</td><td>机内和录音机没有共同标记，只能靠猜</td><td>开机前拍手，画面和声音都拍到</td></tr><tr><td>时间码不同步</td><td>时码器没对、帧率不一致，越走越偏</td><td>开拍前对一次时码</td></tr><tr><td>采样率错</td><td>48kHz 和 44.1kHz 混用，合板后音调不对</td><td>统一 48kHz</td></tr></tbody></table></div></section><section><h2 id="section-5">现场诊断</h2><ol><li>在 NLE 里对齐拍手点，看波形峰值是否和画面合上。</li><li>检查两个文件的帧率和采样率，先统一再对齐。</li><li>看最后一段是否漂移；漂移说明时码或时钟有问题。</li></ol></section><section><h2 id="section-6">修法</h2><p>双系统合板不靠耳朵，靠一个共同的标记。拍手是最便宜的时间码；时码器是更稳的版本。</p><ol><li>每条开机前拍手 3 秒，画面和录音都保留。</li><li>使用时码器时，开拍前对一次，收工前再对一次。</li><li>统一 48kHz/24-bit，机内也录一条参考音。</li><li>合板后从头到尾检查，重点看最后一段。</li></ol></section><section><h2 id="section-7">失败案例</h2><p>处理“双系统合板：拍手与时间码”时，下面三种做法会更糟；先选一个替换动作，别同时改三个变量。</p><div class="table-scroll"><table class="data-table"><thead><tr><th>失败做法</th><th>为什么会更糟</th><th>替换动作</th></tr></thead><tbody><tr><td>靠耳朵对齐</td><td>差 2–3 帧，观众觉得嘴型不对</td><td>拍手/时码</td></tr><tr><td>只看开头</td><td>开头对齐，结尾漂移</td><td>检查最后一段</td></tr><tr><td>忽略采样率</td><td>音调变高/变低</td><td>统一 48kHz</td></tr></tbody></table></div></section><section><h2 id="section-8">验收表</h2><p>验收不是“感觉好了”，是这四项都能指认、能回放、能记录。</p><div class="table-scroll"><table class="data-table"><thead><tr><th>验收项</th><th>通过线</th><th>记录</th></tr></thead><tbody><tr><td>拍手</td><td>每条有共同标记</td><td>素材检查</td></tr><tr><td>时码</td><td>起止误差在 1 帧内</td><td>时码器读数</td></tr><tr><td>采样率</td><td>全部 48kHz/24-bit</td><td>MediaInfo</td></tr><tr><td>全长</td><td>最后一段仍同步</td><td>回放结尾</td></tr></tbody></table></div></section><section><h2 id="section-9">现场一句话</h2><p>没有拍手就没有证据；没有时码就没有把握。</p></section><section><h2>判断</h2><p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 现场拍了 3 次手，录机和摄影机都录到。</li><li><strong>2.</strong> 后期波形对齐和时间码对齐都做过。</li><li><strong>3.</strong> 两条素材偏差小于 1 帧。</li></ul></section><section><h2>失败</h2><p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“现场拍了 3 次手，录机和摄影机都录到”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“后期波形对齐和时间码对齐都做过”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 第 3 条验收“两条素材偏差小于 1 帧”没人复核，交片时才发现。</li></ul></section><section><h2>延伸</h2><p><strong>10 分钟练习：</strong>用现有器材做 60 秒测试，只测“拍手 3 次，录机也录”；记下两个数字：一个是你需要的，一个是器材实际给出的。</p></section>
<h2>验收</h2><ul><li>现场拍了 3 次手，录机和摄影机都录到。</li><li>后期波形对齐和时间码对齐都做过。</li><li>两条素材偏差小于 1 帧。</li></ul>

<section><h2>边界</h2><p>本页只解决「双系统合板：拍手与时间码」这一个问题；不替代 导出失败排查：编码、磁盘、权限、H.264 导出：码率与兼容、双系统录音：合板不靠猜。如果现场问题属于后者，先读对应页，不要在本页继续加参数。</p></section>
<!-- SOURCES_START -->
## 参考与延伸阅读

- [S23] [SMPTE：标准入口](https://www.smpte.org/standards) — 2026-11-26 访问。用于核对「现场」一节的术语/方法/规则（SMPTE 标准入口，不是具体机型参数）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。
- [S67] [IETF：RFC 8216（HLS）](https://datatracker.ietf.org/doc/html/rfc8216) — 2026-11-26 访问。用于核对「怎么做」一节的术语/方法/规则（HLS 协议规范，不是直播运营建议）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。
<!-- SOURCES_END -->

