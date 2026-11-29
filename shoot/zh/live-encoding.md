---
id: shoot.live.live-encoding
site: shoot
type: article
lang: zh
translation_key: shoot.live.live-encoding
translation_status: source
title: 直播编码：码率、推流、备份
summary: 直播编码先算上行带宽，再定码率；永远留一条本地录制备份。
slug: live-encoding
aliases:
- live-encoding
canonical_site: shoot
canonical_path: /article/live-encoding/
status: published
diagram: /images/diagrams/zh/live-encoding.svg
diagram_alt: 直播编码：码率、推流、备份的结构示意图。
diagram_caption: 看“测上传速度，目标码率的 1.5 倍才…”和“设主推流、热点备份，同时本地录一份高…”两处，判断高光、肤色和声音有没有被同时保住。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 拍摄组
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [shoot.exposure.log-footage, shoot.lighting.mixed-light, post.color.color]
source_kind: sourced
sources:
- S67
- S28
- S23
- S28
---
<p>码率按上传带宽的 70% 设，留余量；关键帧间隔 2 秒，音频 128–192 kbps。分辨率高但码率不够，运动画面会糊成块；宁可 720p 稳，不要 4K 卡。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure>
  <img src="/images/diagrams/zh/live-encoding.svg" alt="直播编码：码率、推流、备份的结构示意图。">
  <figcaption>看“测上传速度，目标码率的 1.5 倍才…”和“设主推流、热点备份，同时本地录一份高…”两处，判断高光、肤色和声音有没有被同时保住。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：先测上传速度：要达到目标码率的 1.5 倍才留得出余量。设主推… | 直播不是录播。不能靠后期补，所有信息要一次说清；字幕和图表要提前准备，不要现场找 |
| 现场条件 | 现场做法：测上传速度，目标码率的 1.5 倍才安全 | 别只推一路、别把直播当一次性；断流比画质差更致命 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

## 完整例子

条件：TVCN 教学复盘，用现有材料复现一次判断；不是实验室测试，也不是厂商宣称。

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 测上传速度，目标码率的 1.5 倍才安全 | 能复述动作并指出判断依据 |
| 2 | 设主推流、热点备份，同时本地录一份高码率 | 能复述动作并指出判断依据 |
| 3 | 彩排一次断网切换，记录断流时间和恢复步骤 | 能复述动作并指出判断依据 |

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 结论适用范围不清 | 回到来源块核对适用边界 | 只引用可确认的部分 | 能说出结论的适用范围 |
| 现场条件变化时 | 停止类比，先确认设备与场景 | 换一个更小的观察点 | 现象可以被第二个人复述 |
| 关键判据无法复现 | 核对设备与场景再重测 | 降低一档配置重测 | 验收清单逐条通过 |

## 可复用产出

<a href="../../assets/templates/live-encoding-record.zh.md" download>下载直播编码：码率、推流、备份工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

<section><h2 id="section-1">直播先保“不断”，再保“好看”</h2><p>开播前测 10 分钟：丢帧、延迟、声音同步、备用网络。不要用主网络开播才发现上传不够。</p><h2 id="section-2">边界</h2><p>直播不是录播。不能靠后期补，所有信息要一次说清；字幕和图表要提前准备，不要现场找。</p></section><section><h2 id="section-3">现场</h2><p>先测上传速度：要达到目标码率的 1.5 倍才留得出余量。设主推流和热点备份，同时本地录一份高码率。</p></section><section><h2 id="section-4">怎么做</h2><ol><li>测上传速度，目标码率的 1.5 倍才安全。</li><li>设主推流、热点备份，同时本地录一份高码率。</li><li>彩排一次断网切换，记录断流时间和恢复步骤。</li></ol></section><section><h2 id="section-5">别踩</h2><p>别只推一路、别把直播当一次性；断流比画质差更致命。</p></section><section><h2>判断</h2><p>这一页的判断只看三条可观察的验收，不靠口号：</p><ul><li><strong>1.</strong> 上行带宽至少是目标码率的 1.5 倍，余量有记录。</li><li><strong>2.</strong> 主推流断掉时，热点备份和本地录制都还能工作。</li><li><strong>3.</strong> 彩排记录里能查到断流时间、原因和恢复用了多久。</li></ul></section><section><h2>失败</h2><p>下面任一条出现，先停，不要靠后期补：</p><ul><li><strong>1.</strong> 只做到“上行带宽至少是目标码率的 1.5 倍，余量有记录”的形式，换一个机位或场景就重现不了。</li><li><strong>2.</strong> 把“主推流断掉时，热点备份和本地录制都还能工作”留到后期或口头解释，现场没有留下能复查的记录。</li><li><strong>3.</strong> 别只推一路、别把直播当一次性；断流比画质差更致命。</li></ul></section><section><h2>延伸</h2><p><strong>10 分钟练习：</strong>用同一扇窗拍三条 10 秒，只改“测上传速度，目标码率的 1.5 倍才…”；比较高光、肤色和背景，选一条能直接剪的。</p></section>
<h2>验收</h2><ul><li>上行带宽至少是目标码率的 1.5 倍，余量有记录。</li><li>主推流断掉时，热点备份和本地录制都还能工作。</li><li>彩排记录里能查到断流时间、原因和恢复用了多久。</li></ul>

<!-- SOURCES_START -->
## 参考与延伸阅读

- [S67] [IETF：RFC 8216（HLS）](https://datatracker.ietf.org/doc/html/rfc8216) — 2026-11-26 访问。用于核对「直播先保“不断”，再保“好看”」一节的术语/方法/规则（HLS 协议规范，不是直播运营建议）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。
- [S28] [Netflix：合作伙伴帮助](https://partnerhelp.netflixstudios.com/) — 2026-11-26 访问。用于核对「现场」一节的术语/方法/规则（Netflix 交付帮助，不是通用平台规则）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。
- [S23] [SMPTE：标准入口](https://www.smpte.org/standards) — 2026-11-26 访问。用于核对「怎么做」一节的术语/方法/规则（SMPTE 标准入口，不是具体机型参数）；不核对其中由本页经验得出的数字、型号与现场结论，也不替代测试。
<!-- SOURCES_END -->

